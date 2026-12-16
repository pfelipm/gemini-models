# Trabajo: refactor `data.js`, allowlist del worker y episodio "Cached" de LaLiga

**Fecha**: 7 de noviembre de 2026 (misma fecha que la reparación, sesión posterior) · **Tipo**: trabajo planificado + diagnóstico de falso positivo · **Commits**: `6823d77` (refactor, tras rebase sobre el heartbeat `79363a1`) · **Deploy del worker**: versión `57adfb39`
**Proveniencia**: resumen de la propia sesión que ejecutó el trabajo (GLM-5.3 Flash sobre OpenCode), redactado para este registro.

## Parte 1: refactor del trabajo pendiente de la incidencia matinal

- **`data.js` (nuevo)**: `DATA_PARSED_AT` + `FALLBACK_MODELS` como globals.
  Script clásico (no módulo) para que el fallback siga funcionando por
  `file://`. Generado por Node extrayendo el literal de `index.html` →
  datos idénticos, sin transcripción manual
- **`index.html`**: sin datos embebidos; `<script src="data.js">` antes del
  IIFE. Datos y lógica del SPA separados para siempre
- **`.github/scripts/update-models.js`**: pasa a patchear `data.js`
  (`FALLBACK_MODELS` anclado a inicio de línea; `DATA_PARSED_AT` obligatorio
  con error explícito). El Action ya no toca el SPA
- **`.github/workflows/update-models.yml`**: `git add data.js`
- **`worker.js`**: allowlist + `aistudio.google.com` con `/docs/` (prepara
  el consumo del `.md` canónico desde el navegador)

### Gotcha del rebase, documentado para futuras sesiones

Entre las pruebas y el push llegó el heartbeat de las 12:24 UTC
(`79363a1`) y el push fue rechazado. En el rebase, `--ours` es el lado del
**base** (el heartbeat), no el commit propio: la primera resolución
reintrodujo el bloque embebido y **silenció la referencia a `data.js`**.
Detectado comparando el commit original con el reformado (+91 líneas
inesperadas) y corregido tomando el `index.html` propio intacto — los
cambios del heartbeat (datos + timestamp) están subsumidos por diseño en
`data.js`.

### Verificación

- Action e2e con fetch vivo, doble ejecución: 84 modelos / 13 familias,
  `diff` entre runs = solo el timestamp (sin acumulación de indent)
- `wrangler dev` local: `aistudio .md` → 200, fuera de allowlist → 403
- Worker en producción (despliegue `57adfb39`): `aistudio .md` → 200,
  clásico → 200, sin regresión
- Pages: pill Live, 84 modelos, `data.js` 200 (tras hard-reload; el HTTP
  cache del navegador sirvió una copia vieja durante la ventana del build)

## Parte 2: episodio "Cached" vespertino — falso positivo, sin cambio de código

**Síntoma**: esa tarde el dashboard pasó a pill "Cached" con el fetch al
worker colgado. Peligro de atribución evidente: "tras la refactorización".

**Diagnóstico real**: **bloqueo de IPs de Cloudflare por LaLiga** (sentencia
310/2024, Juzgado Mercantil nº 6 de Barcelona; bloqueo dinámico por IP en
horario de partido, vigente hasta el 20/6/2027). Los operadores españoles
cortan las IPs anycast que comparte `workers.dev` (`188.114.96.5/.97.5`)
cuando detrás hay mirrors de IPTV pirata — daño colateral documentado por
OONI en cientos de miles de dominios legítimos.

Tres lecciones de diagnóstico:

1. **Verificar la perpendicularidad**: el worker colgaba para TODOS los
   targets (también `opencode.ai`), mientras los fetches directos a Google
   y opencode eran instantáneos → el problema era el worker, no la fuente
2. **Cuidado con los "vantages externos"**: el `webfetch` también falló y
   casi se concluye "caída global"… hasta comprobar su IP de salida:
   **88.23.124.29, Telefónica, Castellón** — nunca salió de España. Un
   "externo" que comparte red con el usuario no aporta independencia
3. **La arquitectura aprobó otro examen**: pipeline de datos intacto (los
   runners de GitHub no están en España), dashboard navegable con pill
   honesta, autorreparación al terminar los partidos. Cero cambios de código

**Mitigaciones posibles** (no aplicadas): WARP/VPN para navegación personal;
migrar el proxy fuera de Cloudflare si el daño colateral molesta cada fin de
semana. Decisión: dejar que degrade — el fallback tiene ≤6h de retraso como
peor caso y el costo de infraestructura alternativa no se justifica.

## Nota para el registro

La allowlist añadida aquí quedó "esperando su consumidor" hasta que la
incidencia de diciembre la activó: el navegador consume el `.md` canónico
vía worker desde el fix del 16/12/2026. Preparar infraestructura un paso
antes resultó barato: el fix de diciembre pudo limitarse al parser.
