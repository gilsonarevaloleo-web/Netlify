# SISTEMICAR 2026 (mirror Netlify)

Espejo desplegable del proyecto [sistemicar-2026](https://github.com/gilsonarevaloleo-web/sistemicar-2026) para build/deploy en Netlify.

## Por qué este repo

El agente de Cursor tiene escritura en `gilsonarevaloleo-web/Netlify`, no en `sistemicar-2026`. Aquí se sincroniza el código y se aplican correcciones críticas hasta que haya push directo al repo origen.

## Correcciones incluidas (sobre main de sistemicar-2026 @ a7924d5)

1. `server/index.ts` — import faltante de `getPublicAppBaseUrl` (Mercado Pago back_urls).
2. `client/src/lib/segmentoPeldanoBridge.ts` — import faltante de `getPeldanosByProyecto`.
3. `client/src/pages/admin-semillas.tsx` — `coords` → `subIds` en modal Evolución Completa (ReferenceError).

## Deploy Netlify

Ver `NETLIFY_DEPLOYMENT.md` y `netlify.toml`.

- Build: `npm run build`
- Publish: `dist/public`
- Functions: `netlify/functions`
