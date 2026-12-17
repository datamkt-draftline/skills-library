# Changelog

Historial de cambios significativos por skill. Formato: `### X.Y.Z — YYYY-MM-DD`.

> **Regla de mantenimiento**: cualquier cambio en el contenido compartido de las skills `presentacion-bu-las-*` (layouts, manual de marca, fuentes, lógica común) **debe replicarse en las cinco variantes**: `cbn`, `cervepar`, `chile`, `cmq` y `fnc`.

---

## analyze-survey

### 1.1.0 — 2026-12-03
- Incorpora flujo de input alternativo desde Typeform: obtiene respuestas vía API, las mapea al esquema estándar y pasa a análisis sin necesidad de un xlsx.
- Skill `survey-helper` eliminada: era un router redundante; TreasureAI rutea directamente por las descripciones de cada skill.

### 1.0.0 — 2026-10-21
- Versión inicial publicada.

---

## completion-status

### 1.0.0 — 2026-11-27
- Versión inicial publicada.

---

## content-tracker

### 1.0.0 — 2026-11-27
- Versión inicial publicada.

---

## corona-pptx

### 1.0.0 — 2026-11-27
- Versión inicial publicada.

---

## create-survey

### 1.1.0 — 2026-12-03
- Agrega sección "Auto-selección de design por tópico" con tabla de 17 themes corporativos (marca/variedad/evento → theme ID) clonados a la cuenta de Typeform. Los themes se aplican automáticamente al crear un formulario cuando el tópico matchea inequívocamente.

### 1.0.0 — 2026-11-27
- Versión inicial publicada como renombrado de `survey-creator`.
- El PAT de Typeform está embebido en el SKILL.md local; en el repo se reemplaza por placeholder `{{TYPEFORM_PAT}}` — reemplazar por el token real antes de usar en otra instancia.

---

## design-survey

### 1.0.0 — 2026-11-27
- Versión inicial publicada como extracción del flujo de diseño de `survey-helper` (Pasos 1–9).
- Incluye los 45 xlsx de encuestas de referencia y `surveys_catalog.md`, movidos desde `survey-helper`.

---

## events-dashboard

### 1.0.0 — 2026-11-27
- Versión inicial publicada.

---

## gantt

### 1.0.0 — 2026-10-16
- Versión inicial publicada.

---

## github-updater

### 1.0.0 — 2026-11-03
- Versión inicial publicada.

---

## glosario-skills

### 1.1.0 — 2026-10-30
- Agrega skills Sauron Weekly y Argos Influencer Discovery al glosario.
- Incorpora botón de copiar prompt por skill en el modal.
- Aplica tinte de color por tipo (herramienta/reporte) en los botones de items.
- Ajusta espaciado vertical para que todos los pilares quepan above the fold.

### 1.0.0 — 2026-10-22
- Versión inicial publicada.

---

## influencer-audience

### 1.0.0 — 2026-10-15
- Versión inicial publicada.

---

## inversion-abi-dashboard

### 1.2.0 — 2026-10-30
- Agrega tooltip con desglose por subsistema en el pie chart.
- Implementa filtro YTD como default (reemplaza "Todos").
- Campañas clickeables en el gráfico de campañas.
- Stack mensual diferencia barras de plan vs. real ejecutado con opacidad.
- Switch LOCAL/USD se oculta automáticamente para Paraguay.
- `lastLoadedMonth` default actualizado a SEPTIEMBRE.

### 1.1.0 — 2026-10-22
- Agrega soporte multi-país con selector de país y switch de moneda LOCAL/USD.

### 1.0.0 — 2026-10-15
- Versión inicial publicada.

---

## leila

### 1.0.0 — 2026-10-27
- Versión inicial publicada.

---

## pms-gantt

### 1.1.0 — 2026-12-17
- Agrega segunda variante del HTML (`pms-gantt-status.html`) coloreada por estado (completado / pendiente / atrasado) con ejemplos ilustrativos de hitos atrasados (símbolo original difuminado con stripes rojas + símbolo actualizado en la nueva fecha).
- Simplifica tipos de hitos muy similares (unifica "Presentación marca", "Presentación #2" y "Presentación tratamientos + devolución" en "Presentación"; une "Brief medios" a "Brief") y aumenta el espaciado vertical entre hitos de cada campaña.
- SKILL.md ahora pregunta al usuario qué variante quiere ver (por tipo de hito o por estado) en cada invocación.

### 1.0.0 — 2026-12-15
- Versión inicial publicada.

---

## presentacion-bu-las-cbn

### 1.0.0 — 2026-10-30
- Versión inicial publicada.

---

## presentacion-bu-las-cervepar

### 1.0.0 — 2026-10-30
- Versión inicial publicada.

---

## presentacion-bu-las-chile

### 1.0.0 — 2026-10-30
- Versión inicial publicada.

---

## presentacion-bu-las-cmq

### 1.0.0 — 2026-10-02
- Versión inicial publicada.

---

## presentacion-bu-las-fnc

### 1.0.0 — 2026-10-30
- Versión inicial publicada.

---

