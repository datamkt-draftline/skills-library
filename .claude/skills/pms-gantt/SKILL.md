---
name: pms-gantt
description: Muestra el Gantt de PMs (Flying Fish). El HTML ya está embebido dentro de la propia skill — en cada ejecución solo se copia a la carpeta de trabajo y se abre, sin regenerar el código del HTML. Si el usuario adjunta un xlsx con datos actualizados, se regenera el mismo HTML con esa data. Invocar cuando el usuario pida el gantt de PMs, gantt de project managers, gantt Flying Fish o similar.
action: true
---

## Purpose

Entregar el Gantt de PMs (Flying Fish) como archivo HTML autocontenido y abrirlo para el usuario. Por defecto usa el HTML embebido en la skill; si el usuario adjunta un xlsx con la misma estructura, regenera el mismo HTML preservando el formato visual pero actualizando los datos.

## When to use it

Activar cuando el usuario pida explícitamente:
- "gantt de PMs"
- "gantt de project managers"
- "gantt Flying Fish"
- "/pms-gantt"
- Variantes equivalentes en español/inglés que mencionen PMs o Flying Fish.

## When not to use it

- Si el usuario pide un Gantt genérico (de proyectos, campañas, cronogramas) sin mencionar PMs ni Flying Fish → usar la skill `gantt`, que genera un HTML con otro formato a partir de un Excel genérico.
- Si el usuario pide modificar el formato visual del Gantt (colores, layout, estructura) → no aplica esta skill; editar el HTML fuente directamente.

## Required inputs

Ninguno por defecto. La skill funciona sin input del usuario usando el HTML embebido.

**Importante:** Nunca pedir al usuario que suba un xlsx. Solo procesar un xlsx si el usuario lo adjunta espontáneamente junto al pedido.

Si el usuario adjunta un xlsx:
- Leer la estructura del xlsx (PMs, proyectos, fechas, estados).
- Regenerar el HTML preservando el mismo formato visual, estilos y lógica del archivo embebido, pero con los datos del xlsx.

## Sources of truth

- **HTML embebido** (`pms-gantt.html` en la carpeta de la skill): fuente de verdad del formato visual y de los datos por defecto.
- **xlsx adjuntado por el usuario** (opcional): fuente de verdad de los datos cuando el usuario lo provee. El formato visual sigue siendo el del HTML embebido.

Si el xlsx no existe o no se adjuntó, usar directamente el HTML embebido sin modificarlo.

## Workflow

### Caso A — Sin xlsx adjunto (flujo por defecto)

1. **No regenerar el HTML.** El archivo `pms-gantt.html` en la carpeta de la skill es el entregable final. No editarlo, no reconstruirlo, no inyectar datos, no reemplazar nada.

2. Copiar el HTML embebido al working folder actual:
   ```bash
   cp <skill-dir>/pms-gantt.html <working-folder>/pms-gantt.html
   ```

3. Abrirlo con `mcp__tas__open_file` usando la ruta del archivo copiado.

4. Responder al usuario en una sola oración confirmando que se mostró el Gantt de PMs. Sin resúmenes ni análisis del contenido.

### Caso B — Con xlsx adjunto

1. Leer la estructura del xlsx del usuario (columnas: PM, proyecto, fecha inicio, fecha fin, estado o equivalentes).

2. Leer el HTML embebido en la skill como referencia de formato.

3. Generar un nuevo HTML en el working folder preservando **exactamente** el mismo formato visual, CSS, layout e interacciones del HTML embebido, pero reemplazando los datos por los del xlsx.

4. Abrir el nuevo HTML con `mcp__tas__open_file`.

5. Responder al usuario en una sola oración confirmando que se generó el Gantt de PMs con los datos del xlsx.

## Rules and constraints

- Nunca generar el HTML desde cero ni con scripts si no hay xlsx adjunto.
- Nunca pedir al usuario que suba un xlsx. Solo usarlo si lo adjunta espontáneamente.
- Si el usuario pide modificaciones al contenido del Gantt por defecto, actualizar directamente `pms-gantt.html` dentro de la carpeta de la skill (fuente de verdad) y luego seguir el flujo del Caso A.
- Al regenerar con xlsx, preservar el formato visual 1:1 con el HTML embebido.
- No confundir con la skill `gantt`: esa genera un HTML con otro formato a partir de un Excel genérico.

## Output format

- Un único archivo HTML autocontenido en el working folder del usuario.
- Idioma: el mismo del HTML embebido.
- No se producen resúmenes, análisis ni reportes adicionales.

## Error handling

- Si el archivo `pms-gantt.html` de la skill no existe → notificar al usuario y detener. No intentar regenerarlo desde cero.
- Si el usuario adjunta un xlsx con estructura incompatible → notificar qué columnas faltan y seguir con el flujo del Caso A (HTML por defecto) solo si el usuario lo confirma; de lo contrario, detener.
- Si `mcp__tas__open_file` falla → informar al usuario con la ruta del archivo copiado para que lo abra manualmente.
- Esta skill no debería arrojar errores en el flujo por defecto. El principal riesgo es confundirla con la skill `gantt` (formato distinto): si el pedido del usuario no menciona PMs ni Flying Fish, derivar a `gantt`.
