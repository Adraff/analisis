---
name: analisis
description: Convierte una idea de proyecto de software en un plan concreto y conciso usando agentes especialistas en paralelo (investigación de lo que ya existe, valor, viabilidad TELOS, arquitectura, pre-mortem) y una síntesis con veredicto, stack recomendado y MVP. Usar cuando el usuario invoque /analisis o diga cosas como "quiero hacer un software que...", "¿es viable hacer...?", "¿ya existe algo que...?", "ayúdame a arrancar este proyecto". Con "/analisis rapido <idea>" usa solo 2 agentes, más barato.
argument-hint: "[rapido] <idea del proyecto>"
---

# Análisis de proyecto

Convierte una idea en una decisión y un plan en pocos minutos. El usuario solo describe la idea; tú defines todo lo demás.

Idea recibida: $ARGUMENTS

## Principios (no negociables)

1. **Silencio durante el trabajo.** Lo único que el usuario lee es el resultado final (ver `references/sintesis.md`). No narres el proceso: no anuncies que lanzas agentes, que llegó un informe, cuántas búsquedas hizo un agente, qué falta ni qué viene después. Si la plataforma te obliga a responder mientras esperas a los agentes, no escribas nada o, como máximo, `Analizando…`. Nunca muestres los informes de los agentes.
2. **Ahorro de tokens.** Los agentes escriben su detalle en archivos y te devuelven solo un resumen corto. Tú trabajas con los resúmenes; abres un archivo de detalle solo si el usuario pide profundizar.
3. **Sin datos del usuario.** No uses memoria, perfil ni preferencias del usuario. Solo la idea y lo que él diga en esta conversación.
4. **Evidencia.** Toda afirmación sobre el mundo real (proyectos que existen, precios, licencias, límites de APIs) lleva link o se marca `[supuesto]`.
5. **Idioma.** Responde en el idioma en que el usuario escribió la idea.

## Paso 0 — Brief (sin agentes)

1. Si `$ARGUMENTS` está vacío, pide la idea en una línea y detente.
2. Si empieza con `rapido` o `rápido`, activa el **modo rápido** (ver abajo) y quita esa palabra de la idea.
3. Redacta un brief interpretando la idea. Rellena lo que falte con el supuesto más razonable para un proyecto típico de ese tipo; NO interrogues al usuario.
   - Solo si la idea es tan ambigua que dos interpretaciones darían proyectos totalmente distintos, haz **una** pregunta (máximo 3 opciones) y espera.
4. **Detecta si es un proyecto nuevo o una ampliación (*brownfield*):** si el directorio actual ya contiene código fuente relevante y el usuario hace referencia a su proyecto actual ("agregarle a mi app", "en este repo"), inspecciona brevemente su stack y estructura (por ejemplo `package.json`, `pyproject.toml` o árbol principal) y resúmelo en `Contexto del repo actual`. Si es una idea nueva independiente, pon `"ninguno"`.
5. Crea la carpeta de trabajo `.analisis/<slug>/` en el directorio actual (`<slug>` = 2-4 palabras en kebab-case). Si no existe `.analisis/.gitignore`, créalo con `*` para evitar que estos borradores se suban por accidente a un repositorio Git. Guarda `brief.md` con este formato:

```markdown
# <Nombre tentativo>
Idea original: <texto literal del usuario>
Tipo de proyecto: <uso personal | open source | producto comercial | aprender/portfolio> [supuesto si no se indicó]
Problema: <1 frase>
Usuario objetivo: <1 frase>
Funcionalidad núcleo: <3-5 viñetas>
Éxito = <1 frase medible>
Supuestos: <viñetas; cada una marcada [supuesto]>
Referencias del usuario: <links, videos o documentos que el usuario mencionó, o "ninguna">
Plataforma base: <plataforma que el proyecto extiende (Claude Code, VS Code, Chrome, Figma, Discord, etc.), o "ninguna">
Capacidades de la plataforma: <ver punto 6, o "no aplica">
Contexto del repo actual: <stack y estructura breve si extiende el proyecto actual, o "ninguno">
```

6. **Si el proyecto extiende una plataforma**, sobre todo aquella en la que estás corriendo (por ejemplo Claude Code), revisa antes de lanzar agentes **tus propias herramientas y skills disponibles**: su documentación, sus tipos y sus guías de extensión (plugins, mods, hooks, extensiones). Los subagentes no ven lo que tú tienes cargado y la web suele ir atrasada respecto de la versión actual. Anota en "Capacidades de la plataforma" lo relevante, con una línea cada cosa y su fuente (por ejemplo: "los mods pueden reescribir el prompt al enviarlo — skill plugin-authoring").
7. **Si el usuario dio referencias** (links, videos, repositorios), revísalas tú o pásalas a los agentes que corresponda. Un video se lee por su transcripción, solo en el tramo que el usuario indicó.

No muestres el brief al usuario; sus supuestos aparecerán al final en la síntesis.

## Paso 1 — Agentes en dos oleadas

