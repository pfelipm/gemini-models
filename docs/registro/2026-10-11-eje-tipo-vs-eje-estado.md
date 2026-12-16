# Trabajo: separación del eje de tipo y del eje de estado en la clasificación de modelos

**Fecha**: 11 de octubre de 2026 · **Tipo**: trabajo de feature/refactor · **Commit**: `d92eb16`
**Proveniencia**: reconstruido desde el historial git (commit y diff); el resumen original de esa sesión, si existió, no está disponible en este registro.

## Contexto

Hasta esa fecha, el estado de un modelo mezclaba dos conceptos distintos en un
solo eje. `getModelStatus` incluía un estado `Preview` (`isPreview === true`)
evaluado **antes** que la urgencia de cierre, con un efecto indeseable: un
modelo preview con shutdown a 10 días se mostraba como "Preview" (azul) en vez
de "Critical" (naranja) — la etiqueta de tipo **enmascaraba la urgencia**, que
es justo lo que el dashboard existe para comunicar.

## Cambios

- `getModelStatus`: eliminado el estado `preview`; `isPreview` ya no interviene en el cálculo de urgencia
- Nuevo estado `deprecated` para cierres anunciados a **más de 90 días**; `Active` queda definido como "sin fecha de shutdown anunciada"
- **Paraguas Deprecated**: el chip y la tarjeta agrupan `deprecated + warning + critical + shutdown`, de modo que **Total = Active + Deprecated** (invariante verificado en las incidencias posteriores: 84 = 29+55, 99 = 43+56)
- Timeline: colores unificados vía `getModelStatus` (mismos criterios que el badge de la tabla)
- Terminología: eliminada la etiqueta "Deprecating"
- Preview pasa a ser lo que siempre debió ser: **un eje de tipo independiente** (columna Preview/Stable, chip y tarjeta propios), que por diseño solapa con los estados — un preview sin fecha aparece en Active y en Preview; uno ya cerrado, en Deprecated y en Preview
- README: tabla de estados con orden de evaluación, semántica de chips y tarjetas, capturas regeneradas

## Archivos

`index.html` (lógica de estados y render), `README.md` (documentación y capturas), `.gitignore` (exclusión de un asset personal externo al proyecto).

## Nota de registro

Ese mismo día el Action commiteó heartbeats de datos (`9ca445d`, `01e2e4f`):
el pipeline llevaba meses estable (cada 6h desde junio) y ninguno de estos
cambios lo tocó. La sesión de reparación de noviembre sería continuación de
trabajo previo sobre esta base.
