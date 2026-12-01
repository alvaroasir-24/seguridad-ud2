# Práctica: Túnel SSH Dinámico con SOCKS Proxy

**Módulo:** Seguridad y Alta Disponibilidad (2º ASIR — UD2)  
**Alumno:** Álvaro Martín  
**Documentación en PDF:** [Practica_Tunel_SSH_SOCKS_Alvaro_Martin.pdf](./Practica_Tunel_SSH_SOCKS_Alvaro_Martin.pdf)

---

## 1. Preparación del Servidor SSH (AWS Debian)

Verificamos que el servicio `ssh` está activo con `sudo systemctl status ssh`:

![Estado del servicio SSH](./capturas/01_estado_ssh_servidor.png)

Comprobamos en `/etc/ssh/sshd_config` que `AllowTcpForwarding yes` está habilitado por defecto:

![Configuración sshd_config](./capturas/02_sshd_config.png)

## 2. Creación del Túnel SSH Dinámico

Desde el cliente local lanzamos el túnel SOCKS en el puerto `9999` en segundo plano (`-NfD`) contra la instancia AWS:

```bash
ssh -i "alvaromartin.pem" -NfD 9999 admin@ec2-54-221-35-84.compute-1.amazonaws.com
```

![Creación del túnel SSH](./capturas/03_crear_tunel_ssh.png)

También probamos el modo *verbose* (`-vND 9999`) para ver el detalle de la negociación SSH y el cifrado:

![Túnel SSH en modo verbose](./capturas/03b_tunel_ssh_verbose.png)

## 3. Verificación y Cierre del Túnel

Comprobamos con `ss -tlnp | grep 9999` que el puerto local `127.0.0.1:9999` está escuchando (y cerramos el proceso al finalizar con `pkill -f "9999"`):

![Verificación del puerto 9999](./capturas/07_verificar_y_cerrar_tunel.png)

## 4. Configuración de Firefox

Configuramos el proxy manual en Firefox apuntando a `127.0.0.1:9999` con **SOCKS v5** y **DNS proxy usando SOCKS v5** activados:

![Configuración proxy Firefox](./capturas/04_firefox_proxy_socks5.png)

## 5. Comprobación de Navegación por el Túnel

Al consultar nuestra IP pública desde Firefox, aparece la IP de la instancia AWS (`54.221.35.84`):

![IP pública en Firefox](./capturas/05_firefox_ip_publica.png)

Verificamos lo mismo desde la terminal usando `curl --socks5 127.0.0.1:9999 https://icanhazip.com`:

![Comprobación con curl](./capturas/06_curl_socks5.png)

## 6. Preguntas de Reflexión

- **Túnel dinámico (-D) vs local (-L):** `-L` redirige un único puerto y destino fijo; `-D` crea un proxy SOCKS5 flexible para cualquier destino y puerto.
- **Seguridad en redes públicas:** Sí, todo el tráfico entre cliente y servidor SSH va cifrado, evitando interceptación en redes Wi-Fi abiertas.
- **Tráfico UDP:** SSH solo encapsula TCP; el tráfico UDP no pasa por el túnel salvo que se use un encapsulador adicional.
- **Diferencia frente a una VPN:** El túnel SSH actúa a nivel de aplicación (requiere configurar cada programa o `proxychains`), mientras que una VPN enruta todo el tráfico del sistema a nivel de red.
