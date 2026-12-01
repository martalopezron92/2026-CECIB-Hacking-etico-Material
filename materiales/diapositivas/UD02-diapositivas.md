---
marp: true
theme: slides-theme
paginate: true
html: true
header: 'UD02 · Recopilación de información o footprinting'
footer: 'Módulo 5025 · Hacking Ético · Curso de Especialización en Ciberseguridad'
---

<!--
Uso: marp --theme-set ../tema-curso.css --html Apuntes-UD02-DIAPOSITIVAS.md
La opción --html es necesaria para que se dibujen los diagramas mermaid
(se cargan desde el CDN, así que la presentación necesita conexión).
Las diapositivas acompañan a Apuntes-UD02-Footprinting.md. No sustituyen a las sesiones
«Descubrir»: sirven para el cierre de cada sesión o para repasar antes de la prueba.
-->

<style>
  section.idea { border-left: 14px solid #198754; }
  section.idea h2 { color: #146c43; border-bottom-color: #a3cfbb; }
  .alarma { background: #fff3cd; border-left: 6px solid #ffc107; padding: 6px 14px; font-size: 0.8em; margin-top: 0.6em; }
  .etiqueta { color: #6b7280; font-size: 0.75em; }
</style>

<script type="module">
  import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@10.9.1/dist/mermaid.esm.min.mjs';
  mermaid.initialize({ startOnLoad: true, theme: 'neutral' });
</script>

<!-- _class: lead -->
<!-- _paginate: false -->

# UD02 · Recopilación de información

## *Footprinting*: conocer al objetivo sin que lo note

RA3 a) · Se ha recopilado información sobre la red y sistemas objetivo mediante técnicas pasivas

---

## Objetivos de la unidad

| Objetivo | Apartado |
|---|---|
| Conocer las principales fuentes para obtener información | 2.1 |
| Estudiar el funcionamiento de la *dark web* | 2.2 |
| Utilizar redes anónimas para proteger el anonimato | 2.2 · 2.5.1 |
| Descubrir dominios y subdominios mediante reconocimiento DNS | 2.3 |
| Manejar herramientas para automatizar la recolección | 2.4 · 2.5.2 |

<span class="etiqueta">Libro de texto: *Hacking ético*, Berenguel y Esteban (Paraninfo, 2024), unidad 2</span>

---

## Dónde estamos en el test de intrusión

<div class="mermaid">
flowchart LR
    F1["1 · Reconocimiento<br/>FOOTPRINTING<br/>UD02"] --> F2["2 · Enumeración<br/>UD03"]
    F2 --> F3["3 · Explotación<br/>UD04 · UD05 · UD07"]
    F3 --> F4["4 · Posexplotación<br/>UD06"]
    F4 --> F5["5 · Informe"]
    style F1 fill:#cfe2ff,stroke:#0d6efd,stroke-width:3px
</div>

- Obtener **la mayor cantidad de información** posible…
- … **sin dejar rastro** en los *logs* del objetivo.
- Por eso se llama **reconocimiento pasivo**.

---

## Pasivo, semipasivo y activo

| Nivel | Contacto con el objetivo | Ejemplos |
|---|---|---|
| **Pasivo** | Ninguno | *Whois*, Google, Shodan, Wayback Machine, crt.sh |
| **Semipasivo** | Parece tráfico normal | Consultas DNS A/MX/NS, visitar la web |
| **Activo** | Peticiones anómalas | AXFR, fuerza bruta DNS, `wget -r`, escaneo (UD03) |

<div class="alarma">

El reconocimiento **activo** solo se hace si el contrato lo permite. En el curso: **solo** sobre `drupalia.lab` y `zonetransfer.me`.

</div>

---

<!-- _class: lead -->

# 2.1 · *Intelligence gathering*

---

## De los datos a la inteligencia

<div class="mermaid">
flowchart BT
    D["Datos<br/>jmorales · Drupal 7.57 · 10.20.0.30"] --> I["Información<br/>el director usa jmorales;<br/>el portal es Drupal 7.57"]
    I --> C["Conocimiento<br/>Drupal 7.57 es anterior<br/>al parche de Drupalgeddon2"]
    C --> INT["Inteligencia<br/>priorizar el CMS y avisar<br/>del riesgo de phishing"]
    style INT fill:#f8d7da,stroke:#dc3545
</div>

Más arriba: **más calidad, menos cantidad**. Más datos no implica mejor inteligencia.

---

## Disciplinas de inteligencia

| Sigla | Fuente | Para el *hacker* ético |
|---|---|---|
| **OSINT** | Fuentes abiertas | ⭐⭐⭐ La principal |
| **HUMINT** | Personas | ⭐⭐ Ingeniería social |
| **SIGINT** | Señales | ⭐⭐ Redes inalámbricas |
| GEOINT · IMINT · MASINT | Geoespacial · imágenes · medidas físicas | ⭐ |

> **Fuente abierta ≠ gratuita ni digital.** El registro mercantil o el catastro son públicos, pero pueden tener coste.

---

<!-- _class: lead -->

# 2.2 · Redes anónimas

---

## *Surface*, *deep* y *dark web*

<div class="mermaid">
flowchart LR
    S["Surface web<br/>indexada"] --> DP["Deep web<br/>no indexada<br/>login, captcha, dinámica"] --> DK["Dark web<br/>no indexada + cliente<br/>específico (Tor, I2P)"]
    style S fill:#cfe2ff,stroke:#0d6efd
    style DP fill:#fff3cd,stroke:#ffc107
    style DK fill:#495057,color:#fff
</div>

| Ejemplo | Nivel |
|---|---|
| Web pública del instituto | *Surface* |
| Moodle con tus asignaturas | *Deep* |
| Servicio `.onion` de *malware as a service* | *Dark* |

---

## VPN frente a Tor

| | VPN | Tor |
|---|---|---|
| Control | Una empresa | Miles de voluntarios (P2P) |
| ¿Quién conoce origen y destino? | El proveedor | **Ningún nodo** a la vez |
| Requerimiento judicial | Puede entregar datos | Muy difícil |
| Velocidad | Algo de latencia | Mucha latencia |

> Caso real (2021): un activista fue detenido por la IP que guardaba su servicio de correo cifrado tras un requerimiento judicial.

---

## El circuito de Tor

<div class="mermaid">
sequenceDiagram
    participant U as Usuario
    participant G as Relay entrada
    participant M as Relay intermedio
    participant E as Exit relay
    participant W as site.com
    U->>G: 3 capas de cifrado (G conoce tu IP)
    G->>M: 2 capas (M no conoce nada)
    M->>E: 1 capa (E conoce el destino)
    E->>W: petición (solo cifrada si es HTTPS)
</div>

---

## ¿Quién ve qué?

| Escenario | Lo que se expone |
|---|---|
| Sin Tor ni HTTPS | Todo: URL, usuario, contraseña, datos, ubicación |
| HTTPS sin Tor | Tu IP y el dominio destino |
| Tor sin HTTPS | El *exit relay* ve destino y **datos** |
| **Tor + HTTPS** | El *exit relay* ve solo el dominio |

<div class="alarma">

Tor **no es 100 % anónimo**: *mouse fingerprinting*, *circuit fingerprinting attack*… y la caída de Silk Road (2013).

</div>

---

## Servicios ocultos y herramientas

- Direcciones **`.onion`**: no se resuelven por DNS. v2 = 16 caracteres (obsoleta), **v3 = 56**.
- ***Outproxy***: navegar por Internet con Tor. ***Inproxy***: acceder a `.onion`.

| Herramienta | Uso |
|---|---|
| Tor Browser | Niveles *Standard*, *Safer* y **Safest** (para la *dark web*) |
| Orbot / Orfox | Android |
| **Tor Service + proxychains** | Cualquier comando de Linux |
| Onion Pi | Toda la red doméstica |

---

<!-- _class: lead -->

# 2.3 · Reconocimiento DNS

---

## Qué buscamos en el DNS

| Registro | Qué revela | `drupalia.lab` |
|---|---|---|
| **NS** | A quién preguntar | `ns1`, `ns2` |
| **MX** | Correo (menor = preferente) | `10 mail`, `20 mx-backup` |
| **A** | IP de cada servicio | `intranet → 10.20.0.15` ⚠️ |
| **TXT** | SPF, verificaciones, notas | `v=spf1 … ip4:172.30.2.25` |
| **SRV** | Servicios internos | `_sip._tcp → voip:5060` |
| **PTR** | Nombres extra | `.77 → legacy-crm` |

---

## *Whois*: quién registró el dominio

<div class="mermaid">
flowchart LR
    R["Registrante"] --> RR["Registrador<br/>acreditado ICANN"] --> RO["Operador de registro<br/>base de datos del TLD"] --> I["ICANN"]
</div>

- Fechas de creación y caducidad, registrador, **servidores de nombres**, `…TransferProhibited`.
- Datos personales normalmente **ocultos** por privacidad.
- Dominios **`.es`**: web de **dominios.es** (Red.es exige autorización para la consulta por comandos).

---

## `host` y `dig`

```bash
host -t mx drupalia.lab 172.30.2.54     # un tipo concreto
host -a drupalia.lab 172.30.2.54        # todos los registros
dig @172.30.2.54 drupalia.lab ns +short
dig @172.30.2.54 drupalia.lab txt
dig @172.30.2.53 -x 172.30.2.77 +short  # inversa
```

| *Script* | Destaca por |
|---|---|
| dnsrecon | AXFR, fuerza bruta, inversa, *snoop* |
| dnsenum | Rangos no contiguos, Google, fuerza bruta |
| dnsdict6 · dnsmap · fierce | Fuerza bruta (dnsdict6 en IPv6) |
| dnswalk · knockpy | Depurar DNS · VirusTotal |

---

## Fuerza bruta de subdominios

```bash
dnsrecon -d drupalia.lab -n 172.30.2.54 -t brt -D diccionario.txt
```

<div class="mermaid">
flowchart LR
    D["www, mail, vpn, dev,<br/>intranet, ftp…"] --> Q{"¿palabra.dominio?"}
    Q -->|A| S["dev.drupalia.lab ✔"]
    Q -->|NXDOMAIN| N["descartado"]
</div>

Solo encuentra **lo que está en el diccionario**.

---

## Certificate Transparency

- Las CA **publican** los certificados que emiten (crt.sh).
- Un certificado para `vpn-pruebas.empresa.com` delata el nombre aunque no esté en el DNS público.
- **ct-exposer** (`-d dominio`, `-m` solo IP, `-u` solo nombres) y **certgraph**.
- Lo más interesante: ***Domains with no DNS record*** → posible red interna.

---

## Transferencia de zona (AXFR)

| Tipo | Petición | Copia |
|---|---|---|
| Completa | **AXFR** | Todo el fichero de zona |
| Incremental | **IXFR** | Solo los cambios |

```text
$ dig axfr @172.30.2.54 drupalia.lab   → ; Transfer failed.
$ dig axfr @172.30.2.53 drupalia.lab   → 23 registros, incluida la subzona corp
```

Defensa en BIND: `allow-transfer { servidores-de-confianza; };`

---

## Hay que probar todos los NS

<div class="mermaid">
flowchart TB
    A["dig ns"] --> B["ns1 · ns2"]
    B --> C["AXFR ns2"] --> C2["REFUSED ✔"]
    B --> D["AXFR ns1"] --> D2["zona completa ✘"]
    D2 --> E["AXFR corp.drupalia.lab"] --> F["dc01 · fileserv · erp<br/>10.20.0.0/24"]
    style C2 fill:#d1e7dd,stroke:#198754
    style D2 fill:#f8d7da,stroke:#dc3545
    style F fill:#f8d7da,stroke:#dc3545
</div>

Práctica pública autorizada: **zonetransfer.me** (Robin Wood, digi.ninja).

---

## *Cache snooping* e inversa

**DNS cache snooping**: ¿está este dominio en la caché del servidor?
→ qué webs visitan los empleados y qué software descargan.
`dnsrecon -d dominio -n servidor -t snoop -D diccionario`

**Búsqueda inversa (PTR)**: nombres que no están en la zona directa y ***shared hosting***.
`dnsrecon -r 172.30.2.0/24 -n 172.30.2.53 -t rvl` → `legacy-crm.drupalia.lab`

---

## Automatización y herramientas visuales

| Herramienta | Qué hace |
|---|---|
| **Sublist3r** | Subdominios con buscadores, VirusTotal, DNSdumpster… (`--bruteforce`) |
| **Spiderfoot** | `spiderfoot -l 127.0.0.1:5009` · modos *Footprint* y ***Passive*** |
| **dnsdumpster.com** | Mapa de relaciones entre equipos |
| robtex · netcraft · domaintools · virustotal | IP, AS, DNS, *threat intelligence* |
| **Maltego** | Transformadas *Domain using MX/NS* → *Resolve IP* → *IP owner detail* |

---

<!-- _class: lead -->

# 2.4 · Técnicas y herramientas OSINT

---

## Reconocimiento web

```bash
wget --recursive --no-clobber --page-requisites --html-extension \
     --convert-links --restrict-file-names=unix \
     --domains example.com --no-parent www.example.com
```

```html
<meta name="generator" content="Drupal 7.57">
<!-- TODO (jmorales): quitar el enlace a dev.drupalia.lab -->
```

- **The Wayback Machine** · archive.today · cachedview.com
- **Testigos *online***: eGarante, Save the Proof

---

## robots.txt y *dorks*

```text
User-agent: *
Disallow: /privado/        ← ¡acabas de decirle a todos dónde mirar!
```

| *Dork* | Busca |
|---|---|
| `site:empresa.com filetype:pdf` | PDF del dominio |
| `intext:"index of" ".sql"` | Copias de bases de datos |
| `intitle:"index of" inurl:superadmin` | Directorios expuestos |
| `"you have an error in your sql syntax"` | Errores SQL |

GHDB (Exploit-DB) · **pagodo** (mejor con proxychains)

---

## Buscadores tecnológicos

**No indexan páginas: indexan servicios y *banners*.**

| Filtro Shodan | Ejemplo |
|---|---|
| `city:` `country:` | `city:Sevilla country:ES` |
| `org:` `net:` | `org:"Empresa"` · `net:8.8.0.0/16` |
| `port:` `product:` | `port:21` |
| texto del *banner* | `Apache/2.4.29` |

Shodan · **Censys** · **ZoomEye** · en Tor: Ahmia, Onion Search, Dark.Fail

---

## Análisis de archivos

| Paso | Herramienta |
|---|---|
| Formato real (**número mágico**) | `file`, `hexdump -C` (`89 50 4E 47` = PNG, `25 50 44 46` = PDF, `50 4B` = ZIP/DOCX) |
| Metadatos | **exiftool**, metagoofil, MetaFinder, FOCA |
| Texto | `grep -ir`, `pdftotext -layout` |
| Imágenes | OCR (Tesseract, EasyOCR) · Depix (pixelado) |

```text
Creator  : lortega          Template : \\fileserv.corp.drupalia.lab\plantillas\Normal.dotm
```

---

## Información personal

| Objetivo | Herramienta |
|---|---|
| *Emails* y patrón | **Hunter.io**, Infoga, IKY |
| *Nicknames* en redes | **Sherlock** |
| Twitter (X) · Mastodon · Instagram | Tinfoleak, Tafferugli · Masto · Osintgram |
| Teléfonos | **Phoneinfoga** |

`jmorales`, `lortega`, `avidal` → patrón **inicial + apellido** → correo de cualquier empleado.

---

## Filtraciones (*leaks*)

| Fuente | Herramientas |
|---|---|
| Brechas de datos | **Have I Been Pwned**, Dehashed, GhostProject |
| Sitios *paste* | `site:pastebin.com gmail.com`, pastenum |
| Repositorios | **Gitleaks**, TruffleHog, GitDump |
| Línea de comandos | H8Mail, WhatBreach |

```text
$ git log -p | grep db_pass
-$db_pass = "Dr0p4l1a_2025!";     ← borrada, pero sigue en el historial
```

---

## *Frameworks* para OSINT

| *Framework* | Lo esencial |
|---|---|
| **OSRFramework** | `usufy`, `mailfy`, `domainfy`… |
| **theHarvester** | `-d` dominio, `-b all`; claves en `api-keys.yaml` |
| **recon-ng** | *Workspaces*, *marketplace*, base de datos, informes |
| **FOCA** | Metadatos a escala (Windows) |
| **Maltego** | Entidades + transformadas encadenadas |

---

<!-- _class: lead -->

# 2.5 · Laboratorio

---

## Tor Service + proxychains

```bash
sudo apt install tor proxychains
sudo systemctl enable tor.service && sudo service tor start
proxychains curl -s https://check.torproject.org/api/ip
```

| `/etc/proxychains.conf` | Funcionamiento |
|---|---|
| `dynamic_chain` | En orden; se salta los caídos |
| `strict_chain` | En orden; todos activos |
| `random_chain` | Aleatoria (`chain_len`) |

<div class="alarma">

Solo **TCP**: las consultas DNS por UDP no pasan por Tor; AXFR sí (va por TCP).

</div>

---

## recon-ng en seis pasos

<div class="mermaid">
flowchart LR
    W["workspaces create"] --> M["marketplace install"] --> K["keys add"]
    K --> L["modules load"] --> O["options set SOURCE"] --> R["run → show hosts"]
</div>

```text
[recon-ng][drupalia] > marketplace install recon/domains-hosts/brute_hosts
[recon-ng][drupalia] > modules load brute_hosts
[recon-ng][drupalia][brute_hosts] > options set SOURCE drupalia.lab
[recon-ng][drupalia][brute_hosts] > run
```

---

## Público no es autorizado

| Actividad | ¿Se puede? |
|---|---|
| *Whois*, Google, Shodan, Wayback | ✅ Fuentes públicas |
| AXFR o fuerza bruta contra una empresa sin contrato | ⚠️ Fuera de alcance |
| Entrar en `/privado/` o en un `.git` ajeno | ❌ Arts. 197 y 197 bis CP |
| Guardar datos personales de empleados | ⚠️ RGPD / LOPDGDD |

---

<!-- _class: idea -->

## Seis ideas para llevarse

1. Se busca **inteligencia**, no montañas de datos.
2. **Pasivo ≠ legal** y **público ≠ autorizado**.
3. Una **AXFR** abierta entrega el mapa del dominio: prueba **todos** los NS.
4. robots.txt, comentarios HTML, metadatos y Git **filtran** lo que se cree oculto.
5. Tor protege el **origen**, no el **contenido**.
6. Cada hallazgo termina en una **recomendación defensiva**.
