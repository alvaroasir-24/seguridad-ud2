# Práctica 4: Laboratorio 802.1X (WPA2-Enterprise con FreeRADIUS)

**Módulo:** Seguridad y Alta Disponibilidad (2º ASIR — UD2)  
**Alumno:** Álvaro Martín  
**SSID:** `ASIR-ALVAROM`  
**Servidor FreeRADIUS:** Instancia AWS Debian 13 (`34.219.247.123` / `amr123.ddns.net`)  
**Documentación en PDF:** [Practica_8021X_FreeRADIUS_Alvaro_Martin.pdf](./Practica_8021X_FreeRADIUS_Alvaro_Martin.pdf)

---

## 1. Configuración de FreeRADIUS (AWS Debian 13)

Abrimos los puertos **UDP 1812** (autenticación) y **UDP 1813** (accounting) en el Security Group de AWS:

![Security Group AWS con UDP 1812 y 1813](./capturas/01_aws_sg_radius_1812_1813.png)

Instalamos FreeRADIUS (`3.2.7`), abrimos `1812,1813/udp` en `iptables` y guardamos la persistencia:

![Instalación FreeRADIUS y reglas iptables](./capturas/02_freeradius_iptables_version.png)

Probamos el servidor en local con `radtest alumno1 asir2024 localhost 0 testing123` y verificamos `Received Access-Accept` con el `Reply-Message`:

![radtest local en AWS](./capturas/03_radtest_local_aws.png)

---

## 2. Configuración del Access Point (`hostapd` + `dnsmasq` en `PC214`)

Liberamos `wlp1s0` de NetworkManager e instalamos `hostapd`, `dnsmasq`, `iptables-persistent` y `freeradius-utils`:

![Liberar wlp1s0 e instalar paquetes](./capturas/04_unmanaged_wifi_e_instalacion.png)

Configuramos `hostapd.conf` (`ASIR-ALVAROM`), `dnsmasq.conf` (`10.10.0.10–100`), NAT en `eno1` y verificamos `iw dev wlp1s0 info` (`type AP`):

![Punto de acceso ASIR-ALVAROM activo](./capturas/05_ap_hostapd_ASIR_ALVAROM.png)

---

## 3. Prueba Remota (`radtest` desde `PC214` hacia AWS)

Verificamos la comunicación RADIUS entre el AP (`PC214`) y FreeRADIUS en AWS (`34.219.247.123:1812`) con el *shared secret* `radius-secret-123`:

![radtest remoto hacia AWS](./capturas/06_radtest_remoto_aws.png)

---

## 4. Conexión de Cliente WiFi (`ASIR-ALVAROM`)

El dispositivo móvil se autentica mediante 802.1X en **`ASIR-ALVAROM`** y recibe IP por DHCP (`10.10.0.50`, puerta de enlace `10.10.0.1`):

![Cliente móvil conectado a ASIR-ALVAROM con IP DHCP](./capturas/07_cliente_movil_ip_dhcp.jpg)

Comprobamos salida a Internet a través del NAT del AP (`PC214`), mostrando la IP pública del instituto (`80.31.44.195`):

![Cliente móvil navegando por NAT](./capturas/08_cliente_movil_navegacion_nat.png)
