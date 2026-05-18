# Pi Homelab

![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi%205-C51A4A?style=flat&logo=raspberry-pi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Portainer](https://img.shields.io/badge/Portainer-13BEF9?style=flat&logo=portainer&logoColor=white)
![Pi-hole](https://img.shields.io/badge/Pi--hole-96060C?style=flat&logo=pi-hole&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat&logo=tailscale&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white)
![Nextcloud](https://img.shields.io/badge/Nextcloud-0082C9?style=flat&logo=nextcloud&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=flat&logo=wireguard&logoColor=white)

Self-hosted infrastructure running on a Raspberry Pi 5. Combines network-level services, container orchestration, workflow automation, and secure remote access — all containerized and version-controlled.

[English](#english) · [Español](#español)

---

## English

### Overview

A homelab built on a Raspberry Pi 5 (8GB RAM, NVMe M.2 SSD via PCIe Gen 2) running Raspberry Pi OS. Every service is containerized with Docker and managed through Portainer. The stack covers DNS-based content filtering, workflow automation, secure mesh networking, and remote container management — designed as a practical environment for learning networking, infrastructure administration, and DevOps practices.

See [Setup Guide](docs/setup.md) for installation instructions and [Troubleshooting](docs/troubleshooting.md) for known issues and root cause analysis.

### Tech Stack

| Layer | Technology |
|---|---|
| Hardware | Raspberry Pi 5 (8GB RAM, NVMe M.2 SSD via PCIe Gen 2) |
| OS | Raspberry Pi OS (Debian-based) |
| Containerization | Docker, Docker Compose |
| Container Management | Portainer |
| Remote Access | Tailscale (WireGuard-based mesh VPN) |
| DNS Filtering | Pi-hole |
| Reverse Tunnel | Cloudflare Tunnel (configured, currently inactive) |
| Automation | n8n |
| Container Monitoring | docker-controller-bot (Telegram) |
| File Storage | Nextcloud |
| VPN (self-hosted) | WireGuard via wg-easy (troubleshooting) |

### Network Topology

```
                          ┌──────────────────┐
                          │     Internet     │
                          └────────┬─────────┘
                                   │
                       ┌───────────▼────────────┐
                       │      Router / ISP      │
                       │     192.168.1.254      │
                       │   DNS handed via DHCP  │
                       └───────────┬────────────┘
                                   │
                          Wi-Fi LAN (192.168.1.0/24)
                                   │
                ┌──────────────────┼──────────────────┐
                │                  │                  │
       ┌────────▼────────┐  ┌──────▼──────┐   ┌──────▼──────┐
       │ Raspberry Pi 5  │  │   Laptop    │   │   Mobile    │
       │  192.168.1.10   │  │   (DHCP)    │   │   (DHCP)    │
       │ (static lease)  │  └─────────────┘   └─────────────┘
       └────────┬────────┘
                │
   ┌────────────┴─────────────────────────────┐
   │            Docker Containers             │
   ├──────────────────────────────────────────┤
   │  Portainer        Stack & image manager  │
   │  Pi-hole          Network DNS + filter   │
   │  n8n              Workflow automation    │
   │  docker-bot       Telegram controller    │
   │  cloudflared      Reverse tunnel agent   │
   │  Nextcloud        File storage & sync    │
   │  wg-easy          WireGuard VPN (WIP)    │
   └──────────────────────────────────────────┘
                │
                └─── Tailscale ──→ Encrypted remote access
```

All LAN devices resolve DNS through the Pi via DHCP, which means filtering and logging apply network-wide without per-device configuration. Remote access to the Pi and its services is handled exclusively through Tailscale.

### Dashboards

| Pi-hole | Portainer |
|---|---|
| ![Pi-hole Dashboard](assets/Dashboard%20Pi-hole.png) | ![Portainer Dashboard](assets/Dashboard%20de%20Portainer.png) |

### Deployed Services

#### Pi-hole — Network-wide DNS Filtering
Primary DNS server for the LAN. Filters unwanted traffic at the DNS level through subscribed blocklists. Configured via the router's DHCP settings so all clients use it automatically.

- Upstream DNS: Cloudflare (1.1.1.1) — DoH via `cloudflared` planned
- Access: LAN-only (no public exposure)

#### Tailscale — Mesh VPN for Remote Access
Provides encrypted access to the homelab from any network without exposing ports. Built on WireGuard for low overhead and end-to-end encryption.

- Used for remote SSH, Portainer, n8n, and other internal services
- Subnet routing enabled to reach LAN-only devices (router admin panel, etc.)
- Persistent across reboots (`systemctl enable tailscaled`)

#### docker-controller-bot — Telegram Container Manager
Real-time control of Docker containers from Telegram. Allows start, stop, restart, log inspection, and update notifications without requiring SSH or Portainer access.

- Image: `dgongut/docker-controller-bot:latest`
- Restricted to a specific admin user ID
- Features: multi-language UI, scheduled tasks, update checks

#### n8n — Workflow Automation
Self-hosted automation platform for connecting APIs, scheduling jobs, and building workflows without code. Accessed exclusively through Tailscale.

- Port: 5678
- Persistence: bind mount with explicit UID/GID ownership
- No public hostname exposed

#### Cloudflare Tunnel — Reverse Tunnel (Inactive)
Configured for future use when a service needs to be publicly accessible without opening router ports. Provides automatic HTTPS and edge-level DDoS protection. Currently kept on standby — public exposure is intentionally minimized in favor of Tailscale.

#### Nextcloud — Self-hosted File Storage and Sync
Personal cloud storage platform for file synchronization, sharing, and document management. Serves as a self-hosted alternative to commercial cloud storage, keeping data on the local infrastructure.

- Port: 8080
- Access: LAN and via Tailscale
- Image: `nextcloud:latest`

#### WireGuard (wg-easy) — Self-hosted VPN (Troubleshooting)
Containerized WireGuard VPN with a web-based management UI. Intended to provide standard VPN access as a complement to Tailscale for specific use cases. Currently in troubleshooting — the container exits with code 1 due to a missing or incompatible kernel module. The `wireguard` kernel module is not loaded by default on this Raspberry Pi OS build, causing the container to fail at startup. Under active investigation.

### Design Decisions

- **Tailscale over public tunnels for personal services.** Cloudflare Tunnel is useful when public access is required, but for internal tooling (Portainer, n8n, docker-bot) Tailscale eliminates the attack surface entirely. Public exposure is reserved for services that genuinely need it.
- **DNS filtering at the router level.** Configuring Pi-hole through DHCP applies filtering to every device on the network, including IoT and guest devices, without manual per-device configuration.
- **Container-first architecture.** Every service runs in Docker, with configuration kept in version-controlled compose files. The entire stack is reproducible from scratch.
- **Static lease for the Pi.** Reserving `192.168.1.10` via DHCP ensures DNS, Tailscale routes, and internal references remain stable across reboots and lease renewals.

### Lessons Learned

- **Centralized DNS is a single point of failure.** When the Pi is unavailable, the entire network loses DNS resolution. A secondary upstream DNS configured at the router level prevents network-wide outages and is essential in any production deployment.
- **Persistent storage requires explicit ownership.** Containers like n8n run as non-root users and fail silently when bind mounts have incorrect UID/GID. Setting ownership explicitly avoids permission errors at startup.
- **Modern browsers bypass network-level DNS.** DNS-over-HTTPS in browsers and private DNS profiles on mobile operating systems can bypass network DNS configuration entirely. Effective filtering requires either client-side enforcement or blocking DoH endpoints at the firewall.
- **Document infrastructure as it grows.** Reproducibility and onboarding both depend on documentation kept in sync with the deployment. Compose files in version control are the source of truth.

### Roadmap

- [ ] Add `cloudflared` as DoH upstream for Pi-hole
- [ ] Deploy Uptime Kuma for service health monitoring and alerting
- [ ] Set up Grafana + Prometheus for infrastructure metrics
- [ ] Centralized logging with Loki
- [ ] Vaultwarden for self-hosted credentials management
- [ ] Network segmentation with VLANs (requires capable router)

---

## Español

### Resumen

Homelab construido sobre una Raspberry Pi 5 (8GB RAM, boot desde NVMe M.2 SSD via PCIe Gen 2) corriendo Raspberry Pi OS. Cada servicio está containerizado con Docker y administrado a través de Portainer. El stack cubre filtrado de contenido vía DNS, automatización de workflows, networking seguro tipo mesh y administración remota de contenedores — diseñado como un entorno práctico para aprender redes, administración de infraestructura y prácticas de DevOps.

Ver [Guía de Instalación](docs/setup.md) para instrucciones de instalación y [Troubleshooting](docs/troubleshooting.md) para problemas conocidos y análisis de causa raíz.

### Stack Tecnológico

| Capa | Tecnología |
|---|---|
| Hardware | Raspberry Pi 5 (8GB RAM, NVMe M.2 SSD via PCIe Gen 2) |
| SO | Raspberry Pi OS (basado en Debian) |
| Containerización | Docker, Docker Compose |
| Gestión de Contenedores | Portainer |
| Acceso Remoto | Tailscale (mesh VPN basada en WireGuard) |
| Filtrado DNS | Pi-hole |
| Túnel Inverso | Cloudflare Tunnel (configurado, inactivo) |
| Automatización | n8n |
| Monitoreo de Contenedores | docker-controller-bot (Telegram) |
| Almacenamiento de Archivos | Nextcloud |
| VPN (self-hosted) | WireGuard via wg-easy (en troubleshooting) |

### Topología de Red

```
                          ┌──────────────────┐
                          │     Internet     │
                          └────────┬─────────┘
                                   │
                       ┌───────────▼────────────┐
                       │      Router / ISP      │
                       │     192.168.1.254      │
                       │  DNS asignado por DHCP │
                       └───────────┬────────────┘
                                   │
                          Wi-Fi LAN (192.168.1.0/24)
                                   │
                ┌──────────────────┼──────────────────┐
                │                  │                  │
       ┌────────▼────────┐  ┌──────▼──────┐   ┌──────▼──────┐
       │ Raspberry Pi 5  │  │   Laptop    │   │   Móvil     │
       │  192.168.1.10   │  │   (DHCP)    │   │   (DHCP)    │
       │ (lease estático)│  └─────────────┘   └─────────────┘
       └────────┬────────┘
                │
   ┌────────────┴─────────────────────────────┐
   │           Contenedores Docker            │
   ├──────────────────────────────────────────┤
   │  Portainer        Gestor de stacks       │
   │  Pi-hole          DNS + filtrado de red  │
   │  n8n              Automatización         │
   │  docker-bot       Controlador Telegram   │
   │  cloudflared      Agente de túnel        │
   │  Nextcloud        Almacenamiento         │
   │  wg-easy          WireGuard VPN (WIP)    │
   └──────────────────────────────────────────┘
                │
                └─── Tailscale ──→ Acceso remoto cifrado
```

Todos los dispositivos de la LAN resuelven DNS a través de la Pi vía DHCP, lo cual significa que el filtrado y los logs se aplican a nivel red sin configuración por dispositivo. El acceso remoto a la Pi y sus servicios se maneja exclusivamente por Tailscale.

### Dashboards

| Pi-hole | Portainer |
|---|---|
| ![Pi-hole Dashboard](assets/Dashboard%20Pi-hole.png) | ![Portainer Dashboard](assets/Dashboard%20de%20Portainer.png) |

### Servicios Desplegados

#### Pi-hole — Filtrado DNS a Nivel de Red
Servidor DNS principal de la LAN. Filtra tráfico no deseado a nivel DNS mediante blocklists suscritas. Configurado en el DHCP del router para que todos los clientes lo usen automáticamente.

- DNS Upstream: Cloudflare (1.1.1.1) — DoH vía `cloudflared` planeado
- Acceso: Solo LAN (sin exposición pública)

#### Tailscale — Mesh VPN para Acceso Remoto
Provee acceso cifrado al homelab desde cualquier red sin exponer puertos. Construido sobre WireGuard para overhead bajo y cifrado end-to-end.

- Usado para SSH remoto, Portainer, n8n y otros servicios internos
- Subnet routing habilitado para alcanzar dispositivos LAN (panel del router, etc.)
- Persistente entre reinicios (`systemctl enable tailscaled`)

#### docker-controller-bot — Control de Contenedores vía Telegram
Control en tiempo real de contenedores Docker desde Telegram. Permite start, stop, restart, ver logs y notificaciones de actualizaciones sin requerir SSH o Portainer.

- Imagen: `dgongut/docker-controller-bot:latest`
- Restringido a un user ID de administrador específico
- Features: UI multi-idioma, tareas programadas, checks de actualización

#### n8n — Automatización de Workflows
Plataforma self-hosted de automatización para conectar APIs, programar tareas y construir workflows sin código. Accesible exclusivamente vía Tailscale.

- Puerto: 5678
- Persistencia: bind mount con UID/GID explícito
- Sin hostname público expuesto

#### Cloudflare Tunnel — Túnel Inverso (Inactivo)
Configurado para uso futuro cuando un servicio requiera ser públicamente accesible sin abrir puertos en el router. Provee HTTPS automático y protección DDoS a nivel edge. Actualmente en standby — la exposición pública se minimiza intencionalmente a favor de Tailscale.

#### Nextcloud — Almacenamiento y Sincronización Self-hosted
Plataforma de almacenamiento en la nube personal para sincronización de archivos, compartición y gestión de documentos. Funciona como alternativa self-hosted al almacenamiento en la nube comercial, manteniendo los datos en la infraestructura local.

- Puerto: 8080
- Acceso: LAN y vía Tailscale
- Imagen: `nextcloud:latest`

#### WireGuard (wg-easy) — VPN Self-hosted (En Troubleshooting)
VPN WireGuard containerizada con interfaz web de administración. Diseñada para proveer acceso VPN estándar como complemento a Tailscale para casos de uso específicos. Actualmente en troubleshooting — el contenedor termina con código 1 debido a que el módulo de kernel `wireguard` no está cargado por defecto en esta build de Raspberry Pi OS, lo que impide que el contenedor inicie correctamente. En investigación activa.

### Decisiones de Diseño

- **Tailscale sobre túneles públicos para servicios personales.** Cloudflare Tunnel es útil cuando se requiere acceso público, pero para herramientas internas (Portainer, n8n, docker-bot) Tailscale elimina la superficie de ataque por completo. La exposición pública se reserva para servicios que genuinamente la necesiten.
- **Filtrado DNS a nivel router.** Configurar Pi-hole vía DHCP aplica el filtrado a todos los dispositivos de la red, incluyendo IoT y dispositivos de invitados, sin configuración manual por dispositivo.
- **Arquitectura container-first.** Cada servicio corre en Docker, con la configuración versionada en archivos compose. El stack completo es reproducible desde cero.
- **Lease estático para la Pi.** Reservar `192.168.1.10` vía DHCP garantiza que el DNS, las rutas de Tailscale y las referencias internas permanezcan estables entre reinicios y renovaciones de lease.

### Lecciones Aprendidas

- **Un DNS centralizado es un punto único de falla.** Cuando la Pi no está disponible, toda la red pierde resolución DNS. Configurar un DNS secundario a nivel router previene caídas de red completa y es esencial en cualquier despliegue productivo.
- **El almacenamiento persistente requiere ownership explícito.** Contenedores como n8n corren como usuarios no-root y fallan silenciosamente cuando los bind mounts tienen UID/GID incorrectos. Configurar el ownership explícitamente evita errores de permisos al arrancar.
- **Los navegadores modernos se saltan el DNS de la red.** DNS-over-HTTPS en navegadores y perfiles de DNS privado en móviles pueden saltarse completamente la configuración DNS de la red. El filtrado efectivo requiere o enforcement del lado cliente o bloquear endpoints DoH en el firewall.
- **Documentar la infraestructura conforme crece.** La reproducibilidad y el onboarding dependen de documentación sincronizada con el despliegue. Los archivos compose versionados son la fuente de verdad.

### Roadmap

- [ ] Agregar `cloudflared` como upstream DoH de Pi-hole
- [ ] Desplegar Uptime Kuma para monitoreo de servicios y alertas
- [ ] Configurar Grafana + Prometheus para métricas de infraestructura
- [ ] Logging centralizado con Loki
- [ ] Vaultwarden para gestión self-hosted de credenciales
- [ ] Segmentación de red con VLANs (requiere router capaz)

---

**Iván Narciso Guzmán Hernández** — [@NarcisoIn](https://github.com/NarcisoIn)
Computer Systems Engineering — Instituto Tecnológico de Pinotepa
[narcisoguzman.com](https://narcisoguzman.com)
