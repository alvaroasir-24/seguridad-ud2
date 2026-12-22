# Práctica 4: Laboratorio 802.1X (WPA2-Enterprise con FreeRADIUS)

**Módulo:** Seguridad y Alta Disponibilidad (2º ASIR — UD2)  
**Alumno:** Álvaro Martín  
**SSID:** `ASIR-ALVAROM`  
**Servidor FreeRADIUS:** Instancia AWS Debian 13 (`34.219.247.123` / `amr123.ddns.net`)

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

*(Capturas pendientes en `capturas/`)*

---

## 3. Pruebas Remotas, Cliente WiFi y Logs

*(Pendiente)*
