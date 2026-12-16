# Incidencia: segunda migración de formato del pipeline de datos (diciembre 2026)

**Fecha**: 16 de diciembre de 2026 · **Estado**: resuelto · **Commits**: `fff4ad9` (fix), `391226e` (heartbeat posterior del Action) · **Run del workflow verificado**: `49743181226`
**Proveniencia**: resumen de la propia sesión que diagnosticó y resolvió (GLM-5.3 sobre OpenCode).

## TL;DR

Google volvió a cambiar el formato del endpoint `.md` canónico: de bloques
`{% table %}` (noviembre) a **tablas HTML estándar embebidas**
(`<table><thead><tr><th>…<td>`) dentro del markdown. El parser devolvía 0
modelos y el Action llevaba fallando **de forma intermitente desde ~el
7/12** y **consecutivamente desde el 15/12 00:25 UTC**. Se añadió el parser
del tercer formato (conservando los dos anteriores) y se activó el fetch del
`.md` canónico desde el navegador — el trabajo pendiente de noviembre.
Sistema operativo de nuevo: **99 modelos, 16 familias**.

## Síntoma

- Email de GitHub: "Update Model Data: All jobs have failed" (run sobre
  `fce11d5`, fallido en 7 segundos)
- Dashboard sirviendo fallback congelado: pill "Cached",
  `Data parsed: 15/12/2026, 1:25:03` (~31h de retraso al detectarlo)
- **Pista forense en el historial**: los heartbeats exitosos pasaron de
  cadencia 6h a huecos de 15-21h desde ~el 7/12 → la migración de Google fue
  **progresiva, 9 días a medias tintas** (2 de cada ~4 runs fallando), con
  corte total el 15/12
- Reproducible en local: `Markdown endpoint responded without tables` →
  `Found 0 models in 0 families` → abort

## Causa raíz

- El endpoint `.md` canónico sigue vivo (200, `text/markdown`) pero ya **no
  contiene `{% table %}`**: ahora embebe tablas HTML estándar en el markdown,
  y los headings usan `{#anchor}` en vez de `{% id= %}`
- `fetchSource` usaba `md.includes('{% table %}')` como prueba de vida del
  `.md` → **rechazaba el endpoint nuevo** y caía a la URL clásica
- El shell híbrido de la clásica embebe ese mismo markdown nuevo → el
  parser no encontraba nada → 0 modelos → **abort-on-zero, correcto**
- Cambios de datos coincidentes: familias nuevas **Gemini 4**
  (`gemini-4-argon` deprecado el 15/12, con routing automático a
  `gemini-4-carbon`), **Genie**, **Gemini Decision** — la fecha de corte del
  pipeline y la deprecación de argon son la misma

## Solución

**`.github/scripts/update-models.js`**:
- `parseHTMLTableBlock`: filas `<tr>`, celdas `<th>/<td>` con normalización
  de backticks, links y saltos internos; header "Model" excluye tablas de
  agentes (header "Agent"); replacement recortado en el primer paréntesis
- `parseMarkdown`: rama `<table>…</table>`; el handler `{% table %}` se
  conserva (por si la fuente revierte)
- `fetchSource`: la señal de vida ahora es cualquiera de las dos sintaxis
  de tabla conocidas, no solo una

**`index.html`** (navegador):
- Parser espejo idéntico (`parseHTMLTableBlock` + rama en `parseMarkdownData`)
- `FETCH_TARGETS`: nuevo target preferente `md-worker` → `.md` canónico vía
  worker (allowlist desplegada en nov, en uso por fin); híbrido de la
  clásica como respaldo; directo tercero

**`README.md`**: tabla con las **tres generaciones de formato** de la fuente
(HTML estático → `{% table %}` → `<table>` HTML embebido)

**Fallback regenerado**: 99 modelos, 16 familias.

## Verificación

- Tests de regresión: los **tres formatos** parsean + exclusión de agentes +
  **paridad `.md` vs híbrido: 99 = 99 datasets idénticos** (el camino del
  navegador usa el mismo markdown)
- End-to-end local (`file://`): pill Live, `md-worker` 200 en la red
- Workflow disparado manualmente: **SUCCESS** en los runners de GitHub;
  heartbeat `391226e` commiteado
- Producción (Pages, build de `391226e`): pill **Live**, 99 modelos
  (43 Active + 56 Deprecated = invariante), 16 familias, `gemini-4-carbon`
  en tabla, targets 200/200/ERR-esperado

## Lecciones

1. **El patrón de noviembre se replicó exactamente**: fallo visible (email),
   cero commits de datos corruptos, dashboard navegable con pill honesta.
   Nueve días de fallos intermitentes y el peor caso volvió a ser "datos con
   retraso", nunca una página rota
2. **No atar la señal de vida al formato exacto**: el check `{% table %}`
   era una prueba de vida demasiado estrecha. Los checks de sanidad deben
   aceptar la *clase* de estructura esperada, no su sintaxis concreta de hoy
3. **La cadencia de los heartbeats es un indicador forense por sí misma**:
   los huecos de 15-21h del 7-15/12 contaban la historia de una migración
   progresiva antes de que hubiera fallo total. Monitorizar la cadencia, no
   solo la presencia
4. **La infraestructura preparatoria se pagó sola**: la allowlist del worker
   de nov convirtió parte del fix de diciembre en activar un interruptor ya
   cableado, y el navegador pasó a la vía más estable (`.md` canónico) que
   existe gracias a `llms.txt`

## Trabajo pendiente

- **Validación por invariantes del dataset** (p. ej. "≥80 modelos, familias
  conocidas presentes") para detectar migraciones *parciales* como la del
  7-15/12 antes del fallo total — el abort-on-zero solo dispara con 0 absoluto
- **Alerta de cadencia**: aviso si no llega commit de datos en >12h, para
  que la detección no dependa de leer el email de GitHub

## Posdata (mismo día, 15:30): el propio registro rompió el build de Pages

El push de esta carpeta de registro (`62bec2d`, `f1afe74`) hizo fallar el
**build de GitHub Pages**: Jekyll renderiza `docs/registro/*.md` con
**Liquid**, y las citas literales de la sintaxis de la fuente — `{% id=... %}`,
`{% table %}` — se interpretan como tags Liquid desconocidos (`Liquid syntax
error: Unknown tag 'id'`). Los backticks no protegen: Liquid se parsea antes
que el markdown.

Que el resto del repo sobreviviera hasta entonces fue casualidad estructural:
`README.md` no se renderiza (lo gestiona el plugin `jekyll-readme-index`) y los
regex de `index.html` llevan `{%\s*` — la barra invertida hace que Liquid no
reconozca la secuencia como tag.

**Fix**: `.nojekyll` en la raíz (`f435a06`). El sitio es un SPA estático que
nunca usó Jekyll; ahora Pages sirve el contenido tal cual y cualquier
documento futuro puede citar la sintaxis de la fuente sin riesgo. Verificado:
build SUCCESS y `index.html` / `data.js` / docs servidos con 200.

Lección: en una plataforma con procesador de plantillas, cualquier
documentación que cite sintaxis de una fuente externa es contenido hostil
potencial. Desactiva el procesador si el sitio no lo necesita.

