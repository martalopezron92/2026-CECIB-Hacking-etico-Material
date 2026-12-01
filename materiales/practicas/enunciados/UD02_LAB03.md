# Laboratorio UD02 · Sesión 02 — La web, los documentos y las personas de *Drupalia, S. L.*

**Unidad didáctica 02 — Recopilación de información o *footprinting***
**Curso de Especialización en Ciberseguridad**

> **Modalidad:** equipo de 3 personas con roles (rotan respecto a la Sesión 01).
> **Duración:** 120 minutos: **65 de laboratorio** y **55 de defensa relámpago**.
> **Requisito:** el laboratorio de la Sesión 01 (arráncalo con `cd ~/lab-ud02 && docker compose start`)
> y vuestro mapa de activos DNS.
> **Entregables:**
> 1. **Informe de footprinting** del equipo, con la [plantilla](./Plantilla-Informe-LAB02-ALUMNADO.md)
>    (Moodle, en el plazo que indique la profesora).
> 2. **Defensa relámpago individual** (todo el grupo) al final de esta sesión.

---

## 1. El encargo (continuación)

La semana pasada reconstruisteis la infraestructura de nombres de *Drupalia*. Hoy el cliente quiere
saber **qué cuentan de la empresa su web, sus documentos públicos y su personal**, y si hay algo
publicado que no debería estarlo.

| Apartado del encargo | Detalle |
|---|---|
| **Objetivo** | Servidor web `172.30.2.80` y todos los sitios que sirva (`www`, y los que descubristeis en el DNS) |
| **Alcance** | Navegar y descargar el contenido público, analizar los ficheros descargados, revisar lo que el propio servidor publique por error. Automatizar con `recon-ng` **solo** contra `drupalia.lab` |
| **Buscadores y Shodan** | Solo **diseñar** las consultas (el dominio es ficticio y no está indexado) |
| **Fuera de alcance** | Probar contraseñas encontradas en cualquier servicio, escanear puertos, explotar nada. Hoy **solo se recopila** |
| **Entregable** | Informe de footprinting completo (DNS + web + archivos + personas) |

> ### ⚠️ Norma de oro
> **Encontrar una credencial no te autoriza a usarla.** Si aparece una contraseña, se documenta,
> se valora su gravedad y se recomienda cambiarla. Probarla, aunque sea «para confirmar», es un
> acceso no autorizado y está fuera del alcance de esta unidad.

---

## 2. Qué vas a demostrar

1. Descargar un sitio web de forma controlada y **leer lo que no se ve** en el navegador
   (comentarios, metadatos, `robots.txt`).
2. Acceder a un **sitio virtual** que solo existe en el DNS y explicar por qué el servidor lo sirve.
3. Identificar el **tipo real** de un fichero y extraer sus **metadatos**, y valorar qué revelan
   sobre la empresa.
4. Recuperar información **borrada** de un repositorio Git expuesto.
5. Deducir el **patrón de las direcciones de correo** y construir una lista de objetivos para
   ingeniería social (sin usarla).
6. Automatizar parte del reconocimiento con **recon-ng** y comparar sus resultados con los manuales.

---

## 3. Las cuatro fases de hoy

```mermaid
flowchart LR
    F["F · La web<br/>¿qué cuenta y qué<br/>esconde el sitio?"] --> G["G · Archivos<br/>¿qué delatan los<br/>documentos?"]
    G --> H["H · Personas y<br/>filtraciones<br/>¿quién trabaja y qué<br/>se les escapó?"]
    H --> I["I · Automatizar<br/>y consolidar<br/>¿qué me faltaba?"]
    style F fill:#cfe2ff,stroke:#0d6efd
    style G fill:#fff3cd,stroke:#ffc107
    style H fill:#f8d7da,stroke:#dc3545
    style I fill:#d1e7dd,stroke:#198754
```

| Fase | Pregunta que resuelves | Apartado del libro |
|---|---|---|
| **F · La web** | ¿Qué información técnica y qué rutas «ocultas» revela el sitio? | 2.4.1 |
| **G · Archivos** | ¿Qué saben de la empresa sus PDF, DOCX y fotos? | 2.4.2 |
| **H · Personas y filtraciones** | ¿Quién trabaja allí, cómo son sus correos y qué secretos se han filtrado? | 2.4.3 y 2.4.4 |
| **I · Automatizar** | ¿Qué aporta un *framework* de OSINT respecto al trabajo manual? | 2.4.5 y práctica de recon-ng |

