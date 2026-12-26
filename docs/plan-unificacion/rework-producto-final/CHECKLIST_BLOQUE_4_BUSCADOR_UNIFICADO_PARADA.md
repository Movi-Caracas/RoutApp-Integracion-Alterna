# Checklist Bloque 4 — Buscador Único Real de Movilidad Dentro de `/parada`

> **Objetivo:** Que al buscar un destino o parada en `/parada` se utilice **exactamente el mismo mecanismo de búsqueda, geocodificación, trazado de rutas consolidadas y rastreo en mapa que Movilidad (`/sistema`)**, sin depender del buscador limitado anterior de `/parada`.

## Tareas Técnicas

- [x] **4.1 Extraer el motor de búsqueda unificado a `apps/routapp/src/shared/geo/useUnifiedRouteSearch.ts`:**
  - [x] Migrar la lógica real de búsqueda compartida en `apps/routapp/src/shared/geo/` (`useUnifiedRouteSearch.ts`, `geoClient.ts`, `index.ts`):
    - Búsqueda instantánea sobre las **280 rutas consolidadas** (`fetchConsolidatedRoutes` con caché compartida de catálogo), **2,619 paradas** y **geocodificador unificado (`/api/geocode`)**.
    - Cálculo de rutas más cercanas con **tramo a pie + bus** (`fetchNearestRoutes(destLat, destLng, originLat, originLng)`) desde la ubicación del tótem u origen.
    - Integración con `useLiveGps()` en `DestinationView.tsx` y `MapCaracas.tsx` para mostrar unidades activas.
- [x] **4.2 Sustituir el buscador anterior de `/parada` y corregir el desplegable en PC (`/sistema`):**
  - [x] Conectar `CommandPalette.tsx` y agregar barra táctil visible (`>= 52px`) en `HomeView.tsx` conectada al **mismo buscador unificado** (`useUnifiedRouteSearch`), con botones táctiles `>= 48px`.
  - [x] Al elegir una ruta consolidada o un lugar geocodificado en `/parada`:
    - Cargar el detalle real vía `fetchConsolidatedRouteDetail(routeCode)` o `upsertGeocodeDestination(...)`, preservar `geojson` en `destinations.ts`, y priorizarlo en `MapCaracas.tsx` para trazar la polilínea GeoJSON real junto a `fetchNearestRoutes` y `useLiveGps`.
  - [x] Conectar `GlobalSearchBar` de `/sistema` (`SistemaApp.jsx`) al mismo `useUnifiedRouteSearch` (corrigiendo también el recorte en PC en `.dash-top` de `components.css` y la lectura de respuesta de `fetchGeocode`).

## Criterios añadidos — proveedor de mosaicos y fallback

- [x] No volver a usar el endpoint estándar de OSM que bloqueó estas solicitudes ni intentar eludir bloqueos o límites.
- [ ] Confirmar que las condiciones de uso, atribución y capacidad del proveedor primario y del fallback admiten el uso previsto en producción antes de considerar el mapa listo para release.
- [x] Mantener la atribución exigida por el proveedor activo y por el fallback.
- [x] Ocultar individualmente los mosaicos que fallen y cambiar al fallback tras errores repetidos para que las imágenes de bloqueo no se presenten como mapa.
- [x] En navegador, las capas principales responden y cargan mosaicos en tema claro y oscuro; la ruta seleccionada, métricas y paradas continúan visibles.
- [ ] Forzar una indisponibilidad de la capa primaria en prueba controlada y comprobar el fallback, su atribución y que ningún mosaico de error quede visible.
- [ ] Repetir la verificación de mapa y rutas en Chrome Android/tablet y escritorio.

## Verificación del Bloque 4
- [x] Consultas en vivo contra `http://127.0.0.1:8000` (`/api/geocode` para `Estadio`, `Petare`, `La Hoyada`, `CCCT`, `Altamira`, `Sambil`; `/api/routes/consolidated` con `280` rutas y `2619` paradas; `/api/routes/nearest` con `3` coincidencias) en `200 OK`.
- [x] `npm run build:app` (`2820` módulos, `13.16s`, `exit code 0`) y `npm run verify` (`25/25` pruebas aprobadas, `exit code 0`).
- [x] `sonar analyze` (`--depth STANDARD` sobre `9` archivos): `0` secretos detectados (análisis local Vortex omitido por conexión).
