# Changelog

Todas las versiones de la skill `/analisis`. Cada una se publica también como release en GitHub.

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