> **Las pistas se encadenan.** Casi todo lo que encontraréis hoy está señalado por algo que
> encontrasteis antes. Si os atascáis, volved a leer vuestras evidencias: la respuesta suele estar
> ahí.

---

## 4. Las fases, una a una

### Fase F · La web (18 min)

**Qué buscas:** todo lo que el sitio publica, incluido lo que el navegador no muestra.

**Herramientas:** `wget` (descarga recursiva), `curl`, `grep`, el navegador con «Ver código fuente»,
`/etc/hosts`.

**Pasos orientativos:**

1. Añade a `/etc/hosts` **solo** la línea `172.30.2.80 www.drupalia.lab drupalia.lab` y abre la web
   en el navegador.
2. Descarga el sitio completo con `wget` (apartado 2.4.1). ¿Qué ficheros obtienes?
3. Busca en lo descargado comentarios HTML, etiquetas `meta` y direcciones de correo.
4. Lee `robots.txt`. Visita **cada** ruta que menciona y anota qué responde el servidor (código
   HTTP incluido).
5. En la Sesión 01 descubristeis otros nombres que apuntan a `172.30.2.80`. Añádelos a
   `/etc/hosts` y visítalos. ¿El servidor responde lo mismo?

**Preguntas que debes poder responder:**

- ¿Qué gestor de contenidos y qué versión dice usar la web? ¿Dónde lo has visto? ¿Qué harías con
  ese dato en la siguiente fase de una auditoría?
- ¿Para qué sirve realmente `robots.txt`? ¿Por qué es un error listar en él rutas sensibles?
- Si dos nombres apuntan a la misma IP, ¿cómo sabe el servidor qué sitio servirte? (Pista: cabecera
  `Host` de HTTP.)
- **Buscadores (de escritorio):** escribid **cinco** consultas avanzadas (*dorks*) de Google y
  **dos** filtros de Shodan que habrían encontrado lo que estáis viendo si `drupalia.lab` fuera un
  dominio real. Explicad qué buscaría cada una.

> 🚩 En esta fase hay **dos flags** y una pista que os lleva a la fase H.

### Fase G · Archivos y metadatos (15 min)

**Qué buscas:** quién creó cada documento, con qué programa, en qué equipo y desde dónde.

**Herramientas:** `file`, `exiftool`, `pdfinfo`, `unzip -l` (un DOCX es un ZIP).

**Pasos orientativos:**

1. Comprueba el **tipo real** de cada fichero de `docs/` con `file` antes de abrirlo.
2. Extrae los metadatos de los tres documentos.
3. Para el DOCX, compara lo que da `exiftool` con lo que hay dentro del ZIP (`docProps/core.xml` y
   `docProps/app.xml`).

**Preguntas que debes poder responder:**

- ¿Qué **nombres de usuario** internos aparecen? ¿Coinciden con algo que ya sabíais?
- ¿Qué versión de la suite ofimática usa la empresa? ¿Por qué le interesa eso a un atacante que
  prepara un documento malicioso?
- La plantilla del DOCX apunta a una ruta de red. ¿Qué revela sobre la red interna? ¿Encaja con
  vuestro mapa de activos DNS?
- ¿Desde dónde se tomó la foto? ¿Con qué cámara? ¿Quién la hizo? ¿Qué riesgo físico o de ingeniería
  social supone?

> 🚩 En esta fase hay **una flag**.

### Fase H · Personas y filtraciones (20 min)

**Qué buscas:** la plantilla del personal, el formato de sus correos y cualquier secreto filtrado.

**Herramientas:** el navegador, `grep`, `wget`, `git`.

**Pasos orientativos:**

1. Con `equipo.html`, deduce el **patrón** de las direcciones de correo de la empresa.
2. Con ese patrón, ¿qué direcciones probables tendrían otras personas que aparecen en los
   metadatos o en los documentos?
3. En la fase F encontrasteis una nota que menciona algo que «hay que retirar» del servidor web.
   Compruébalo. Si un directorio `.git` está accesible, **descárgalo completo** y reconstruye el
   repositorio (apartado 2.4.4: filtraciones en repositorios).
