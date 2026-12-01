# Práctica 1 · CTF de *footprinting* — Lee lo que el objetivo ya ha publicado

**Unidad didáctica 02 — Recopilación de información o *footprinting***
**Curso de Especialización en Ciberseguridad**

> **Modalidad:** por equipos, en CTFd · **Entorno:** tu Kali (o WSL) y los archivos adjuntos de cada reto
> **Carácter:** práctica **evaluable** (fichas de razonamiento)
> **Lo que se evalúa:** no tanto la *flag* que obtienes, sino **que sepas explicar por qué haces
> cada cosa**. Una flag sin explicación no puntúa; una explicación correcta con un pequeño error
> sí puntúa.

---

## 1. Objetivos de aprendizaje

Al terminar esta práctica serás capaz de:

1. Interpretar la salida de **whois**, **dig** y una **transferencia de zona** y extraer de ella la
   información útil para una auditoría.
2. Identificar el **formato real** de un archivo por su número mágico y extraer sus **metadatos**.
3. Analizar resultados de **Certificate Transparency** y de un **buscador tecnológico** (Shodan)
   sin lanzar un solo paquete contra el objetivo.
4. Recuperar un **secreto filtrado** en el historial de un repositorio Git.
5. **Correlacionar** varias fuentes abiertas para llegar a una conclusión que ninguna da por
   separado.
6. Usar la **inteligencia artificial como guía de tu razonamiento**, no como quien resuelve el reto.

```mermaid
mindmap
  root((Práctica 1<br/>CTF UD02))
    DNS
      Whois
      MX y SPF
      Transferencia de zona
      Certificate Transparency
    Archivos
      Número mágico
      Metadatos PDF
      Metadatos DOCX
    OSINT
      Shodan y banners
      Historial de Git
      Patrón de correos
    Competencia transversal
      Usar la IA como guía
      Explicar el porqué
```

> **Todo es ficticio y está en local.** Los retos trabajan sobre **archivos que ya contienen la
> información** (salidas de comandos, exportaciones, documentos). La empresa del CTF, *Hispalia
> Seguros, S. A.*, y su dominio `hispalia.lab` **no existen**. No tienes que lanzar ninguna
> herramienta contra Internet.

---

## 2. Normas del laboratorio (léelas antes de empezar)

- Todo se hace sobre los **archivos adjuntos** de CTFd, en tu equipo.
- **No busques ni consultes** dominios, IP o personas reales relacionados con los retos: no
  existen y, si existieran, no estarían dentro del alcance.
- **El hacker ético se define por la autorización, no por la técnica.** Leer una salida que te dan
  es legal; obtenerla de una empresa real sin contrato puede no serlo.

---

## 3. Cómo se evalúa esta práctica

La entrega es una **ficha de razonamiento por reto** (plantilla en el
[cuaderno de fichas](./Fichas-razonamiento-Practica1-ALUMNADO.md)). Para cada reto documentas *qué
tipo de reto es, qué concepto hay detrás, qué herramienta usas, por qué, y la flag obtenida*.

| Qué se valora | Peso |
|---|---|
| **Identificación del concepto** — reconoces la técnica de *footprinting* que hay detrás | 25 % |
| **Justificación del procedimiento** — explicas *por qué* cada paso, no solo lo ejecutas | 35 % |
| **Uso reflexivo de la IA** — tus preguntas buscan entender, y detectas si se equivoca | 20 % |
| **Resultado técnico** — la flag es correcta y está en el formato pedido | 10 % |
| **Expresión y rigor** — vocabulario técnico correcto y claridad | 10 % |

> El **resultado** pesa solo un 10 %. El 60 % se lo llevan el *porqué* y el *cómo razonas*.

---

## 4. Cómo usar la IA como guía (y no como quien hackea)

> **Si no sabes explicar qué hace un comando, aún no estás listo para ejecutarlo.**
> Antes de ejecutar nada que te sugiera la IA, escribe en una línea qué hace y qué esperas obtener.

