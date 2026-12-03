# Laboratorio UD02 · Ficha de despliegue — El dominio de *Drupalia, S. L.* en tu Kali

**Unidad didáctica 02 — Recopilación de información o *footprinting***
**Curso de Especialización en Ciberseguridad**

> **Para quién:** el **operador** de cada equipo, al inicio de la Sesión 01 del laboratorio.
> **Duración:** 10–15 minutos si Kali ya está preparada; **25–30 minutos** si hay que configurar
> la red e instalar Docker por primera vez (apartado 2).
> **Requisitos:** tu máquina virtual Kali de la Misión 0, con **conexión a Internet** (adaptador
> de red en modo **NAT**) y **Docker + Docker Compose** instalados. Una Kali recién instalada
> **no** trae Docker: el apartado 2 explica cómo dejarla lista.
> **Resultado:** tres contenedores en una red privada de Docker dentro de tu Kali, que simulan la
> infraestructura pública de *Drupalia, S. L.*

---

## 1. Qué vas a desplegar

En la UD01 atacaste una máquina. En la UD02 el objetivo es **una organización**: sus servidores de
nombres, su web y lo que publica. Como no se puede hacer reconocimiento activo contra una empresa
real sin contrato, desplegarás una **réplica ficticia** de su infraestructura con su propio dominio,
`drupalia.lab`.

```mermaid
flowchart LR
    subgraph KALI["🐉 Tu Kali"]
        T["Terminal<br/>dig · dnsrecon · wget<br/>exiftool · recon-ng"]
        subgraph RED["Red Docker ud02net · 172.30.2.0/24"]
            NS1["ns1 · 172.30.2.53<br/>DNS primario"]
            NS2["ns2 · 172.30.2.54<br/>DNS primario"]
            WEB["web · 172.30.2.80<br/>www y otros sitios"]
        end
        T --> NS1
        T --> NS2
        T --> WEB
    end
    style NS1 fill:#cfe2ff,stroke:#0d6efd
    style NS2 fill:#cfe2ff,stroke:#0d6efd
    style WEB fill:#d1e7dd,stroke:#198754
```

| Contenedor | IP | Qué simula | Qué sabes de él al empezar |
|---|---|---|---|
| `ud02-ns1` | `172.30.2.53` | Servidor de nombres de *Drupalia* | Que existe y que sirve el dominio `drupalia.lab` |
| `ud02-ns2` | `172.30.2.54` | Segundo servidor de nombres | Lo mismo |
| `ud02-web` | `172.30.2.80` | Servidor web corporativo | Que publica `www.drupalia.lab` |

> **No mires los ficheros de configuración** que crea el *script* (`~/lab-ud02/zones`,
> `~/lab-ud02/web`…). Contienen las respuestas del laboratorio. Un auditor no ve la configuración
> del cliente: la **deduce** desde fuera. Lo que encuentres leyendo esos ficheros no cuenta como
> hallazgo.

> **Aislamiento.** La red `ud02net` es una red *bridge* de Docker **interna a tu Kali**: los
> contenedores no son accesibles desde la red del aula ni desde Internet.

---

## 2. Prerrequisitos · Preparar Kali antes del despliegue

Antes de lanzar el *script*, tu Kali debe cumplir **tres condiciones**, en este orden. Cada una
depende de la anterior: sin red no se puede instalar Docker, y sin permisos sobre Docker no se
puede desplegar.

```mermaid
flowchart TD
    A([Inicio]) --> B{"¿ping google.com<br/>responde?"}
    B -- No --> B1["2.1 · Adaptador de la VM en NAT<br/>reiniciar NetworkManager<br/>revisar DNS"]
    B1 --> B
    B -- Sí --> C{"¿docker --version<br/>funciona?"}
    C -- No --> C1["2.2 · apt update<br/>apt install docker.io docker-compose<br/>systemctl enable --now docker"]
    C1 --> C
    C -- Sí --> D{"¿docker ps funciona<br/>sin sudo?"}
    D -- No --> D1["2.3 · usermod -aG docker $USER<br/>newgrp docker o cerrar sesión"]
    D1 --> D
    D -- Sí --> E([Apartado 3 · Despliegue])
    style B1 fill:#fff3cd,stroke:#ffc107
    style C1 fill:#fff3cd,stroke:#ffc107
    style D1 fill:#fff3cd,stroke:#ffc107
    style E fill:#d1e7dd,stroke:#198754
```

| # | Condición | Comprobación rápida | Resultado correcto |
|---|---|---|---|
| 2.1 | Kali tiene red y resuelve nombres | `ping -c3 8.8.8.8` y `ping -c3 google.com` | `3 packets transmitted, 3 received` en ambos |
| 2.2 | Docker y Compose están instalados y arrancados | `docker --version` y `docker compose version` | Muestran versión, sin `command not found` |
| 2.3 | Tu usuario puede usar Docker sin `sudo` | `docker ps` | Una tabla (vacía) con `CONTAINER ID … NAMES` |

