# Práctica 3: Servidor OpenVPN en Debian 13 (AWS EC2)

**Módulo:** Seguridad y Alta Disponibilidad (2º ASIR — UD2)  
**Alumno:** Álvaro Martín  

---

## 1. Antes de la VPN (Cliente)

Comprobamos las interfaces de red y la tabla de rutas originales del cliente (`ip a && ip r`) sin ningún túnel activo:

![Interfaces y rutas antes de la VPN](./capturas/01_antes_vpn_ip_rutas.png)

Verificamos nuestra IP pública original antes de conectar (`80.31.44.195`):

![IP pública antes de la VPN](./capturas/02_antes_vpn_ip_publica.png)

---

## 2. Despliegue del Servidor OpenVPN en AWS

### 2.1. Firewall Cloud (AWS Security Group)
Configuramos las reglas de entrada necesarias en el Security Group (SSH 22, HTTP 80 temporal para Let's Encrypt y OpenVPN 1194):

![Reglas de entrada Security Group AWS](./capturas/03_aws_security_group.png)

---

## 3. Con VPN (Comprobaciones)

*(Pendiente)*
