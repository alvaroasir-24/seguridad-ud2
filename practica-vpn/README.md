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

Activamos la conexión VPN `vpnbook-ca149-tcp80`:

![VPN conectada en GUI](./capturas/01_vpn_conectada_gui.png)

## 2. Pruebas de Conectividad

Comprobamos la conectividad ICMP hacia `8.8.8.8` con `ping -c 4 8.8.8.8`:

![Ping a 8.8.8.8](./capturas/04_ping_8888.png)
