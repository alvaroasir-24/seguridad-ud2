# Práctica 3: Servidor OpenVPN en Debian 13 (AWS EC2)

**Módulo:** Seguridad y Alta Disponibilidad (2º ASIR — UD2)  
**Alumno:** Álvaro Martín  
**Dominio:** `amr123.ddns.net` (`34.219.247.123`)  
**Documentación en PDF:** [Practica_OpenVPN_AWS_Alvaro_Martin.pdf](./Practica_OpenVPN_AWS_Alvaro_Martin.pdf)

---

## 1. Antes de la VPN (Cliente)

Comprobamos las interfaces de red y la tabla de rutas originales del cliente (`ip a && ip r`) sin ningún túnel activo:

![Interfaces y rutas antes de la VPN](./capturas/01_antes_vpn_ip_rutas.png)

Verificamos nuestra IP pública original antes de conectar (`80.31.44.195`):

![IP pública antes de la VPN](./capturas/02_antes_vpn_ip_publica.png)

---

## 2. Despliegue del Servidor OpenVPN en AWS

### 2.1. Firewall Cloud (AWS Security Group)
Configuramos las reglas de entrada necesarias en el Security Group (**UDP 1194** para OpenVPN, **TCP 80** temporal para Let's Encrypt y **TCP 22** para SSH):

![Reglas de entrada Security Group AWS](./capturas/03_aws_security_group.png)

### 2.2. Instalación de Paquetes
Instalamos `openvpn`, `easy-rsa`, `certbot` e `iptables-persistent`, y verificamos la versión de OpenVPN (`2.6.14`):

![Versión de OpenVPN instalada](./capturas/04_openvpn_version.png)

### 2.3. PKI Privada (Easy-RSA)
Inicializamos la PKI en `/etc/openvpn/server/easy-rsa/`:

![Inicialización PKI Easy-RSA](./capturas/05a_easyrsa_init_pki.png)

Creamos la Autoridad Certificadora raíz (`CN=alvarango`) e iniciamos la generación de parámetros Diffie-Hellman:

![Creación de CA con Easy-RSA](./capturas/05b_easyrsa_build_ca.png)

Finalizamos los parámetros Diffie-Hellman de 2048 bits:

![Parámetros DH generados](./capturas/05c_easyrsa_gen_dh.png)

Copiamos `ca.crt` y `dh.pem` a `/etc/openvpn/server/`:

![Archivos ca.crt y dh.pem en /etc/openvpn/server/](./capturas/05d_server_dir_ca_dh.png)

### 2.4. Certificado del Servidor (Let's Encrypt)
Obtenemos el certificado TLS para el dominio `amr123.ddns.net` mediante `certbot certonly --standalone`:

![Certificado Let's Encrypt obtenido](./capturas/06a_certbot_amr123.png)

Creamos los enlaces simbólicos `server-le.crt` y `server-le.key` en `/etc/openvpn/server/`:

![Enlaces simbólicos server-le](./capturas/06b_symlinks_server_le.png)

### 2.5. Configuración del Servidor (`server.conf`)
Creamos `/etc/openvpn/server/server.conf` con la subred `10.8.0.0/24`, protocolo UDP `1194`, `redirect-gateway`, DNS `8.8.8.8` y los certificados configurados:

![Contenido de server.conf](./capturas/07_server_conf.png)

### 2.6. Firewall Interno (`iptables`) y NAT
Habilitamos IP Forwarding y añadimos las reglas de `INPUT`, `FORWARD` y `MASQUERADE` en `ens5`:

![Reglas iptables y NAT](./capturas/08_iptables_nat.png)

### 2.7. Servicio OpenVPN y Automatización (`crontab`)
Habilitamos e iniciamos `openvpn-server@server` (`active (running)` / `Initialization Sequence Completed`):

![Servicio OpenVPN activo](./capturas/09a_servicio_openvpn_activo.png)

Configuramos la renovación automática del certificado Let's Encrypt en `crontab`:

![Crontab de renovación Certbot](./capturas/09b_crontab_certbot.png)

### 2.8. Generación y Transferencia del Cliente (`.ovpn`)
Descargamos el perfil generado (`cliente_portatil.ovpn`) mediante `scp`:

![Descarga del archivo cliente_portatil.ovpn con scp](./capturas/10_scp_cliente_ovpn.png)

---

## 3. Con VPN (Comprobaciones)

Lanzamos la conexión OpenVPN desde el cliente con `sudo openvpn --config cliente_portatil.ovpn`:

![Conexión del cliente OpenVPN](./capturas/11_conexion_cliente_openvpn.png)

Verificamos la interfaz `tun0` (`10.8.0.2/24`), las rutas `0.0.0.0/1` y `128.0.0.0/1` vía `10.8.0.1`, la nueva IP pública (`34.219.247.123`, IP de AWS) y los pings a `8.8.8.8` y `google.es`:

![Interfaz tun0, rutas, IP pública AWS y pings](./capturas/12_tun0_rutas_ip_pings.png)

Comprobamos en el servidor AWS (`/var/log/openvpn/openvpn-status.log`) que el cliente figura conectado con `10.8.0.2` y cifrado `AES-256-GCM`:

![Log de estado en el servidor OpenVPN](./capturas/13_openvpn_status_log.png)
