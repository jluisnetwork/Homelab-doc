# 🏠 Red Doméstica Avanzada — Documentación Completa

> Guía completa del proceso de configuración de una red doméstica avanzada con router propio, Pi-hole, VPN, acceso remoto y stack de monitorización completo sobre Raspberry Pi 3B+.

---

## 📋 Índice

1. [Hardware utilizado](#hardware-utilizado)
2. [Sustitución del router del operador](#sustitución-del-router-del-operador)
3. [Configuración del Cudy WR3000S](#configuración-del-cudy-wr3000s)
4. [DNS personalizado](#dns-personalizado)
5. [VPN con ProtonVPN y WireGuard](#vpn-con-protonvpn-y-wireguard)
6. [Pi-hole](#pi-hole)
7. [Docker](#docker)
8. [Uptime Kuma](#uptime-kuma)
9. [Homarr](#homarr)
10. [Portainer](#portainer)
11. [Beszel](#beszel)
12. [Speedtest Tracker](#speedtest-tracker)
13. [Tailscale](#tailscale)
14. [Resumen de servicios y puertos](#resumen-de-servicios-y-puertos)
15. [Pendiente](#pendiente)
16. [Notas importantes](#notas-importantes)

---

## 🔧 Hardware utilizado

### ONT
| Campo | Valor |
|---|---|
| Modelo | Nokia G-010G-P C |
| Red | Movistar NEBA |
| Función | Convierte fibra óptica a ethernet |

### Router
| Campo | Valor |
|---|---|
| Modelo | Cudy WR3000S |
| CPU | MediaTek MT7981B 1.3GHz dual-core |
| RAM | 256MB DDR3 |
| WiFi | WiFi 6 AX3000 |
| Antenas | 4 externas 5.3 dBi ajustables |
| Firmware | Stock Cudy 2.4.6 |
| IP LAN | 192.168.1.1 (la tuya puede variar) |

### Router sustituido (operador)
| Campo | Valor |
|---|---|
| Modelo | Sercomm W1-H500s |
| CPU | Broadcom BCM63167 400MHz |
| WiFi | WiFi 5 AC |

### Servidor local (Raspberry Pi)
| Campo | Valor |
|---|---|
| Modelo | Raspberry Pi 3B+ |
| RAM | 1GB |
| Red | Fast Ethernet 100 Mbps |
| IP | 192.168.1.X (asigna una IP fija) |

---

## 🔄 Sustitución del router del operador

### Lo que NO hace falta pedir al operador
- ❌ No hace falta "desatar el HGU" (eso es solo para Movistar con su propio router)
- ❌ No hace falta clonar la MAC del router del operador (en la mayoría de casos)

### Descubrimiento importante para Lowi en Valencia
> ⚠️ Aunque la infraestructura física es **NEBA (Movistar)** con ONT Nokia, Lowi en Valencia usa autenticación **PPPoE sobre VLAN 24**, que es configuración de red Vodafone. No uses DHCP ni VLAN 6 (que sería NEBA puro).

### Configuración WAN correcta para Lowi en Valencia

| Parámetro | Valor |
|---|---|
| Protocolo | **PPPoE** |
| Usuario | `TU_USUARIO@lowi` |
| Contraseña | La proporcionada por Lowi |
| VLAN ID | **24** |
| Prioridad VLAN | **3** |
| VLAN VoIP | Desactivada |
| IPTV VLAN | Desactivada |

### Configuración por operador (referencia general)

| Operador | Protocolo | VLAN |
|---|---|---|
| Movistar (NEBA puro) | DHCP | 6 |
| Vodafone | PPPoE | 100 |
| Lowi en Valencia | PPPoE | 24 |
| Orange | PPPoE | 832 |

---

## ⚙️ Configuración del Cudy WR3000S

### Acceso al panel
- URL: `http://192.168.10.1` (por defecto)

### Paso 1 — Configuración WAN
1. Ir a **Configuración rápida → WAN**
2. Protocolo: **PPPoE**
3. Introducir usuario y contraseña del operador
4. Expandir **Configuración avanzada**
5. Activar **IPTV/VLAN**
6. Modo: **Personalizado**
7. Activar **Etiqueta 802.1Q de Internet**
8. ID de VLAN: **24** (o el de tu operador)
9. Prioridad: **3**
10. VLAN VoIP: **desactivada**
11. IPTV VLAN: **desactivada**
12. Pulsar **Guardar y aplicar**

### Paso 2 — Verificación
En **Estado del sistema** debe aparecer:
- Internet: **Conectado** ✅
- WAN Estado: **Conectado** ✅
- Protocolo: PPPoE

### Organización WiFi recomendada
| Red | Uso |
|---|---|
| 5G | Dispositivos principales (PCs, móviles) |
| 2.4G | Invitados |
| Red de invitados | Dispositivos IoT (bombillas, cámaras) |

---

## 🌐 DNS personalizado

En **Configuración avanzada → DNS personalizado**:

| Campo | Valor |
|---|---|
| Configuración de DNS | Manual |
| DNS preferido | `IP_DE_TU_RASPBERRY` (Pi-hole) |
| DNS alternativo | `1.1.1.1` (Cloudflare, fallback) |

---

## 🔒 VPN con ProtonVPN y WireGuard

### Obtener configuración WireGuard
1. Acceder a `https://account.proton.me/u/3/vpn/WireGuard`
2. Nombre del dispositivo: nombre descriptivo (ej: `Router`)
3. Plataforma: **Enrutador**
4. Seleccionar servidor
5. Pulsar **Crear** y descargar el archivo `.conf`

### Servidores gratuitos disponibles
- Suiza: CH-FREE (~87% carga)
- Canadá: CA-FREE (más lejos, mayor latencia)

### Configurar WireGuard en el Cudy
1. Ir a **Configuración general → VPN**
2. Protocolo: **Cliente WireGuard**
3. Importar el archivo `.conf` descargado
4. Guardar y aplicar

### Resultado de velocidad con VPN
| | Sin VPN | Con VPN (gratis) |
|---|---|---|
| Bajada | ~370 Mbps | ~232 Mbps |
| Subida | ~161 Mbps | ~64 Mbps |
| Ping | 25ms | 128ms |

> ⚠️ La versión gratuita reduce la velocidad significativamente. Recomendado desactivar para uso diario y activar solo cuando sea necesario para saltar bloqueos.

---

## 🕳️ Pi-hole

Pi-hole instalado directamente en la Raspberry (sin Docker).

### Comandos útiles
```bash
# Cambiar contraseña (Pi-hole v6)
pihole setpassword

# Actualizar listas de bloqueo
pihole -g

# Ver estado
pihole status
```

### Listas de bloqueo recomendadas

| Lista | URL | Dominios |
|---|---|---|
| Steven Black | `https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts` | ~80.800 |
| OISD Big | `https://raw.githubusercontent.com/sjhgvr/oisd/main/domainswild2_big.txt` | ~327.400 |
| **Total** | | **~383.600 únicos** |

> ⚠️ La URL `https://big.oisd.nl` puede dar timeout con algunos ISPs. Usar la URL de GitHub como alternativa.
> ⚠️ La URL `https://dbl.oisd.nl` devuelve error 410 (obsoleta).

### Acceso web
- URL: `http://IP_RASPBERRY/admin`

---

## 🐳 Docker

### Instalación
```bash
curl -sSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# Cerrar sesión y volver a entrar para que aplique el grupo
docker --version
```

### Comandos útiles
```bash
# Ver contenedores activos
sudo docker ps

# Ver todos los contenedores (incluyendo parados)
sudo docker ps -a

# Ver logs de un contenedor
sudo docker logs nombre-contenedor

# Reiniciar contenedor
sudo docker restart nombre-contenedor

# Parar y borrar contenedor
sudo docker stop nombre-contenedor && sudo docker rm nombre-contenedor
```

---

## 📊 Uptime Kuma

Monitorización de servicios con alertas.

### Instalación
```bash
sudo docker run -d --restart=always -p 3001:3001 -v uptime-kuma:/app/data --name uptime-kuma louislam/uptime-kuma:1
```

### Acceso
- URL: `http://IP_RASPBERRY:3001`

### Monitores recomendados

| Nombre | Tipo | URL/Host |
|---|---|---|
| Pi-hole | HTTP | http://IP_RASPBERRY/admin |
| Homarr | HTTP | http://IP_RASPBERRY:7575 |
| Beszel | HTTP | http://IP_RASPBERRY:8090 |
| Portainer | HTTP | http://IP_RASPBERRY:9000 |
| Router | HTTP | http://IP_ROUTER |
| Internet | Ping | 8.8.8.8 |
| Raspberry | Ping | IP_RASPBERRY |
| Speedtest Tracker | HTTP | http://IP_RASPBERRY:8080 |

---

## 🏠 Homarr

Dashboard para acceder a todos los servicios.

### Instalación
```bash
sudo docker run -d --name homarr -p 7575:7575 --restart=always ghcr.io/ajnart/homarr:latest
```

### Acceso
- URL: `http://IP_RASPBERRY:7575`

> ⚠️ **Homepage** no es compatible con ARM v7 (Pi 3B+). Usar Homarr como alternativa.
> ⚠️ Homarr muestra healthcheck "insalubre" en ARM, es un bug conocido. Funciona correctamente.

---

## 🐳 Portainer

Gestión visual de contenedores Docker.

### Instalación
```bash
sudo docker run -d --name portainer -p 9000:9000 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  --restart=always portainer/portainer-ce
```

### Acceso
- URL: `http://IP_RASPBERRY:9000`

---

## 📈 Beszel

Monitorización de hardware del servidor (CPU, RAM, temperatura, red, Docker).

### Instalación

#### Servidor Beszel
```bash
sudo docker run -d --name beszel -p 8090:8090 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v beszel:/app/data \
  --restart=always henrygd/beszel
```

#### Agente Beszel
> ⚠️ La KEY es la **clave SSH pública** que aparece en Beszel web → Configuración → Tokens → empieza por `ssh-ed25519 AAAA...`

```bash
sudo docker run -d --name beszel-agent --network host \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -e KEY="ssh-ed25519 TU_CLAVE_PUBLICA_AQUI" \
  --restart=always henrygd/beszel-agent
```

### Añadir sistema en Beszel web
1. Abrir `http://IP_RASPBERRY:8090`
2. Pulsar **+ Sistema de Cambio**
3. Name: nombre descriptivo
4. Host: `IP_RASPBERRY`
5. Port: `45876`

### Acceso
- URL: `http://IP_RASPBERRY:8090`

> ⚠️ Beszel muestra "bad memory stats" en contenedores en ARM v7, es un bug cosmético conocido.

---

## 🚀 Speedtest Tracker

Historial automático de velocidad de internet.

### Instalación
```bash
sudo docker run -d --name speedtest-tracker -p 8080:80 \
  -e OOKLA_EULA_GDPR=true \
  --restart=always henrywhitaker3/speedtest-tracker:latest-arm
```

> ⚠️ Las siguientes imágenes **no son compatibles** con ARM v7 (Pi 3B+):
> - `lscr.io/linuxserver/speedtest-tracker`
> - `ghcr.io/alexjustesen/speedtest-tracker`
>
> Usar: `henrywhitaker3/speedtest-tracker:latest-arm`

### Configuración recomendada
- Horario CRON: `0 * * * *` (cada hora)
- Servidor: vacío (automático)
- Mostrar promedio, máximo y mínimo: activados

### Acceso
- URL: `http://IP_RASPBERRY:8080`

> ⚠️ La Raspberry Pi 3B+ tiene interfaz de red **Fast Ethernet (100 Mbps)**, por lo que el test nunca superará ~94 Mbps. Útil para detectar caídas y medir latencia, no para verificar velocidad máxima contratada.

---

## 🔐 Tailscale

VPN mesh para acceso remoto seguro a todos los servicios sin abrir puertos.

### Instalación
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
# Seguir el enlace para autenticarse con la cuenta de Tailscale
```

### Acceso remoto a servicios
Una vez instalado Tailscale en el dispositivo remoto y conectado con la misma cuenta:

| Servicio | URL remota |
|---|---|
| Pi-hole | http://IP_TAILSCALE/admin |
| Uptime Kuma | http://IP_TAILSCALE:3001 |
| Homarr | http://IP_TAILSCALE:7575 |
| Portainer | http://IP_TAILSCALE:9000 |
| Beszel | http://IP_TAILSCALE:8090 |
| Speedtest Tracker | http://IP_TAILSCALE:8080 |

> ℹ️ Tailscale es privado, solo dispositivos con la misma cuenta pueden acceder. Ideal para dashboards internos.

---

## 📊 Resumen de servicios y puertos

| Servicio | Puerto | URL |
|---|---|---|
| Pi-hole | 80 | http://IP_RASPBERRY/admin |
| Uptime Kuma | 3001 | http://IP_RASPBERRY:3001 |
| Homarr | 7575 | http://IP_RASPBERRY:7575 |
| Portainer | 9000 | http://IP_RASPBERRY:9000 |
| Beszel | 8090 | http://IP_RASPBERRY:8090 |
| Speedtest Tracker | 8080 | http://IP_RASPBERRY:8080 |
| Router | 80 | http://IP_ROUTER |

---

## ✅ Pendiente

- [ ] Red de invitados para dispositivos IoT (bombillas y cámaras)
- [ ] IPs fijas (Enlace IP/MAC en router) para dispositivos IoT
- [ ] Cambiar pasta térmica de la Raspberry
- [ ] Configurar notificaciones en Uptime Kuma (Telegram/email)

---

## 📝 Notas importantes

### Compatibilidad ARM v7 (Raspberry Pi 3B+)
Imágenes Docker **no compatibles**:
- `ghcr.io/gethomepage/homepage` → error de arquitectura
- `lscr.io/linuxserver/speedtest-tracker` → error de arquitectura
- `ghcr.io/alexjustesen/speedtest-tracker` → error de arquitectura
- Homepage instalado sin Docker → error heap out of memory (falta RAM)

Alternativas **compatibles**:
- Dashboard: `ghcr.io/ajnart/homarr:latest`
- Speedtest: `henrywhitaker3/speedtest-tracker:latest-arm`

### Bugs conocidos en ARM
- **Homarr**: healthcheck aparece como "insalubre" → funciona correctamente
- **Beszel**: muestra "bad memory stats" en contenedores → cosmético, no afecta

### Raspberry Pi 3B+ — Consumo de recursos
| Servicio | RAM aprox. |
|---|---|
| Pi-hole | ~50MB |
| Uptime Kuma | ~80MB |
| Homarr | ~100MB |
| Portainer | ~50MB |
| Beszel | ~30MB |
| Tailscale | ~30MB |
| Speedtest Tracker | ~50MB |
| **Total estimado** | **~390MB de 1GB (~39%)** |