4. Revisa el **historial** completo del repositorio, no solo la última versión.

**Preguntas que debes poder responder:**

- ¿Qué patrón siguen los correos? ¿Cuántos correos válidos podrías generar si tuvieras una lista de
  empleados sacada de una red social profesional?
- ¿Por qué «borrar» un secreto en un nuevo *commit* no lo elimina? ¿Qué habría que hacer de verdad?
- ¿Qué gravedad tiene lo que encontrasteis en el historial? ¿Qué recomendarías al cliente, **además**
  de borrarlo?

> 🚩 En esta fase hay **una flag** y una credencial. Recordad la norma de oro: se documenta, no se
> prueba.

### Fase I · Automatizar y consolidar (10 min)

**Qué buscas:** comprobar qué aporta un *framework* y cerrar el mapa de activos.

**Herramientas:** `recon-ng` (práctica del libro). Módulo de fuerza bruta de subdominios
`recon/domains-hosts/brute_hosts`, base de datos de *hosts* y módulo de informes
`reporting/html`.

**Pasos orientativos:**

1. Crea un *workspace* llamado `drupalia`.
2. Configura `recon-ng` para que pregunte al **servidor de nombres de *Drupalia*** (`172.30.2.54`)
   y no al DNS de tu Kali. Pista: hay una opción global de nombre `NAMESERVER`.
3. Instala el módulo de fuerza bruta desde el *marketplace*, inserta el dominio y lánzalo con
   vuestro diccionario de la Sesión 01.
4. Muestra los *hosts* descubiertos y genera un informe HTML.

**Preguntas que debes poder responder:**

- ¿Encuentra `recon-ng` algo que no tuvierais? ¿Le falta algo que sí teníais? ¿Por qué?
- ¿Qué ventaja tiene guardar todo en una base de datos por *workspace* en una auditoría real de
  varias semanas?

> Si `recon-ng` da problemas, no perdáis más de 10 minutos: anotad el error, consultad a la IA para
> diagnosticarlo y pasad a consolidar el mapa de activos. Lo importante es la comparación razonada.

---

## 5. Cómo usar la IA (fase por fase)

| Fase | ✅ Pregunta que te enseña | ❌ Pregunta que no te ayuda a aprender |
|---|---|---|
| F · Web | «¿Qué es un *virtual host* en un servidor web y cómo decide qué sitio servir?» | «Dime qué hay oculto en esta web» |
| G · Archivos | «Esta es la salida de `exiftool` de un DOCX. ¿Qué significa el campo *Template* y por qué tiene una ruta de red?» | «Analiza estos documentos por mí» |
| H · Personas | «¿Por qué Git guarda los ficheros borrados? ¿Cómo se limpia de verdad un secreto del historial?» | «Recupera la contraseña de este repositorio» |
| I · Automatizar | «He lanzado este módulo de recon-ng y da este error: [pego error]. ¿Qué compruebo?» | «Dame todos los comandos de recon-ng para la práctica» |

> **Datos personales.** Los nombres del personal de *Drupalia* son ficticios, pero en una auditoría
> real serían datos personales protegidos por el RGPD. No los peguéis en una IA en la nube y, en el
> informe, limitaos a lo necesario para demostrar el riesgo.

---

## 6. Guion de la sesión (120 min)

| Tiempo | Qué haces |
|---|---|
| 0–2 | **Briefing:** encargo, norma de oro sobre credenciales, nuevos roles |
| 2–20 | **Fase F · La web** |
| 20–35 | **Fase G · Archivos y metadatos** |
| 35–55 | **Fase H · Personas y filtraciones** |
| 55–65 | **Fase I · Automatizar y consolidar** (mapa de activos final) |
| 65–120 | **Defensa relámpago:** **todos** pasáis, uno a uno y en orden sorteado, unos 2 minutos cada uno. Mientras no te toca, rellenas la [ficha de escucha activa](./Defensa-LAB02-Escucha-activa-ALUMNADO.md) |

> El informe **no** se termina en clase. Al acabar el laboratorio tenéis las evidencias; la
> redacción la cerráis en el plazo de entrega con la plantilla.

---

## 7. Bitácora de la sesión

### 7.1. Bitácora por fases

