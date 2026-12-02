# Kickoff (solo cuando el usuario lo pide)

Convierte el análisis en un proyecto listo para empezar a programar. Usa los archivos de `.analisis/<slug>/` como fuente.

## Antes de crear nada

Pregunta en **una sola línea** dónde crear el proyecto. Por defecto, en una carpeta `<slug>/` dentro del directorio actual. Si la carpeta ya existe y no está vacía, no sobrescribas nada: pregunta antes.

## Qué crear

1. **Archivo de contexto del proyecto** (máximo ~60 líneas): qué es el proyecto (en 2 frases), el stack, la arquitectura (de 3 a 5 líneas), las decisiones clave, qué queda fuera del MVP y los comandos de build y test cuando se conozcan. Así cualquier sesión futura arranca con el contexto cargado:
   - En **Claude Code:** crea `CLAUDE.md`.
   - En **Google Antigravity** (u otros agentes compatibles con el estándar): crea `AGENTS.md`.
   - Si el usuario trabaja con ambos entornos, crea `AGENTS.md` y replica o enlaza el contexto en `CLAUDE.md`.
2. **`docs/decisiones/ADR-00N-<titulo>.md`:** un archivo por cada decisión del Arquitecto, con el formato *Contexto · Decisión · Alternativas descartadas · Consecuencias*.
3. **`BACKLOG.md`:** las tareas del MVP ordenadas, cada una con una casilla `- [ ]` y un tamaño (S/M/L). La primera tarea es validar el supuesto más peligroso. Agrupa las tareas en hitos: *Hito 0: validar* → *Hito 1: núcleo* → *Hito 2: MVP usable*.
4. **`.gitignore`:** si creas o actualizas `.gitignore` en el proyecto, asegúrate de incluir `.analisis/` para no subir borradores de análisis al repositorio.
5. **El esqueleto del proyecto**, solo si el usuario confirma: comprueba primero que el runtime necesario esté instalado (por ejemplo `node`, `python`, `uv`) y, si lo está, inicializa el stack elegido con su herramienta oficial (por ejemplo `npm create vite@latest`) en lugar de escribir el boilerplate a mano. Instala únicamente las librerías clave del análisis. Si falta el runtime, avísalo en una línea sin instalar programas sin permiso.

## Al terminar

Muestra solo la lista de archivos creados (una línea cada uno) y la primera tarea del backlog. No repitas el contenido de los archivos.
