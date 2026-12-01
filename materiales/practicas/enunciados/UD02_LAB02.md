# Laboratorio UD02 · Sesión 01 — Anonimato y reconocimiento DNS de *Drupalia, S. L.*

**Unidad didáctica 02 — Recopilación de información o *footprinting***
**Curso de Especialización en Ciberseguridad**

> **Modalidad:** equipo de 3 personas con roles.
> **Duración:** una sesión de 120 minutos.
> **Requisito:** Kali de la Misión 0 con Docker y el laboratorio desplegado con la
> [ficha de despliegue](./Despliegue-laboratorio-UD02-ALUMNADO.md) (lo hacéis al principio de esta
> sesión).
> **Entregable:** esta sesión no se entrega por separado. Todo lo que anotéis hoy es la primera mitad
> del **informe de footprinting** que entregaréis al final de la Sesión 02, con la
> [plantilla del informe](./Plantilla-Informe-LAB02-ALUMNADO.md).

---

## 1. El encargo

*Drupalia, S. L.* ha quedado satisfecha con la auditoría de su servidor web (UD01) y os encarga
ahora la fase anterior a cualquier ataque: **averiguar qué información sobre la empresa puede
obtener cualquier persona desde fuera**. Esta semana os centráis en su infraestructura de nombres
(DNS). La próxima semana, en su web, sus documentos y su personal.

| Apartado del encargo | Detalle |
|---|---|
| **Cliente** | Drupalia, S. L. (ficticio) |
| **Objetivo** | Dominio `drupalia.lab` y sus servidores de nombres `172.30.2.53` y `172.30.2.54` |
| **Alcance** | Consultas DNS de cualquier tipo, transferencias de zona, fuerza bruta de subdominios y resolución inversa **solo** en `172.30.2.0/24` |
| **Dominio público autorizado** | `zonetransfer.me`, publicado por su autor para practicar transferencias de zona |
| **Fuera de alcance** | Cualquier otra IP o dominio, la red del centro, escaneos de puertos (llegan en la UD03), denegación de servicio |
| **Entregable** | Informe de footprinting con hallazgos y recomendaciones (al final de la Sesión 02) |

> ### ⚠️ Norma de oro
> **Solo se consulta lo que está dentro del alcance.** Las técnicas de hoy son *pasivas* o
> *semipasivas*, pero no inocuas: una transferencia de zona o una fuerza bruta contra el DNS de una
> empresa real **queda registrada** en sus servidores. Sin autorización, la diferencia entre
> «curiosear» y «atacar» la decide un juez, no tú.

> **No leas los ficheros de `~/lab-ud02`.** Contienen las respuestas. Un auditor no ve la
> configuración del cliente: la deduce desde fuera.

---

## 2. Qué vas a demostrar

Al terminar la sesión serás capaz de:

1. Ocultar tu IP de origen con **Tor y proxychains** y explicar qué tráfico queda protegido y cuál
   no.
2. Obtener los registros DNS públicos de un dominio (`NS`, `MX`, `TXT`, `SRV`…) y **deducir** qué
   servicios tiene la empresa a partir de ellos.
3. Comprobar si un servidor de nombres permite la **transferencia de zona (AXFR)** y valorar la
   gravedad de lo que expone.
4. Comparar **fuerza bruta de subdominios** y **resolución inversa** y explicar por qué cada una
   encuentra cosas que la otra no.
5. Ponerte en el lugar del defensor: **qué huella deja** cada técnica en los registros del cliente.

---

## 3. Las cinco fases de hoy

```mermaid
flowchart LR
    A["A · Anonimato<br/>¿desde dónde me<br/>ven conectar?"] --> B["B · Consultas básicas<br/>¿qué publica el<br/>dominio?"]
    B --> C["C · Transferencia<br/>de zona<br/>¿me lo dan todo?"]
    C --> D["D · Fuerza bruta<br/>e inversa<br/>¿y si no me lo dan?"]
    D --> E["E · El defensor<br/>¿qué rastro<br/>he dejado?"]
    style A fill:#e2d9f3,stroke:#6f42c1
    style B fill:#cfe2ff,stroke:#0d6efd
    style C fill:#f8d7da,stroke:#dc3545
    style D fill:#fff3cd,stroke:#ffc107
    style E fill:#d1e7dd,stroke:#198754
```

