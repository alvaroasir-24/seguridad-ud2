# Práctica: Túneles SSH (`-L`, `-R` y `-D`) con instancias EC2 de AWS

**Módulo:** Seguridad y Alta Disponibilidad (2º ASIR — UD2 / RA2)  
**Alumno:** Álvaro Martín  
**Enunciado:** [practica_tuneles_ssh_aws.md.pdf](./practica_tuneles_ssh_aws.md.pdf)

---

## Estructura de la práctica

- **Parte 0:** Preparación del entorno, verificación de huella TOFU y servicio interno (`nginx` en loopback)
- **Parte 1 (`-L`):** Reenvío local, exposición en red local y acceso a instancia privada
- **Parte 2 (`-R`):** Reenvío remoto y `GatewayPorts`
- **Parte 3 (`-D`):** Proxy SOCKS, acceso al VPC y comprobación de fuga DNS
- **Parte 4:** Verificación, endurecimiento de `sshd` e inventario

*(En construcción: se irán añadiendo las capturas en `capturas/` y la memoria en PDF).*
