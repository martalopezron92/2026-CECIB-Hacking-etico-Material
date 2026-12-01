# UD02 · Recopilación de información o *footprinting* — Apuntes

**Unidad didáctica 2 — Recopilación de información o *footprinting***
**Módulo 5025 · Hacking ético · Curso de Especialización en Ciberseguridad**

> **Qué son estos apuntes.** Son el resumen técnico de la unidad 2 del libro de texto (*Hacking
> ético*, J. L. Berenguel y P. Esteban, Paraninfo, 2024, apartados 2.1 a 2.5), reorganizado para
> estudiar y repasar. Cada apartado lleva su referencia al libro, tablas de comparación, diagramas
> y ejemplos sobre el cliente ficticio del curso, *Drupalia, S. L.*, cuyo dominio de laboratorio es
> `drupalia.lab`.
>
> **Resultado de aprendizaje:** RA3 · *Ataca y defiende en entornos de prueba, redes y sistemas
> consiguiendo acceso a información y sistemas de terceros.*
> **Criterio de evaluación:** RA3 a) · *Se ha recopilado información sobre la red y sistemas
> objetivo mediante técnicas pasivas.*

---

## Índice

1. [El *footprinting* dentro del test de intrusión](#1-el-footprinting-dentro-del-test-de-intrusión)
2. [*Intelligence gathering*: de los datos a la inteligencia](#2-intelligence-gathering-de-los-datos-a-la-inteligencia)
3. [Redes anónimas](#3-redes-anónimas)
4. [Reconocimiento de infraestructura mediante DNS](#4-reconocimiento-de-infraestructura-mediante-dns)
5. [Técnicas y herramientas para recopilar información](#5-técnicas-y-herramientas-para-recopilar-información)
6. [Laboratorio: Tor, proxychains y recon-ng](#6-laboratorio-tor-proxychains-y-recon-ng)
7. [Marco legal y ético del *footprinting*](#7-marco-legal-y-ético-del-footprinting)
8. [Resumen y mapa de herramientas](#8-resumen-y-mapa-de-herramientas)

---

## 1. El *footprinting* dentro del test de intrusión

En la UD01 se estudiaron las fases de un test de intrusión. La **recopilación de información** es
la primera y una de las más importantes: permite conocer en detalle el objetivo y diseñar una
estrategia de ataque efectiva. Se intenta obtener la mayor cantidad posible de información **sin
dejar rastro en los registros (*logs*)** que pueda hacer saltar las alarmas del objetivo. Para
ello se consultan fuentes y bases de datos públicas que no pertenecen a la entidad auditada. Por
eso esta fase también se llama **reconocimiento pasivo** o ***footprinting***.

```mermaid
flowchart LR
    F1["1 · Reconocimiento<br/><b>footprinting</b><br/>UD02"] --> F2["2 · Enumeración<br/>fingerprinting<br/>UD03"]
    F2 --> F3["3 · Explotación<br/>UD04 · UD05 · UD07"]
    F3 --> F4["4 · Posexplotación<br/>UD06"]
    F4 --> F5["5 · Documentación<br/>informe"]
    style F1 fill:#cfe2ff,stroke:#0d6efd,stroke-width:3px
```

### 1.1. Pasivo, semipasivo y activo

No todas las técnicas de esta unidad son igual de silenciosas. Conviene distinguir tres niveles
según el contacto que se tiene con la infraestructura del objetivo.

| Nivel | Contacto con el objetivo | Ejemplos de la unidad | ¿Deja huella en sus *logs*? |
|---|---|---|---|
| **Pasivo** | Ninguno: se consultan fuentes de terceros | *Whois*, buscadores, *dorks*, Shodan, The Wayback Machine, Certificate Transparency, Have I Been Pwned | No |
| **Semipasivo** | Peticiones que parecen tráfico normal | Consultas DNS ordinarias (A, MX, NS), visitar la web como un usuario, descargar documentos públicos | Mínima, indistinguible de un visitante |
| **Activo** | Peticiones anómalas o masivas | Transferencia de zona (AXFR), fuerza bruta de subdominios, descarga completa con `wget -r`, escaneo de puertos (UD03) | Sí, y pueden activar alertas |

> **Idea clave.** El libro afirma que el reconocimiento DNS se puede hacer «en su mayor parte» de
> forma pasiva. La transferencia de zona y la fuerza bruta de subdominios, en cambio, **interactúan
> directamente con los servidores del objetivo**. En una auditoría real solo se hacen si el
> contrato (las *rules of engagement* de la UD01) lo permite.

### 1.2. Qué información interesa

| Tipo | Qué se busca | Ejemplo en *Drupalia, S. L.* |
|---|---|---|
| **Comercial y legal** | Empleados y cargos, direcciones de correo, relaciones con otras empresas, proveedores, clientes, marcas y patentes | La página `equipo.html` publica nombres, cargos y correos |
| **Tecnológica** | Servidor web y gestor de contenidos, servicios en la nube, metadatos de documentos, dominios activos y abandonados, rangos de IP, documentación interna publicada por error, infraestructura de red interna, protocolos | La etiqueta `generator` revela *Drupal 7.57*; un registro DNS revela la IP interna `10.20.0.15` |

> **Ninguna herramienta sustituye al analista.** El uso exclusivo de herramientas automáticas
> conlleva el riesgo de pasar por alto información relevante que un buen analista sí sabría
> identificar.

---

## 2. *Intelligence gathering*: de los datos a la inteligencia

*(Libro, apartado 2.1)*

La información recopilada puede ser enorme y poco útil. Para que sirva, debe **tratarse y
procesarse** hasta convertirse en **inteligencia**: un producto más útil y preciso, que aumenta las
probabilidades de éxito del test de intrusión. Este proceso se denomina ***intelligence
gathering***. La **ciberinteligencia** aplica la inteligencia al ciberespacio para detectar las
amenazas y neutralizarlas antes de que ocurran.

### 2.1. La pirámide de la información

```mermaid
flowchart BT
    D["<b>Datos</b><br/>material no organizado<br/>una fecha, un nombre, una IP"] --> I["<b>Información</b><br/>datos organizados<br/>y procesados"]
    I --> C["<b>Conocimiento</b><br/>información + experiencia<br/>+ intuición"]
    C --> INT["<b>Inteligencia</b><br/>permite decidir<br/>con acierto"]
    style D fill:#cfe2ff,stroke:#0d6efd
    style I fill:#d1e7dd,stroke:#198754
    style C fill:#fff3cd,stroke:#ffc107
    style INT fill:#f8d7da,stroke:#dc3545
```

A medida que se sube por la pirámide **aumenta la calidad y disminuye la cantidad**. Tener más
datos no garantiza mejor inteligencia: puede incluso entorpecer el análisis.

| Nivel | Ejemplo sobre *Drupalia, S. L.* |
|---|---|
| **Dato** | `jmorales`, `Drupal 7.57`, `10.20.0.30` |
| **Información** | El director técnico es Juan Morales (`jmorales`); el portal usa Drupal 7.57; el ERP está en `10.20.0.30` |
| **Conocimiento** | Drupal 7.57 es anterior al parche de *Drupalgeddon2* (CVE-2018-7600, UD01). El nombre de usuario del director coincide con el patrón de los correos |
| **Inteligencia** | El portal es probablemente vulnerable y los correos siguen el patrón *inicial + apellido*: hay que priorizar la verificación del CMS y advertir del riesgo de *phishing* dirigido |

### 2.2. Disciplinas de inteligencia

La Oficina del Director de Inteligencia Nacional de EE. UU. distingue seis disciplinas:

| Sigla | Nombre | Fuente | Relevancia para el *hacker* ético |
|---|---|---|---|
| **OSINT** | *Open Source Intelligence* | Fuentes abiertas | ⭐⭐⭐ La principal de esta unidad |
| **HUMINT** | *Human Intelligence* | Personas | ⭐⭐ Base de la ingeniería social |
| **SIGINT** | *Signal Intelligence* | Señales y transmisiones | ⭐⭐ Relacionada con redes inalámbricas (UD07) |
| GEOINT | *Geospatial Intelligence* | Información geoespacial | ⭐ |
| IMINT | *Imagery Intelligence* | Imágenes | ⭐ |
| MASINT | *Measurement and Signature Intelligence* | Medidas físicas | — |

#### OSINT: inteligencia en fuentes abiertas

Es la búsqueda de información en **fuentes públicas**. **Fuente abierta no significa gratuita ni
digital**: el registro mercantil, el catastro o un archivo provincial son fuentes públicas cuyo
acceso puede tener un coste.

| Tipo de fuente abierta | Ejemplos |
|---|---|
| Buscadores generalistas y especializados | Google, DuckDuckGo, Bing; buscadores de imágenes y tecnológicos (apartado 5.2) |
| Medios de comunicación | Prensa *online* y escrita, televisión, radio |
| Fuentes gubernamentales | BOE, boletines autonómicos y provinciales, registros oficiales |
| Fuentes académicas y profesionales | Conferencias, simposios, artículos de investigación, bibliotecas *online* |

#### HUMINT: inteligencia de fuentes humanas

Se elabora con información recogida o suministrada directamente por personas (comúnmente,
**espionaje**). Tiene dos fases: la **captación e infiltración** de la fuente, que suele requerir
muchos recursos, y la **evaluación** de lo obtenido. Ejemplo del libro: escuchar las
conversaciones de los empleados en la cafetería donde desayunan.

#### SIGINT: inteligencia de señales

Se elabora a partir de la detección, interceptación y descifrado de señales y transmisiones de
cualquier tipo. El libro recomienda la charla *Matrioshka SIGINT. Análisis de señales ocultas*, de
David Marugán (IntelCon 2020).

---

## 3. Redes anónimas

*(Libro, apartado 2.2)*

La navegación por Internet deja rastro. Las **redes anónimas** buscan una navegación plenamente
anónima. La más conocida es **Tor** (*The Onion Router*); otras son **I2P** (*The Invisible
Internet Project*) y **FreeNET**. El pentester las usa para **anonimizar su entorno de trabajo** y
buscar información durante el reconocimiento sin dejar rastro.

### 3.1. La red oculta: *surface*, *deep* y *dark web*

```mermaid
flowchart TB
    S["<b>Surface web</b><br/>indexada por los buscadores<br/>la punta del iceberg"]
    DP["<b>Deep web</b><br/>accesible pero NO indexada<br/>contenido dinámico, tras login o captcha"]
    DK["<b>Dark web</b><br/>no indexada y requiere<br/>un cliente específico (Tor, I2P)"]
    S --> DP --> DK
    style S fill:#cfe2ff,stroke:#0d6efd
    style DP fill:#fff3cd,stroke:#ffc107
    style DK fill:#495057,stroke:#212529,color:#fff
```

| Nivel | Indexada | Acceso | Ejemplo |
|---|---|---|---|
| ***Surface web*** | Sí | Navegador normal | La web pública del instituto con la oferta educativa |
| ***Deep web*** | No | Navegador normal + credenciales, formularios o *captchas* | El aula virtual (Moodle) donde el profesorado sube materiales |
| ***Dark web*** | No | Cliente específico (Tor Browser) | Un servicio `.onion` de *malware as a service* |

La *dark web* se asocia a la ciberdelincuencia, pero **no todo es ilícito**: según el estudio de
2016 que recoge el libro, el 43,2 % de los sitios activos de Tor tenía contenido lícito o
desconocido y el 56,8 % ilícito.

### 3.2. VPN frente a redes anónimas

| Aspecto | VPN | Red anónima (Tor) |
|---|---|---|
| Qué oculta | La IP de origen ante el destino | La IP de origen ante el destino **y** la relación origen-destino ante cada nodo |
| Quién controla la red | Una empresa privada | Miles de voluntarios (red descentralizada, P2P) |
| Confianza necesaria | Total en el proveedor: conoce tu IP y tu destino | Ningún nodo conoce a la vez origen y destino |
| Ante un requerimiento judicial | El proveedor puede entregar datos (caso de un activista detenido en 2021 por datos de ProtonMail) | Mucho más difícil de controlar |
| Velocidad | Ligera latencia | Latencia notable (varios saltos y capas de cifrado) |
| Bloqueos | Ocasionales | Frecuentes: muchos servicios bloquean los nodos de salida |

### 3.3. Funcionamiento de Tor

Tor nace del proyecto ***Onion Routing*** del Laboratorio de Investigación Naval de EE. UU. (años
90). En 2004 se libera el código; en 2006 se funda el **Tor Project**, sin ánimo de lucro. La red
está formada por miles de nodos (***relays***) operados por voluntarios.

Para cada comunicación se construye un **circuito de tres *relays* aleatorios**. Cada capa de
cifrado se «pela» en un nodo, como las capas de una cebolla. El último nodo, el ***exit relay***,
envía el tráfico al destino.

```mermaid
sequenceDiagram
    participant U as Usuario (Tor Browser)
    participant G as Relay de entrada
    participant M as Relay intermedio
    participant E as Exit relay
    participant W as site.com
    Note over U: Cifra el mensaje en 3 capas
    U->>G: capa 1 (conoce la IP del usuario, no el destino)
    G->>M: capa 2 (no conoce ni origen ni destino)
    M->>E: capa 3 (conoce el destino, no el origen)
    E->>W: petición final (cifrada solo si se usa HTTPS)
    W-->>U: respuesta por el mismo circuito
```

| Escenario | Quién puede ver qué |
|---|---|
| Sin Tor ni HTTPS | Cualquiera en el camino (wifi, ISP, administrador) ve URL, usuario, contraseña, datos y ubicación |
| HTTPS sin Tor | Los datos van cifrados, pero se siguen viendo tu IP y el dominio al que te conectas |
| Tor sin HTTPS | Hasta el primer *relay* se conoce tu ubicación, pero no el destino; desde el *exit relay* se ve el destino y los datos, pero no tu origen |
| Tor + HTTPS | Lo más seguro: el *exit relay* ve el dominio destino, pero no el contenido |

> **El anonimato de Tor no es del 100 %.** Hay investigaciones que correlacionan el tráfico de
> entrada y salida: análisis de los movimientos del ratón (***mouse fingerprinting***) o
> identificación de la huella del circuito (***circuit fingerprinting attack***). Caso célebre:
> la caída de **Silk Road** en 2013 y la detención de su creador, Ross Ulbricht.

#### Servicios ocultos (*hidden services*)

Cualquiera puede publicar un servicio accesible solo en Tor. Sus direcciones terminan en
**`.onion`** y **no se resuelven por DNS**. Se generan a partir de la clave pública del servicio:

| Versión | Longitud | Estado |
|---|---|---|
| v2 | 16 caracteres | Obsoleta |
| v3 | 56 caracteres | Actual |

Ejemplo (DuckDuckGo en Tor): `duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion`.
Conseguir un prefijo concreto exige generar claves al azar hasta dar con él: es muy costoso.

### 3.4. Uso de Tor en las comunicaciones

| Modo | Finalidad |
|---|---|
| **Navegación *outproxy*** | Navegar por Internet con la privacidad de Tor |
| **Navegación *inproxy*** | Acceder a los servicios ocultos (`.onion`) |

| Herramienta | Plataforma | Uso |
|---|---|---|
| **Tor Browser** | Escritorio | Navegador con tres niveles de seguridad: *Standard*, *Safer* y *Safest* (recomendado para la *dark web*: desactiva JavaScript y otras funciones) |
| **Get Tor** | Todas | Vías de acceso desde países con censura |
| **Orbot** / **Orfox** | Android | *Proxy* para todas las *apps* / navegador |
| **Tor Service + Proxychains** | Linux | *Proxy* SOCKS5 para cualquier comando de terminal (laboratorio, apartado 6) |
| *Router* / Raspberry Pi (Onion Pi) | Red doméstica | Todo el tráfico de la red sale por Tor de forma transparente |

---

## 4. Reconocimiento de infraestructura mediante DNS

*(Libro, apartado 2.3)*

El objetivo es determinar **direcciones DNS, nombres de dominio y subdominios, servidores de correo,
servidores web, servidores de nombres, rangos de IP** y **configuraciones erróneas** que revelen
información que no debería ser pública. Cada recurso descubierto se explora después con las
técnicas del apartado 5, y lo obtenido alimenta la fase de enumeración (UD03).

### 4.1. Repaso: registros DNS que interesan al auditor

| Registro | Contenido | Qué revela al auditor | Ejemplo en `drupalia.lab` |
|---|---|---|---|
| **A** / **AAAA** | Nombre → IPv4 / IPv6 | Las IP de cada servicio | `www → 172.30.2.80` |
| **NS** | Servidores de nombres autorizados | A quién preguntar (y probar AXFR) | `ns1`, `ns2` |
| **MX** | Servidores de correo y prioridad (menor = preferente) | Proveedor de correo, servidores expuestos | `10 mail`, `20 mx-backup` |
| **SOA** | Servidor primario, correo del responsable, número de serie y tiempos | El servidor maestro y la frecuencia de cambios | `ns1.drupalia.lab. hostmaster.drupalia.lab.` |
| **CNAME** | Alias | Servicios en la nube o de terceros | `autodiscover → mail` |
| **TXT** | Texto libre | SPF, DMARC, verificaciones de servicios (Google, Facebook…), notas olvidadas | `v=spf1 mx ip4:172.30.2.25 …` |
| **SRV** | Servicio, protocolo, puerto | Servicios internos (VoIP, LDAP, Kerberos) | `_sip._tcp → voip:5060` |
| **PTR** | IP → nombre (resolución inversa) | Nombres que no aparecen en la zona directa | `172.30.2.77 → legacy-crm` |

### 4.2. Información *whois*

El **registrante** (*registrant*) de un dominio debe aportar información básica para hacerse con
él. El protocolo **whois** (RFC 3912) permite consultarla: nombre, correo, dirección, teléfono,
contactos administrativo y técnico, registrador, fechas de creación y expiración y servidores DNS.
Hoy gran parte de los datos personales aparecen ocultos (*Not Disclosed*, *REDACTED*) por
privacidad.

```mermaid
flowchart LR
    R["<b>Registrante</b><br/>persona u organización<br/>que registra el dominio"] --> RR["<b>Registrador</b> (registrar)<br/>acreditado por la ICANN<br/>toma el pedido"]
    RR --> RO["<b>Operador de registro</b><br/>(registry operator)<br/>base de datos maestra del TLD<br/>y archivo de zona"]
    RO --> I["<b>ICANN</b><br/>coordina el DNS<br/>sin ánimo de lucro"]
```

| Actor | Función |
|---|---|
| **Registrante** | Persona o entidad que registra el dominio |
| **Registrador** | Empresa acreditada por la ICANN que gestiona el registro y lo asocia a direcciones IP. Debe exigir la aceptación de términos, avisar de la caducidad y publicar la información *whois* actualizada |
| **Operador de registro** | Gestiona, bajo contrato con la ICANN, un dominio de primer nivel (gTLD): mantiene la base de datos maestra y genera el archivo de zona |
| **ICANN** | Coordina el sistema de nombres de dominio |

**Consulta por línea de comandos** (salida abreviada de un dominio ficticio):

```text
$ whois ejemplo-auditoria.com
   Domain Name: EJEMPLO-AUDITORIA.COM
   Registrar WHOIS Server: whois.registrador-ejemplo.com
   Creation Date: 2009-03-17T10:22:41Z
   Registry Expiry Date: 2027-03-17T10:22:41Z
   Registrar: Registrador Ejemplo, S. L.
   Domain Status: clientTransferProhibited
   Name Server: NS1.EJEMPLO-AUDITORIA.COM
   Name Server: NS2.EJEMPLO-AUDITORIA.COM
   DNSSEC: unsigned
   Registrant Name: REDACTED FOR PRIVACY
```

| Campo | Qué se lee |
|---|---|
| *Creation / Expiry Date* | Antigüedad del dominio y fecha de caducidad (un dominio a punto de caducar puede ser secuestrado) |
| *Registrar* | Empresa con la que se registró |
| *Domain Status* `server/clientTransferProhibited`, `…DeleteProhibited`, `…UpdateProhibited` | Medidas para impedir que alguien elimine, transfiera o cambie los DNS del dominio |
| *Name Server* | Servidores autorizados: el siguiente objetivo del reconocimiento DNS |
| *Registrant Name* | Normalmente oculto por privacidad |

| Situación | Qué hacer |
|---|---|
| Dominios `.com`, `.net`, `.edu` | `whois` consulta los servidores gestionados por la ICANN |
| Otros TLD | `whois` intenta elegir el servidor adecuado (por defecto `whois.arin.net`); `-h` fuerza un servidor; `--verbose` muestra a quién pregunta |
| Dominios **`.es`** | Red.es exige autorización previa para la consulta por línea de comandos. Se usa la web **dominios.es**, que muestra los dominios registrados con un nombre y sus datos (titular, fechas, agente registrador, servidores DNS) |
| Herramientas web | whois.net, who.is, lookup.icann.org, godaddy.com/whois |

### 4.3. Herramientas en línea de comandos

#### `host`

```bash
host www.ejemplo.com                 # registros A y AAAA
host drupalia.lab 172.30.2.54        # preguntar a un servidor concreto (A, AAAA y MX por defecto)
host -t mx drupalia.lab 172.30.2.54  # -t: un tipo de registro concreto
host -a drupalia.lab 172.30.2.54     # -a: todos los registros disponibles
host -t ns drupalia.lab              # servidores de nombres
host -l -a drupalia.lab 172.30.2.53  # -l: transferencia de zona
host -t PTR 172.30.2.77 172.30.2.53  # resolución inversa
```

#### `nslookup` y `dig`

`nslookup` también viene en el sistema. `dig` es la herramienta de referencia del auditor:

```bash
dig @172.30.2.54 drupalia.lab ns +short   # @servidor  tipo  +short (salida abreviada)
dig @172.30.2.54 drupalia.lab mx
dig @172.30.2.54 drupalia.lab txt
dig @172.30.2.53 -x 172.30.2.77 +short    # -x: resolución inversa
dig axfr @172.30.2.53 drupalia.lab        # transferencia de zona completa
```

#### *Scripts* de enumeración DNS (disponibles en Kali)

| Herramienta | Lenguaje | Para qué destaca |
|---|---|---|
| **dnsrecon** | Python | Enumeración general, transferencia de zona, fuerza bruta, búsqueda inversa, *cache snooping* |
| **dnsenum** | Perl | Rangos de IP no contiguos, transferencias de zona, subdominios con Google y fuerza bruta |
| **dnsdict6** | — (THC IPv6 Attack Toolkit) | Fuerza bruta de subdominios sobre IPv6, a menudo olvidado por los administradores |
| **dnsmap** | — | Fuerza bruta de subdominios |
| **dnswalk** | Perl | Depurador: busca fallos e inconsistencias en la configuración DNS |
| **fierce** | — | Localizar IP no contiguas de un dominio |
| **knockpy** | Python | Subdominios con diccionario y la API de VirusTotal |

Ejemplo con dnsrecon: comprobación de la transferencia de zona en **todos** los servidores de
nombres (salida real del laboratorio, abreviada):

```text
$ dnsrecon -d drupalia.lab -n 172.30.2.53 -t axfr
[*] Checking for Zone Transfer for drupalia.lab name servers
[+]      SOA ns1.drupalia.lab 172.30.2.53
[+]      NS ns1.drupalia.lab 172.30.2.53
[+]      NS ns2.drupalia.lab 172.30.2.54
[*] Trying NS server 172.30.2.54
[-] Zone Transfer Failed (Zone transfer error: REFUSED)
[*] Trying NS server 172.30.2.53
[+] Zone Transfer was successful!!
[*]      TXT v=spf1 mx ip4:172.30.2.25 include:_spf.correo-externo.lab -all
[*]      A dev.drupalia.lab 172.30.2.80
[*]      A intranet.drupalia.lab 10.20.0.15
```

> Con un dominio de Internet, `dnsrecon -d dominio` sin `-t` hace la enumeración general (SOA, NS,
> MX, A, TXT, SRV). Con el dominio ficticio del laboratorio conviene indicar siempre el tipo
> (`-t axfr`, `-t brt`, `-t rvl`), porque la comprobación DNSSEC de la enumeración general
> pregunta al resolutor del sistema, que no conoce `drupalia.lab`.

### 4.4. Subdominios mediante fuerza bruta (*DNS brutting*)

Muchos subdominios no aparecen en ningún registro público. La única forma de saber si existen es
**preguntar uno a uno** con un diccionario de nombres comunes y esperar la respuesta.

```bash
fierce   --domain <dominio>
dnsenum  <dominio> -f <diccionario>
dnsdict6 <dominio> <diccionario>
dnsmap   <dominio> -w <diccionario>
dnsrecon -d <dominio> -D <diccionario> -t brt
```

```mermaid
flowchart LR
    D["Diccionario<br/>www, mail, vpn, dev,<br/>intranet, ftp…"] --> Q{"¿existe<br/>palabra.dominio?"}
    Q -->|"respuesta A"| S["Subdominio encontrado<br/>dev.drupalia.lab"]
    Q -->|"NXDOMAIN"| N["Se descarta"]
```

> **Limitación.** Solo se encuentra lo que está en el diccionario. En el laboratorio, la fuerza
> bruta encuentra `dev`, `vpn` o `intranet`, pero **nunca** `zz-nota-sysadmin`, que solo revela
> la transferencia de zona.

### 4.5. Subdominios mediante certificados digitales

Las autoridades de certificación (CA) publican los certificados que emiten en registros de
auditoría abiertos: es el protocolo **Certificate Transparency** (consultable, por ejemplo, en
`crt.sh`). Si una empresa pide un certificado para `vpn-pruebas.empresa.com`, ese nombre queda
publicado aunque no tenga entrada DNS pública.

| Herramienta | Uso |
|---|---|
| **ct-exposer** (Python) | `./ct-exposer.py -d dominio` · `-m` solo IP · `-u` solo nombres |
| **certgraph** (en Kali) | Similar, construye el grafo de certificados |

Los nombres **sin registro DNS** (*Domains with no DNS record*) son los más interesantes: pueden
pertenecer a la red interna.

### 4.6. Transferencias de zona

La **transferencia de zona** copia el contenido de un servidor DNS principal a uno secundario.

| Tipo | Petición | Qué se transfiere |
|---|---|---|
| **Completa** | **AXFR** | El fichero de zona entero |
| **Parcial (incremental)** | **IXFR** | Solo los cambios desde la última actualización |

Si el servidor principal **no filtra** qué IP pueden pedir la transferencia, cualquiera obtiene
todos los registros de la zona, incluidos los de la red interna.

**Configuración segura en BIND** (`/etc/named.conf`):

```text
acl servidores-de-confianza {
  192.168.0.100;   // servidor DNS secundario
  192.168.1.200;   // servidor DNS terciario
};
zone "zonetransfer.me" {
  type master;
  file "zones/zonetransfer.me";
  allow-transfer { servidores-de-confianza; };
};
```

**Demostración en el laboratorio** (los dos servidores sirven la misma zona; solo uno está mal
configurado):

```text
$ dig axfr @172.30.2.54 drupalia.lab
; Transfer failed.                         <- ns2: allow-transfer { none; }

$ dig axfr @172.30.2.53 drupalia.lab       <- ns1: allow-transfer { any; }
drupalia.lab.          3600 IN SOA  ns1.drupalia.lab. hostmaster.drupalia.lab. 2026112601 ...
corp.drupalia.lab.     3600 IN NS   ns1.drupalia.lab.
dev.drupalia.lab.      3600 IN A    172.30.2.80
intranet.drupalia.lab. 3600 IN A    10.20.0.15
zz-nota-sysadmin.drupalia.lab. 3600 IN TXT "Recordatorio: cerrar AXFR en ns1 antes de la auditoria. ..."
...
;; XFR size: 23 records
```

```mermaid
flowchart TB
    A["dig ns drupalia.lab"] --> B["ns1 y ns2"]
    B --> C["AXFR a ns2"] --> C2["Transfer failed<br/>bien configurado"]
    B --> D["AXFR a ns1"] --> D2["23 registros<br/>incluye la subzona corp"]
    D2 --> E["AXFR de corp.drupalia.lab a ns1"] --> F["dc01, fileserv, erp, copias…<br/>red interna 10.20.0.0/24"]
    style C2 fill:#d1e7dd,stroke:#198754
    style D2 fill:#f8d7da,stroke:#dc3545
    style F fill:#f8d7da,stroke:#dc3545
```

> **En una auditoría hay que probar todos los servidores de nombres**: uno puede estar bien
> configurado y otro no. Es exactamente lo que ocurre con `ns1` y `ns2`, y con el dominio público
> **zonetransfer.me**, creado por Robin Wood (digi.ninja) para practicar esta técnica.

Otras formas de pedir la transferencia: `host -l -a <dominio> <servidor>` y `dnsrecon -d
<dominio> -a`.

### 4.7. *DNS cache snooping*

Consiste en preguntar a un servidor DNS si un dominio está en su **caché**, sin pedirle que lo
resuelva. Así se averigua **qué sitios visitan los usuarios** de la organización, con qué
frecuencia (jugando con el tiempo de caché) y qué software descargan. Es útil para preparar
ingeniería social. Con acceso a la red interna y un ataque *Man-in-the-Middle* previo, el
*framework* **Evilgrade** podría inyectar actualizaciones maliciosas de software que no compruebe
la firma digital.

```bash
dnsrecon -d <dominio> -n <servidor> -t snoop -D <diccionario>
```

> Solo funciona si el servidor admite consultas recursivas de terceros. Los servidores del
> laboratorio tienen `recursion no;`, así que la técnica fallará: es la configuración correcta.

### 4.8. Búsqueda inversa de direcciones IP

La búsqueda inversa (*reverse IP lookup*) obtiene el nombre a partir de la IP mediante el registro
**PTR**. Los filtros *antispam* la usan para comprobar que la IP del remitente corresponde a su
dominio. Al auditor le permite descubrir:

- Nombres que **no aparecen** en la zona directa (en el laboratorio, `legacy-crm.drupalia.lab`).
- Si una IP aloja **varios dominios** (***shared hosting***): si uno es vulnerable, se compromete
  el servidor entero.

```bash
host -t PTR <ip>
dnsrecon -r <ip_inicial>-<ip_final> -n <servidor> -t rvl
```

### 4.9. Herramientas de automatización

| Herramienta | Características |
|---|---|
| **Sublist3r** | *Script* en Python que enumera subdominios con OSINT: Google, Yahoo, Bing, Baidu, Ask, Netcraft, VirusTotal, ThreatCrowd, DNSdumpster y ReverseDNS. Con `--bruteforce` usa **subbrute** (lento) |
| **Spiderfoot** | OSINT para reconocimiento DNS. Modo cliente-servidor: `spiderfoot -l 127.0.0.1:5009` y se abre `http://localhost:5009`. Modos de escaneo *By Use Case*: *All*, ***Footprint***, *Investigate* y ***Passive*** (el más silencioso). Existe la versión profesional SpiderFoot HX |

### 4.10. Herramientas visuales

| Web | Qué ofrece |
|---|---|
| **domaintools.com** | Servicios avanzados de *threat intelligence* (de pago) |
| **robtex.com** | IP, DNS y sistemas autónomos (AS) de fuentes públicas en una consulta |
| **netcraft.com** | Protección de servicios; herramientas de búsqueda DNS en *resources* |
| **virustotal.com** | Sección *intelligence* con información de todo tipo |
| **dnsdumpster.com** | Servidores de nombres y de correo, *hosts*, software y versiones, y un **mapa de relaciones** entre equipos |

### 4.11. Transformadas de Maltego para DNS

| Transformada | Resultado |
|---|---|
| *DNS from Domain → Other transforms → Domain using MX* | Servidores de correo |
| *DNS from Domain → Other transforms → Domain using NS* | Servidores de nombres |
| *Resolve IP* (sobre MX y NS) | Sus direcciones IP |
| *Resolve IP → IP owner detail* | Propietario de cada IP |
| *Other transforms → To website where IP appear* | Webs donde aparecen esas IP |

---

## 5. Técnicas y herramientas para recopilar información

*(Libro, apartado 2.4)*

Las herramientas no garantizan el éxito: deben integrarse en una **metodología** (las de la UD01,
o *The Bug Hunter's Methodology* de Jason Haddix). Recursos de referencia: **OSINT Framework**
(osintframework.com), Ciberpatrulla, OSINT.Link, *OSINT Techniques* (IntelTechniques) y el *OSINT
Handbook*.

```mermaid
mindmap
  root((Técnicas OSINT))
    Reconocimiento web
      Descarga del sitio
      Versiones anteriores
      Testigos online
    Hacking con buscadores
      Dorks
      Buscadores tecnológicos
      Redes anónimas
      Imágenes y vídeos
    Análisis de archivos
      Formato y número mágico
      Metadatos
      Texto y OCR
      Imágenes pixeladas
    Información personal
      Emails
      Redes sociales
      Teléfonos
    Filtraciones
      Have I Been Pwned
      Pastes
      Repositorios de código
    Frameworks
      OSRFramework
      theHarvester
      Recon-ng
      FOCA
      Maltego
```

### 5.1. Reconocimiento web

#### Descarga de un sitio web

Se obtiene una copia local de todos los ficheros respetando su estructura. Los **comentarios HTML**
viajan al navegador y quedan a la vista de cualquiera; también pueden aparecer correos,
subdominios, indicios de configuración, archivos privados y metadatos.

```bash
wget --recursive --no-clobber --page-requisites --html-extension \
     --convert-links --restrict-file-names=unix --domains example.com \
     --no-parent www.example.com
```

| Opción | Significado |
|---|---|
| `--recursive` | Sigue los enlaces de forma recursiva |
| `--no-clobber` | No sobrescribe; si se repite el nombre, añade `.1`, `.2`… |
| `--page-requisites` | Descarga todo lo que compone la página (imágenes, CSS, JavaScript) |
| `--html-extension` | Guarda con extensión `.html` |
| `--convert-links` | Convierte los enlaces para navegar en local |
| `--restrict-file-names` | Escapa caracteres peligrosos (`windows`, `unix`, `nocontrol`, `ascii`, `lowercase`, `uppercase`) |
| `--domains` | Dominios que se pueden seguir |
| `--no-parent` | No sube a directorios superiores |

Ejemplo en el laboratorio: el código fuente de `www.drupalia.lab` contiene

```html
<meta name="generator" content="Drupal 7.57 (https://www.drupal.org)">
<!-- TODO (jmorales): quitar el enlace a dev.drupalia.lab antes de pasar a produccion -->
<!-- El panel antiguo sigue en /privado/ hasta terminar la migracion -->
```

Tres hallazgos en tres líneas: tecnología y versión, un subdominio y un directorio.

#### Versiones anteriores del sitio

| Servicio | Funcionamiento |
|---|---|
| **The Wayback Machine** (web.archive.org) | Capturas desde 1996 (más de 700 000 millones de páginas). Calendario con esferas: mayor tamaño = más copias. API para comparar versiones. Permite guardar una copia a petición |
| **archive.today** | Solo guarda las copias que piden los usuarios |
| **cachedview.com** | Caché de los buscadores |

> Una captura indica que se guardó el estado de la web, **no** que cambiara ese día. En España hay
> sentencias que aceptan The Wayback Machine como prueba y otras que no: para pruebas, mejor un
> testigo *online*.

#### Testigo *online*

Certifica el contenido de una web para que sirva como prueba si desaparece: **eGarante**
(correo, web y documentos) y **Save the Proof** (sesiones de navegación de hasta 15 minutos,
*tweets*).

### 5.2. *Hacking* con buscadores

#### Buscadores web y *dorks*

Los buscadores recopilan información con un ***crawler*** (rastreador, *bot* o araña) que deja
huella con su cabecera **User-Agent** (por ejemplo, `Googlebot/2.1`).

El fichero **robots.txt** indica qué rutas no deben indexarse:

```text
User-agent: *
Disallow: /privado/
Disallow: /copias/
Disallow: /admin/
```

> **robots.txt no es seguridad.** Respetarlo es voluntario y cualquiera puede leerlo. Usarlo para
> «esconder» directorios es **seguridad por oscuridad**, una práctica desaconsejada. En el
> laboratorio, `/privado/` tiene el listado de directorios activado y contiene notas internas.

Los ***dorks*** son parámetros de búsqueda que afinan los resultados (en Google, ***Google
Dorks*** o *Google Hacking*). Exploit-DB mantiene la **Google Hacking Database (GHDB)**.

| Operador | Función | Ejemplo |
|---|---|---|
| `site:` | Limita a un dominio | `site:drupalia.es filetype:pdf` |
| `filetype:` | Tipo de fichero | `filetype:sql password` |
| `inurl:` | Texto en la URL | `inurl:robots.txt intext:"disallow: /wp-admin"` |
| `intitle:` | Texto en el título | `intitle:"index of" inurl:superadmin` |
| `intext:` | Texto en el cuerpo | `intext:"index of" ".sql"` |
| `"…"` | Frase exacta | `"you have an error in your sql syntax" inurl:/events.php?id=` |
| `-` | Excluir | `site:empresa.com -www` (subdominios distintos de www) |

| Objetivo del *dork* (libro) | Cadena |
|---|---|
| Paneles de WordPress en robots.txt | `inurl:robots.txt intext:"disallow: /wp-admin"` |
| Directorios con copias de bases de datos | `intext:"index of" ".sql"` |
| Ficheros SQL con la palabra *password* | `filetype:sql password` |
| Errores SQL | `"you have an error in your sql syntax" inurl:/events.php?id=` |
| Fotos de cámaras o móviles | `index.of.dcim` |
| Directorios con *superadmin* en la URL | `intitle:"index of" inurl:superadmin` |
| Cámaras Linksys accesibles | `camera linksys inurl:main.cgi` |

**pagodo** automatiza las búsquedas de la GHDB. Muchas consultas seguidas provocan el bloqueo de
la IP; por eso se recomienda lanzarlo a través de **proxychains**.

#### Buscadores tecnológicos

No indexan contenido sino **servicios**: escanean Internet, identifican puertos abiertos y guardan
las cabeceras (***banners***), con software y versión, ubicación, ISP y sistema operativo. Así se
obtiene **de forma pasiva** información que, de otro modo, exigiría un escaneo activo.

| Buscador | Características |
|---|---|
| **Shodan** | *Freemium*. Filtros con cuenta registrada; API con clave; búsqueda por CVE en cuentas empresariales |
| **Censys** | Nació en la Universidad de Michigan; cuentas especiales para investigadores |
| **ZoomEye** | Origen chino; cuenta gratuita limitada (400 resultados), API y librería Python |

| Filtro de Shodan | Significado | Ejemplo |
|---|---|---|
| `city:` / `country:` | Ciudad / país (código de 2 letras) | `city:Sevilla country:ES` |
| `net:` | Rango en notación CIDR | `net:8.8.0.0/16` |
| `org:` | Organización propietaria de las IP | `org:"Google"` |
| `port:` | Puerto | `port:21` |
| `product:` | Software del servicio | `product:"Samsung Smart TV"` |
| `http.title:` | Título de la web | `http.title:"Hacked"` |
| `ip:` | Una IP concreta | Servicios activos del objetivo |

Se pueden combinar con texto del *banner*: `city:Sevilla country:ES Apache/2.4.29` devuelve servidores
Apache 2.4.29 con sus puertos, cabeceras y la lista de CVE que les afectan.

#### Buscadores en redes anónimas

| Buscador | Notas |
|---|---|
| **Ahmia** | Tor e I2P; censura contenido ilegal |
| **The Hidden Wiki** | Categorías de servicios ocultos |
| **Onion Search** | Específico para Tor |
| **Dark.Fail** | Comprueba la veracidad de servicios en Tor |
| **Haystack**, **Torch** | Solo accesibles desde Tor |

#### Búsqueda inversa de imágenes y vídeos

Usos: comprobar **derechos de autor** (Berify), la **veracidad** de una imagen o vídeo (bulos) y
las **publicaciones de un perfil** (detectar cuentas falsas). Herramientas: Google Imágenes, Bing,
Yandex, **TinEye** y la extensión **Search-by-Image**. Para vídeo se extrae un fotograma y se busca
como imagen.

### 5.3. Análisis de archivos

#### Identificación del formato

| Enfoque | Ventaja | Inconveniente |
|---|---|---|
| **Extensión** | Fácil | Se manipula con facilidad. Caso *ILOVEYOU*: `LOVE-LETTER-FOR-YOU.TXT.vbs` parecía un `.txt` porque Windows ocultaba la extensión `.vbs` (50 millones de infecciones) |
| **Número mágico** | Fiable: valor fijo en la cabecera, difícil de falsificar | Exige leer los primeros bytes |

```text
$ file imagen.png
imagen.png: PNG image data, 1213 x 607, 8-bit/color RGB, non-interlaced

$ hexdump -C imagen.png | head -1
00000000  89 50 4e 47 0d 0a 1a 0a  00 00 00 0d 49 48 44 52  |.PNG........IHDR|
```

| Formato | Número mágico (hex) | ASCII |
|---|---|---|
| PNG | `89 50 4E 47 0D 0A 1A 0A` | `.PNG....` |
| PDF | `25 50 44 46 2D` | `%PDF-` |
| ZIP / DOCX / XLSX | `50 4B 03 04` | `PK..` |
| JPEG | `FF D8 FF` | `ÿØÿ` |
| ELF (ejecutable Linux) | `7F 45 4C 46` | `.ELF` |
| EXE de Windows | `4D 5A` | `MZ` |

> Identificar mal el formato causa vulnerabilidades como las ***file upload vulnerabilities***
> (UD04): una aplicación que se fía de la extensión puede aceptar un *script* disfrazado de imagen.

#### Análisis de metadatos

Los metadatos describen el fichero: autor, fechas, herramienta, nombres de equipos, rutas locales y,
en las imágenes, coordenadas GPS y cámara. Revelan **versiones de software** y **nombres de
usuario**. Ejemplo del libro: saber que la empresa usa una versión de Word vulnerable a **Follina
(CVE-2022-30190)** permitiría enviar un documento malicioso a sus empleados.

Ejemplo en el laboratorio:

```text
$ exiftool procedimiento-teletrabajo.docx
Creator                 : lortega
Last Modified By        : admin.sistemas
Template                : \\fileserv.corp.drupalia.lab\plantillas\Normal.dotm
Application             : Microsoft Office Word
App Version             : 15.0000
Company                 : Drupalia S.L.
```

| Metadato | Inteligencia que aporta |
|---|---|
| `Creator`, `Last Modified By` | Nombres de usuario del dominio interno (`lortega`, `admin.sistemas`) |
| `Template` | Nombre de un servidor interno (`fileserv.corp.drupalia.lab`) y una ruta compartida |
| `App Version 15.0000` | Word 2013: versión antigua, posible candidata a vulnerabilidades conocidas |
| GPS (`foto-oficina.jpg`) | Ubicación física de la oficina |

| Herramienta | Función |
|---|---|
| **exiftool** | Lee (y escribe) metadatos de casi cualquier formato |
| **metagoofil** | Busca con Google ficheros de un dominio (`-d dominio -t pdf,docx -l 5 -e 30 -f`) y los descarga; **no** analiza metadatos |
| **MetaFinder** | Como metagoofil, con Google, Bing y Baidu |
| **FOCA** | Busca, descarga y analiza (apartado 5.6) |

#### Búsqueda de información textual

```bash
grep alicia /etc/passwd             # una cadena en un fichero
grep sh$ /etc/passwd                # $ = final de línea (usuarios con shell); ^ = principio
grep -ir "password" /directorio     # -i sin distinguir mayúsculas, -r recursivo
grep -ir "password" --include=*.php /var/www
```

| Opción | Significado |
|---|---|
| `-i`, `--ignore-case` | Ignora mayúsculas y minúsculas |
| `-r`, `--recursive` | Recorre directorios y subdirectorios |
| `-e patrón`, `--regexp=patrón` | Expresión regular |
| `--color` | Resalta las coincidencias |
| `--include` | Solo ciertos ficheros |

#### Texto en archivos no textuales

`grep "contraseña" *.pdf` no encuentra nada porque el PDF no es texto plano. Hay que extraerlo:

```bash
pdftotext -layout secret.pdf secret.txt
grep "contraseña" *.txt
```

Para imágenes se usa **OCR**: **Tesseract** (de HP, libre desde 2005) y **EasyOCR** (Python, más
de 80 idiomas).

#### Reversión de imágenes pixeladas

Pixelar texto sensible es **inseguro**; hay que usar cajas 100 % opacas. **Depix** revierte el
pixelado de filtro de caja lineal; **DepixHMM** usa modelos ocultos de Markov y mejora los
resultados; **Unredacter** resolvió un reto lanzado como respuesta a Depix. Para rostros o paisajes
pixelados, lo más eficaz es la **búsqueda inversa de imágenes**.

### 5.4. Información personal

Se identifica a los trabajadores, su departamento y su información personal (correos, teléfonos,
redes sociales) para preparar, por ejemplo, campañas de *phishing* (UD05).

#### Reconocimiento de *emails*

| Herramienta | Características |
|---|---|
| **Hunter** (hunter.io) | Web; muestra el **patrón más común** (p. ej. `{f}{last}@dominio`). Cuenta gratuita: 25 búsquedas al mes, 10 resultados |
| **Infoga** | Línea de comandos: buscadores, servidores PGP, Shodan y Have I Been Pwned |
| **IKY** (*I Know You*) | Interfaz visual; informes y línea de tiempo; requiere API Keys |

Ejemplo en el laboratorio: `equipo.html` publica `jmorales`, `lortega`, `avidal` y `csaez`. El
patrón es **inicial del nombre + primer apellido**. Con él se puede deducir el correo de cualquier
empleado del que solo se conozca el nombre.

#### Redes sociales

| Red | Herramientas y notas |
|---|---|
| Varias | **Sherlock** (`sudo apt install sherlock`): comprueba si un *nickname* existe en cientos de redes. Coincidir el nombre no garantiza que sea la misma persona |
| LinkedIn | Currículos completos: permite listar los empleados de una empresa |
| Twitter (X) | Búsqueda avanzada; **Tinfoleak**, **Tafferugli**; **Twint** archivado en 2022 |
| Mastodon | Arquitectura descentralizada; herramienta **Masto** |
| Instagram | **Osintgram** (no funciona con cuentas privadas que no se siguen) |

> Las herramientas que dependen de API pueden dejar de funcionar si la red social cambia sus
> condiciones. Para investigar suele hacer falta una cuenta registrada; de ahí el uso de
> identidades ficticias en ciberinvestigación.

#### Números de teléfono

**Phoneinfoga** obtiene el tipo de línea, el propietario y el proveedor, y busca la huella del
número en Google (directorios, reputación, redes sociales, webs y documentos).

### 5.5. Búsqueda de información en filtraciones (*leaks*)

Una **filtración** o ***leak*** es la publicación de datos confidenciales de una organización, por
un *insider*, un ciberdelincuente o un error humano. Casos: **Wikileaks** (2010, unos 750 000
documentos del ejército de EE. UU. obtenidos de Chelsea Manning) y las filtraciones de
ciberdelincuentes tras un rescate no pagado.

| Servicio | Notas |
|---|---|
| **Have I Been Pwned** | Correos y teléfonos en brechas; contraseñas comprometidas (*Pwned Passwords*, descarga de 17 GB); notificaciones; API gratuita (1 petición cada 1500 ms) |
| **Dehashed** | Más campos (nombres, usuarios, IP); registro y servicios de pago |
| **GhostProject** | De pago |

| Fuente de fugas | Ejemplos y herramientas |
|---|---|
| **Sitios *paste*** | Pastebin, AnonPaste, PasteHTML, Pastie. *Dork*: `site:pastebin.com gmail.com`. *Script* **pastenum** (Ruby) |
| **Repositorios de código** | GitHub, GitLab. El secreto queda en el **historial de *commits*** aunque se borre después. **Gitleaks** (SAST, `gitleaks detect`), **TruffleHog** (repositorios en línea), **GitDump** (clona un directorio `.git` expuesto en un servidor web) |
| **Línea de comandos** | **H8Mail** y **WhatBreach** (requieren API Keys) |

Ejemplo en el laboratorio: el servidor web publica por error su directorio `.git`:

```text
$ wget -q -r -np -nH -R "index.html*" http://172.30.2.80/.git/
$ git checkout -- .
$ git log --oneline
e63a434 Quitar credenciales del codigo
984d71a Primera version del portal
$ git log -p | grep db_pass
-$db_pass = "Dr0p4l1a_2025!";          <- la contraseña borrada sigue en el historial
+$db_pass = getenv("DB_PASS");
```

### 5.6. *Frameworks* para OSINT

| *Framework* | Autor | Características |
|---|---|---|
| **OSRFramework** | Félix Brezo y Yaiza Rubio | Módulos `mailfy`, `phonefy`, `usufy` (más de 300 plataformas), `searchfy`, `alias_generator`, `checkfy` y `domainfy`. `sudo apt install osrframework`; `osrf domainfy -n iberdrola` o `domainfy -n iberdrola` |
| **theHarvester** | Christian Martorella | Correos, usuarios y subdominios con Baidu, Bing, Censys, Shodan, HackerTarget, IntelligenceX… `-d` obligatorio, `-b` motores. Claves en `/etc/theHarvester/api-keys.yaml` |
| **Recon-ng** | Tim Tomes | Estilo Metasploit; *workspaces*, *marketplace* de módulos, base de datos e informes. Aplicaciones `recon-ng`, `recon-web` y `recon-cli` |
| **FOCA** | ElevenPaths (Telefónica), Chema Alonso | Metadatos de documentos obtenidos con Google, Bing y DuckDuckGo; DNS Search, PTR Scanning, DNS Prediction, Robtex. Solo Windows |
| **Maltego** | Paterva | Muy potente. **Entidades** (infraestructuras y personas) y **transformadas** encadenables. Versión *community* gratuita en Kali |

```text
$ theHarvester --domain www.iberdrola.es -b all       (salida abreviada del libro)
[*] ASNS found: 4
[*] Interesting Urls found: 27
[*] IPs found: 7
[*] Emails found: 2
```

---

## 6. Laboratorio: Tor, proxychains y recon-ng

*(Libro, apartado 2.5)*

### 6.1. Tor Service y Proxychains en línea de comandos

Permite que **cualquier comando** salga por Tor, a cambio de tiempos de respuesta mayores.

```bash
sudo apt install tor proxychains
sudo systemctl enable tor.service
sudo service tor start
sudo service tor status          # debe aparecer "active"
```

Configuración en `/etc/proxychains.conf` (o `/etc/proxychains4.conf`):

| Modo | Funcionamiento |
|---|---|
| `dynamic_chain` | Usa los *proxies* en orden; al menos uno debe estar activo (se salta los caídos) |
| `strict_chain` | Usa los *proxies* en orden; **todos** deben estar activos |
| `random_chain` | Cadena aleatoria de `chain_len` *proxies* |

```text
[ProxyList]
# defaults set to "tor"
socks4  127.0.0.1 9050
socks5  127.0.0.1 9050
```

```bash
proxychains firefox www.dnsleaktest.com     # comprobar que la IP pública ya no es la nuestra
proxychains curl -s https://check.torproject.org/api/ip
```

```mermaid
flowchart LR
    K["Kali<br/>proxychains comando"] --> P["Tor local<br/>SOCKS 127.0.0.1:9050"]
    P --> G["Relay de entrada"] --> M["Relay intermedio"] --> E["Exit relay"] --> T["Destino"]
    style P fill:#fff3cd,stroke:#ffc107
```

> **Limitación importante.** Proxychains solo redirige conexiones **TCP**. Las consultas DNS
> normales van por **UDP** y no pasan por Tor; la transferencia de zona sí, porque AXFR usa TCP.
> Los escaneos que necesitan paquetes manipulados (UD03) tampoco funcionan a través de Tor.

### 6.2. Reconocimiento en fuentes abiertas con recon-ng

```mermaid
flowchart LR
    W["workspaces create<br/>proyecto"] --> MK["marketplace search<br/>marketplace install"]
    MK --> K["keys add<br/>(si el módulo lo requiere)"]
    K --> L["modules load"]
    L --> O["options set SOURCE"]
    O --> R["run"]
    R --> S["show hosts<br/>dashboard"]
    S --> REP["reporting/html<br/>recon-web"]
```

| Comando | Función |
|---|---|
| `help`, `<comando> help` | Ayuda (con autocompletado con Tab) |
| `shell <cmd>` o `!<cmd>` | Ejecuta un comando de la *shell* |
| `workspaces create\|list\|load\|remove <proyecto>` | Espacios de trabajo: el *prompt* muestra el cargado |
| `snapshots take\|list\|load\|remove` | Copias del estado del *workspace* |
| `db schema\|query\|insert\|delete` | Base de datos (`~/.recon-ng/workspaces/<proyecto>/data.db`, también con *sqlitebrowser*) |
| `marketplace search\|info\|install\|refresh\|remove` | Módulos; columna **D** = dependencias, **K** = requiere clave |
| `modules search\|load\|reload` | Módulos instalados |
| `info`, `options list\|set\|unset`, `input` | Información, opciones (columna *Required*) y entradas del módulo |
| `run` | Ejecuta el módulo cargado |
| `keys add\|list\|remove` | API Keys (por ejemplo, `keys add shodan_api <clave>`) |
| `show hosts\|domains\|contacts…`, `dashboard` | Resultados y resumen de actividad |
| `recon-web` | Interfaz web en `http://localhost:5000` |

Ejemplo del libro:

```text
[recon-ng][default] > marketplace install hackertarget
[recon-ng][default] > modules load hackertarget
[recon-ng][default][hackertarget] > options set SOURCE ieszaidinvergeles.org
[recon-ng][default][hackertarget] > run
[recon-ng][default][hackertarget] > show hosts
```

---

## 7. Marco legal y ético del *footprinting*

Que la información sea pública **no significa que cualquier uso sea legal**.

| Actividad | Valoración | Por qué |
|---|---|---|
| Consultar *whois*, buscadores, Shodan o The Wayback Machine | ✅ Legal | Son fuentes públicas de terceros |
| Transferencia de zona o fuerza bruta DNS contra una empresa sin contrato | ⚠️ Fuera del alcance | Interactúa con sus servidores; solo con autorización y *rules of engagement* |
| Probar en `zonetransfer.me` o en el laboratorio `drupalia.lab` | ✅ Autorizado | Diseñados para practicar |
| Acceder a `/privado/` o a un `.git` expuesto de una web ajena | ❌ Puede ser delito | Acceder a datos o sistemas sin autorización (arts. 197 y 197 bis del Código Penal), aunque estén mal protegidos |
| Recopilar y almacenar datos personales de empleados | ⚠️ Regulado | Tratamiento de datos personales (RGPD y LOPDGDD): solo lo necesario, para el fin pactado y con custodia segura |
| Crear perfiles falsos para investigar | ⚠️ Delicado | Puede vulnerar las condiciones de uso de la red social y, si se suplanta a una persona real, ser delito |

> **Regla del curso.** El reconocimiento activo (AXFR, fuerza bruta, descargas masivas, acceso a
> directorios) se hace **solo** sobre `drupalia.lab` y sobre `zonetransfer.me`. Sobre organizaciones
> reales, únicamente consultas pasivas a fuentes públicas.

---

## 8. Resumen y mapa de herramientas

| Objetivo | Técnica | Herramientas | Nivel |
|---|---|---|---|
| Anonimizar el trabajo | Red anónima | Tor Browser, Tor Service + proxychains | — |
| Datos del registro del dominio | *Whois* | `whois`, dominios.es, lookup.icann.org | Pasivo |
| Registros DNS | Consultas | `host`, `nslookup`, `dig`, dnsrecon, dnsenum | Semipasivo |
| Todos los registros | Transferencia de zona | `dig axfr`, `host -l`, `dnsrecon -a` | Activo |
| Subdominios ocultos | Fuerza bruta | dnsrecon `-t brt`, dnsmap, fierce, dnsdict6 | Activo |
| Subdominios ocultos | Certificate Transparency | ct-exposer, certgraph, crt.sh | Pasivo |
| Nombres adicionales | Búsqueda inversa | `host -t PTR`, dnsrecon `-t rvl` | Semipasivo |
| Automatizar DNS | OSINT | Sublist3r, Spiderfoot | Pasivo |
| Contenido web | Descarga y versiones | `wget`, The Wayback Machine | Activo / pasivo |
| Información indexada | *Dorks* | Google, GHDB, pagodo | Pasivo |
| Servicios y versiones | Buscadores tecnológicos | Shodan, Censys, ZoomEye | Pasivo |
| Metadatos | Análisis de archivos | exiftool, metagoofil, FOCA | Pasivo |
| Personas | *Emails* y redes sociales | Hunter, Infoga, Sherlock, Phoneinfoga | Pasivo |
| Filtraciones | *Leaks* | Have I Been Pwned, Gitleaks, TruffleHog | Pasivo |
| Todo en uno | *Frameworks* | theHarvester, recon-ng, Maltego, OSRFramework | Pasivo |

### Ideas que deben quedar claras

1. El *footprinting* busca **inteligencia**, no montañas de datos.
2. **Pasivo** no es lo mismo que **legal**, y **público** no es lo mismo que **autorizado**.
3. Una **transferencia de zona** abierta entrega el mapa completo del dominio; hay que probar
   **todos** los servidores de nombres.
4. **robots.txt**, los **comentarios HTML**, los **metadatos** y el **historial de Git** filtran
   información que el administrador cree oculta.
5. Tor protege el **origen**, no el **contenido**: sin HTTPS, el *exit relay* lo ve todo.
6. Todo hallazgo del reconocimiento debe acabar en una **recomendación defensiva** en el informe.

### Glosario

| Término | Definición |
|---|---|
| ***Footprinting*** | Recopilación de información sobre un objetivo, principalmente con fuentes públicas |
| **OSINT** | Inteligencia obtenida de fuentes abiertas |
| ***Intelligence gathering*** | Proceso de obtener inteligencia procesando la información |
| ***Deep web*** / ***dark web*** | Contenido no indexado / no indexado y accesible solo con cliente específico |
| ***Relay*** / ***exit relay*** | Nodo de Tor / último nodo del circuito, que conecta con el destino |
| ***Hidden service*** | Servicio publicado solo en Tor, con dirección `.onion` |
| **Registrante, registrador, operador de registro** | Quien registra un dominio / empresa acreditada que lo gestiona / quien mantiene la base de datos del TLD |
| **AXFR / IXFR** | Transferencia de zona completa / incremental |
| ***DNS brutting*** | Descubrir subdominios probando un diccionario |
| **Certificate Transparency** | Registro público de los certificados emitidos por las CA |
| ***DNS cache snooping*** | Averiguar qué dominios están en la caché de un servidor DNS |
| **PTR** | Registro de resolución inversa (IP → nombre) |
| ***Dork*** | Operador de búsqueda avanzada en un buscador |
| ***Banner*** | Cabecera que devuelve un servicio con su software y versión |
| **Número mágico** | Bytes iniciales que identifican el formato real de un fichero |
| **Metadatos** | Datos sobre un fichero (autor, fechas, software, GPS…) |
| ***Leak*** | Filtración de datos confidenciales |
| ***Paste*** | Sitio para compartir texto sin registro |
| **Seguridad por oscuridad** | Confiar la seguridad en mantener algo oculto |
