# Asset Up

![Asset Up](../assets/banner.png)

[English](../README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · **Español** · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md)

Asset Up es una habilidad en Markdown para agentes de programación de videojuegos. Describe con tus palabras qué falla, desde un bosque sin profundidad hasta un golpe que apenas se siente. El agente identifica los recursos de la escena, planifica los cambios y comprueba el resultado en el juego.

[23 procesos](../skills/asset-up/references/pipelines.md) · [470 entradas de glosario](../skills/asset-up/references/terms.md) · [Buscar por síntoma](../skills/asset-up/references/symptoms.md) · [Guía de ejecución](../skills/asset-up/references/run.md)

## Prueba con esta petición

> Usa asset-up para dar profundidad al bosque de mi juego de plataformas 2D. Conserva las colisiones y la paleta de píxeles. Quiero elegir la dirección artística antes de que edites nada.

El [proceso de escenarios 2D](../skills/asset-up/references/pipelines/tile.md) incluye contraste y profundidad (`tile-4`), paralaje (`tile-5`) y oclusión en primer plano (`tile-6`). Una vez elegida la dirección artística, el agente puede comprobar si los enemigos y las zonas de aterrizaje siguen visibles al mover la cámara.

## Instalación en un proyecto

Copia la carpeta [`skills/asset-up/`](../skills/asset-up/) completa en el directorio de habilidades de tu agente. La ruta indicada en la tabla debe contener directamente `SKILL.md` y `references/`. No hace falta ejecutar scripts ni instalar paquetes para cargar la habilidad.

| Agente | Carpeta del proyecto | Cómo empezar |
|---|---|---|
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/asset-up/` | `$asset-up` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/asset-up/` | `/asset-up` |
| [Cursor](https://cursor.com/docs/context/skills) | `.agents/skills/asset-up/` | Escribe `/` y elige `asset-up` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.agents/skills/asset-up/` | Pide a Gemini que use `asset-up` |
| [Antigravity](https://antigravity.google/docs/skills/) | `.agents/skills/asset-up/` | `/asset-up` |

Codex, la ventana de agentes de Cursor, Gemini CLI y Antigravity pueden compartir una copia. Claude Code usa otra ruta. A otros agentes con acceso a archivos puedes indicarles la ruta de [SKILL.md](../skills/asset-up/SKILL.md) junto con la tarea.

### Comprueba la instalación

> Usa asset-up para consultar `prop-4`. Indica las técnicas y el criterio de aceptación sin modificar archivos.

La respuesta debe incluir **Bevel**, **Weighted Normals** y la estabilidad de los reflejos al girar el objeto. Si no encuentra [esta etapa](../skills/asset-up/references/pipelines/prop.md), comprueba que la carpeta no esté duplicada como `asset-up/asset-up/`.

## Elige cómo trabajar

- **Proceso completo** — «Usa asset-up para mejorar la espada. Revisa la silueta, los biseles y los materiales cuando el personaje la empuña».
- **Solo planificación** — «Planifica la iluminación del mercado nocturno. Enumera los cambios y las comprobaciones sin editar archivos».
- **Elegir primero** — «Propón dos efectos para el hechizo y compara su aspecto y su coste de rendimiento. Espera a que elija».

## Resultados

El agente consulta las páginas pertinentes, registra los identificadores de las etapas y añade pasos cuando hace falta. El informe distingue los cambios verificados, los elementos conservados o excluidos y las comprobaciones pendientes. Ejecutar la escena o medir el tiempo por fotograma requiere acceso a las herramientas del juego.
