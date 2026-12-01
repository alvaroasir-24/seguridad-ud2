# Práctica: Túnel SSH Dinámico con SOCKS Proxy

**Módulo:** Seguridad y Alta Disponibilidad (2º ASIR — UD2)  
**Documentación:** [Practica_Tunel_SSH_SOCKS_Alvaro_Martin.pdf](./Practica_Tunel_SSH_SOCKS_Alvaro_Martin.pdf)

## Resumen de pasos y capturas

1. **Preparación del servidor (AWS Debian):** Verificación de `ssh.service` activo y `AllowTcpForwarding yes` en `/etc/ssh/sshd_config`.
   - `capturas/01_estado_ssh_servidor.png`
   - `capturas/02_sshd_config.png`
2. **Creación del túnel SSH:** `ssh -i "alvaromartin.pem" -NfD 9999 admin@ec2-54-221-35-84.compute-1.amazonaws.com`
   - `capturas/03_crear_tunel_ssh.png`
3. **Verificación del puerto y cierre:** `ss -tlnp | grep 9999` y `pkill -f "9999"`.
   - `capturas/07_verificar_y_cerrar_tunel.png`
4. **Configuración de Firefox:** Proxy SOCKS v5 en `127.0.0.1:9999` con DNS sobre SOCKS v5.
   - `capturas/04_firefox_proxy_socks5.png`
5. **Comprobación de IP pública (`54.221.35.84`):** Desde Firefox y `curl --socks5 127.0.0.1:9999 https://icanhazip.com`.
   - `capturas/05_firefox_ip_publica.png`
   - `capturas/06_curl_socks5.png`
