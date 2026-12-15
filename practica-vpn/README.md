# Práctica: Configuración y Análisis de OpenVPN

**Módulo:** Seguridad y Alta Disponibilidad (2º ASIR — UD2)  
**Alumno:** Álvaro Martín  
**Guía del laboratorio:** [Laboratorio_OpenVPN_Ubuntu_22.04.pdf](./Laboratorio_OpenVPN_Ubuntu_22.04.pdf)

---

## 1. Antes de la VPN

Comprobamos las interfaces de red (`ip a`) y la tabla de rutas (`ip r`) sin ninguna interfaz `tun` activa, saliendo por `eno1` (`172.26.0.1`):

![Interfaces y rutas antes de la VPN](./capturas/00a_antes_vpn_ip_rutas.png)

Verificamos nuestra IP pública original (`80.31.44.195`):

![IP pública antes de la VPN](./capturas/00b_antes_vpn_ip_publica.png)

---

## 2. Configuración de OpenVPN

Revisamos las directivas del archivo `.ovpn` (`client`, `dev tun3`, `proto tcp`, `remote`, `redirect-gateway`, etc.):

![Contenido del archivo .ovpn](./capturas/03_archivo_ovpn.png)

Configuramos el perfil VPN en el gestor de red con la pasarela, usuario `vpnbook` y su certificado CA:

![Configuración VPN en GUI](./capturas/02_configuracion_vpn_gui.png)

Perfiles OpenVPN importados en el gestor de red:

![Perfiles VPN en GUI](./capturas/01_perfiles_vpn_gui.png)

---

## 3. Con VPN

Con la VPN activa comprobamos la interfaz virtual `tun3` (`10.102.65.182 peer 10.102.65.181/32`) y las pruebas de `ping`:

![Interfaz tun3 y ping a 8.8.8.8](./capturas/04_tun3_y_ping_8888.png)

Verificamos conectividad IP (`ping 8.8.8.8`) y resolución DNS (`ping google.es`) a través del túnel VPN:

![Ping 8.8.8.8 y google.es con VPN](./capturas/05_ping_8888_y_google_vpn.png)

Comprobamos que nuestra IP pública ha cambiado a la del servidor VPN (`5.196.64.200`):

![IP pública con VPN](./capturas/06_ip_publica_vpn.png)

Comprobamos conectividad y escaneo de puertos (`ping` y `nmap -sV`) hacia otro equipo conectado dentro de la misma red VPN (`10.102.64.22`):

![Ping y nmap a cliente VPN 10.102.64.22](./capturas/07_ping_y_nmap_cliente_vpn.png)
