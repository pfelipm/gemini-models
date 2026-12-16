# Registro de trabajo — Rediseño de clasificación de modelos

**Fecha**: 11 de octubre de 2026 · **Tipo**: trabajo de feature/refactor · **Commit**: `d92eb16` (pushed a main)
**Proveniencia**: resumen original de la sesión de trabajo, preservado verbatim (sustituye a la reconstrucción desde git que había provisionalmente en este registro).

## Origen

- Análisis del README detectó 3 ambigüedades: precedencia de estados no documentada, vocabulario inconsistente (Warning/Deprecating/Deprecated), chips no excluyentes con double-counting en stats

## Decisiones de diseño confirmadas

- Badge de estado = urgencia pura; isPreview fuera del estado (el tipo ya lo muestra la columna Preview/Stable)
- Active = sin fecha de cierre; nuevo estado Deprecated para cierres anunciados a > 90 días
- Paraguas Deprecated (deprecated + warning + critical + shutdown) → Total = Active + Deprecated
- Chip Preview = eje de tipo, solapa por diseño (documentado)
- Terminología unificada en "Deprecated" (eliminado "Deprecating")
- Timeline con el mismo criterio de color que el badge

## Cambios en `index.html`

- `getModelStatus`: eliminada rama isPreview; > 90d pasa de active a deprecated
- `statusBadge` y `daysBadge`: nuevos estilos/etiquetas (5 estados, amarillo suave para > 90d)
- Chip y stat Deprecated: agrupamiento ampliado con deprecated
- Timeline: colores vía getModelStatus (sin barras verdes)

## Cambios en `README.md`

- Tabla de estados reescrita con precedencia y nota de ejes independientes
- Chips, stats y timeline actualizados; árbol de archivos completado (favicon.svg, LICENSE); "monitorear" → "monitorizar"

## Assets y config

- Capturas regeneradas por el autor (verificadas: sin barras verdes, sin píldoras azules de estado)
- `assets/destacado TT.png` añadida a `.gitignore` (imagen de portfolio, uso externo)

## Verificación

- `node --check` sobre el JS del archivo: OK
- Test de lógica con funciones reales: 8/8 PASS
- chrome-devtools contra datos en vivo (pill "Live"): stats 76 = 29 + 47, chips correctos, 47 barras = Deprecated, previews mostrando Critical/Warning sin enmascaramiento
- Comparación antes/después confirmada por el autor: Active 32→29, Deprecated 34→47 (3 modelos > 90d + 10 previews ≤ 90d antes invisibles para ambos contadores)

## Git

- Push inicial rechazado por 4 commits del GitHub Action → pull --rebase limpio → push OK
- Post-rebase verificado: cambios de estados y datos del Action coexisten (regiones distintas del archivo); el workflow seguirá funcionando

## Resultado

Desplegado a GitHub Pages; README, demo en vivo y capturas sincronizados.