Lanza cada agente con la herramienta de subagentes (Agent/Task), tipo de propósito general. Si la herramienta permite elegir modelo, usa uno intermedio (p. ej. Sonnet) para ahorrar costo. Lanza en **paralelo** los agentes de una misma oleada (en un solo mensaje).

Prompt para cada agente (sustituye los valores entre `<>`; `<base>` es el directorio base de esta skill):

```
Eres el agente <ROL> de un análisis de proyecto.
1. Lee tus instrucciones: <base>/references/<archivo>.md
2. Lee el brief: <ruta>/.analisis/<slug>/brief.md
<solo oleada 2:> 3. Hallazgos de la oleada 1 (resúmenes):
<pegar resúmenes de investigador y valor>
   El detalle completo está en <ruta>/.analisis/<slug>/investigador.md y valor.md si lo necesitas.
Escribe tu informe completo en <ruta>/.analisis/<slug>/<archivo>.md (incluye al final una sección "## Fuentes consultadas" con las URLs reales que visitaste).
Tu respuesta final debe ser SOLO el bloque RESUMEN en el formato exacto de tus instrucciones. Nada más.
```

| Oleada | Agente | Archivo de instrucciones |
|---|---|---|
| 1 | Investigador (¿ya existe? ¿qué reutilizo?) | `references/investigador.md` |
| 1 | Valor y usuario (¿alguien lo necesita?) | `references/valor.md` |
| 2 | Viabilidad TELOS (¿se puede?) | `references/viabilidad.md` |
| 2 | Arquitecto (¿cómo?) | `references/arquitecto.md` |
| 2 | Abogado del diablo (¿por qué fallará?) | `references/abogado-del-diablo.md` |

La oleada 2 empieza cuando termina la 1, porque el Arquitecto y Viabilidad deben construir sobre lo que encontró el Investigador en vez de reinventarlo.

**Control de búsqueda y fuentes:** cada RESUMEN termina con `Búsquedas: <n>`, y el informe de detalle incluye `## Fuentes consultadas` con las URLs reales verificadas. Los mínimos son Investigador 6, Valor 3, Viabilidad 3, Arquitecto 3 y Abogado del diablo 2. Si un agente quedó por debajo de su mínimo (o reporta búsquedas pero no cita links verificables en su resumen cuando corresponde):
- Si puedes continuar a ese mismo agente (por ejemplo con SendMessage), pídele **una vez** que complete las búsquedas que faltan, actualice las fuentes y te devuelva el RESUMEN corregido. No lances un agente nuevo para esto.
- Si no puedes, o si sigue por debajo del mínimo, trata todo su resumen como `[supuesto]` y baja la confianza del veredicto (reflejándolo en la síntesis).

**Si no tienes herramienta de subagentes:** ejecuta tú mismo cada rol en orden, leyendo su archivo de instrucciones, y guarda solo el RESUMEN de cada uno (sin informe de detalle).

### Modo rápido (`/analisis rapido <idea>`)

Para descartar o confirmar ideas en poco tiempo y por menos de la mitad de los tokens: **2 agentes en vez de 5**. Úsalo cuando la pregunta sea "¿vale la pena?" y no "¿cómo lo construyo?".

Una sola oleada en paralelo: **Investigador** + **Viabilidad**; se omiten Valor, Arquitecto y Abogado del diablo. No se crean más archivos que el brief y los dos informes. A Viabilidad indícale en el prompt: "Modo rápido: no hay hallazgos del Investigador; haz tu propia búsqueda breve si la necesitas." En la síntesis, las secciones sin datos se omiten y al final se ofrece "análisis completo".

Si el usuario después pide **"análisis completo"**: reutiliza el brief y el informe del Investigador, lanza primero **Valor** (lo que faltó de la oleada 1) y después ejecuta la **oleada 2 completa** (relanzando **Viabilidad** ya con los hallazgos de Investigador y Valor + **Arquitecto** + **Abogado del diablo**) para que todos los resultados sean coherentes entre sí.

## Paso 2 — Síntesis (la haces tú)

Lee `references/sintesis.md` y sigue sus reglas: resuelve las contradicciones entre agentes, decide el veredicto y muestra **solo** la síntesis en el formato indicado. Guarda también una copia en `.analisis/<slug>/sintesis.md`.

## Paso 3 — Seguimiento (bajo demanda)

Las respuestas de seguimiento usan el mismo estilo que la síntesis: directas, en lenguaje simple y sin narrar el proceso. Después de la síntesis el usuario puede:

- **Profundizar en un tema** ("profundiza en los riesgos", "¿por qué esa tecnología?"): abre solo el archivo de detalle relevante y responde de forma breve. Lanza un agente nuevo solo si el detalle no alcanza.
- **Cambiar un supuesto** ("¿y si fuera web en vez de escritorio?"): actualiza el brief y vuelve a lanzar solo los agentes afectados (normalmente Arquitecto + Viabilidad, y Abogado del diablo si cambia el riesgo). Después rehace la síntesis.
- **Arrancar el proyecto** ("kickoff", "arranquemos"): sigue `references/kickoff.md`.

Si el usuario vuelve a un análisis previo, busca primero `.analisis/<slug>/` y reutiliza lo que ya exista.