> Si las tres comprobaciones ya son correctas, salta directamente al
> [apartado 3](#3-despliegue-paso-a-paso).

### 2.1. Red: adaptador en modo NAT y resolución DNS

**Por qué.** En el aula, la VM suele estar configurada con «Red interna» o «Solo anfitrión» para
aislarla. Esos modos **no dan salida a Internet**, y `apt` y Docker necesitan descargar paquetes e
imágenes. El modo **NAT** permite que Kali salga a Internet a través del equipo anfitrión sin
quedar expuesta a la red del aula.

| Modo del adaptador | ¿Salida a Internet? | ¿Visible desde la red del aula? | Uso en el curso |
|---|---|---|---|
| **NAT** | ✅ Sí | ❌ No | **El que necesitas para este despliegue** |
| Adaptador puente (*bridged*) | ✅ Sí | ⚠️ Sí | Solo si la docente lo indica |
| Red interna / Solo anfitrión | ❌ No | ❌ No | Laboratorios aislados sin Internet |

**Paso A · Cambiar el adaptador a NAT** (con la VM apagada o en caliente):

| Hipervisor | Ruta |
|---|---|
| **VirtualBox** | Seleccionar la VM → **Configuración** → **Red** → **Adaptador 1** → «Conectado a: **NAT**» → Aceptar |
| **VMware Workstation / Player** | **VM** → **Settings** → **Network Adapter** → **NAT: Used to share the host's IP address** → OK |

**Paso B · Reiniciar la red dentro de Kali:**

```bash
sudo systemctl restart NetworkManager
ip -brief address                  # eth0 debe tener una IP (VirtualBox NAT: 10.0.2.15)
```

**Paso C · Verificar conectividad y DNS** (son dos pruebas distintas):

```bash
ping -c3 8.8.8.8                   # 1) ¿Hay salida a Internet? (prueba por IP)
ping -c3 google.com                # 2) ¿Funciona la resolución de nombres? (prueba por nombre)
```

| `ping 8.8.8.8` | `ping google.com` | Diagnóstico | Qué hacer |
|---|---|---|---|
| ✅ Responde | ✅ Responde | Red y DNS correctos | Continúa en 2.2 |
| ✅ Responde | ❌ `Temporary failure in name resolution` | Hay red, pero **falla el DNS** | Solución alternativa de DNS (abajo) |
| ❌ `Network is unreachable` | ❌ | **No hay red** | Revisa el paso A y repite el paso B |

**Solución alternativa para el DNS.** Si hay red pero no se resuelven nombres, indica a Kali un
servidor DNS público editando `/etc/resolv.conf`:

```bash
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
ping -c3 google.com
```

> **Ojo:** NetworkManager puede regenerar `/etc/resolv.conf` al reiniciar la red o la VM. Si el
> problema vuelve, repite el comando. Es una solución de aula, no una configuración permanente.

### 2.2. Instalar Docker y Docker Compose

**Por qué.** Kali **no incluye Docker** de serie. Además, el nombre del paquete es distinto al de
otras distribuciones, lo que provoca errores frecuentes:

| Paquete | ¿Instalar? | Comentario |
|---|---|---|
| `docker.io` | ✅ Sí | **Motor de Docker** empaquetado por Debian/Kali. Es el que hay que instalar |
| `docker-compose` | ✅ Sí | Docker Compose **v2**. Proporciona `docker compose` (*plugin*) y `docker-compose` |
| `docker-cli` | ❌ No lo instales | Nombre propio de otras distribuciones. En Kali suele responder `Unable to locate package`; el cliente ya viene con `docker.io` |
| `podman-docker` | ❌ No lo instales | Emula Docker sobre Podman. Puede no existir en tu Kali y no sirve para este laboratorio |

**Instalación** (requiere haber superado 2.1):

```bash
sudo apt update
sudo apt install -y docker.io docker-compose
sudo systemctl enable --now docker       # arranca Docker ahora y en cada inicio de Kali
```

**Comprobación:**

```bash
docker --version                         # p. ej.: Docker version 27.x.x, build …
docker compose version                   # p. ej.: Docker Compose version 2.x.x
systemctl is-active docker               # debe responder: active
```

> **¿`docker compose` o `docker-compose`?** El *script* del anexo usa **`docker compose`** (con
> espacio, Compose v2) y necesita la v2 porque el fichero `docker-compose.yml` incluye la clave
> `name:`. El paquete `docker-compose` de Kali instala la v2, así que ambas formas funcionan. Si en
> tu sistema solo funciona `docker-compose` (con guion), el *script* lo detecta y lo usa
> automáticamente. Si `docker-compose version` muestra una versión **1.x**, avisa a la docente.

### 2.3. Permisos: usar Docker sin `sudo`

**Por qué.** Docker se controla a través del *socket* `/var/run/docker.sock`, que solo pueden usar
`root` y los miembros del grupo `docker`. Recién instalado, tu usuario **no** pertenece a ese
grupo, así que cualquier orden `docker` falla con `permission denied`.

```bash
sudo usermod -aG docker $USER            # añade tu usuario al grupo docker
newgrp docker                            # aplica el grupo en ESTA terminal
docker ps                                # ya no debe pedir sudo
```

> `newgrp docker` solo afecta a la terminal en la que lo ejecutas. Para que se aplique en todas,
> **cierra la sesión de Kali y vuelve a entrar** (o reinicia la VM). Comprueba con `id` que
> aparece `docker` en la lista de grupos.

> **Reflexión de seguridad.** Pertenecer al grupo `docker` equivale en la práctica a tener
> privilegios de `root` en la máquina: quien controla el *socket* puede montar `/` en un
> contenedor. Es aceptable en tu VM de laboratorio, pero en una auditoría real un usuario
> en el grupo `docker` es un **vector de escalada de privilegios** que conviene reportar.

---

## 3. Despliegue paso a paso

### Paso 1 · Comprobar los requisitos (2 min)

```bash
docker --version && docker compose version
git --version && python3 --version
docker ps                                # sin sudo y sin errores
```

> Si algo falla aquí, vuelve al [apartado 2](#2-prerrequisitos--preparar-kali-antes-del-despliegue)
> o consulta la [tabla de problemas](#5-resolución-de-problemas). En una Kali estándar, `git` y
> `python3` ya vienen instalados; si no, `sudo apt install -y git python3`.

### Paso 2 · Crear el *script* de despliegue (3 min)

Crea el fichero y pega dentro **todo** el bloque del [anexo](#anexo--script-de-despliegue):

```bash
mkdir -p ~/ud02 && cd ~/ud02
nano despliegue-ud02.sh          # pega el contenido del anexo, guarda con Ctrl+O y sal con Ctrl+X
```

> **Microrregla.** Antes de ejecutar un *script* que no has escrito tú, léelo por encima o pide a
> la IA que te explique qué hace **cada bloque** (sin pegarle las zonas DNS, para no
> estropearte el laboratorio). Ejecutar código sin saber qué hace es exactamente lo que no debe
> hacer un profesional de la seguridad.

### Paso 3 · Lanzarlo (5 min)

```bash
bash despliegue-ud02.sh
```

La primera vez descargará las imágenes `ubuntu/bind9` y `nginx:alpine` (necesita Internet). Al
final debe aparecer:

```text
 Container ud02-ns1 Started
 Container ud02-ns2 Started
 Container ud02-web Started

Laboratorio UD02 desplegado:
  ns1 (vulnerable) 172.30.2.53 · ns2 (seguro) 172.30.2.54 · web 172.30.2.80
```

### Paso 4 · Comprobar que responde (2 min)

```bash
docker ps --format "table {{.Names}}\t{{.Status}}"
dig @172.30.2.53 drupalia.lab SOA +short
curl -sI http://172.30.2.80/ | head -3
```

| Comprobación | Resultado esperado |
|---|---|
| `docker ps` | Tres contenedores `ud02-*` en estado `Up` |
| `dig … SOA +short` | `ns1.drupalia.lab. hostmaster.drupalia.lab. 2026112601 …` |
| `curl -sI …` | `HTTP/1.1 200 OK` y una cabecera `Server: nginx/…` |

### Paso 5 · Que Kali conozca el nombre de la web (1 min)

El dominio `.lab` no existe en Internet, así que el navegador y `wget` no saben resolverlo. Añade
**solo** el nombre público de la web al fichero `/etc/hosts`:

```bash
echo "172.30.2.80  www.drupalia.lab drupalia.lab" | sudo tee -a /etc/hosts
ping -c1 www.drupalia.lab
```

> Durante el laboratorio descubriréis **otros nombres** que apuntan a la misma IP. Cuando los
> encontréis (y solo entonces), añadidlos también a `/etc/hosts` para poder visitarlos.

**Evidencia para el informe:** captura de `docker ps` y del `dig … SOA`.

---

## 4. Gestión del laboratorio

| Quiero… | Comando (desde `~/lab-ud02`) |
|---|---|
| Ver si está en marcha | `docker compose ps` |
| Pararlo al terminar la sesión | `docker compose stop` |
| Arrancarlo en la sesión siguiente | `docker compose start` |
| Ver los registros de un servidor (lo que vería el *blue team*) | `docker logs ud02-ns1` · `docker logs ud02-web` |
| Volver al estado inicial | `docker compose down` y `bash ~/ud02/despliegue-ud02.sh` |
| Borrarlo del todo al acabar la unidad | `docker compose down --rmi all` · `rm -rf ~/lab-ud02` · quitar la línea de `/etc/hosts` |

> Si en tu Kali solo funciona `docker-compose` (con guion), usa esa forma en todos los comandos de
> la tabla: `docker-compose ps`, `docker-compose stop`, etc.

> **Los *logs* son parte del aprendizaje.** Después de cada técnica, mira `docker logs ud02-web` o
> `docker logs ud02-ns1`. Verás qué técnicas dejan rastro en el servidor del objetivo y cuáles no.
> Es la diferencia entre reconocimiento **pasivo** y **activo**.

> **Cambio de red durante el laboratorio.** Una vez descargadas las imágenes, el laboratorio
> funciona **sin Internet**: la red `ud02net` es interna a Kali. Si la docente te pide volver a
> «Red interna» tras el despliegue, los contenedores seguirán respondiendo.

---

## 5. Resolución de problemas

Los errores aparecen en el orden en que suelen presentarse en una Kali recién instalada. Busca el
**texto exacto** del mensaje en la primera columna.

### 5.1. Red y DNS

| Mensaje de error (texto exacto) | Causa | Solución |
|---|---|---|
| `Temporary failure resolving 'http.kali.org'` (al hacer `sudo apt update`) | Kali no tiene salida a Internet o no resuelve nombres. Lo más habitual: adaptador en «Red interna» o «Solo anfitrión» | Adaptador en **NAT** → `sudo systemctl restart NetworkManager` → `ping -c3 8.8.8.8` y `ping -c3 google.com` ([2.1](#21-red-adaptador-en-modo-nat-y-resolución-dns)) |
| `ping: google.com: Temporary failure in name resolution` | Hay red, pero el DNS no funciona | `echo "nameserver 8.8.8.8" \| sudo tee /etc/resolv.conf` |
| `ping: connect: Network is unreachable` | Kali no tiene IP ni ruta por defecto | Revisa el modo NAT del hipervisor y que el cable virtual esté «conectado»; reinicia NetworkManager |
| `pull access denied` o la descarga de imágenes se queda parada | Sin Internet al lanzar el *script* | Igual que la primera fila; después relanza el *script* |

**Ejemplo real del fallo y su corrección:**

```text
$ sudo apt update
Err:1 http://http.kali.org/kali kali-rolling InRelease
  Temporary failure resolving 'http.kali.org'
W: Failed to fetch http://http.kali.org/kali/dists/kali-rolling/InRelease
   Temporary failure resolving 'http.kali.org'

# → VirtualBox: Configuración > Red > Adaptador 1 > NAT
$ sudo systemctl restart NetworkManager
$ ping -c3 google.com
3 packets transmitted, 3 received, 0% packet loss
$ sudo apt update
Get:1 http://kali.download/kali kali-rolling InRelease [41.5 kB]
...
```

### 5.2. Instalación de Docker

| Mensaje de error (texto exacto) | Causa | Solución |
|---|---|---|
| `docker: command not found` | Docker no está instalado (Kali no lo trae de serie) | `sudo apt update && sudo apt install -y docker.io docker-compose` ([2.2](#22-instalar-docker-y-docker-compose)) |
| `E: Unable to locate package docker-cli` | Ese paquete no está disponible en Kali | Instala `docker.io` |
| `E: Unable to locate package podman-docker` | Ese paquete no está disponible en Kali (y no es el adecuado) | Instala `docker.io` |
| `E: Unable to locate package docker.io` | No se ha ejecutado `apt update` o no hay red | `sudo apt update` (y, si falla, apartado 5.1) |
| `docker: 'compose' is not a docker command.` | Falta Docker Compose v2 | `sudo apt install -y docker-compose`; si persiste, el *script* usará `docker-compose` |
| `Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?` | El servicio Docker está parado | `sudo systemctl enable --now docker` |

### 5.3. Permisos y despliegue

| Mensaje de error (texto exacto) | Causa | Solución |
|---|---|---|
| `permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock` | Tu usuario no pertenece al grupo `docker` | `sudo usermod -aG docker $USER` y después `newgrp docker`, o cierra la sesión y vuelve a entrar ([2.3](#23-permisos-usar-docker-sin-sudo)) |
| Sigue el `permission denied` tras `usermod` | El grupo no se aplica hasta abrir una sesión nueva | `newgrp docker` en la terminal actual, o cerrar sesión / reiniciar la VM. Verifica con `id` |
| `Pool overlaps with other one on this address space` | Ya existe una red Docker con `172.30.2.0/24` | `docker network ls` y borra la red antigua (`docker network rm …`) |
| `dig` responde `connection timed out` | Los contenedores no están arrancados | `cd ~/lab-ud02 && docker compose up -d` |
| `curl` devuelve la página pero el navegador no | Falta la línea en `/etc/hosts` | Paso 5 del apartado 3 |
| Al relanzar el *script* falla `git` | Restos de un despliegue anterior | `rm -rf /tmp/drupalia-git` y relanzar |

> **Uso de la IA como acompañante.** Si aparece un error que no está en estas tablas, pega a la IA
> **el mensaje exacto y el comando que lo produjo** (nunca el contenido del *script* con las zonas
> DNS) y pídele que te explique la causa antes de darte la solución. Anota en el informe el error,
> la causa y cómo lo resolviste: el diagnóstico también es una competencia evaluable.

---

## 6. Lista de cotejo del despliegue

| Hito | Evidencia | ✔ |
|---|---|---|
| P1 · Kali con red y DNS | `ping -c3 google.com` responde | ☐ |
| P2 · Docker y Compose instalados | `docker --version` y `docker compose version` | ☐ |
| P3 · Docker sin `sudo` | `docker ps` sin errores | ☐ |
| D1 · Tres contenedores `Up` | Captura de `docker ps` | ☐ |
| D2 · El DNS responde | `dig @172.30.2.53 drupalia.lab SOA +short` | ☐ |
| D3 · La web responde por nombre | `curl -sI http://www.drupalia.lab/` | ☐ |

---

## Anexo · *Script* de despliegue

Copia **todo** el bloque, desde `#!/usr/bin/env bash` hasta la última línea.

```bash
#!/usr/bin/env bash
# Laboratorio UD02 · Footprinting de Drupalia, S. L. (dominio ficticio drupalia.lab)
# Crea ~/lab-ud02 con dos servidores DNS (ns1 vulnerable, ns2 bien configurado) y un servidor web.
# Uso: bash despliegue-ud02.sh      (requiere docker, docker compose, git y python3)
set -euo pipefail

# ---------- 0. Comprobaciones previas ----------
for c in docker git python3; do
  command -v "$c" >/dev/null || { echo "ERROR: falta '$c'. Revisa el apartado 2 de la ficha."; exit 1; }
done
if docker compose version >/dev/null 2>&1; then COMPOSE="docker compose"
elif command -v docker-compose >/dev/null; then COMPOSE="docker-compose"
else echo "ERROR: falta Docker Compose. Ejecuta: sudo apt install -y docker-compose"; exit 1; fi
docker info >/dev/null 2>&1 || { echo "ERROR: no se puede hablar con Docker (servicio parado o permisos). Revisa los apartados 2.2 y 2.3."; exit 1; }
LAB="$HOME/lab-ud02"
mkdir -p "$LAB"/{zones,ns1,ns2,web/www/privado,web/www/copias,web/www/docs,web/dev,web/conf}
cd "$LAB"

# ---------- 1. docker-compose.yml ----------
cat > docker-compose.yml <<'EOF'
name: lab-ud02
services:
  ns1:
    image: ubuntu/bind9:latest
    container_name: ud02-ns1
    environment: [TZ=Europe/Madrid]
    volumes:
      - ./ns1/named.conf:/etc/bind/named.conf:ro
      - ./zones:/etc/bind/zones:ro
    networks:
      ud02net: {ipv4_address: 172.30.2.53}
  ns2:
    image: ubuntu/bind9:latest
    container_name: ud02-ns2
    environment: [TZ=Europe/Madrid]
    volumes:
      - ./ns2/named.conf:/etc/bind/named.conf:ro
      - ./zones:/etc/bind/zones:ro
    networks:
      ud02net: {ipv4_address: 172.30.2.54}
  web:
    image: nginx:alpine
    container_name: ud02-web
    volumes:
      - ./web/conf/default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./web/www:/usr/share/nginx/www:ro
      - ./web/dev:/usr/share/nginx/dev:ro
    networks:
      ud02net: {ipv4_address: 172.30.2.80}
networks:
  ud02net:
    driver: bridge
    ipam:
      config: [{subnet: 172.30.2.0/24}]
EOF

# ---------- 2. Servidores DNS ----------
# ns1: MAL configurado (permite la transferencia de zona a cualquiera)
cat > ns1/named.conf <<'EOF'
options {
  directory "/var/cache/bind";
  recursion no;
  allow-query { any; };
  allow-transfer { any; };      // ERROR DE CONFIGURACIÓN: cualquiera puede pedir AXFR
  listen-on { any; };
  listen-on-v6 { none; };
};
zone "drupalia.lab"            { type master; file "/etc/bind/zones/db.drupalia.lab"; };
zone "corp.drupalia.lab"       { type master; file "/etc/bind/zones/db.corp.drupalia.lab"; };
zone "2.30.172.in-addr.arpa"   { type master; file "/etc/bind/zones/db.172.30.2"; };
EOF
# ns2: BIEN configurado (no permite la transferencia de zona)
cat > ns2/named.conf <<'EOF'
options {
  directory "/var/cache/bind";
  recursion no;
  allow-query { any; };
  allow-transfer { none; };     // CORRECTO: nadie puede pedir AXFR
  listen-on { any; };
  listen-on-v6 { none; };
};
zone "drupalia.lab"            { type master; file "/etc/bind/zones/db.drupalia.lab"; };
zone "2.30.172.in-addr.arpa"   { type master; file "/etc/bind/zones/db.172.30.2"; };
EOF

cat > zones/db.drupalia.lab <<'EOF'
$TTL 3600
@   IN SOA ns1.drupalia.lab. hostmaster.drupalia.lab. ( 2026112601 7200 900 1209600 3600 )
@   IN NS   ns1.drupalia.lab.
@   IN NS   ns2.drupalia.lab.
@   IN MX   10 mail.drupalia.lab.
@   IN MX   20 mx-backup.drupalia.lab.
@   IN A    172.30.2.80
@   IN TXT  "v=spf1 mx ip4:172.30.2.25 include:_spf.correo-externo.lab -all"
@   IN TXT  "site-verification=Xb7dR2kQ9pLm3vT8nYwZ4aE1sC6uF0hJ"
_dmarc          IN TXT "v=DMARC1; p=none; rua=mailto:it-seguridad@drupalia.lab"
_sip._tcp       IN SRV 10 60 5060 voip.drupalia.lab.
ns1             IN A    172.30.2.53
ns2             IN A    172.30.2.54
www             IN A    172.30.2.80
dev             IN A    172.30.2.80
mail            IN A    172.30.2.25
mx-backup       IN A    172.30.2.26
vpn             IN A    172.30.2.90
voip            IN A    172.30.2.95
intranet        IN A    10.20.0.15
autodiscover    IN CNAME mail.drupalia.lab.
zz-nota-sysadmin IN TXT "Recordatorio: cerrar AXFR en ns1 antes de la auditoria. flag{AXFR_abierto_en_ns1}"
corp            IN NS   ns1.drupalia.lab.
EOF

cat > zones/db.corp.drupalia.lab <<'EOF'
$TTL 3600
@   IN SOA ns1.drupalia.lab. hostmaster.drupalia.lab. ( 2026112601 7200 900 1209600 3600 )
@   IN NS   ns1.drupalia.lab.
dc01      IN A   10.20.0.10
fileserv  IN A   10.20.0.20
erp       IN A   10.20.0.30
copias    IN A   10.20.0.40
impresora IN A   10.20.0.50
_nota     IN TXT "Zona interna publicada por error. flag{zona_interna_expuesta}"
EOF

cat > zones/db.172.30.2 <<'EOF'
$TTL 3600
@   IN SOA ns1.drupalia.lab. hostmaster.drupalia.lab. ( 2026112601 7200 900 1209600 3600 )
@   IN NS   ns1.drupalia.lab.
@   IN NS   ns2.drupalia.lab.
25  IN PTR  mail.drupalia.lab.
26  IN PTR  mx-backup.drupalia.lab.
53  IN PTR  ns1.drupalia.lab.
54  IN PTR  ns2.drupalia.lab.
77  IN PTR  legacy-crm.drupalia.lab.
80  IN PTR  www.drupalia.lab.
90  IN PTR  vpn.drupalia.lab.
95  IN PTR  voip.drupalia.lab.
EOF

# ---------- 3. Servidor web (dos sitios virtuales: www y dev) ----------
cat > web/conf/default.conf <<'EOF'
server {
  listen 80 default_server;
  server_name www.drupalia.lab drupalia.lab;
  root /usr/share/nginx/www;
  index index.html;
  server_tokens on;
  location /privado/ { autoindex on; }
  location /.git/    { autoindex on; }
  location /copias/  { deny all; }
}
server {
  listen 80;
  server_name dev.drupalia.lab;
  root /usr/share/nginx/dev;
  index index.html;
}
EOF

cat > web/www/index.html <<'EOF'
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="generator" content="Drupal 7.57 (https://www.drupal.org)">
  <title>Drupalia, S. L. · Soluciones web para tu empresa</title>
</head>
<body>
  <!-- TODO (jmorales): quitar el enlace a dev.drupalia.lab antes de pasar a produccion -->
  <!-- El panel antiguo sigue en /privado/ hasta terminar la migracion -->
  <h1>Drupalia, S. L.</h1>
  <p>Desarrollo y mantenimiento de portales web desde 2009. Sevilla.</p>
  <ul>
    <li><a href="equipo.html">Nuestro equipo</a></li>
    <li><a href="docs/">Documentación pública</a></li>
    <li><a href="mailto:info@drupalia.lab">info@drupalia.lab</a></li>
  </ul>
  <footer>© 2026 Drupalia, S. L. · CIF B-00000000 · Avda. de la Innovación, s/n, Sevilla</footer>
</body>
</html>
EOF

cat > web/www/robots.txt <<'EOF'
User-agent: *
Disallow: /privado/
Disallow: /copias/
Disallow: /admin/
EOF

cat > web/www/equipo.html <<'EOF'
<!DOCTYPE html>
<html lang="es"><head><meta charset="utf-8"><title>Equipo · Drupalia</title></head>
<body>
<h1>Nuestro equipo</h1>
<table border="1">
<tr><th>Nombre</th><th>Puesto</th><th>Contacto</th></tr>
<tr><td>Juan Morales Díaz</td><td>Director técnico</td><td>jmorales@drupalia.lab</td></tr>
<tr><td>Lucía Ortega Ruiz</td><td>Responsable de sistemas</td><td>lortega@drupalia.lab</td></tr>
<tr><td>Andrés Vidal Peña</td><td>Desarrollador web</td><td>avidal@drupalia.lab</td></tr>
<tr><td>Carmen Sáez Lora</td><td>Administración y RR. HH.</td><td>csaez@drupalia.lab</td></tr>
</table>
<p>¿Quieres trabajar con nosotros? Escribe a <a href="mailto:rrhh@drupalia.lab">rrhh@drupalia.lab</a></p>
</body></html>
EOF

cat > web/www/docs/index.html <<'EOF'
<!DOCTYPE html>
<html lang="es"><head><meta charset="utf-8"><title>Documentación · Drupalia</title></head>
<body>
<h1>Documentación pública</h1>
<ul>
  <li><a href="memoria-anual-2025.pdf">Memoria anual 2025 (PDF)</a></li>
  <li><a href="procedimiento-teletrabajo.docx">Procedimiento de teletrabajo (DOCX)</a></li>
  <li><a href="foto-oficina.jpg">Nuestra oficina (JPG)</a></li>
</ul>
</body></html>
EOF

cat > web/www/privado/notas-migracion.txt <<'EOF'
NOTAS DE MIGRACION (no publicar)
- Servidor ERP antiguo: erp.corp.drupalia.lab (10.20.0.30)
- Usuario de servicio de copias: svc_backup
- Pendiente: cerrar /privado/ y retirar /.git/ del servidor web
flag{robots_no_es_seguridad}
EOF

cat > web/dev/index.html <<'EOF'
<!DOCTYPE html>
<html lang="es"><head><meta charset="utf-8"><title>DEV · Drupalia</title></head>
<body>
<h1>Entorno de desarrollo · uso interno</h1>
<p>Versión candidata 3.2.0-rc1. Credenciales de prueba en la wiki del equipo.</p>
<!-- flag{subdominio_oculto_dev} -->
</body></html>
EOF

# ---------- 4. Documentos con metadatos ----------
python3 - "$LAB/web/www/docs" <<'EOF'
import sys, zipfile, os
out = sys.argv[1]
# PDF mínimo con diccionario de información (metadatos)
objs = [
 b"<< /Type /Catalog /Pages 2 0 R >>",
 b"<< /Type /Pages /Kids [3 0 R] /Count 1 >>",
 b"<< /Type /Page /Parent 2 0 R /MediaBox [0 0 595 842] /Contents 4 0 R /Resources << /Font << /F1 5 0 R >> >> >>",
 None,
 b"<< /Type /Font /Subtype /Type1 /BaseFont /Helvetica >>",
 b"<< /Title (Memoria anual 2025) /Author (jmorales) /Creator (Microsoft Word 2013) /Producer (Microsoft Word 2013) /Subject (Uso interno) /Keywords (flag{metadatos_delatores}) /CreationDate (D:20260115093000+01'00') >>",
]
text = b"BT /F1 18 Tf 72 760 Td (Drupalia, S. L. - Memoria anual 2025) Tj ET\nBT /F1 11 Tf 72 730 Td (Documento publico. Resumen de actividad del ejercicio 2025.) Tj ET"
objs[3] = b"<< /Length %d >>\nstream\n" % len(text) + text + b"\nendstream"
pdf = bytearray(b"%PDF-1.4\n"); offs = []
for i, o in enumerate(objs, 1):
    offs.append(len(pdf)); pdf += b"%d 0 obj\n" % i + o + b"\nendobj\n"
x = len(pdf)
pdf += b"xref\n0 %d\n0000000000 65535 f \n" % (len(objs)+1)
for o in offs: pdf += b"%010d 00000 n \n" % o
pdf += b"trailer\n<< /Size %d /Root 1 0 R /Info 6 0 R >>\nstartxref\n%d\n%%%%EOF\n" % (len(objs)+1, x)
open(os.path.join(out, "memoria-anual-2025.pdf"), "wb").write(pdf)
# DOCX mínimo con propiedades del documento
f = {
"[Content_Types].xml": '<?xml version="1.0" encoding="UTF-8" standalone="yes"?><Types xmlns="http://schemas.openxmlformats.org/package/2006/content-types"><Default Extension="rels" ContentType="application/vnd.openxmlformats-package.relationships+xml"/><Default Extension="xml" ContentType="application/xml"/><Override PartName="/word/document.xml" ContentType="application/vnd.openxmlformats-officedocument.wordprocessingml.document.main+xml"/><Override PartName="/docProps/core.xml" ContentType="application/vnd.openxmlformats-package.core-properties+xml"/><Override PartName="/docProps/app.xml" ContentType="application/vnd.openxmlformats-officedocument.extended-properties+xml"/></Types>',
"_rels/.rels": '<?xml version="1.0" encoding="UTF-8" standalone="yes"?><Relationships xmlns="http://schemas.openxmlformats.org/package/2006/relationships"><Relationship Id="rId1" Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/officeDocument" Target="word/document.xml"/><Relationship Id="rId2" Type="http://schemas.openxmlformats.org/package/2006/relationships/metadata/core-properties" Target="docProps/core.xml"/><Relationship Id="rId3" Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/extended-properties" Target="docProps/app.xml"/></Relationships>',
"word/document.xml": '<?xml version="1.0" encoding="UTF-8" standalone="yes"?><w:document xmlns:w="http://schemas.openxmlformats.org/wordprocessingml/2006/main"><w:body><w:p><w:r><w:t>Procedimiento de teletrabajo. Conexion a la VPN corporativa (vpn.drupalia.lab) con el cliente OpenVPN.</w:t></w:r></w:p></w:body></w:document>',
"docProps/core.xml": '<?xml version="1.0" encoding="UTF-8" standalone="yes"?><cp:coreProperties xmlns:cp="http://schemas.openxmlformats.org/package/2006/metadata/core-properties" xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:dcterms="http://purl.org/dc/terms/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"><dc:title>Procedimiento de teletrabajo</dc:title><dc:creator>lortega</dc:creator><cp:lastModifiedBy>admin.sistemas</cp:lastModifiedBy><dcterms:created xsi:type="dcterms:W3CDTF">2025-09-02T08:15:00Z</dcterms:created><dcterms:modified xsi:type="dcterms:W3CDTF">2025-11-20T12:40:00Z</dcterms:modified></cp:coreProperties>',
"docProps/app.xml": '<?xml version="1.0" encoding="UTF-8" standalone="yes"?><Properties xmlns="http://schemas.openxmlformats.org/officeDocument/2006/extended-properties"><Application>Microsoft Office Word</Application><AppVersion>15.0000</AppVersion><Company>Drupalia S.L.</Company><Template>\\\\fileserv.corp.drupalia.lab\\plantillas\\Normal.dotm</Template></Properties>',
}
with zipfile.ZipFile(os.path.join(out, "procedimiento-teletrabajo.docx"), "w", zipfile.ZIP_DEFLATED) as z:
    for n, c in f.items(): z.writestr(n, c)
EOF
base64 -d > web/www/docs/foto-oficina.jpg <<'EOF'
/9j/4AAQSkZJRgABAQAAAQABAAD/4QEkRXhpZgAATU0AKgAAAAgABgEPAAIAAAAGAAAAVgEQAAIA
AAAQAAAAXAExAAIAAAAoAAAAbAEyAAIAAAAUAAAAlAE7AAIAAAANAAAAqIglAAQAAAABAAAAtgAA
AABDYW5vbgBDYW5vbiBFT1MgMjAwMEQAQWRvYmUgUGhvdG9zaG9wIExpZ2h0cm9vbSA2LjAgKFdp
bmRvd3MpADIwMjU6MTA6MTQgMDk6NDE6MjIATHVjaWEgT3J0ZWdhAAAABAABAAIAAAACTgAAAAAC
AAUAAAADAAAA7AADAAIAAAACVwAAAAAEAAUAAAADAAABBAAAAAAAAAAlAAAAAQAAABcAAAABAAAA
bAAAAAUAAAAFAAAAAQAAADsAAAABAAAAQgAAAAX/2wBDAA0JCgsKCA0LCgsODg0PEyAVExISEycc
HhcgLikxMC4pLSwzOko+MzZGNywtQFdBRkxOUlNSMj5aYVpQYEpRUk//2wBDAQ4ODhMREyYVFSZP
NS01T09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT0//wAAR
CABaAKADASIAAhEBAxEB/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL/8QAtRAAAgED
AwIEAwUFBAQAAAF9AQIDAAQRBRIhMUEGE1FhByJxFDKBkaEII0KxwRVS0fAkM2JyggkKFhcYGRol
JicoKSo0NTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqDhIWGh4iJipKTlJWW
l5iZmqKjpKWmp6ipqrKztLW2t7i5usLDxMXGx8jJytLT1NXW19jZ2uHi4+Tl5ufo6erx8vP09fb3
+Pn6/8QAHwEAAwEBAQEBAQEBAQAAAAAAAAECAwQFBgcICQoL/8QAtREAAgECBAQDBAcFBAQAAQJ3
AAECAxEEBSExBhJBUQdhcRMiMoEIFEKRobHBCSMzUvAVYnLRChYkNOEl8RcYGRomJygpKjU2Nzg5
OkNERUZHSElKU1RVVldYWVpjZGVmZ2hpanN0dXZ3eHl6goOEhYaHiImKkpOUlZaXmJmaoqOkpaan
qKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4uPk5ebn6Onq8vP09fb3+Pn6/9oADAMBAAIR
AxEAPwDtqKKK3MAoqrd3TxTRQQRLLPKGYKz7VCrjJJwfUDp3qhJrnl3AhlhETRJK9xncyoECnggd
CHBzj2xkiqSbA2aKpT6raQ+cDLzCrMxKsF+UZYBsYJA7DJpzanZrdNbGVvMR1jb9221WYAqC2MDO
RjnvSswLdFV7W9t7tnWCQsUwTlSODnBGRyDg8jjiqMGtEWlvd38CW9vcQ+arpIZNuE3kEbRztBPG
ehoswNaiqp1G1EUsjSFVhhE8mUYFUO7Bxj/Zb8qbJqtlFcSQSTFXjYK5KNtUlQwBbGOhHeizAuUV
RGpwyNbi3BfzpzCdwKFCI2fkEZ6AfnmnW+qWlw0CJLl50DphW2nK7gMkYzjnB5x2oswLlFFFIAoo
ooAKKKKACiiigAooooAq3dq8s0M9vKsU8QZQzJuUq2MgjI9AevaqU2iGZJy9z+9uIJ4pH8vgmQIM
gZ4ACAY/Wteimm0Bly6VNJa3dot4Ft7hZsL5WSpkySSc8gFiccfWpZNN3/af3uPPuorj7vTZ5fy9
e/l9ff2q/RTuwM3StLewmmlkuBM0kaITs2k7Sx3McnJO7np0qv8A2HLJpiWNxeI6Q2zQRFIduCUK
bj8xycE8cdTW1RRzMDM1PS5b03Xk3Swi6txbyZi38DdgjkY++fX8Kgn0q6u5tRRrjyIJ50kQquXy
saYYNnjDL0x/D71tUUczAybXR2t3R/PjLLdfaMLEVX/VeWRjce3Oc9ajs9Ce2uLKRrsSLaBQoMXP
ERjwDu4Bzuxjr3raoo5mAUUUVIBRRRQAUUUUAFFFFABRRXKa3/yFp/8AgP8A6CKBpXOrorhaKLlc
h3VFcLRRcOQ7qiuFoouHId1RXC0UXDkO6orhaKLhyHdUVwtFFw5DuqK4Wii4ch3VFcLRRcOQ7qiu
NsP+P+2/66r/ADFdlQS1YK5TW/8AkLT/APAf/QRXV1ymt/8AIWn/AOA/+gihjjuUKKKKRoFFFFAB
RRRQAUUUUAFFFFABRRRQAUUUUAFFFFAFiw/4/wC2/wCuq/zFdlXG2H/H/bf9dV/mK7KmiJBXKa3/
AMhaf/gP/oIrq65TW/8AkLT/APAf/QRQxR3KFFFFI0CiiigAooooAKKKKACiiigAooooAKKKKACi
iigCxYf8f9t/11X+Yrsq42w/4/7b/rqv8xXZU0RIK5/VNNvLjUJZYYdyNjB3Adh710FFBKdjlP7H
1D/n3/8AH1/xo/sfUP8An3/8fX/GuroosPmZyn9j6h/z7/8Aj6/40f2PqH/Pv/4+v+NdXRRYOZnK
f2PqH/Pv/wCPr/jR/Y+of8+//j6/411dFFg5mcp/Y+of8+//AI+v+NH9j6h/z7/+Pr/jXV0UWDmZ
yn9j6h/z7/8Aj6/40f2PqH/Pv/4+v+NdXRRYOZnKf2PqH/Pv/wCPr/jR/Y+of8+//j6/411dFFg5
mcp/Y+of8+//AI+v+NH9j6h/z7/+Pr/jXV0UWDmZyn9j6h/z7/8Aj6/40f2PqH/Pv/4+v+NdXRRY
OZnM2mlX0d5DI8GFWRSTvXgA/WumoooE3c//2Q==
EOF

# ---------- 5. Repositorio .git expuesto por error ----------
rm -rf /tmp/drupalia-git && mkdir -p /tmp/drupalia-git && cd /tmp/drupalia-git
git init -q -b main
git config user.name "Andres Vidal"; git config user.email "avidal@drupalia.lab"
printf '<?php\n// Configuracion del portal\n$db_host = "10.20.0.30";\n$db_user = "portal";\n$db_pass = "Dr0p4l1a_2025!";\n$api_key = "flag{git_nunca_olvida}";\n' > config.php
echo "# Portal Drupalia" > README.md
git add . && git commit -qm "Primera version del portal"
printf '<?php\n// Configuracion del portal\n$db_host = getenv("DB_HOST");\n$db_user = getenv("DB_USER");\n$db_pass = getenv("DB_PASS");\n$api_key = getenv("API_KEY");\n' > config.php
git commit -qam "Quitar credenciales del codigo"
git update-server-info
rm -rf "$LAB/web/www/.git" && cp -r .git "$LAB/web/www/.git"
cp README.md "$LAB/web/www/"
cd "$LAB"

# ---------- 6. Arranque ----------
chmod -R a+rX "$LAB"
$COMPOSE up -d
echo
echo "Laboratorio UD02 desplegado:"
echo "  ns1 (vulnerable) 172.30.2.53 · ns2 (seguro) 172.30.2.54 · web 172.30.2.80"
echo "Comprobacion rapida:  dig @172.30.2.53 drupalia.lab SOA +short"
```