| Fase | Pregunta que resuelves | Nivel de la técnica | Apartado del libro |
|---|---|---|---|
| **A · Anonimato** | ¿Qué IP ve el servidor cuando me conecto a través de Tor? | — (preparación) | 2.2 y práctica 2.1 |
| **B · Consultas básicas** | ¿Quién registró el dominio? ¿Qué servidores de correo, nombres y servicios anuncia? | Pasivo / semipasivo | 2.3.1 |
| **C · Transferencia de zona** | ¿Alguno de los servidores de nombres entrega la zona completa a cualquiera? | Semipasivo | 2.3.3 |
| **D · Fuerza bruta e inversa** | Si no hay transferencia, ¿cuántos nombres puedo descubrir igualmente? | Semipasivo (ruidoso) | 2.3.2 y 2.3.3 |
| **E · El defensor** | ¿Qué ha quedado registrado de todo lo anterior? | — (reflexión) | 2.1 |

> **No saltes de fase sin entender la anterior.** Lo que importa no es la flag, sino poder contar
> qué averiguaste en cada fase y por qué eso te llevó a la siguiente.

---

## 4. Tu rol en esta sesión

| Rol | Qué haces |
|---|---|
| 🖥️ **Operador** | Despliegas el laboratorio y ejecutas los comandos. **Antes de cada uno**, dices en voz alta qué hace y qué esperas obtener |
| 🔎 **Investigador** | Consultas el libro y la IA, interpretas las salidas y propones el siguiente paso |
| 📝 **Documentalista** | Guardas comando + salida + captura de cada hallazgo y vas rellenando la plantilla del informe |

> Los roles **rotan** respecto a la UD01: quien fue operador pasa a investigador, y así
> sucesivamente. La defensa de la Sesión 02 se sortea: todos tenéis que entenderlo todo.

---

## 5. Las fases, una a una

En cada fase tienes **qué buscar**, **con qué herramientas** y **qué preguntas** debes poder
responder. Los comandos exactos los construís vosotros con el libro, la página de manual (`man`) y
la IA como tutora.

### Fase A · Anonimato con Tor y proxychains (15 min)

**Qué buscas:** comprobar que tu tráfico TCP sale a Internet con la IP de un nodo de salida de Tor
y no con la de tu centro.

**Herramientas:** `tor`, `proxychains4`, `curl`. Servicio de comprobación:
`https://check.torproject.org/api/ip`.

**Pasos orientativos:**

1. Instala y arranca el servicio `tor` (práctica 2.1 del libro).
2. Revisa la última línea de `/etc/proxychains4.conf`: ¿a qué dirección y puerto envía el tráfico?
3. Consulta tu IP pública **sin** Tor y **con** Tor y compara las dos respuestas.

**Preguntas que debes poder responder:**

- ¿Qué es el puerto `9050` y quién escucha en él?
- `proxychains` solo redirige conexiones **TCP**. Una consulta DNS normal con `dig` usa **UDP**.
  ¿Qué implica eso para tu anonimato si haces reconocimiento DNS «a través de Tor»?
- ¿Por qué **no tiene sentido** usar Tor contra el laboratorio `172.30.2.0/24`? (Pista: ¿dónde está
  el nodo de salida y dónde está la red de Docker?)

> Si la red del centro bloquea Tor, anotad el error, explicad en el informe qué habría pasado y
> seguid con la fase B. Bloquear Tor es también una **medida defensiva** que merece un comentario.

### Fase B · Consultas básicas (15 min)

**Qué buscas:** la ficha pública del dominio y el «mapa» de servicios que anuncian sus registros.

**Herramientas:** `whois`, `host`, `dig` (con `@servidor` para preguntar a un servidor concreto).

**Pasos orientativos:**

1. **whois real:** consulta el registro de `zonetransfer.me`. Localiza el registrador, las fechas y
   los servidores de nombres. ¿Aparecen datos personales del titular? ¿Por qué?
2. **Laboratorio:** pregunta a `172.30.2.53` por los registros `NS`, `MX`, `TXT` y `A` de
   `drupalia.lab`. Pregunta también por el registro `SRV` de `_sip._tcp.drupalia.lab` y por el
   `TXT` de `_dmarc.drupalia.lab`.

**Preguntas que debes poder responder:**

- ¿Cuántos servidores de correo tiene *Drupalia* y cuál se usa primero? ¿Cómo lo sabes?
- El registro SPF incluye un `include:` a otro dominio. ¿Qué te dice eso sobre los **proveedores**
  de la empresa? ¿Para qué podría usarlo un atacante?
- El registro SRV anuncia un servicio en el puerto `5060`. ¿Qué servicio es y qué deduces de la
  empresa?
- ¿Qué significa `p=none` en la política DMARC? ¿Facilitaría la suplantación de correos de
  `@drupalia.lab`?

### Fase C · Transferencia de zona (20 min)

**Qué buscas:** comprobar si **cada** servidor de nombres entrega la zona completa a cualquiera.

**Herramientas:** `dig axfr`, `host -l`, `dnsrecon -t axfr`.

**Pasos orientativos:**

