# Changelog

Todas las versiones de la skill `/analisis`. Cada una se publica también como release en GitHub.

## [1.1.0] — 2026-12-02

### Soporte para Google Antigravity (multi-agente)
- La misma carpeta `analisis/` ahora funciona de forma nativa tanto en **Claude Code** como en **Google Antigravity** (y agentes compatibles con `~/.agents/skills/`).
- Despacho de subagentes adaptado por plataforma: `Agent`/`Task` (modelo intermedio) + `SendMessage` en Claude Code; `invoke_subagent` con `TypeName: "self"` (con acceso a `search_web` y `write_file`), `Model: "flash"`, `Workspace: "inherit"` y `send_message` en Antigravity.
- Invocación flexible: funciona con `$ARGUMENTS` en Claude Code y con el texto directo del mensaje en Antigravity.
- `kickoff` genera `CLAUDE.md` en Claude Code, `AGENTS.md` en Antigravity, o ambos si trabajas en los dos entornos.
- Paso 0.6 ampliado para revisar las skills internas de Antigravity (`antigravity-guide`, `agy-customizations`, `plugin`, `mcp-app-development`) cuando la idea extiende la plataforma.
- Seguimiento visual opcional en plataformas con artefactos o UI interactiva (diagramas de arquitectura o mockups bajo demanda).
- `README.md` actualizado con instalación guiada para Claude Code, Antigravity o ambos a la vez.

### Correcciones
- **Transición modo rápido → análisis completo:** al escalar a análisis completo ahora se lanza `Valor` primero y se actualiza la oleada 2 completa (relanzando `Viabilidad` con los hallazgos de `Investigador` y `Valor` junto a `Arquitecto` y `Abogado del diablo`).
- **Abogado del diablo en paralelo:** se reemplazó la regla incompatible *"No repitas los datos de Viabilidad"* por una división clara de foco respecto de `Viabilidad`.
- **Tipo de proyecto consistente:** se añadió `Tipo de proyecto` (`uso personal | open source | producto comercial | aprender/portfolio`) en `brief.md` para que todos los especialistas evalúen licencias, valor y economía bajo la misma premisa.
- **Protección de repositorios Git:** la skill crea automáticamente `.analisis/.gitignore` con `*` y `kickoff` agrega `.analisis/` al `.gitignore` del proyecto.
- **Longitud y confianza en la síntesis:** se ajustó el rango objetivo a 400–650 palabras y se definió cómo reflejar explícitamente una baja confianza cuando faltan búsquedas verificadas.
- Corregida la redacción del encabezado en Paso 3 de `SKILL.md`.

### Mejoras
- **Verificación real de fuentes:** cada informe de detalle debe incluir al final una sección `## Fuentes consultadas` con las URLs reales visitadas.
- **Soporte *brownfield*:** si el directorio actual ya contiene código fuente y la idea extiende ese proyecto, el Paso 0 registra `Contexto del repo actual` en `brief.md` para que Investigador, Viabilidad y Arquitecto trabajen sobre el stack existente.
- **Checklist para proyectos con IA/LLMs:** `Viabilidad` y `Arquitecto` evalúan explícitamente costos variables por usuario (tokens/inferencia), latencia, precisión mínima aceptable y estrategia de evaluación (*evals*) o respaldo determinista.
- **Matiz para aprendizaje/portfolio:** si ya existe una alternativa pero el objetivo es aprender, el veredicto recomienda qué usar hoy y en qué enfocar el MVP formativo.
- **Verificación de runtimes en `kickoff`:** comprueba que las herramientas (`node`, `python`, `uv`, etc.) estén disponibles antes de inicializar el esqueleto del proyecto.

## [1.0.2] — 2026-11-27

### Instalación a prueba de todo
- Antes de cambiar algo, Claude pregunta "¿Quieres que lo haga por ti?" y actúa solo con un sí explícito. Informa cada paso y su resultado.
- Ya no hace falta Git: si no está, Claude descarga el ZIP con las herramientas que ya trae el sistema, sin instalar nada.
- Si Claude no puede escribir archivos (por ejemplo, en el chat web), ofrece controlar la computadora con permiso o da una guía manual paso a paso.
- Se detiene ante permisos de administrador o contraseñas.
- La skill no cambia.

## [1.0.1] — 2026-11-27

### Cambios
- El repositorio pasó a llamarse `Adraff/analisis` (antes `Adraff/skill-analisis`). Se actualizaron los links del README y las instrucciones de instalación. Los links anteriores redirigen al nuevo.
- La skill no cambia.

## [1.0.0] — 2026-11-27

Primera versión pública.

### Funcionalidades
- `/analisis <idea>`: análisis completo con 5 especialistas en dos etapas (Investigador y Valor; después Viabilidad, Arquitecto y Abogado del diablo) y una síntesis final.
- `/analisis rapido <idea>`: solo Investigador y Viabilidad, 2 agentes en lugar de 5, con menos de la mitad del costo. Puede ampliarse después al análisis completo reutilizando lo ya hecho.
- Seguimiento en el chat: profundizar en un tema, cambiar un supuesto (solo se vuelven a ejecutar los agentes afectados) y `kickoff`, que genera `CLAUDE.md`, decisiones de arquitectura (ADR), `BACKLOG.md` y, si el usuario lo confirma, el esqueleto del proyecto.

### Calidad del análisis
- Búsqueda web obligatoria con mínimos por especialista: Investigador 6, Valor 3, Viabilidad 3, Arquitecto 3 y Abogado del diablo 2. Cada uno informa cuántas hizo; si queda por debajo, se le pide completarlas una vez y, si no puede, su aporte cuenta como supuesto y baja la confianza.
- Toda afirmación sobre el mundo real lleva link o se marca como supuesto.
- Si la idea extiende una plataforma (Claude Code, VS Code, Chrome…), se revisan primero su documentación oficial actual y las herramientas disponibles en la sesión. Afirmar que algo "no se puede" exige una fuente oficial vigente.
- Se revisan las referencias que aporte el usuario (links, repositorios, videos por su transcripción).
- El Abogado del diablo hace un pre-mortem para contrarrestar el optimismo de los demás especialistas.

### Respuesta
- Silencio durante el trabajo: no se narran los pasos, los agentes ni las búsquedas. Solo se muestra el resultado.
- Una respuesta escrita para una persona: empieza por el veredicto, usa lenguaje simple y no tiene jerga del proceso, títulos decorativos ni puntajes crípticos. Entre 300 y 500 palabras, pensada para resolver casi todas las dudas en la primera lectura.
- Secciones: ¿Ya existe algo así? · Cómo lo haría · Qué tan difícil y caro es · Qué podría salir mal · Primera versión · Por dónde empezar.

### Costo
- Cada especialista guarda su informe completo en `.analisis/<proyecto>/` y devuelve solo un resumen corto; el detalle se lee solo si el usuario lo pide.
- Los subagentes usan un modelo intermedio cuando la herramienta permite elegirlo.
- La skill no usa datos ni preferencias del usuario: es genérica y sirve para cualquier persona.
