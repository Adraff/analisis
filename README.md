# /analisis — de idea a plan en minutos

Skill para **Claude Code** que convierte una idea de software en un análisis claro: si se puede hacer, si conviene, si ya existe algo parecido, cómo construirlo, qué puede salir mal y por dónde empezar.

```
/analisis quiero un software para recortar imágenes y dejarlas todas del mismo tamaño
```

Tú solo describes la idea. La skill investiga en internet con varios agentes especialistas en paralelo y te devuelve **una sola respuesta**, escrita para leerla de un vistazo y sin pasos intermedios.

---

## Instalación rápida

Pega esto en el chat de Claude Code:

> Instala la skill de este repositorio: https://github.com/Adraff/analisis

Claude sigue las instrucciones de la sección de abajo.

---

## Instrucciones de instalación (para Claude)

> Claude: sigue estos pasos al pie de la letra cuando el usuario te pida instalar esta skill. La persona que la instala puede no saber nada técnico: háblale simple y no le pidas que haga nada que puedas hacer tú.

**Requisitos:** Claude Code (CLI, app de escritorio o extensión de IDE) con acceso a la búsqueda web. La skill usa subagentes (herramienta Agent/Task) si están disponibles y, si no, ejecuta los roles uno por uno. No hacen falta Git, Node ni ningún otro programa. No funciona en el chat web de claude.ai, porque necesita escribir archivos y lanzar subagentes.

### Reglas durante toda la instalación
- **Nunca actúes a ciegas.** Primero revisa qué tienes disponible. Antes de cambiar algo, di en una frase qué vas a hacer y pregunta: **"¿Quieres que lo haga por ti?"**. Actúa solo con un sí explícito.
- **No instales programas** (Git incluido): esta skill no los necesita. Si un camino exige instalar algo o cambiar configuraciones del sistema, pide confirmación aparte o prefiere otro camino.
- **Si un paso pide permisos de administrador o una contraseña, detente** y pídele al usuario que lo haga él. Nunca escribas contraseñas.
- **Informa cada paso y su resultado** en una línea.
- **Terminas cuando** el usuario confirma que `/analisis` funciona, o cuando le explicas en lenguaje simple qué falló y qué falta.

