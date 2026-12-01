# UD02 · Descubrimiento · Técnicas y herramientas para recopilar información

**Unidad didáctica 2 — Recopilación de información o *footprinting***
**Curso de Especialización en Ciberseguridad**

**Briefing:** el reconocimiento DNS de *Drupalia, S. L.* ha revelado su mapa de servidores. Ahora hay que averiguar todo lo que la empresa expone sin saberlo: lo que dice su web, lo que indexan los buscadores, lo que esconden sus documentos, quiénes son sus empleados y qué se ha filtrado. El jefe de proyecto os pide la **caja de herramientas** que vais a usar en el laboratorio 2.


## Bloque A · *Whois* y consultas DNS básicas (apartados 2.3, 2.3.1 y 2.3.2)

1. ¿Qué información se busca en el reconocimiento DNS? ¿Por qué el libro dice que se puede hacer
   «en su mayor parte» de forma pasiva?
2. ¿Qué es el protocolo ***whois*** (RFC 3912)? Explica el papel del **registrante**, el
   **registrador**, el **operador de registro** y la **ICANN**.
3. ¿Qué significan los estados `clientTransferProhibited` o `serverDeleteProhibited`? ¿Por qué no
   funciona `whois` con los dominios `.es` y qué alternativa hay?
4. Para cada tipo de registro (**A, AAAA, NS, MX, SOA, CNAME, TXT, SRV, PTR**) escribe qué
   contiene y qué información útil da a un auditor.
5. ¿Qué hacen las opciones `-t` y `-a` del comando `host`? ¿Y `@servidor`, `+short` y `-x` en
   `dig`?

> **Prompt sugerido:** «Explícame qué es un registro MX y qué significa el número de prioridad.
> Después ponme una salida de `dig` inventada con tres servidores MX y pregúntame cuál recibe el
> correo primero».

### Bloque B · Subdominios: fuerza bruta y certificados (apartados 2.3.3 y 2.3.4)

1. ¿Por qué muchos subdominios **no aparecen** en los registros DNS públicos? ¿En qué consiste el
   ***DNS brutting***?
2. Compara **dnsrecon, dnsenum, dnsdict6, dnsmap, dnswalk, fierce** y **knockpy**: lenguaje y
   para qué destaca cada una. ¿Por qué dnsdict6 usa IPv6?
3. ¿Cuál es la **limitación principal** de la fuerza bruta? ¿Qué subdominios nunca encontrará?
4. ¿Qué es el protocolo **Certificate Transparency** y por qué permite descubrir subdominios?
5. ¿Qué hacen las opciones `-m` y `-u` de **ct-exposer**? ¿Por qué los dominios *with no DNS
   record* son los más interesantes?

> **Prompt sugerido:** «¿Qué diferencia hay entre descubrir subdominios por fuerza bruta y por
> Certificate Transparency? ¿Cuál deja huella en los servidores del objetivo y cuál no?».
> Comprueba la respuesta con lo que dice el libro sobre técnicas pasivas.

### Bloque C · Transferencias de zona, *cache snooping* e inversa (apartados 2.3.5 a 2.3.11)

1. ¿Qué es una **transferencia de zona**? Diferencia entre **AXFR** e **IXFR**.
2. ¿Qué configuración errónea permite a cualquiera pedir la transferencia? Explica qué hace la
   directiva `allow-transfer` en el `named.conf` de BIND.
3. ¿Por qué el libro insiste en probar la transferencia con **todos** los servidores de nombres
   del dominio? ¿Qué es `zonetransfer.me` y quién lo creó?
4. ¿Qué es el ***DNS cache snooping*** y para qué serviría en una campaña de ingeniería social?
5. ¿Qué es la **búsqueda inversa** de direcciones IP y el registro **PTR**? ¿Qué es el ***shared
   hosting*** y por qué supone un riesgo?
6. ¿Qué aportan **Sublist3r, Spiderfoot** y **dnsdumpster.com**? ¿Qué modo de Spiderfoot es el
   más silencioso?

> **Prompt sugerido:** «Te pego un fragmento de `named.conf` [copia el del libro]. Explícame
> línea a línea qué hace y qué pasaría si `allow-transfer` dijera `any`».

### Glosario de la sesión

| Término | Definición con tus palabras | Ejemplo |
|---|---|---|
| *Whois* | | |
| Registrante / registrador | | |
| Registro MX | | |
| Registro TXT (SPF) | | |
| *DNS brutting* | | |
| Certificate Transparency | | |
| AXFR / IXFR | | |
| `allow-transfer` | | |
| *DNS cache snooping* | | |
| Registro PTR / *shared hosting* | | |

---


## Autoevaluación al final de cada sesión

Marca del 1 al 4 cuánto dominas cada idea (1 = nada, 4 = podría explicarla a otra persona).

| Idea | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Puedo explicar con un ejemplo los conceptos de mi bloque | ☐ | ☐ | ☐ | ☐ |
| He entendido los bloques que me han explicado mis compañeros | ☐ | ☐ | ☐ | ☐ |
| He comprobado en los apuntes lo que me dijo la IA | ☐ | ☐ | ☐ | ☐ |

