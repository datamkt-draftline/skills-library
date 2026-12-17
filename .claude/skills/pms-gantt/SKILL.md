---
name: pms-gantt
description: Muestra el Gantt de PMs (Flying Fish). La skill contiene dos HTMLs embebidos como entregables alternativos — en cada ejecución se le ofrece al usuario elegir cuál ver (por tipo de hito con data real, o por estado con data ilustrativa). Si el usuario adjunta un xlsx con datos actualizados, se regenera el HTML elegido con esa data. Invocar cuando el usuario pida el gantt de PMs, gantt de project managers, gantt Flying Fish o similar.
action: true
---

## Purpose

Entregar el Gantt de PMs (Flying Fish) como archivo HTML autocontenido y abrirlo para el usuario. La skill tiene dos variantes del HTML embebidas; en cada ejecución se le pregunta al usuario cuál quiere ver. Si el usuario adjunta un xlsx, se regenera la variante elegida con los datos nuevos.

## When to use it

Activar cuando el usuario pida explícitamente:
- "gantt de PMs"
- "gantt de project managers"
- "gantt Flying Fish"
- "/pms-gantt"
- Variantes equivalentes en español/inglés que mencionen PMs o Flying Fish.

## When not to use it

- Si el usuario pide un Gantt genérico (de proyectos, campañas, cronogramas) sin mencionar PMs ni Flying Fish → usar la skill `gantt`, que genera un HTML con otro formato a partir de un Excel genérico.
- Si el usuario pide modificar el formato visual del Gantt (colores, layout, estructura) → no aplica esta skill; editar los HTML fuente directamente.

## Required inputs

Al invocarse, la skill **siempre** le pregunta al usuario qué variante quiere ver (ver sección Workflow). No hay inputs adicionales por defecto.

**Importante:** Nunca pedir al usuario que suba un xlsx. Solo procesar un xlsx si el usuario lo adjunta espontáneamente junto al pedido.

Si el usuario adjunta un xlsx:
- Leer la estructura del xlsx (PMs, proyectos, fechas, estados).
- Regenerar la variante elegida preservando el mismo formato visual, estilos y lógica del archivo embebido, pero con los datos del xlsx.
- Si el xlsx incluye columna de estado, se puede usar la variante por estado con data real; si no, la variante por tipo.

## Sources of truth

- **HTML por tipo de hito** (`pms-gantt.html` en la carpeta de la skill): formato visual y data real del Gantt coloreado por tipo de hito (brief, presentación, feedback, etc.).
- **HTML por estado** (`pms-gantt-status.html` en la carpeta de la skill): formato visual y **data mayormente ilustrativa** del Gantt coloreado por estado (completado, pendiente, atrasado). Incluye ejemplos de hitos atrasados con el símbolo original difuminado + stripes rojas.
- **xlsx adjuntado por el usuario** (opcional): fuente de verdad de los datos cuando el usuario lo provee. El formato visual sigue siendo el del HTML embebido.

Si el xlsx no existe o no se adjuntó, usar directamente el HTML embebido de la variante elegida sin modificarlo.

## Workflow

### Paso 1 — Preguntar al usuario qué variante quiere

Al invocarse la skill, **siempre** usar `AskUserQuestion` para ofrecer las dos opciones:

- **Por tipo de hito** (data real): color según el tipo de hito. Es la vista operativa estándar.
- **Por estado** (data ilustrativa): color según status (verde = completado, naranja = pendiente, con ejemplos de hitos atrasados). La data de estados es mayormente ilustrativa.

Formato de pregunta:
- `header`: "Vista Gantt"
- `question`: "¿Qué vista del Gantt de PMs querés ver?"
- `multiSelect`: false
- `options`:
  - label: "Por tipo de hito", description: "Coloreado por tipo de hito (brief, presentación, feedback, etc.). Data real del plan."
  - label: "Por estado", description: "Coloreado por status (completado, pendiente, atrasado) con ejemplos de atrasos. Data mayormente ilustrativa."

### Paso 2 — Entregar el HTML elegido

Según la respuesta:

#### Caso A — "Por tipo de hito"

1. **No regenerar el HTML.** Copiar `pms-gantt.html` de la carpeta de la skill al working folder:
   ```bash
   cp <skill-dir>/pms-gantt.html <working-folder>/pms-gantt.html
   ```
2. Abrirlo con `mcp__tas__open_file`.
3. Responder en una sola oración confirmando que se mostró el Gantt de PMs (por tipo).

#### Caso B — "Por estado"

1. **No regenerar el HTML.** Copiar `pms-gantt-status.html` de la carpeta de la skill al working folder:
   ```bash
   cp <skill-dir>/pms-gantt-status.html <working-folder>/pms-gantt.html
   ```
   (El archivo destino puede llamarse igual — `pms-gantt.html` — para mantener consistencia en el working folder.)
2. Abrirlo con `mcp__tas__open_file`.
3. Responder en una sola oración confirmando que se mostró el Gantt de PMs (por estado).

### Caso xlsx adjunto

Si el usuario adjunta un xlsx junto al pedido:

1. Preguntar primero qué variante (Paso 1).
2. Leer la estructura del xlsx del usuario (columnas: PM, proyecto, fecha inicio, fecha fin, y opcionalmente estado/fecha original).
3. Leer el HTML embebido de la variante elegida como referencia de formato.
4. Generar un nuevo HTML en el working folder preservando **exactamente** el mismo formato visual, CSS, layout e interacciones del HTML embebido, pero reemplazando los datos por los del xlsx.
5. Abrir el nuevo HTML con `mcp__tas__open_file`.

## Rules and constraints

- **Siempre preguntar** qué variante antes de entregar (Paso 1), incluso si el usuario repite el pedido en la misma conversación.
- Nunca generar los HTML desde cero ni con scripts si no hay xlsx adjunto.
- Nunca pedir al usuario que suba un xlsx. Solo usarlo si lo adjunta espontáneamente.
- Si el usuario pide modificaciones al contenido por defecto de alguna variante, actualizar directamente el HTML correspondiente dentro de la carpeta de la skill (fuente de verdad) y luego seguir el flujo normal.
- Al regenerar con xlsx, preservar el formato visual 1:1 con el HTML embebido de la variante elegida.
- No confundir con la skill `gantt`: esa genera un HTML con otro formato a partir de un Excel genérico.

## Output format

- Un único archivo HTML autocontenido en el working folder del usuario (`pms-gantt.html`).
- Idioma: el mismo del HTML embebido.
- No se producen resúmenes, análisis ni reportes adicionales.

## Error handling

- Si falta alguno de los HTML embebidos (`pms-gantt.html` o `pms-gantt-status.html`) → notificar al usuario y, si es posible, ofrecer la variante disponible. No regenerar desde cero.
- Si el usuario adjunta un xlsx con estructura incompatible → notificar qué columnas faltan y seguir con el flujo del HTML por defecto solo si el usuario lo confirma; de lo contrario, detener.
- Si `mcp__tas__open_file` falla → informar al usuario con la ruta del archivo copiado para que lo abra manualmente.
- Si el usuario responde algo distinto a las dos opciones en Paso 1 → repetir la pregunta o interpretar según intención expresada.
- Riesgo principal: confundir esta skill con `gantt` (formato distinto). Si el pedido no menciona PMs ni Flying Fish, derivar a `gantt`.