1. **Dominio público autorizado:** averigua los servidores de nombres de `zonetransfer.me` y pide
   la transferencia a uno de ellos. ¿Cuántos registros obtienes? Si la red del centro bloquea el
   puerto 53/TCP de salida, anotadlo y continuad.
2. **Laboratorio:** pide la transferencia de `drupalia.lab` a `ns2` (`172.30.2.54`) y después a
   `ns1` (`172.30.2.53`). Compara.
3. Revisa la zona obtenida con lupa. ¿Hay **alguna otra zona** que valga la pena pedir?

**Preguntas que debes poder responder:**

- ¿Por qué uno de los dos servidores responde y el otro no, si sirven el mismo dominio? ¿Qué te dice
  eso sobre cómo se configuró cada uno?
- ¿Qué tipo de direcciones IP aparecen en la zona? ¿Todas son públicas? ¿Por qué es grave que un
  DNS público revele **direcciones internas**?
- Ordena por interés para un atacante los nombres que has descubierto. Justifica las tres primeras
  posiciones.

> 🚩 En esta fase hay **dos flags**. Anotadlas, pero sobre todo anotad *dónde* estaban y *por qué*
> un administrador no debería haberlas dejado ahí.

### Fase D · Fuerza bruta e inversa (15 min)

Imagina que el administrador lee vuestro informe y cierra la transferencia en `ns1`. ¿Qué podríais
averiguar igualmente? Trabajad **solo contra `ns2`** (que ya no transfiere) para simularlo.

**Qué buscas:** reconstruir la zona sin transferencia.

**Herramientas:** `dnsrecon -t brt -D <diccionario>`, `dnsrecon -r <rango> -t rvl`, o un bucle
`for` con `host` (apartado 2.3.2 del libro).

**Pasos orientativos:**

1. Crea un diccionario pequeño (`diccionario.txt`) con **20 nombres** de subdominio que creáis
   probables en una empresa: `www`, `mail`, `vpn`… Pensad en qué nombres usaría *vuestro*
   departamento de sistemas.
2. Lanza la fuerza bruta contra `ns2` con vuestro diccionario.
3. Lanza una resolución inversa del rango `172.30.2.0/24` contra `ns2`.
4. Compara las tres listas: transferencia (fase C), fuerza bruta e inversa.

**Preguntas que debes poder responder:**

- ¿Hay algún nombre que solo haya aparecido en la **resolución inversa**? ¿Por qué no lo encontró
  la fuerza bruta?
- ¿Hay algún nombre de la transferencia que no hayan encontrado **ni** la fuerza bruta **ni** la
  inversa? ¿Qué tendríais que cambiar para encontrarlo?
- Si el diccionario tuviera 100 000 palabras en lugar de 20, ¿qué cambiaría en los registros del
  servidor del cliente?

> 🧭 **Hito:** en esta fase aparece un servidor «olvidado» que no está en la zona directa.

### Fase E · El defensor (10 min)

Ahora cambiáis de lado. Los contenedores registran lo que reciben. Mirad los registros (*logs*) de
los dos servidores de nombres.

**Herramientas:** `docker logs ud02-ns1` y `docker logs ud02-ns2`, filtrando con `grep`.

**Preguntas que debes poder responder:**

- ¿Aparece vuestra transferencia de zona en el registro de `ns1`? ¿Y el intento rechazado en `ns2`?
  ¿Qué datos vuestros conoce el defensor?
- La consulta `whois` de la fase B, ¿dejó huella en los servidores de *Drupalia*? ¿Dónde la dejó?
- Clasifica cada técnica de hoy en **pasiva**, **semipasiva** o **activa** según el rastro que
  deja en la infraestructura del cliente.

---

## 6. Cómo usar la IA (fase por fase)

La regla es siempre la misma: **la IA explica, tú ejecutas y decides.**

> **Microrregla.** Antes de ejecutar un comando que te sugiera la IA, escribe en una línea *qué
> hace y qué esperas obtener*. Si no sabes escribirlo, todavía no estás listo para ejecutarlo.

| Fase | ✅ Pregunta que te enseña | ❌ Pregunta que no te ayuda a aprender |
|---|---|---|
| A · Anonimato | «¿Qué hace `proxychains` por debajo? ¿Por qué no protege el tráfico UDP?» | «Dame los comandos para usar Tor» |
| B · Consultas | «Esta es la salida de `dig` con los MX y el SPF. ¿Me ayudas a interpretar qué servicios tiene la empresa?» | «Dime todo lo que hay en drupalia.lab» |
| C · Transferencia | «¿Qué es la directiva `allow-transfer` de BIND y por qué un servidor la tendría abierta?» | «Hazme la transferencia de zona» |
| D · Fuerza bruta | «¿Por qué una resolución inversa encuentra nombres que la fuerza bruta no encuentra?» | «Dame un diccionario con los subdominios de drupalia.lab» |
| E · Defensor | «Esta es una línea del log de BIND. ¿Qué información da sobre el cliente que hizo la petición?» | «Escríbeme la conclusión del informe» |

