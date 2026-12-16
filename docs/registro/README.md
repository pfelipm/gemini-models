# Registro del proyecto

Bitácora de trabajo e incidencias del dashboard, en orden cronológico. Cada
entrada enlaza su documento y declara la proveniencia del relato (resumen de
sesión o reconstrucción desde el historial git).

| Fecha | Tipo | Documento | Resumen |
|----------|------|-----------|---------|
| 2026-10-11 | trabajo | [eje tipo vs eje estado](2026-10-11-eje-tipo-vs-eje-estado.md) | `isPreview` deja de enmascarar la urgencia: tipo y estado pasan a ser ejes independientes; nace el invariante Total = Active + Deprecated |
| 2026-11-07 | incidencia | [migración a AI Studio](2026-11-07-migracion-formato-aistudio.md) | Google pasa de HTML estático a app Angular con markdown embebido; parser reescrito para el formato `{% table %}` y descubierto el endpoint `.md` canónico (`llms.txt`) |
| 2026-11-07 | trabajo | [refactor `data.js` + worker](2026-11-07-refactor-data-js-worker-laliga.md) | Fallback extraído del SPA a `data.js`; allowlist del worker para el `.md`; incluye el episodio "Cached" vespertino (falso positivo: bloqueo de IPs de Cloudflare por LaLiga) |
| 2026-12-16 | incidencia | [tablas HTML embebidas](2026-12-16-parser-tablas-html.md) | Tercer formato de la fuente (`<table>` HTML en el `.md`); parser de tercera generación y navegador consumiendo el `.md` canónico vía worker |

## Invariantes que el registro ha verificado en producción

- **Total = Active + Deprecated** (desde 2026-10-11): 76 = 29+47 (oct) · 84 = 29+55 (nov) · 99 = 43+56 (dic)
- **Abort-on-zero del Action**: dos migraciones de formato (nov, dic) y 0 commits de datos corruptos
- **Degradación honesta**: el peor caso observado ha sido siempre "datos con retraso" (pill "Cached"), nunca una página rota
- **Patrón recurrente de git**: en las sesiones de trabajo (oct y nov), el push inicial chocó con heartbeats del Action que llegaron entremedias — rebase limpio y verificación post-rebase; conviene esperar ese choque cuando se trabaja sobre archivos que el bot también commitea
