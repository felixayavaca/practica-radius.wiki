Welcome to the practica-radius wiki!

# 01-RADIUS

## 01 Arquitectura y Requisitos

```mermaid
flowchart LR
    W[Wi-Fi Client<br/>EAP-PEAP/MSCHAPv2] -->|802.1X / RADIUS| N[TP-Link NAS<br/>192.168.1.1]
    N -->|UDP 1812 auth<br/>UDP 1813 accounting| R[FreeRADIUS<br/>192.168.1.4]
    R -->|SQL / loopback| D[(MariaDB<br/>radius.radcheck)]
```

| Componente | Especificación |
|---|---|
| Servidor | AlmaLinux (RHEL-compatible), `192.168.1.4` |
| Autenticación | FreeRADIUS `radiusd` v3.2.8 |
| Base de datos | MariaDB; base `radius`; tabla `radcheck` |
| NAS | TP-Link router, `192.168.1.1` |
| Wi-Fi | WPA2-Enterprise, EAP-PEAP/MSCHAPv2 |
| Usuario QA | `felix_wifi` |
| Autor / curso | Felix Daniel Ayavaca Quezada — Control de Accesos (UCuenca) |

**[CAPTURA 1]** Diagrama/topología con IP del servidor, NAS y cliente Wi-Fi.

## 02 Despliegue y Configuración

Ejecutar como administrador. Mantener MariaDB escuchando solo en loopback. Sustituir `CAMBIAR_CLAVE_DB` por una contraseña fuerte antes de ejecutar.

```bash
sudo dnf install -y freeradius freeradius-utils freeradius-mysql mariadb-server
sudo systemctl enable --now mariadb
sudo systemctl enable radiusd
sudo mariadb-secure-installation
sudo mariadb -e "CREATE DATABASE radius;"
sudo mariadb -e "CREATE USER 'radius'@'localhost' IDENTIFIED BY 'CAMBIAR_CLAVE_DB'; GRANT ALL PRIVILEGES ON radius.* TO 'radius'@'localhost'; FLUSH PRIVILEGES;"
sudo mariadb radius < /etc/raddb/mods-config/sql/main/mysql/schema.sql
```

Configure certificados y usuario:

```bash
sudo /etc/raddb/certs/bootstrap
sudo chown -R radiusd:radiusd /etc/raddb/certs
sudo chmod 640 /etc/raddb/certs/server.pem /etc/raddb/certs/server.key
sudo mariadb radius -e "INSERT INTO radcheck (username,attribute,op,value) VALUES ('felix_wifi','Cleartext-Password',':=','CAMBIAR_CLAVE_WIFI');"
sudo mariadb radius -e "SELECT username,attribute,op FROM radcheck WHERE username='felix_wifi';"
```

Configure `/etc/raddb/mods-available/sql`: driver `rlm_sql_mysql`, dialect `mysql`, server `localhost`, login `radius`, contraseña DB anterior y radius_db `radius`.

```bash
sudo ln -s ../mods-available/sql /etc/raddb/mods-enabled/sql
sudoedit /etc/raddb/mods-available/sql
sudoedit /etc/raddb/sites-enabled/default
sudoedit /etc/raddb/sites-enabled/inner-tunnel
```

En `default`, habilite `sql` en `authorize {}`, `accounting {}` y `post-auth {}`. En `inner-tunnel`, habilite `sql` en `authorize {}` para PEAP. Use `sql` (no `-sql`) en `authorize`.

Configure NAS:

```bash
sudoedit /etc/raddb/clients.conf
```

Añada:

```text
client tplink-router {
    ipaddr = 192.168.1.1
    secret = SecretoRouter2026
    nastype = other
}
```

En TP-Link use RADIUS `192.168.1.4`, autenticación UDP `1812`, accounting UDP `1813`, el mismo secret y WPA2-Enterprise PEAP/MSCHAPv2.

