# UD02 · Descubrimiento · Técnicas y herramientas para recopilar información

**Unidad didáctica 2 — Recopilación de información o *footprinting***
**Curso de Especialización en Ciberseguridad**

**Briefing:** el reconocimiento DNS de *Drupalia, S. L.* ha revelado su mapa de servidores. Ahora hay que averiguar todo lo que la empresa expone sin saberlo: lo que dice su web, lo que indexan los buscadores, lo que esconden sus documentos, quiénes son sus empleados y qué se ha filtrado. El jefe de proyecto os pide la **caja de herramientas** que vais a usar en el laboratorio 2.


### Bloque A · Reconocimiento web y *hacking* con buscadores (apartados 2.4.1 y 2.4.2)

1. ¿Qué información se puede encontrar al **descargar un sitio web**? Explica qué hacen las
   opciones `--recursive`, `--page-requisites`, `--convert-links`, `--domains` y `--no-parent` de
   `wget`.
2. ¿Para qué sirven **The Wayback Machine** y los **testigos *online***? ¿Por qué un testigo
   *online* es mejor prueba en un juicio?
3. ¿Qué es el fichero **robots.txt**? ¿Por qué usarlo para ocultar directorios es **seguridad por
   oscuridad**?
4. ¿Qué es un ***dork***? Explica los operadores `site:`, `filetype:`, `inurl:`, `intitle:` e
   `intext:` con un ejemplo propio. ¿Qué es la GHDB?
5. ¿Qué diferencia a un **buscador tecnológico** (Shodan, Censys, ZoomEye) de Google? ¿Por qué
   su uso se considera pasivo? Explica tres filtros de Shodan.

> **Prompt sugerido:** «Quiero encontrar con Google los PDF publicados en la web de mi propio
> instituto. ¿Qué operadores combinarías y por qué? Explícame cada uno antes de darme la cadena».

### Bloque B · Análisis de archivos (apartado 2.4.3)

1. ¿Por qué identificar el formato por la **extensión** es inseguro? Explica el caso del virus
   ***ILOVEYOU***.
2. ¿Qué es el **número mágico** de un fichero? ¿Qué hacen los comandos `file` y `hexdump -C`?
   ¿Cuál es el número mágico de un PNG y de un PDF?
3. ¿Qué son los **metadatos** y qué información pueden revelar? Explica el ejemplo de **Follina
   (CVE-2022-30190)**.
4. ¿Qué diferencia hay entre **exiftool** y **metagoofil**? ¿Por qué el libro recomienda usar
   metagoofil a través de proxychains?
5. ¿Por qué `grep "contraseña" *.pdf` no encuentra nada? ¿Qué herramientas extraen texto de PDF e
   imágenes? ¿Por qué **pixelar** un texto no es una forma segura de ocultarlo?

> **Prompt sugerido:** «Explícame qué metadatos guarda un documento de Word y cuáles podrían
> servirle a un atacante. Después hazme tres preguntas para comprobar que lo he entendido».

### Bloque C · Personas, filtraciones y *frameworks* (apartados 2.4.4 a 2.4.6)

1. ¿Para qué quiere un *hacker* ético la **información personal** de los empleados? ¿Qué hacen
   **Hunter**, **Infoga** e **IKY**? ¿Qué es el «patrón más común» que muestra Hunter?
2. ¿Qué hace **Sherlock**? ¿Por qué coincidir el *nickname* no garantiza que sea la misma persona?
3. ¿Qué es un ***leak***? ¿Qué ofrece **Have I Been Pwned**? ¿Qué es un sitio ***paste***?
4. ¿Por qué un secreto subido a **GitHub** sigue siendo accesible aunque se borre en un *commit*
   posterior? ¿Qué hacen **Gitleaks**, **TruffleHog** y **GitDump**?
5. Compara **OSRFramework, theHarvester, recon-ng, FOCA** y **Maltego**: autor, qué hace cada uno
   y una limitación.

> **Prompt sugerido:** «Explícame cómo funciona el historial de Git y por qué borrar una
> contraseña en un *commit* nuevo no la elimina. Usa un ejemplo con dos *commits*».

### Glosario de la sesión

| Término | Definición con tus palabras | Ejemplo |
|---|---|---|
| robots.txt | | |
| Seguridad por oscuridad | | |
| *Dork* / GHDB | | |
| Buscador tecnológico / *banner* | | |
| Número mágico | | |
| Metadatos | | |
| OCR | | |
| *Leak* / *paste* | | |
| Historial de Git | | |
| *Framework* de OSINT | | |

---

---


## Autoevaluación al final de cada sesión

Marca del 1 al 4 cuánto dominas cada idea (1 = nada, 4 = podría explicarla a otra persona).

| Idea | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Puedo explicar con un ejemplo los conceptos de mi bloque | ☐ | ☐ | ☐ | ☐ |
| He entendido los bloques que me han explicado mis compañeros | ☐ | ☐ | ☐ | ☐ |
| He comprobado en los apuntes lo que me dijo la IA | ☐ | ☐ | ☐ | ☐ |

