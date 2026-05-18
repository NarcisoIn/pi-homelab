# Setup Guide

Step-by-step instructions to reproduce this homelab from scratch on a Raspberry Pi 5.

[English](#english) · [Español](#español)

---

## English

## Requirements

- Raspberry Pi 5 (4GB or 8GB RAM)
- NVMe M.2 SSD + PCIe adapter for Raspberry Pi 5, or microSD card (32GB minimum, High Endurance recommended)
- Another computer to flash the OS image
- Local network with router access
- Telegram account (for docker-controller-bot)
- Tailscale account (free tier is sufficient)

---

## 1. Flash the OS

**1.1** Download and install [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on your computer.

**1.2** Open Raspberry Pi Imager and select:
- Device: Raspberry Pi 5
- OS: Raspberry Pi OS Lite (64-bit) — no desktop needed for a headless server
- Storage: your SSD or microSD

**1.3** Before writing, click the settings gear icon and configure:
- Hostname: `raspberrypi` (or your preference)
- Enable SSH: yes, with password authentication
- Username: `pi`
- Password: set a strong password
- WiFi: set your SSID and password if connecting wirelessly
- Locale and timezone: set accordingly

**1.4** Write the image and insert the SSD/SD into the Pi.

---

## 2. First Boot and SSH Access

**2.1** Power on the Pi and wait ~60 seconds for the first boot to complete.

**2.2** Find the Pi's IP address from your router's DHCP client list, or use:

```bash
nmap -sn 192.168.1.0/24
```

**2.3** Connect via SSH:

```bash
ssh pi@<PI_IP>
```

**2.4** Update the system:

```bash
sudo apt update && sudo apt upgrade -y
```

---

## 3. Reserve a Static IP via DHCP

Assign a fixed IP to the Pi from your router's admin panel so it never changes. This is critical for DNS stability.

Log into your router (typically `192.168.1.1` or `192.168.1.254`) → find the DHCP reservation or static lease section → bind the Pi's MAC address to a fixed IP (e.g. `192.168.1.10`).

To find the Pi's MAC address:

```bash
ip link show wlan0   # WiFi
ip link show eth0    # Ethernet
```

Reboot the Pi after reserving the IP to confirm it takes effect:

```bash
sudo reboot
```

---

## 4. Install Docker

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker pi
newgrp docker
```

Verify:

```bash
docker version
```

Enable Docker to start on boot:

```bash
sudo systemctl enable docker
```

---

## 5. Install Portainer

Portainer provides a web UI to manage all Docker stacks and containers.

```bash
docker volume create portainer_data

docker run -d \
  --name portainer \
  --restart always \
  -p 8000:8000 \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  portainer/portainer-ce:latest
```

Access Portainer at `https://<PI_IP>:9443` and create your admin account on first login.

> After initial setup, all subsequent stacks are deployed from Portainer → Stacks → Add stack.

---

## 6. Install Tailscale

Tailscale provides encrypted remote access to the Pi and the entire LAN without opening router ports.

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Follow the authentication URL printed in the terminal. After authenticating:

```bash
sudo systemctl enable tailscaled
```

To enable subnet routing (access all LAN devices remotely, not just the Pi):

```bash
sudo tailscale up --advertise-routes=192.168.1.0/24
```

Approve the subnet route from the Tailscale admin panel at `tailscale.com/admin`.

---

## 7. Deploy Pi-hole

Pi-hole acts as the network-wide DNS server and ad/content blocker.

**7.1** Create the data directory:

```bash
mkdir -p /home/pi/pihole
```

**7.2** In Portainer → Stacks → Add stack, paste the contents of `stacks/pihole/docker-compose.yml`. Set the environment variable `PIHOLE_PASSWORD` to a strong password and deploy.

**7.3** Configure your router to use the Pi as DNS server. In your router's DHCP settings, set the primary DNS to the Pi's static IP (e.g. `192.168.1.10`). Set a secondary DNS (e.g. `1.1.1.1`) as fallback in case the Pi is unavailable.

**7.4** Reconnect all devices to WiFi to pick up the new DNS assignment.

Verify Pi-hole is resolving DNS:

```bash
nslookup google.com <PI_IP>
```

Access the Pi-hole dashboard at `http://<PI_IP>/admin`.

---

## 8. Deploy docker-controller-bot

Allows controlling Docker containers directly from Telegram.

**8.1** Get your Telegram bot token from [@BotFather](https://t.me/BotFather) and your Telegram user ID from [@userinfobot](https://t.me/userinfobot).

**8.2** Create the schedule directory:

```bash
mkdir -p /home/pi/docker-controller-bot/schedule
```

**8.3** In Portainer → Stacks → Add stack, paste `stacks/docker-controller-bot/docker-compose.yml`. Set `TELEGRAM_TOKEN` and `TELEGRAM_ADMIN` and deploy.

---

## 9. Deploy n8n

Self-hosted workflow automation platform.

**9.1** Create the data directory with correct ownership (n8n runs as UID 1000):

```bash
mkdir -p /home/pi/n8n/data
sudo chown -R 1000:1000 /home/pi/n8n/data
```

**9.2** In Portainer → Stacks → Add stack, paste `stacks/n8n/docker-compose.yml` and deploy.

Access n8n at `http://<PI_IP>:5678` or via Tailscale IP. Create your account on first login.

> n8n is intentionally kept off the public internet. Access via Tailscale only.

---

## Optional Services

The following services can be deployed using the same pattern (Portainer → Stacks → Add stack) with the compose files in the `stacks/` directory:

| Service | Compose file | Notes |
|---|---|---|
| Nextcloud | `stacks/nextcloud/` | Self-hosted file storage. Access on port 8080. |
| Minecraft | `stacks/minecraft-server/` | Fabric server. Requires port 25565 open or Tailscale access. |
| Cloudflare Tunnel | `stacks/cloudflared/` | For public HTTPS exposure of any service. Requires a Cloudflare account and tunnel token. |
| WireGuard (wg-easy) | `stacks/wireguard/` | Self-hosted VPN. Requires the `wireguard` kernel module. Currently not functional on this Raspberry Pi OS build — under investigation. |

---

## Verification Checklist

After completing the setup, verify the following:

- [ ] SSH access works from the local network
- [ ] Tailscale is connected and the Pi is reachable from another device
- [ ] Portainer is accessible at `https://<PI_IP>:9443`
- [ ] Pi-hole dashboard loads at `http://<PI_IP>/admin`
- [ ] DNS queries are resolving through Pi-hole (check the query log)
- [ ] docker-controller-bot responds in Telegram
- [ ] n8n is accessible at `http://<TAILSCALE_IP>:5678`
- [ ] All containers show healthy or running status in Portainer

---

## Troubleshooting

**Pi not reachable after boot**
Check that the static DHCP lease is active in the router. If connecting via WiFi, confirm the credentials were set correctly in Raspberry Pi Imager before flashing.

**Network loses DNS when Pi is down**
Ensure a secondary DNS (e.g. `1.1.1.1`) is configured in the router's DHCP settings as fallback.

**n8n fails to start with permission error**
The bind mount directory must be owned by UID 1000. Run `sudo chown -R 1000:1000 /home/pi/n8n/data` and redeploy the stack.

**Portainer shows stacks as "Limited" control**
Stacks created outside of Portainer (via CLI or direct Docker commands) show as limited. Remove and recreate them through Portainer → Stacks → Add stack using the compose files in this repository to regain full control.

**Pi-hole not filtering on a device**
The device may have DNS-over-HTTPS enabled in the browser or a private DNS profile installed at the OS level. Disable DoH in browser settings and remove any third-party DNS profiles from the device's network configuration.

---

## Español

Instrucciones paso a paso para reproducir este homelab desde cero en una Raspberry Pi 5.

---

## Requisitos

- Raspberry Pi 5 (4GB u 8GB RAM)
- SSD NVMe M.2 + adaptador PCIe para Raspberry Pi 5, o tarjeta microSD (mínimo 32GB, High Endurance recomendada)
- Otra computadora para flashear la imagen del SO
- Acceso a la red local y al router
- Cuenta de Telegram (para docker-controller-bot)
- Cuenta de Tailscale (el plan gratuito es suficiente)

---

## 1. Flashear el SO

**1.1** Descarga e instala [Raspberry Pi Imager](https://www.raspberrypi.com/software/) en tu computadora.

**1.2** Abre Raspberry Pi Imager y selecciona:
- Device: Raspberry Pi 5
- OS: Raspberry Pi OS Lite (64-bit) — no se necesita escritorio para un servidor headless
- Storage: tu SSD o microSD

**1.3** Antes de escribir, haz clic en el ícono de configuración y configura:
- Hostname: `raspberrypi` (o el que prefieras)
- Enable SSH: sí, con autenticación por contraseña
- Username: `pi`
- Password: establece una contraseña fuerte
- WiFi: configura tu SSID y contraseña si conectas de forma inalámbrica
- Locale y timezone: configura según tu región

**1.4** Escribe la imagen e inserta el SSD/SD en la Pi.

---

## 2. Primer Arranque y Acceso SSH

**2.1** Enciende la Pi y espera ~60 segundos a que complete el primer arranque.

**2.2** Encuentra la IP de la Pi en la lista de clientes DHCP de tu router, o usa:

```bash
nmap -sn 192.168.1.0/24
```

**2.3** Conéctate vía SSH:

```bash
ssh pi@<IP_DE_LA_PI>
```

**2.4** Actualiza el sistema:

```bash
sudo apt update && sudo apt upgrade -y
```

---

## 3. Reservar una IP Estática vía DHCP

Asigna una IP fija a la Pi desde el panel de tu router para que nunca cambie. Esto es crítico para la estabilidad del DNS.

Entra al router (típicamente `192.168.1.1` o `192.168.1.254`) → busca la sección de reservas DHCP o leases estáticos → vincula la dirección MAC de la Pi a una IP fija (ej. `192.168.1.10`).

Para encontrar la MAC de la Pi:

```bash
ip link show wlan0   # WiFi
ip link show eth0    # Ethernet
```

Reinicia la Pi después de reservar la IP para confirmar que toma efecto:

```bash
sudo reboot
```

---

## 4. Instalar Docker

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker pi
newgrp docker
```

Verifica:

```bash
docker version
```

Habilita Docker para que arranque con el sistema:

```bash
sudo systemctl enable docker
```

---

## 5. Instalar Portainer

Portainer provee una UI web para administrar todos los stacks y contenedores Docker.

```bash
docker volume create portainer_data

docker run -d \
  --name portainer \
  --restart always \
  -p 8000:8000 \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  portainer/portainer-ce:latest
```

Accede a Portainer en `https://<IP_DE_LA_PI>:9443` y crea tu cuenta de administrador en el primer login.

> Después de la configuración inicial, todos los stacks siguientes se despliegan desde Portainer → Stacks → Add stack.

---

## 6. Instalar Tailscale

Tailscale provee acceso remoto cifrado a la Pi y a toda la LAN sin abrir puertos en el router.

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Sigue la URL de autenticación que aparece en la terminal. Después de autenticarte:

```bash
sudo systemctl enable tailscaled
```

Para habilitar subnet routing (acceder a todos los dispositivos LAN de forma remota, no solo la Pi):

```bash
sudo tailscale up --advertise-routes=192.168.1.0/24
```

Aprueba la ruta de subred desde el panel de administración de Tailscale en `tailscale.com/admin`.

---

## 7. Desplegar Pi-hole

Pi-hole actúa como servidor DNS de toda la red y bloqueador de contenido.

**7.1** Crea el directorio de datos:

```bash
mkdir -p /home/pi/pihole
```

**7.2** En Portainer → Stacks → Add stack, pega el contenido de `stacks/pihole/docker-compose.yml`. Establece la variable de entorno `PIHOLE_PASSWORD` con una contraseña fuerte y despliega.

**7.3** Configura tu router para usar la Pi como servidor DNS. En los ajustes DHCP del router, establece el DNS primario como la IP estática de la Pi (ej. `192.168.1.10`). Establece un DNS secundario (ej. `1.1.1.1`) como fallback en caso de que la Pi no esté disponible.

**7.4** Reconecta todos los dispositivos al WiFi para que reciban la nueva asignación DNS.

Verifica que Pi-hole está resolviendo DNS:

```bash
nslookup google.com <IP_DE_LA_PI>
```

Accede al dashboard de Pi-hole en `http://<IP_DE_LA_PI>/admin`.

---

## 8. Desplegar docker-controller-bot

Permite controlar contenedores Docker directamente desde Telegram.

**8.1** Obtén tu token de bot de Telegram desde [@BotFather](https://t.me/BotFather) y tu user ID de Telegram desde [@userinfobot](https://t.me/userinfobot).

**8.2** Crea el directorio de schedules:

```bash
mkdir -p /home/pi/docker-controller-bot/schedule
```

**8.3** En Portainer → Stacks → Add stack, pega `stacks/docker-controller-bot/docker-compose.yml`. Establece `TELEGRAM_TOKEN` y `TELEGRAM_ADMIN` y despliega.

---

## 9. Desplegar n8n

Plataforma de automatización de workflows self-hosted.

**9.1** Crea el directorio de datos con el ownership correcto (n8n corre como UID 1000):

```bash
mkdir -p /home/pi/n8n/data
sudo chown -R 1000:1000 /home/pi/n8n/data
```

**9.2** En Portainer → Stacks → Add stack, pega `stacks/n8n/docker-compose.yml` y despliega.

Accede a n8n en `http://<IP_DE_LA_PI>:5678` o vía la IP de Tailscale. Crea tu cuenta en el primer login.

> n8n se mantiene intencionalmente fuera del internet público. Acceso solo vía Tailscale.

---

## Servicios Opcionales

Los siguientes servicios se pueden desplegar con el mismo patrón (Portainer → Stacks → Add stack) usando los archivos compose en el directorio `stacks/`:

| Servicio | Archivo compose | Notas |
|---|---|---|
| Nextcloud | `stacks/nextcloud/` | Almacenamiento de archivos self-hosted. Acceso en puerto 8080. |
| Minecraft | `stacks/minecraft-server/` | Servidor Fabric. Requiere puerto 25565 abierto o acceso vía Tailscale. |
| Cloudflare Tunnel | `stacks/cloudflared/` | Para exposición HTTPS pública de cualquier servicio. Requiere cuenta Cloudflare y token de tunnel. |
| WireGuard (wg-easy) | `stacks/wireguard/` | VPN self-hosted. Requiere el módulo de kernel `wireguard`. Actualmente no funcional en esta build de Raspberry Pi OS — en investigación. |

---

## Checklist de Verificación

Después de completar el setup, verifica lo siguiente:

- [ ] El acceso SSH funciona desde la red local
- [ ] Tailscale está conectado y la Pi es alcanzable desde otro dispositivo
- [ ] Portainer es accesible en `https://<IP_DE_LA_PI>:9443`
- [ ] El dashboard de Pi-hole carga en `http://<IP_DE_LA_PI>/admin`
- [ ] Las consultas DNS se resuelven a través de Pi-hole (revisar el query log)
- [ ] docker-controller-bot responde en Telegram
- [ ] n8n es accesible en `http://<IP_TAILSCALE>:5678`
- [ ] Todos los contenedores muestran estado healthy o running en Portainer

---

## Solución de Problemas

**La Pi no es alcanzable después de arrancar**
Verifica que el lease estático DHCP esté activo en el router. Si conectas vía WiFi, confirma que las credenciales se configuraron correctamente en Raspberry Pi Imager antes de flashear.

**La red pierde DNS cuando la Pi se apaga**
Asegúrate de que un DNS secundario (ej. `1.1.1.1`) esté configurado en los ajustes DHCP del router como fallback.

**n8n falla al arrancar con error de permisos**
El directorio del bind mount debe ser propiedad de UID 1000. Ejecuta `sudo chown -R 1000:1000 /home/pi/n8n/data` y redesplega el stack.

**Portainer muestra los stacks con control "Limited"**
Los stacks creados fuera de Portainer (vía CLI o comandos Docker directos) aparecen como limitados. Elimínalos y recréalos desde Portainer → Stacks → Add stack usando los archivos compose de este repositorio para recuperar el control total.

**Pi-hole no filtra en un dispositivo**
El dispositivo puede tener DNS-over-HTTPS activado en el navegador o un perfil DNS privado instalado a nivel SO. Desactiva DoH en la configuración del navegador y elimina cualquier perfil DNS de terceros en la configuración de red del dispositivo.