```bash
sudo radiusd -C
sudo systemctl restart radiusd
sudo systemctl --no-pager --full status radiusd
```

**[CAPTURA 2]** Configuración del TP-Link y `clients.conf` (ocultar secrets al compartir).

## 03 Aseguramiento Seguridad SELinux/Firewall

| Puerto | Protocolo | Origen/destino | Política |
|---|---|---|---|
| 1812 | UDP | NAS → RADIUS | Permitir autenticación |
| 1813 | UDP | NAS → RADIUS | Permitir accounting si está habilitado |
| 3306 | TCP | Loopback local únicamente | No abrir en firewall; MariaDB no escucha en red |
| 22 | TCP | Red administrativa → servidor | SSH solo desde red administrativa |

Reemplace la red administrativa si difiere de `192.168.1.0/24`.

```bash
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.1/32" port port="1812" protocol="udp" accept'
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.1/32" port port="1813" protocol="udp" accept'
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" port port="22" protocol="tcp" accept'
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
sudo ss -lntup
```

No agregue regla de entrada para `3306/tcp`. Compruebe binding:

```bash
sudo mariadb -e "SHOW VARIABLES LIKE 'bind_address';"
sudo grep -Rni '^[[:space:]]*bind-address' /etc/my.cnf /etc/my.cnf.d 2>/dev/null
```

Fije `bind-address=127.0.0.1` en configuración MariaDB si es necesario y reinicie MariaDB. SELinux debe seguir Enforcing:

```bash
getenforce
sudo ls -Z /etc/raddb /etc/raddb/certs
sudo semanage port -l | grep -E 'radius|181[23]'
sudo restorecon -Rv /etc/raddb
```

**[CAPTURA 3]** `getenforce`, firewall y listeners; confirme que 3306 solo está en loopback.

## 04 Pruebas de Aceptación y Troubleshooting

Ejecute debug en una terminal y las pruebas en otra:

```bash
sudo systemctl stop radiusd
sudo radiusd -X
```

```bash
radtest felix_wifi 'CAMBIAR_CLAVE_WIFI' 127.0.0.1 0 testing123
radtest felix_wifi 'CLAVE_INCORRECTA' 127.0.0.1 0 testing123
```

Esperado: `Access-Accept` y luego `Access-Reject`. `testing123` corresponde al cliente localhost predeterminado; confirme su valor localmente. Para EAP real, mantenga `radiusd -X` y conecte el cliente Wi-Fi al TP-Link con PEAP/MSCHAPv2. Detenga con Ctrl+C y reactive el servicio.

**[CAPTURA 4]** Salida Accept/Reject y negociación EAP en `radiusd -X`; oculte contraseñas/secrets.

| Error | Causa | Corrección |
|---|---|---|
| `rlm_eap_tls: ... certificate ... not found` | Certificados ausentes, ruta errónea o permisos/etiquetas | Ejecutar `sudo /etc/raddb/certs/bootstrap`; revisar rutas de `/etc/raddb/mods-enabled/eap`; aplicar `sudo chown -R radiusd:radiusd /etc/raddb/certs && sudo restorecon -Rv /etc/raddb/certs`; validar `sudo radiusd -C`. |
| PEAP rechaza usuario; SQL no aparece en `inner-tunnel` | SQL deshabilitado en `inner-tunnel` o credenciales DB erróneas | Habilitar `sql` en `authorize {}` de `/etc/raddb/sites-enabled/inner-tunnel`; verificar enlace `mods-enabled/sql`, conexión MariaDB y `radiusd -X`. |
| No llegan peticiones / `Ignoring request` / `Invalid Message-Authenticator` | Firewall bloquea UDP o secret/IP NAS no coincide | Permitir UDP 1812/1813 desde `192.168.1.1`; igualar IP origen y secret en TP-Link y `clients.conf`; revisar `sudo tcpdump -ni any host 192.168.1.1 and udp`. |


