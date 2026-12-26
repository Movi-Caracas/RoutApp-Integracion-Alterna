# Pendientes para continuar en un chat nuevo

**Actualizado:** 2026-12-26  
**Repositorio de trabajo:** `Movi-Caracas/RoutApp-Integracion-Alterna`  
**Checkout observado:** rama `trabajo-desde-tablet`  
**Objetivo inmediato:** comprobar acceso al vault privado `Movi-Caracas/obsidian-vault`, leer el cronograma y alinear el plan de trabajo con la evidencia real.

## 1. Primera comprobación: acceso al vault privado

En esta sesión, GitHub CLI está autenticado como `Dragosus` mediante un `GITHUB_TOKEN`, pero las peticiones a `Movi-Caracas/obsidian-vault` todavía fallan:

- `gh repo view Movi-Caracas/obsidian-vault`: no puede resolver el repositorio.
- GitHub API: `404 Not Found`.
- Lectura Git: `403`.
- No se encontró un checkout del vault ni una carpeta `.obsidian` en `/workspaces`, `/home/codespace` o `/mnt/data`.

Al comenzar el nuevo chat, sin mostrar ni copiar tokens:

1. Ejecutar `gh auth status --hostname github.com` y confirmar qué usuario/token usa ese entorno.
2. Probar `gh repo view Movi-Caracas/obsidian-vault`.
3. Si aún no abre, pedir que el repositorio privado se habilite para el `GITHUB_TOKEN` de Codespaces o que se monte/clone con permisos de lectura. No asumir que el permiso de la cuenta personal se transmite automáticamente al token del workspace.
4. Cuando sea accesible, localizar y leer:
   - `01_Proyectos/Routapp-integracion-cronograma-trabajo`
   - Las notas pertinentes al proyecto RoutApp y su historial de entregables.
5. Contrastar esas notas con `docs/EVALUACION_PENDIENTES_2026-12-23.md` y los checklists activos antes de proponer cambios.

## 2. Rama y documento de evaluación

- El checkout de esta sesión está en `trabajo-desde-tablet`; no cambiar de rama ni sobrescribir cambios pendientes.
- Existe la referencia remota `origin/urban-giggle`, actualmente en el commit `7dd924d` (2026-12-24). Se inspeccionó su `docs/EVALUACION_PENDIENTES_2026-12-23.md` sin cambiar el checkout.
- La evaluación de esa rama es anterior a las revalidaciones del 2026-12-26: afirma que `urban-giggle` no existía y conserva como pendientes la consulta de Laura/rutas y el uso del cliente compartido de voz.
- El archivo de evaluación en el checkout de trabajo tiene una revalidación del 2026-12-26. No confundir esa copia modificada con el contenido confirmado en `origin/urban-giggle`.
- El documento `01_Proyectos/Routapp-integracion-cronograma-trabajo` no apareció en el repo ni en las ramas accesibles durante esta sesión. Confirmar su ubicación dentro del vault.

## 3. Cambios existentes: preservar

El árbol ya tenía cambios sin commit. Antes de hacer cualquier cosa, ejecutar `git status --short` y revisar `git diff`; no usar `reset`, checkout destructivo ni revertir cambios ajenos.

Entre los cambios observados están:

- Laura y Movilidad: `SistemaApp.jsx`, `useLauraAssistant.ts`.
- Mapa y contraste: `UnifiedCaracasMap.tsx`, `TripPlannerPanel.jsx`, `components.css`, `tokens.css`.
- Documentación: auditoría, evaluación, plan de unificación y checklists de producto final.
- `package-lock.json` también aparece modificado; se dejó intacto en esta sesión.

No se hizo commit, push ni deploy.

## 4. Objetivos recientes ya implementados localmente

- Laura en `/sistema`: consultas de ubicación conectadas al flujo de rutas/localización; acciones sin requisitos innecesarios de datos; idioma/chips y voz compartida revisados en navegador.
- Mapa de Movilidad: retirada la URL estándar de OSM que mostraba mosaicos de bloqueo; capas CARTO claro/oscuro, atribuciones, ocultación de mosaicos fallidos y fallback HOT.
- Panel de rutas: ajustes de contraste en ruta seleccionada, métricas, paradas y alternativas para los temas claro/oscuro.
- Las tareas previas registran `npm run build:app` y `npm run verify` (25/25) como aprobados. Esta nota no sustituye una nueva ejecución si se realizan más cambios.

## 5. Pendientes de aceptación y verificación

1. Revisar el cronograma y las notas de Obsidian cuando el vault sea accesible; determinar cuál documento es la fuente de verdad y si contiene pasos adicionales.
2. Probar Laura y el panel de Movilidad en Chrome Android/tablet: permisos de micrófono, voz, idioma, chips, búsqueda, ruta, métricas, solicitud de unidad, paradas y rutas cercanas.
3. Probar de forma controlada el fallo de la capa primaria y confirmar fallback, atribuciones y ausencia de mosaicos de error.
4. Confirmar las condiciones de uso/capacidad de los proveedores cartográficos para el uso previsto en producción.
5. Verificar SonarCloud `OK` en la rama objetivo; el `OK` de `main` no acredita `trabajo-desde-tablet`.
6. Confirmar en Railway que `rutapp-web` y `rutapp-gateway` estén en `SUCCESS`. Los endpoints que devuelvan 404 no acreditan el estado de despliegue.
7. No cerrar el bloque ni publicar mientras falte evidencia requerida. No hacer commit, push o deploy sin aprobación expresa.

## 6. Plan activo de producto

La hoja de ruta activa conserva cinco bloques:

1. Laura compartida en `/parada` y `/sistema`.
2. Estética, contraste y UX nativa/responsive.
3. Conductor con periféricos reales, sin cámara 3D.
4. Búsqueda, rutas y mapa compartidos.
5. QA integral y gates externos.

Consultar `docs/plan-unificacion/rework-producto-final/00_PLAN_PRODUCTO_FINAL.md` y `STATUS_REWORK.md`. El plan original de cinco fases está marcado como histórico.