### Si no puedes escribir archivos en la carpeta del usuario
Por ejemplo, en el chat web de claude.ai:
- Si tienes herramientas para controlar la computadora (*computer use*, por ejemplo `mcp__computer-use__*`), pregunta: *"No puedo instalarla directamente desde aquí. ¿Quieres que lo haga por ti controlando tu computadora? Te cuento cada paso."* Con su sí, haz los pasos de abajo usando las apps del equipo (navegador para descargar el ZIP, explorador de archivos para descomprimir y copiar). Antes de cada acción, toma una captura para confirmar que estás donde corresponde, y detente ante cualquier pedido de permisos o contraseña.
- Si no tienes esas herramientas, explícale que necesita Claude Code y dale los pasos de abajo como guía manual, de a uno: descargar el ZIP, descomprimirlo y copiar la carpeta `analisis` a `~/.claude/skills/` (en Windows, `%USERPROFILE%\.claude\skills\`).

### Pasos de instalación
Con el sí del usuario a "¿Quieres que lo haga por ti? Voy a descargar la skill y copiarla en tu carpeta de skills de Claude":

1. **Descarga el repositorio** en una carpeta temporal (no dentro del proyecto del usuario). Si `git` está disponible:
   ```bash
   git clone --depth 1 https://github.com/Adraff/analisis.git <carpeta-temporal>/analisis
   ```
   Si no está, no lo instales: descarga y descomprime el ZIP `https://github.com/Adraff/analisis/archive/refs/heads/main.zip`. En Windows: `Invoke-WebRequest <url> -OutFile <zip>` y luego `Expand-Archive`. En macOS y Linux: `curl -L -o <zip> <url>` y luego `unzip`.

2. **Elige dónde instalarla.** Por defecto, para el usuario (en todos sus proyectos):
   - macOS / Linux: `~/.claude/skills/analisis/`
   - Windows: `%USERPROFILE%\.claude\skills\analisis\`

   Solo si el usuario la pide para un único proyecto: `<proyecto>/.claude/skills/analisis/`.

3. **Copia la carpeta `analisis/`** del repositorio a ese destino. Copia solo esa carpeta; el README, el CHANGELOG y la licencia no hacen falta. Si el destino ya existe, es una actualización: reemplaza su contenido.

4. **Verifica** que el destino tenga exactamente estos archivos:
   ```
   analisis/SKILL.md
   analisis/references/investigador.md
   analisis/references/valor.md
   analisis/references/viabilidad.md
   analisis/references/arquitecto.md
   analisis/references/abogado-del-diablo.md
   analisis/references/sintesis.md
   analisis/references/kickoff.md
   ```

5. **Borra la carpeta temporal** del paso 1.

6. **Avisa al usuario** que ya puede usarla con `/analisis <idea>`. Si `/analisis` no aparece, debe abrir una sesión nueva de Claude Code para que se cargue la skill.

No modifiques los archivos de la skill durante la instalación.

---

## Qué recibes

Una respuesta de entre 300 y 500 palabras, en lenguaje simple:

- **Veredicto en una frase:** se puede y conviene, se puede con cambios, o no conviene (y qué usar en su lugar).
- **¿Ya existe algo así?** Alternativas y proyectos de código abierto con link, y en qué se quedan cortos.
- **Cómo lo haría:** qué tipo de aplicación sería, qué tecnología usar, qué piezas existentes ahorran trabajo y qué es lo más difícil.
- **Qué tan difícil y caro es:** la dificultad, el tiempo para una primera versión, el costo de mantenerla y los temas legales o de licencias.
- **Qué podría salir mal** y cómo evitarlo.
- **Primera versión:** qué incluye y qué dejar para después.
- **Por dónde empezar:** 3 acciones concretas.

Si quieres más detalle sobre algo, pregúntalo en el chat ("¿por qué esa tecnología?", "profundiza en los riesgos"). Para cambiar un supuesto, prueba con "¿y si fuera una app web?", y para dejar el proyecto armado y listo para programar, pide `kickoff`.

### Modo rápido

```
/analisis rapido <idea>
```

Usa 2 agentes en lugar de 5, con menos de la mitad del costo. Responde solo si ya existe algo, si se puede y cuánto cuesta. Sirve para descartar ideas rápido. Después puedes pedir el análisis completo y solo se ejecutan los agentes que faltan.

---

## Cómo funciona

| Etapa | Especialista | Pregunta |
|---|---|---|
| 1 | Investigador | ¿Ya existe? ¿Qué puedo reutilizar? |
| 1 | Valor y usuario | ¿Alguien lo necesita? ¿Qué lo diferencia? |
| 2 | Viabilidad | ¿Se puede, con las limitaciones técnicas, económicas, legales y de tiempo? |
| 2 | Arquitecto | ¿Cuál es la forma más simple y probada de construirlo? |
| 2 | Abogado del diablo | Si en 6 meses fracasó, ¿por qué fue? |
| — | Síntesis | Resuelve las contradicciones y escribe la respuesta |

- **Búsqueda web obligatoria:** cada especialista tiene un mínimo de búsquedas y cita sus fuentes. Lo que no pudo confirmar lo marca como supuesto.
- **Plataformas actualizadas:** si la idea extiende una plataforma (Claude Code, VS Code, Chrome…), primero revisa su documentación oficial actual, para no dar por imposible algo que la versión nueva ya permite.
- **Ahorro de tokens:** cada especialista guarda su informe completo en `.analisis/<proyecto>/`, dentro del directorio donde trabajas, y solo envía un resumen corto. Ese detalle se consulta únicamente si lo pides.
- **Sin datos personales:** la skill trabaja solo con la idea y lo que digas en la conversación.

Se basa en marcos usados en consultoría: estudio de viabilidad TELOS, la decisión de construir, comprar o reutilizar, los cuatro riesgos de Product Discovery (Cagan), Jobs to be Done, pre-mortem (Klein), Architecture Decision Records e Inception Deck (ThoughtWorks).

---

## Versiones

Cada versión se publica como un [release](https://github.com/Adraff/analisis/releases) con la lista de cambios. El historial completo está en [CHANGELOG.md](CHANGELOG.md). Para actualizar, vuelve a pedirle a Claude que instale la skill desde este repositorio.

## Licencia

[MIT](LICENSE)
