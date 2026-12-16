# Incidencia: fallo del pipeline de datos del dashboard (noviembre 2026)

**Fecha**: 7 de noviembre de 2026 · **Estado**: resuelto · **Commits**: `8b2f48d` (fix), `09f65db` (heartbeat del Action posterior)
**Proveniencia**: resumen de la sesión de reparación (GLM-5.3 sobre OpenCode), preservado verbatim tal como se registró ese día.

## TL;DR

Google migró la página de deprecaciones de HTML estático a una app Angular.
El parser (regex sobre `<h2>` + `<table>`) devolvió 0 modelos y el GitHub
Action falló desde el ~3 de noviembre. El dashboard resistió 4 días en
producción degradado a datos de respaldo, sin romperse. Se reescribió el
parser para el formato markdown nuevo y el sistema quedó operativo de nuevo.

## Síntoma

- Action "Fetch and update model data" fallando con `No models found,
  aborting` / `Found 0 models in 0 families` desde ~3 nov (último run
  exitoso: 2 nov 14:41 UTC)
- Dashboard navegable pero sirviendo fallback congelado (pill "Cached")

## Causa raíz

- `ai.google.dev/gemini-api/docs/deprecations` redirige ahora a
  **Google AI Studio** (`aistudio.google.com/docs/deprecations`), una app
  Angular client-rendered
- La respuesta es un shell HTML cuyo **markdown fuente va embebido en
  `<noscript><pre>`** (con entidades HTML codificadas): cero `<table>`,
  cero `<h2>` — el parser no encontraba nada
- La fuente ahora usa: headings `## Familia models {% id=... %}`,
  subsecciones `### Preview models` / `### Deprecated models`, tablas como
  bloques `{% table %}…{% /table %}` con filas de bullets (`* celda`)
  separadas por `---`
- Descubrimiento clave: Google publica un **endpoint markdown canónico**
  (`/docs/deprecations.md`) anunciado en `llms.txt` — la documentación se
  sirve también para consumo de LLMs
- Cambios de datos detectados: familia nueva **Nano Banana** (ej.
  `gemini-nano-banana-2.1`), sección nueva **Managed agents** (agentes, no
  modelos), `gemini-2.5-pro` deprecado → ruta a `gemini-3.8-flash`

## Solución

**`.github/scripts/update-models.js`** (reescrito):
- Fetch al endpoint `.md` canónico, con fallback a la URL clásica
- Parser markdown: `##` fija familia, `### Preview` marca contexto
  `isPreview`, bloques `{% table %}` → filas de 4 celdas
  (name / release / shutdown / replacement)
- Exigir header "Model" excluye las tablas de agentes (header "Agent")
- Replacement: recorte de prosa en el primer paréntesis
- Parser legacy HTML conservado como último recurso
- Fetch directo desde GitHub: sin CORS en ningún caso

**`index.html`** (navegador):
- Misma cadena markdown en `parseHTML`: `extractMarkdown` acepta tanto el
  `.md` limpio como el shell híbrido (extrae `<noscript><pre>` y decodifica
  entidades) → el worker NO necesitó cambios (la redirección es transparente
  para el fetch de Cloudflare)

**Bug latente arreglado de paso**: el reemplazo por `slice` acumulaba 8
espacios por ejecución → líneas de ~4.400 caracteres (44+ runs). Fix:
reemplazo desde inicio de línea + `tsRegex` anclado con `^[ \t]*` y `/m`.

**Fallback regenerado**: 84 modelos, 13 familias.

## Verificación

- Tests unitarios del parser: híbrido y `.md` producen **datasets idénticos**
  (84/13); regresión del parser legacy OK
- End-to-end en navegador (chrome-devtools, datos en vivo): pill "Live",
  84 modelos, Active 29 + Deprecated 55 = 84
- Workflow disparado manualmente: SUCCESS en 9s en los runners de GitHub
- Rebase sobre 44 commits de datos acumulados, conflicto resuelto

## Lecciones

1. **La arquitectura de degradación aprobó el examen**: abort-on-zero del
   Action (fallo visible, nunca commitear datos vacíos) + fallback navegable
   en el navegador + pill Live/Cached honesto. El peor caso fue "datos
   viejos", nunca una página rota
2. **La fuente ya cambió de formato una vez** — el parser legacy se conserva
   como seguro; si vuelve a cambiar, el Action fallará ruidosamente (visible)
   en lugar de corromper datos
3. Los endpoints tipo `llms.txt` son la dirección de la documentación:
   consumir markdown canónico es más estable que scrapear HTML renderizado

## Trabajo pendiente

- **Refactor `data.js`**: extraer `loadFallbackData()` de `index.html` a un
  archivo de datos propio. Beneficios: reduce el coste (en tokens y en
  fragilidad) de toda interacción futura con `index.html`, simplifica el
  patching del Action (tocaría `data.js`, no el SPA) y elimina la
  co-localización de datos y lógica. Considerar también añadir
  `aistudio.google.com/docs/*` a la allowlist del worker para poder usar el
  `.md` canónico desde el navegador
