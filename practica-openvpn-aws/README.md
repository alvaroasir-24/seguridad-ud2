# Práctica 3: Servidor OpenVPN en Debian 13 (AWS EC2)

**Módulo:** Seguridad y Alta Disponibilidad (2º ASIR — UD2)  
**Alumno:** Álvaro Martín  

---

## 1. Antes de la VPN (Cliente)

- Interfaces de red y rutas originales del cliente (`ip a`, `ip r`)
- IP pública original del cliente antes de conectar (`curl ifconfig.me` / navegador)

*(Capturas pendientes en `capturas/`)*

---

## 2. Despliegue del Servidor OpenVPN en AWS

1. **Firewall Cloud (AWS Security Group):** Reglas de entrada (TCP 22, UDP 1194, TCP 80 temporal).
2. **Instalación de paquetes:** `openvpn`, `easy-rsa`, `certbot`, `iptables-persistent`.
3. **PKI privada (Easy-RSA):** `init-pki`, `build-ca`, `gen-dh`.
4. **Certificado del servidor (Let's Encrypt):** `certbot certonly --standalone -d <dominio>` y enlaces simbólicos.
5. **Configuración (`/etc/openvpn/server/server.conf`):** Subred `10.8.0.0/24`, `redirect-gateway`, DNS y cifrado.
6. **IP Forwarding, `iptables` y NAT:** `net.ipv4.ip_forward=1` y `MASQUERADE`.
7. **Servicio y automatización:** `openvpn-server@server` activo + `crontab` de renovación.
8. **Generación de cliente (`gen_client.sh`):** Creación y transferencia del `.ovpn`.

*(Capturas pendientes en `capturas/`)*

---

## 3. Con VPN (Comprobaciones)

- Conexión del cliente con el `.ovpn` generado (`Initialization Sequence Completed`)
- Interfaz `tun` y tabla de rutas en el cliente (`ip a`, `ip r`)
- Verificación de IP pública (cambia a la IP de la instancia AWS)
- Conectividad y resolución DNS (`ping 8.8.8.8`, `ping google.es`) y estado en el servidor (`openvpn-status.log`)

*(Capturas pendientes en `capturas/`)*