| Fase | ¿Qué buscaba? | ¿Qué encontré? (evidencia) | ¿Qué decidí hacer y por qué? |
|---|---|---|---|
| F · La web | | | |
| G · Archivos | | | |
| H · Personas y filtraciones | | | |
| I · Automatizar | | | |

### 7.2. Cadena de pistas

Completad la cadena: cada hallazgo, ¿qué os llevó a buscar después?

```mermaid
flowchart LR
    A["Hallazgo 1<br/>…"] --> B["Hallazgo 2<br/>…"] --> C["Hallazgo 3<br/>…"] --> D["Hallazgo 4<br/>…"]
```

### 7.3. Personas e identidades

| Persona | Cargo | Correo (visto o deducido) | Usuario interno (si aparece) | ¿Dónde apareció? |
|---|---|---|---|---|
| | | | | |

### 7.4. Bitácora de IA (individual)

| Pregunta que hice a la IA | Qué aprendí | ¿Detecté algún error de la IA? ¿Cuál? |
|---|---|---|
| | | |

---

## 8. La defensa relámpago (individual)

Al terminar el laboratorio, **toda la clase defiende**, uno a uno, en un orden que se sortea en ese
momento. A cada persona le toca una tarjeta con una pregunta en tres escalones (unos 2 minutos en
total):

| Escalón | Qué te pide | Ejemplo |
|---|---|---|
| ★ **¿Qué?** | Describir un hallazgo | «¿Qué encontrasteis en `robots.txt`?» |
| ★★ **¿Por qué?** | Explicar por qué funciona o por qué es un problema | «¿Por qué `robots.txt` no protege nada?» |
| ★★★ **¿Y entonces?** | Visión defensiva o consecuencias | «¿Qué le recomendarías al cliente y cómo comprobaría que lo ha corregido?» |

Mientras, el resto de la clase rellena la [ficha de escucha activa](./Defensa-LAB02-Escucha-activa-ALUMNADO.md).

> **Cómo prepararla:** la tarjeta puede tocar **cualquier** hallazgo de las dos sesiones, DNS
> incluido. Repasad juntos la cadena de pistas del apartado 7.2: si sabéis contarla, sabéis
> responder.

---

## 9. Checklist antes de entregar el informe

```mermaid
flowchart LR
    A["Mapa de activos<br/>DNS + web"] --> B["Cada hallazgo:<br/>evidencia, causa,<br/>gravedad, recomendación"]
    B --> C["Dorks y filtros<br/>Shodan razonados"]
    C --> D["Credenciales<br/>documentadas,<br/>no probadas"]
    D --> E["Uso de la IA"]
    E --> F["Laboratorio<br/>borrado al final"]
    style F fill:#d4edda,stroke:#28a745
```

- [ ] El informe sigue la [plantilla](./Plantilla-Informe-LAB02-ALUMNADO.md) y tiene todos sus apartados.
- [ ] Cada hallazgo tiene evidencia reproducible (comando + salida), causa, gravedad y recomendación.
- [ ] La cadena de pistas está explicada: se entiende cómo llegasteis a cada hallazgo.
- [ ] No he probado ninguna credencial encontrada.
- [ ] Los datos personales del informe son los mínimos necesarios.
- [ ] Cuando la profesora lo indique, borro el laboratorio (`cd ~/lab-ud02 && docker compose down`).

---

## 10. Recuerda

| Pregunta | Respuesta |
|---|---|
| ¿Puedo usar la contraseña que he encontrado para ver si funciona? | No. Hoy solo se recopila. Probarla es un acceso no autorizado |
| ¿Puedo buscar con Google a personas reales con el patrón de correo de mi centro? | No. Diseñáis las consultas para `drupalia.lab`, que es ficticio |
| ¿`robots.txt` es una medida de seguridad? | No: es una petición de cortesía a los buscadores, y además es un mapa de lo que el administrador quiere esconder |
| ¿Borrar un fichero en Git lo elimina? | No: sigue en el historial hasta que se reescribe la historia, y aun así hay que dar el secreto por comprometido y cambiarlo |
| ¿Quién defiende? | Todo el mundo, uno a uno y en orden sorteado. La tarjeta puede tocar cualquier fase, así que todos debéis poder contar la cadena de pistas |
