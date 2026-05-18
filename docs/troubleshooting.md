# Troubleshooting

Real issues encountered during the setup of this homelab, with root cause analysis and resolution.

[English](#english) · [Español](#español)

---

## English

### 1. WireGuard (wg-easy) — Container Exits with Code 1

**Status:** Under investigation — no resolution applied yet.

#### Symptoms

The `wg-easy` container starts, initializes the WireGuard configuration, and immediately fails when attempting to bring up the `wg0` interface. The container then restarts in a loop.

#### Environment

- Kernel: `6.18.29+rpt-rpi-2712`
- Image: `ghcr.io/wg-easy/wg-easy:14`

#### Relevant Logs

```
$ wg-quick up wg0
[#] ip link add dev wg0 type wireguard
[#] wg setconf wg0 /dev/fd/63
[#] ip -4 address add 10.8.0.1/24 dev wg0
[#] ip link set mtu 1420 up dev wg0
[#] iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE
modprobe: module ip_tables not found in modules.dep
iptables v1.8.11 (legacy): can't initialize iptables table `nat': Table does not exist
Perhaps iptables or your kernel needs to be upgraded.
[#] ip link delete dev wg0
Error: Command failed: wg-quick up wg0 (exit code 3)
```

#### Root Cause Analysis

The WireGuard interface itself creates successfully — `ip link add dev wg0 type wireguard` completes without error, which confirms the `wireguard` kernel module is present. The failure occurs at the `iptables` NAT table step.

The kernel `6.18.29+rpt-rpi-2712` does not have the `ip_tables` module available as a loadable module. Without `ip_tables`, legacy `iptables` cannot initialize the `nat` table required by `wg-quick` to set up masquerading for VPN traffic. This is a kernel-level limitation of this Raspberry Pi OS build — not a misconfiguration of the container or compose file.

#### Potential Fixes Under Evaluation

**Option A — Switch to nftables mode**
The `wg-easy` image supports `WG_IPTABLES=false` which disables iptables rules. This was already set in the compose but is insufficient alone — `wg-quick` still calls legacy iptables internally before the flag takes effect.

**Option B — Use a custom `wg-quick` script**
Override `wg-quick` inside the container to use `nft` instead of `iptables` for NAT rules. Requires a custom Docker image build.

**Option C — Switch to a different WireGuard container**
Some alternatives (e.g. `linuxserver/wireguard`) handle the nftables/iptables fallback more gracefully on recent kernels.

---

### 2. n8n — Permission Denied on Startup

**Status:** Resolved.

#### Symptoms

The n8n container failed to start and entered a restart loop immediately after deployment. No UI was accessible at port 5678.

#### Relevant Logs

```
No encryption key found - Auto-generating and saving to: /home/node/.n8n/config
Error: EACCES: permission denied, open '/home/node/.n8n/config'
    at writeFileSync (node:fs:2413:20)
    at InstanceSettings.save (...)
```

#### Root Cause Analysis

n8n runs as a non-root user with UID `1000` inside the container. The bind mount directory `/home/pi/n8n/data` was created by root (via `mkdir`), making it owned by `root:root`. When the container tried to write its configuration file, it was denied because UID 1000 had no write access to the directory.

A secondary issue: using `~/n8n/data` as the volume path in the Portainer stack editor caused Portainer to map the volume to a literal path instead of expanding `~`, creating a fresh root-owned directory on each deploy.

**Directory ownership before fix:**

```
drwxr-xr-x  3 root root 4096 n8n/
drwxr-xr-x  2 root root 4096 n8n/data/
```

#### Resolution

**Step 1 — Use an absolute path in the compose file:**

```yaml
volumes:
  - /home/pi/n8n/data:/home/node/.n8n
```

**Step 2 — Create the directory and set ownership to UID 1000:**

```bash
sudo mkdir -p /home/pi/n8n/data
sudo chown -R 1000:1000 /home/pi/n8n/data
```

**Step 3 — Remove and redeploy the stack in Portainer.** A simple restart is not sufficient — the container must be recreated to pick up the corrected volume mapping.

**Directory ownership after fix:**

```
drwxrwxr-x  3 pi   pi   4096 n8n/
drwxr-xr-x  4 pi   pi   4096 n8n/data/
-rw-------  1 pi   pi     56 n8n/data/config
```

#### Key Takeaway

Any container running as a non-root user requires the bind mount directory to be pre-created with the correct UID/GID ownership on the host before deploying. This applies to n8n and any other service that runs under a specific UID.

---

### 3. Network-wide DNS Outage When Pi Goes Down

**Status:** Mitigated.

#### Symptoms

When the Raspberry Pi was powered off or rebooted, all devices on the LAN lost internet connectivity entirely. Browsers showed `DNS_PROBE_FINISHED_BAD_CONFIG` and similar errors. No hostname could be resolved from any device on the network.

#### Root Cause Analysis

Pi-hole was configured as the sole DNS server via the router's DHCP settings with no secondary DNS defined (`secondary DNS: 0.0.0.0`). When the Pi became unavailable, every DNS query on the network timed out with no fallback.

The failure cascaded to full connectivity loss because modern operating systems treat DNS failure as network failure — even when the upstream internet connection is functional.

#### Mitigation Applied

Set a secondary DNS in the router's DHCP configuration:

- Primary DNS: `192.168.1.10` (Pi-hole)
- Secondary DNS: `1.1.1.1` (Cloudflare fallback)

Devices now fall back to Cloudflare automatically if Pi-hole is unreachable. The tradeoff is that during Pi downtime, DNS filtering and logging are inactive — but network connectivity is maintained.

#### Key Takeaway

Any self-hosted service that becomes a critical network dependency requires a fallback configured before going into production. A single point of failure at the DNS layer affects every device simultaneously — this is equally true in enterprise environments where redundant DNS resolvers are standard practice.

---

## Español

### 1. WireGuard (wg-easy) — El Contenedor Termina con Código 1

**Estado:** En investigación — sin resolución aplicada aún.

#### Síntomas

El contenedor `wg-easy` arranca, inicializa la configuración de WireGuard, y falla inmediatamente al intentar levantar la interfaz `wg0`. El contenedor entra en un bucle de reinicios.

#### Entorno

- Kernel: `6.18.29+rpt-rpi-2712`
- Imagen: `ghcr.io/wg-easy/wg-easy:14`

#### Logs Relevantes

```
$ wg-quick up wg0
[#] ip link add dev wg0 type wireguard
[#] wg setconf wg0 /dev/fd/63
[#] ip -4 address add 10.8.0.1/24 dev wg0
[#] ip link set mtu 1420 up dev wg0
[#] iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE
modprobe: module ip_tables not found in modules.dep
iptables v1.8.11 (legacy): can't initialize iptables table `nat': Table does not exist
Perhaps iptables or your kernel needs to be upgraded.
[#] ip link delete dev wg0
Error: Command failed: wg-quick up wg0 (exit code 3)
```

#### Análisis de Causa Raíz

La interfaz WireGuard se crea correctamente — `ip link add dev wg0 type wireguard` completa sin error, lo que confirma que el módulo `wireguard` del kernel sí está presente. El fallo ocurre en el paso de la tabla NAT de `iptables`.

El kernel `6.18.29+rpt-rpi-2712` no tiene el módulo `ip_tables` disponible como módulo cargable. Sin `ip_tables`, `iptables` legacy no puede inicializar la tabla `nat` que `wg-quick` necesita para configurar el enmascaramiento del tráfico VPN. Esta es una limitación a nivel de kernel de esta build de Raspberry Pi OS — no es una mala configuración del contenedor ni del compose.

#### Posibles Soluciones en Evaluación

**Opción A — Cambiar a modo nftables**
La imagen `wg-easy` soporta `WG_IPTABLES=false` para deshabilitar las reglas de iptables. Esta opción ya estaba en el compose, pero es insuficiente por sí sola — `wg-quick` llama a iptables legacy internamente antes de que el flag tenga efecto.

**Opción B — Usar un script `wg-quick` personalizado**
Sobreescribir `wg-quick` dentro del contenedor para usar `nft` en lugar de `iptables` para las reglas NAT. Requiere construir una imagen Docker personalizada.

**Opción C — Cambiar a un contenedor WireGuard diferente**
Algunas alternativas (ej. `linuxserver/wireguard`) manejan el fallback nftables/iptables de manera más robusta en kernels recientes.

---

### 2. n8n — Permiso Denegado al Arrancar

**Estado:** Resuelto.

#### Síntomas

El contenedor de n8n falló al arrancar y entró en un bucle de reinicios inmediatamente después del deploy. La UI no era accesible en el puerto 5678.

#### Logs Relevantes

```
No encryption key found - Auto-generating and saving to: /home/node/.n8n/config
Error: EACCES: permission denied, open '/home/node/.n8n/config'
    at writeFileSync (node:fs:2413:20)
    at InstanceSettings.save (...)
```

#### Análisis de Causa Raíz

n8n corre como usuario no-root con UID `1000` dentro del contenedor. El directorio del bind mount `/home/pi/n8n/data` fue creado por root (vía `mkdir`), quedando con owner `root:root`. Cuando el contenedor intentó escribir su archivo de configuración, fue denegado porque UID 1000 no tenía permisos de escritura sobre el directorio.

Un problema secundario: usar `~/n8n/data` como ruta del volumen en el editor de stacks de Portainer causó que Portainer mapeara el volumen a la ruta literal en lugar de expandir `~`, creando un directorio nuevo con owner root en cada deploy.

**Estado del directorio antes del fix:**

```
drwxr-xr-x  3 root root 4096 n8n/
drwxr-xr-x  2 root root 4096 n8n/data/
```

#### Resolución

**Paso 1 — Usar ruta absoluta en el compose:**

```yaml
volumes:
  - /home/pi/n8n/data:/home/node/.n8n
```

**Paso 2 — Crear el directorio y asignar ownership a UID 1000:**

```bash
sudo mkdir -p /home/pi/n8n/data
sudo chown -R 1000:1000 /home/pi/n8n/data
```

**Paso 3 — Eliminar y redesplegar el stack en Portainer.** Un simple restart no es suficiente — el contenedor debe ser recreado para que tome el mapeo de volumen corregido.

**Estado del directorio después del fix:**

```
drwxrwxr-x  3 pi   pi   4096 n8n/
drwxr-xr-x  4 pi   pi   4096 n8n/data/
-rw-------  1 pi   pi     56 n8n/data/config
```

#### Lección Aprendida

Cualquier contenedor que corra como usuario no-root requiere que el directorio del bind mount sea pre-creado con el ownership UID/GID correcto en el host antes del deploy. Esto aplica a n8n y a cualquier otro servicio que corra bajo un UID específico.

---

### 3. Caída Total de DNS en la Red al Apagar la Pi

**Estado:** Mitigado.

#### Síntomas

Cuando la Raspberry Pi se apagó o reinició, todos los dispositivos de la LAN perdieron conectividad a internet por completo. Los navegadores mostraban `DNS_PROBE_FINISHED_BAD_CONFIG` y errores similares. Ningún hostname podía resolverse desde ningún dispositivo de la red.

#### Análisis de Causa Raíz

Pi-hole estaba configurado como el único servidor DNS vía la configuración DHCP del router, sin DNS secundario definido (`DNS secundario: 0.0.0.0`). Cuando la Pi dejó de estar disponible, todas las consultas DNS de la red expiraron sin ningún fallback.

El fallo se propagó a pérdida total de conectividad porque los sistemas operativos modernos tratan el fallo de DNS como fallo de red — aunque la conexión a internet upstream esté perfectamente funcional.

#### Mitigación Aplicada

Se configuró un DNS secundario en los ajustes DHCP del router:

- DNS primario: `192.168.1.10` (Pi-hole)
- DNS secundario: `1.1.1.1` (Cloudflare fallback)

Los dispositivos ahora caen automáticamente a Cloudflare si Pi-hole no está disponible. El tradeoff es que durante el tiempo que la Pi esté inactiva, el filtrado y los logs de DNS dejan de funcionar — pero la conectividad de red se mantiene.

#### Lección Aprendida

Cualquier servicio self-hosted que se convierte en una dependencia crítica de la red requiere un fallback configurado antes de ponerlo en producción. Un punto único de falla a nivel DNS afecta todos los dispositivos simultáneamente — esto aplica igualmente en entornos empresariales donde los resolvers DNS redundantes son práctica estándar.