> **No pegues a la IA la zona completa del cliente.** En una auditoría real, los datos del cliente
> son confidenciales y una IA en la nube es un tercero. Pega solo fragmentos y anonimiza nombres e
> IP cuando no sean necesarios para la pregunta.

> **La IA se equivoca**, sobre todo con opciones de comandos y con la diferencia entre `dig` y
> `host`. Si detectas un error, anótalo en tu bitácora de IA: se valora.

---

## 7. Guion de la sesión (120 min)

| Tiempo | Qué haces |
|---|---|
| 0–10 | **Briefing:** la profesora lee el encargo y el alcance. Confirmáis roles y la norma de oro |
| 10–25 | **Despliegue** con la [ficha de despliegue](./Despliegue-laboratorio-UD02-ALUMNADO.md) (cotejo D1–D4) |
| 25–40 | **Fase A · Anonimato con Tor y proxychains** |
| 40–55 | **Fase B · Consultas básicas** |
| 55–75 | **Fase C · Transferencia de zona** |
| 75–90 | **Fase D · Fuerza bruta e inversa** |
| 90–100 | **Fase E · El defensor** |
| 100–115 | **Mapa de activos y debriefing:** completáis el mapa del apartado 8.2 y la profesora lanza preguntas |
| 115–120 | **Cierre:** guardáis las evidencias y paráis el laboratorio (`docker compose stop`) |

---

## 8. Bitácora de la sesión (rellénala mientras trabajas)

> 📝 **Documentalista:** podéis rellenar directamente los apartados 2 y 3 de la
> [plantilla del informe](./Plantilla-Informe-LAB02-ALUMNADO.md) en lugar de estas tablas.

### 8.1. Bitácora por fases

| Fase | ¿Qué buscaba? | ¿Qué encontré? (evidencia) | ¿Qué decidí hacer y por qué? |
|---|---|---|---|
| A · Anonimato | | | |
| B · Consultas básicas | | | |
| C · Transferencia de zona | | | |
| D · Fuerza bruta e inversa | | | |
| E · El defensor | | | |

### 8.2. Mapa de activos de *Drupalia* (versión DNS)

Completad la tabla con **todo** lo que hayáis descubierto. Es la pieza central del informe.

| Nombre | IP | ¿Pública o interna? | ¿Qué servicio deduces? | ¿Cómo lo descubriste? (AXFR / brt / rvl / consulta) | Interés para un atacante (alto / medio / bajo) |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |

### 8.3. Bitácora de IA (individual)

| Pregunta que hice a la IA | Qué aprendí | ¿Detecté algún error de la IA? ¿Cuál? |
|---|---|---|
| | | |

---

## 9. Checklist antes de cerrar la sesión

```mermaid
flowchart LR
    A["Laboratorio<br/>desplegado (D1–D4)"] --> B["Cinco fases<br/>con evidencias"]
    B --> C["Mapa de activos<br/>completo"]
    C --> D["Flags y hito<br/>con su porqué"]
    D --> E["Bitácora de IA<br/>individual"]
    E --> F["Laboratorio<br/>parado, no borrado"]
    style F fill:#d4edda,stroke:#28a745
```

- [ ] Confirmé que todas mis consultas iban a `172.30.2.0/24` o a `zonetransfer.me`.
- [ ] Tengo comando + salida + captura de cada fase.
- [ ] El mapa de activos indica cómo se descubrió cada nombre.
- [ ] Sé explicar por qué `ns1` y `ns2` se comportan distinto.
- [ ] Sé explicar qué encontró la inversa que no encontró la fuerza bruta, y por qué.
- [ ] He parado el laboratorio con `docker compose stop` (no `down`: la Sesión 02 continúa aquí).

---

## 10. Recuerda

| Pregunta | Respuesta |
|---|---|
| ¿Qué puedo consultar? | `drupalia.lab` en `172.30.2.53` y `172.30.2.54`, el rango `172.30.2.0/24` y `zonetransfer.me` |
| ¿Puedo probar la transferencia de zona con el dominio de mi centro o de una empresa real? | No. Queda registrada y no tienes autorización |
| ¿Tor me hace invisible? | No. Oculta tu IP de origen al destino en el tráfico TCP que pasa por él; el DNS por UDP, tu navegador y tus errores te siguen delatando |
| ¿El objetivo es conseguir las flags? | No: es construir un mapa de activos fiable y saber explicar cómo lo obtuviste |
| ¿Esto es legal? | Sí, porque el dominio es ficticio, la red es tuya y `zonetransfer.me` está publicado para practicar |