| ❌ Pregunta que resuelve por ti (no la hagas) | ✅ Pregunta que te enseña (haz estas) |
|---|---|
| «Te pego este JSON de Shodan: ¿cuál es la flag?» | «¿Qué es un *banner* y qué información da? ¿Por qué una versión concreta de un servicio puede ser un hallazgo?» |
| «Saca los metadatos de este PDF» | «¿Qué metadatos guarda un PDF y qué herramienta los muestra? ¿Qué hace cada opción de `exiftool`?» |
| «Dame la contraseña que hay en este repositorio» | «¿Cómo funciona el historial de Git? ¿Qué comando muestra los cambios de cada *commit*?» |
| «¿Cuál es el correo de esta persona?» | «Tengo tres correos de una empresa. ¿Cómo deduzco el patrón que siguen?» |

```mermaid
flowchart LR
    A[Lees el reto] --> B{¿Entiendes el concepto?}
    B -->|No| C[Pregunta a la IA por el QUÉ y el PORQUÉ]
    C --> B
    B -->|Sí| D[Formulas tu hipótesis]
    D --> E[Ejecutas TÚ el comando]
    E --> F{¿Resultado correcto?}
    F -->|No| G[Pides a la IA un diagnóstico del error]
    G --> E
    F -->|Sí| H[Explicas en la ficha por qué ha funcionado]
    style C fill:#fff3cd,stroke:#ffc107
    style H fill:#d4edda,stroke:#28a745
```

**Señal de alarma:** si copias la respuesta de la IA sin entenderla, se notará en la ficha.
Además, la IA **se equivoca a veces** con opciones de comandos y con el formato de las salidas:
parte de la práctica es detectarlo.

---

## 5. PARTE A — Casos guiados (aprende con los 4 ejemplos resueltos)

Estos cuatro retos están **resueltos paso a paso** para que aprendas el método. Reprodúcelos con
los archivos adjuntos y **entiende cada línea** antes de pasar a la Parte B. En tu ficha basta un
resumen breve del concepto que te enseñó cada uno.

### Caso guiado 1 — ¿Quién registró el dominio? (*whois*)

**Archivo:** `C1_whois_hispalia-seguros.com.txt`
**Enunciado:** observa la salida de `whois`. ¿Qué **estado del dominio** impide que un tercero se
lo lleve a otro registrador? Envía `flag{estado}`.

**Concepto:** el protocolo *whois* (RFC 3912) publica los datos del registro de un dominio. Los
estados `…TransferProhibited`, `…DeleteProhibited` y `…UpdateProhibited` son medidas de
seguridad contra el secuestro del dominio.

```bash
grep -i "status" C1_whois_hispalia-seguros.com.txt
#    Domain Status: clientTransferProhibited https://icann.org/epp#clientTransferProhibited
```

**Flag:** `flag{clientTransferProhibited}`

> **Lee también lo que no se ve.** El nombre y el correo del registrante están *REDACTED FOR
> PRIVACY*, pero la **organización** (*Hispalia Seguros, S. A.*), el **país**, las **fechas** y
> los **servidores de nombres** sí aparecen. Los NS son el siguiente objetivo del reconocimiento.

### Caso guiado 2 — ¿Quién envía y quién recibe el correo? (MX y SPF)

**Archivo:** `C2_dig_hispalia.lab.txt`
**Enunciado:** según el registro **SPF**, ¿qué dirección IPv4 está autorizada a enviar correo en
nombre de `hispalia.lab`? Envía `flag{ip}`.

**Concepto:** los registros **MX** dicen qué servidores **reciben** el correo (el número menor es
el preferente). El registro **TXT** con `v=spf1` dice qué servidores pueden **enviarlo**.

```bash
grep "v=spf1" C2_dig_hispalia.lab.txt
# hispalia.lab. 3600 IN TXT "v=spf1 ip4:203.0.113.21 include:_spf.correo-externo.lab ~all"
```

