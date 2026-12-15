# Práctica: Configuración y Análisis de OpenVPN

**Módulo:** Seguridad y Alta Disponibilidad (2º ASIR — UD2)  
**Alumno:** Álvaro Martín  
**Guía del laboratorio:** [Laboratorio_OpenVPN_Ubuntu_22.04.pdf](./Laboratorio_OpenVPN_Ubuntu_22.04.pdf)

---

## 1. Configuración y Conexión a OpenVPN

Revisamos las directivas del archivo `vpnbook-ca149-tcp80.ovpn` (`client`, `dev tun3`, `proto tcp`, `remote 144.217.253.149 80`, `redirect-gateway`, etc.):

![Contenido del archivo .ovpn](./capturas/03_archivo_ovpn.png)

Configuramos el perfil VPN en el gestor de red con la pasarela `144.217.253.149:80`, usuario `vpnbook` y su certificado CA:

![Configuración VPN en GUI](./capturas/02_configuracion_vpn_gui.png)

Perfiles OpenVPN importados en el gestor de red (`tcp80` y `udp25000`):

![Perfiles VPN en GUI](./capturas/01_perfiles_vpn_gui.png)

## 2. Verificación de Interfaz TUN y Conectividad

Comprobamos la interfaz virtual `tun3` (`10.102.65.182 peer 10.102.65.181/32`) y la conectividad con `ping 8.8.8.8`:

![Interfaz tun3 y ping a 8.8.8.8](./capturas/04_tun3_y_ping_8888.png)

Verificamos la conectividad IP (`ping 8.8.8.8`) y la resolución DNS (`ping google.es`) con la VPN activa:

![Ping 8.8.8.8 y google.es con VPN](./capturas/05_ping_8888_y_google_vpn.png)

Comprobamos que nuestra IP pública ha cambiado a la del servidor VPN (`5.196.64.200`):

![IP pública con VPN](./capturas/06_ip_publica_vpn.png)
