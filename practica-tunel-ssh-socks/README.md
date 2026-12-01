# Práctica: Túnel SSH Dinámico con SOCKS Proxy

**Módulo:** Seguridad y Alta Disponibilidad (2º ASIR — UD2)  
**Alumno:** Álvaro Martín  
**PDF Parte 1 (SOCKS Proxy):** [Practica_Tunel_SSH_SOCKS_Alvaro_Martin.pdf](./Practica_Tunel_SSH_SOCKS_Alvaro_Martin.pdf)  
**PDF Parte 2 (Ampliación):** [Practica_Tunel_SSH_Ampliacion_Alvaro_Martin.pdf](./Practica_Tunel_SSH_Ampliacion_Alvaro_Martin.pdf)

---

# Parte 1 — Túnel SSH Dinámico con SOCKS Proxy (`-D`)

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

---

# Parte 2 — Ampliación: Túneles SSH (`-L`, `-R` y `-D`)

## 1. Reenvío Local (`-L`): Acceso al Servicio Web Interno

Lanzamos el túnel local desde el cliente hacia el puerto `80` de la instancia AWS:

```bash
ssh -i "alvaromartin.pem" -N -L 8080:localhost:80 admin@ec2-54-221-35-84.compute-1.amazonaws.com
```

![Túnel local -L 8080](./capturas_ampliacion/01_tunel_local_L_8080.png)

Accedemos en Firefox a `http://localhost:8080` y comprobamos que responde el servidor web interno de la instancia:

![Navegador localhost:8080](./capturas_ampliacion/02_navegador_localhost_8080.png)

Verificamos con `curl http://localhost` directamente en la instancia AWS que devuelve la misma página:

![curl localhost en instancia](./capturas_ampliacion/03_curl_localhost_instancia.png)

## 2. Exposición del Túnel a la Red Local (`0.0.0.0:8080`)

Lanzamos el túnel escuchando en todas las interfaces (`0.0.0.0:8080`) para permitir el acceso desde otros equipos de la red local:

```bash
ssh -i "alvaromartin.pem" -v -N -L 0.0.0.0:8080:localhost:80 admin@54.221.35.84
```

![Túnel local en 0.0.0.0:8080](./capturas_ampliacion/04_tunel_local_0000_8080.png)

Comprobamos el cortafuegos local (`ufw`) y abrimos el puerto `8080/tcp` para permitir las conexiones entrantes desde la LAN:

![Abrir puerto 8080 en UFW](./capturas_ampliacion/05_ufw_allow_8080.png)