**Flag:** `flag{203.0.113.21}`

> **Observa el orden de los MX.** En el archivo aparecen desordenados (30, 10, 20). El servidor
> preferente es `smtp.hispalia.lab` (prioridad **10**), que además resuelve a la misma IP del SPF.
> Los otros TXT revelan que la empresa usa servicios de Microsoft (`MS=…`) y Facebook.

### Caso guiado 3 — El mapa completo (transferencia de zona)

**Archivo:** `C3_axfr_hispalia.lab.txt`
**Enunciado:** el servidor `ns1` permitió una transferencia de zona. ¿Cuántos registros **A**
apuntan a direcciones **privadas** (RFC 1918: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`)?
Envía `flag{número}`.

**Concepto:** una transferencia de zona (AXFR) abierta entrega **todos** los registros, incluidos
los de la red interna, que nunca deberían publicarse en el DNS externo.

```bash
grep " IN A " C3_axfr_hispalia.lab.txt | grep -E " (10\.|172\.(1[6-9]|2[0-9]|3[01])\.|192\.168\.)"
# crm.hispalia.lab.        3600 IN A     10.8.0.12
# dc1.hispalia.lab.        3600 IN A     10.8.0.5
# nas-copias.hispalia.lab. 3600 IN A     172.16.4.20
# wiki.hispalia.lab.       3600 IN A     10.8.0.30
```

**Flag:** `flag{4}`

> **Qué es inteligencia aquí:** el registro **SRV** `_ldap._tcp` apunta a `dc1`: es un
> **controlador de dominio** (Active Directory) en `10.8.0.5`. `nas-copias` delata un servidor de
> copias de seguridad. Un atacante ya sabe qué buscar cuando consiga entrar en la red.

### Caso guiado 4 — La extensión miente (número mágico)

**Archivo:** `C4_presupuesto_2026.pdf`
**Enunciado:** el archivo dice ser un PDF, pero no se abre con el visor. Averigua qué es en
realidad, ábrelo como lo que es y envía la flag que contiene.

**Concepto:** la extensión la elige quien nombra el fichero; el **número mágico** (los primeros
bytes) delata el formato real.

```bash
file C4_presupuesto_2026.pdf
# C4_presupuesto_2026.pdf: Zip archive data, at least v2.0 to extract
head -c 4 C4_presupuesto_2026.pdf | od -A x -t x1z
# 000000 50 4b 03 04                                      >PK..<
unzip -p C4_presupuesto_2026.pdf
# ... flag{la_extension_miente}
```

**Flag:** `flag{la_extension_miente}`

> **¿Por qué `od` y no `hexdump`?** Ambos muestran los bytes en hexadecimal; `od` viene siempre
> instalado. Un PDF real empezaría por `25 50 44 46` (`%PDF`); `50 4B` (`PK`) es un ZIP, igual que
> los DOCX y XLSX, que por dentro son ficheros ZIP.

| Caso | Concepto nuclear | Herramienta |
|---|---|---|
| 1 | *Whois* y estados del dominio | `grep` sobre la salida de `whois` |
| 2 | MX (recibir) frente a SPF (enviar) | `grep` sobre la salida de `dig` |
| 3 | AXFR abierta y fuga de la red interna | `grep -E` con expresiones regulares |
| 4 | Número mágico frente a extensión | `file`, `od`, `unzip` |

---

## 6. PARTE B — Retos autónomos (resuélvelos tú y explica el porqué)

Estos **5 retos** no tienen la solución escrita. Para cada uno, entrega su **ficha de
razonamiento**. Lo que más puntúa es **explicar por qué** haces cada paso.

### Reto 5 — «Firmado por…» (metadatos de un PDF)

- **Archivo:** `R5_memoria-hispalia-2025.pdf`, publicado en la web de la empresa.
- **Tarea:** averigua el **nombre de usuario** de quien creó el documento. Envía `flag{usuario}`.
- **Para tu ficha, responde:** ¿qué herramienta has usado y qué otros metadatos aparecen? ¿Qué
  podría hacer un atacante con el usuario y con el nombre del software que generó el PDF?

> *Pista conceptual para preguntar a la IA:* «¿Qué campos del diccionario de información de un PDF
> pueden revelar datos internos de una empresa?».

### Reto 6 — «Lo que dicen los certificados» (Certificate Transparency)

- **Archivo:** `R6_crtsh_hispalia.lab.json`, una exportación en formato JSON de una consulta a
  crt.sh.
- **Tarea:** obtén la lista de nombres únicos que aparecen en los certificados. Uno de ellos
  corresponde a un **servidor de integración continua de desarrollo** que no debería estar expuesto.
  Envía `flag{nombre_completo_del_host}`.
- **Para tu ficha, responde:** ¿cuántos nombres únicos hay (sin contar el comodín `*`)? ¿Por qué
  un campo `name_value` puede contener varios nombres? ¿Por qué esta técnica es **pasiva**?

> *Pista conceptual:* `jq` permite extraer un campo de cada elemento de un JSON. Pregúntale a la
> IA qué hace `jq -r '.[].campo'` antes de usarlo.

### Reto 7 — «El *banner* que delata» (buscador tecnológico)

- **Archivo:** `R7_shodan_org-hispalia.json`: resultados de Shodan para la organización, un
  servicio por línea.
- **Tarea:** uno de los servicios de *Hispalia* ejecuta una versión de un servidor **FTP** famosa
  porque una de sus distribuciones oficiales llegó a contener una **puerta trasera**. Envía
  `flag{ip}` de ese servicio.
- **Para tu ficha, responde:** ¿cómo has filtrado los servicios de *Hispalia* y descartado los de
  otra organización? ¿Por qué obtener esta información en Shodan se considera **pasivo**, aunque
  revele lo mismo que un escaneo de puertos? Busca en <https://www.cve.org> el CVE de esa versión.

### Reto 8 — «Git nunca olvida» (filtración en un repositorio)

- **Archivo:** `R8_portal-clientes.bundle`, una copia completa de un repositorio Git que un
  desarrollador dejó en un servidor público.
- **Tarea:** la versión actual del código ya no contiene la clave de la pasarela de pagos… pero
  alguna versión anterior sí. Envía la clave, que tiene formato `flag{...}`.
- **Para tu ficha, responde:** ¿qué comandos has usado para recuperar el repositorio y revisar su
  historial? ¿Por qué el último *commit* no protege la clave? ¿Qué debería hacer la empresa
  además de borrarla del código? ¿Qué herramienta automatiza esta búsqueda?

> *Pista conceptual:* un fichero `.bundle` se puede clonar como si fuera un repositorio remoto.

### Reto 9 — «Cadena OSINT» (correlación de fuentes) ⭐

Ninguna fuente da la respuesta por sí sola: hay que **combinar dos**.

- **Archivos:** `R9_equipo.html` (página pública del equipo directivo) y
  `R9_instrucciones-pagos.docx` (documento descargado de la web de la empresa).
- **Tarea:** averigua el **nombre completo de la persona que creó el documento** y, aplicando el
  **patrón de correo** de la empresa, deduce su **dirección de correo corporativa**. Envía
  `flag{correo}`.
- **Para tu ficha, responde:** ¿qué patrón siguen los correos y cómo lo has deducido? ¿Qué has
  hecho con las tildes? ¿Por qué esta persona sería un objetivo especialmente interesante para un
  atacante, teniendo en cuenta el contenido del documento? ¿Qué otros metadatos son relevantes?

```mermaid
flowchart LR
    A["R9_instrucciones-pagos.docx"] -->|metadatos| B["Nombre de la autora"]
    C["R9_equipo.html"] -->|correos publicados| D["Patrón nombre.apellido"]
    B --> E["Correo deducido"]
    D --> E
    E --> F["flag{correo}"]
    style F fill:#d4edda,stroke:#28a745
```

---

## 7. Qué debes entregar

1. Una ficha de razonamiento **por cada uno de los 9 retos** (4 guiados + 5 autónomos), en el
   [cuaderno de fichas](./UD02_FR01.md).
   - Para los 4 guiados basta un resumen breve del concepto aprendido.
   - Para los 5 autónomos, la ficha completa es lo que se evalúa.
2. Un **documento en formato `.md`** con todas las fichas, subido a Moodle por el documentalista.
3. Opcional y valorado: una reflexión final de 5-10 líneas sobre *en qué momento la IA te ayudó a
   entender algo* y *si te dio alguna respuesta incorrecta que supiste detectar*.

---

## Anexo A — Rúbrica de evaluación por comprensión

| Criterio | Franja alta (Excelente, Sobresaliente) | Franja media (Notable, Bien, Aprobado) | Franja baja (Insuficiente, Muy insuficiente) |
|---|---|---|---|
| **Identificación del concepto** (25 %) | Nombra la técnica con precisión y la relaciona con otros retos y con la fase de reconocimiento | Identifica la técnica principal | No reconoce de qué trata el reto |
| **Justificación del procedimiento** (35 %) | Explica el porqué de *cada* paso y detalle (qué campo, qué filtro, por qué ese orden) | Explica los pasos principales | Solo ejecuta comandos sin justificar |
| **Uso reflexivo de la IA** (20 %) | Sus preguntas buscan entender; detecta errores de la IA | Usa la IA para apoyarse y entender | Copia respuestas de la IA sin entenderlas |
| **Resultado técnico** (10 %) | Flag correcta y en el formato pedido | Flag correcta con fallo menor de formato | Flag incorrecta |
| **Expresión y rigor** (10 %) | Vocabulario técnico correcto y claro | Se entiende con imprecisiones menores | Vocabulario incorrecto o confuso |

> Se puede sacar buena nota aunque una flag salga mal, si el razonamiento es correcto. Y se puede
> suspender con todas las flags correctas, si no se sabe explicar por qué.

---

## Anexo B — Preparación del entorno y comandos de referencia

Todo se resuelve con herramientas que ya tiene Kali. En WSL (Ubuntu) puedes instalarlas con
`sudo apt install libimage-exiftool-perl jq git unzip`.

| Necesitas | Comando de Kali | Alternativa |
|---|---|---|
| Buscar texto | `grep`, `grep -E`, `grep -i` | El buscador del editor de texto |
| Formato real | `file`, `od -A x -t x1z`, `hexdump -C` | CyberChef → *Detect File Type* |
| Metadatos | `exiftool archivo` | CyberChef → *Extract EXIF* (solo imágenes) |
| JSON | `jq` | Abrir el JSON en Firefox (vista JSON) |
| Git | `git clone`, `git log`, `git log -p`, `git show` | — |
| ZIP | `unzip -l` (listar), `unzip -p` (mostrar) | Cambiar la extensión a `.zip` |

### Chuleta (entiéndela, no la copies a ciegas)

```bash
grep -i "texto" archivo                 # buscar sin distinguir mayúsculas
grep -E "expresión|regular" archivo     # varias alternativas
file archivo                            # formato según el número mágico
head -c 8 archivo | od -A x -t x1z      # primeros 8 bytes en hexadecimal
exiftool archivo                        # todos los metadatos
jq '.' archivo.json                     # mostrar un JSON con formato
jq -r '.[].campo' archivo.json          # un campo de cada elemento de una lista
jq -r 'select(.org=="X") | .ip_str'     # filtrar líneas JSON por un campo
sort -u                                 # ordenar y quitar duplicados
git clone repo.bundle carpeta           # recuperar un repositorio desde un bundle
git log --oneline                       # lista de commits
git log -p                              # cambios de cada commit
```
