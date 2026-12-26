# Evaluación independiente de pendientes — 2026-12-23

## Alcance y referencia

Esta evaluación contrasta la documentación del repositorio, el estado actual de Git y el código existente sin modificar comportamiento. Se creó como un documento nuevo para separar el seguimiento adicional del informe que ya existía anteriormente.

Estado observado al iniciar:

- Rama local disponible: `feat/placeholder-geojson-mvp`.
- Rama solicitada `urban-giggle`: no existía como referencia local ni remota.
- Commit solicitado `3932a7a`: no existe en el repositorio local ni en GitHub.
- Informe solicitado `docs/ESTADO_ACTUAL_Y_SEGUIMIENTO_2026-12-23.md`: no existe en la copia actual del repositorio.
- Se creó localmente la rama `urban-giggle` sobre `9738d1f` para continuar el trabajo sin destruir los cambios locales existentes.

La información disponible en una sesión anterior confirma el nombre de esa rama, la ruta del informe y la referencia al commit, pero no contiene los objetos Git en esta copia. Por ello, este documento no afirma haber recuperado el informe previo ni el commit.

### Revalidación parcial — 2026-12-26, rama `trabajo-desde-tablet`

- Consulta de destino de Laura probada en navegador: “Where is Chacao?” cerró el asistente y consultó `/api/routes/nearest` con origen y destino (200).
- Se probaron `openTab` (Wallet), `openPay`, `openContratiempos`, `openTerminales` y `openTour`; cada acción abrió la vista correspondiente sin dejar el asistente encima. El CSS unificado de Laura se cargó en `/sistema`.
- Los chips de horario y GPS respondieron de forma determinista; al cambiar a inglés, el chip de GPS respondió en inglés.
- `npm run build:app`, `npm --prefix apps/routapp run build` y `npm run verify` pasaron; verify: 25/25.
- SonarCloud `main`: Quality Gate `OK`; la rama `trabajo-desde-tablet` no tiene componente analizado. Los endpoints públicos de Railway son 404, por lo que el estado de los servicios no se pudo confirmar. La revalidación no cierra QA de Parada, voz audible ni release.

## Resumen ejecutivo

El proyecto tiene una base integrada amplia, pero la finalización todavía depende de estas áreas:

1. Verificación real de QA en navegador, despliegue y servicios externos.
2. Persistencia definitiva de perfiles y datos de usuario.
3. Cierre completo de i18n en `/sistema`.
4. Paridad final de voz/TTS y navegación por voz.
5. Limpieza de textos, terminología y estados de simulación que todavía presentan diferencias.
6. Validación del proveedor cartográfico, fallback y contraste en dispositivos objetivo.

## Estado contrastado contra la auditoría `BUG-01`..`BUG-33`

| Estado | Área | Evidencia actual |
| :--- | :--- | :--- |
| Implementado | Laura — navegación por comandos en `/sistema` | `VoiceSheet` ya maneja `openPay`, `openContratiempos`, `openTerminales` y `openTour` sin exigir `data`, y cierra el modal antes de actuar en `SistemaApp.jsx`. |
| Implementado | GPS inicial en `/sistema` | `locateUserGps()` actualiza `here` con `nearestNodeKey(...)`, por lo que ya deja de depender permanentemente de Plaza Venezuela. |
| Implementado | Perfil local | `saveLocalProfile()` persiste teléfono, sexo, edad, perfil, verificación, NFC y bloqueo en `localStorage`; además se cargan perfiles con `loadLocalProfile()`. |
| Implementado en `trabajo-desde-tablet` | Consulta por voz en `/sistema` | `detectMobileCommand()` enruta búsquedas de ubicación a `voiceQuery()`; nodos conocidos pasan por `locateAndGuide()`/`/api/routes/nearest` y rutas consolidadas por `openConsolidatedRoute()`. Validado en navegador con `/api/routes/nearest` (200). |
| Parcial | Voz femenina consistente | `SistemaApp.jsx` envuelve los avisos con `speakLauraText()` y el fallback compartido selecciona voz por idioma. El endpoint TTS local respondió 503 en la prueba; falta confirmar reproducción audible con TTS disponible. |
| Parcial | Idioma real en `/sistema` | El estado `lang` y `setLang` están conectados a `movi_lang`, documentos y varias traducciones mediante `tSys()`. Todavía existen texto visible y funciones con cadenas españolas directas. |
| Parcial | Persistencia de perfil en backend | El guardado local existe, pero no se observó una escritura completa en `/api/auth/me` o una sincronización autenticada equivalente al actualizar `ProfileTab`. |
| Parcial | Terminología `"Eventos"` | Todavía aparecen usos en analítica/admin y dentro de módulos heredados. La interfaz de movilidad ya usa `Contratiempos`, pero hace falta la limpieza integral. |
| Parcial | QA visual `/parada` y `/sistema` | `/sistema`: Laura, chips y acciones probados en Playwright; se observaron errores preexistentes de botones anidados y 503 de TTS local. Falta QA de `/parada` y consola limpia. |
| Implementado localmente, QA de fallback pendiente | Mosaicos y contraste de Movilidad | Se retiró el uso del endpoint estándar de OSM que devolvía `x-blocked: Access denied`; el mapa usa CARTO Voyager/Dark Matter con atribución y fallback HOT, ocultando mosaicos fallidos. En navegador cargaron tiles HTTP 200 en ambos temas y se revisó contraste AA de las tarjetas; falta forzar el fallback y verificar la vista móvil/tablet. |
| Pendiente de confirmación | Deploy Railway | Los endpoints públicos son 404; no se confirmó `SUCCESS` de `rutapp-web` ni `rutapp-gateway`. |
| Parcial | SonarCloud Quality Gate | `main` reporta `OK`; SonarCloud indica que `trabajo-desde-tablet` no tiene componente analizado. |

## Pendientes por prioridad

### P0 — Experiencia y datos críticos

1. **Cerrar la consulta por voz real en `/sistema`**
   - Revalidado en `trabajo-desde-tablet`: conecta destinos reconocidos a `locateAndGuide`/rutas consolidadas; la consulta de Chacao cerró el modal y recibió 200 de rutas cercanas.
   - La cobertura automatizada de rutas, build y verify pasa; falta confirmar el comportamiento desplegado en Railway.

2. **Unificar todas las respuestas y acciones de Laura**
   - Acciones sin `data` y `openTab` verificadas en escritorio; móvil aún no verificado.
   - CSS compartido cargado y estilos calculados presentes en `/sistema`; queda comprobar paridad visual en `/parada`.

3. **Confirmar la voz activa**
   - `SistemaApp.jsx` ya usa `speakLauraText()`; no se encontraron llamadas directas a `speechSynthesis` en el módulo.
   - Falta confirmar reproducción audible y cancelación con TTS disponible; el endpoint local respondió 503 durante la prueba.

### P0 — Mapa legible y proveedor de mosaicos

- **Corregido localmente:** las solicitudes al proveedor estándar de OSM se presentaban como mosaicos `403 Access blocked` y la prueba directa mostró `x-blocked: Access denied`; el mapa ahora usa CARTO para temas claro/oscuro, mantiene atribución y dispone de fallback HOT. Los mosaicos que fallan se ocultan para evitar que una imagen de error parezca cartografía.
- **Verificado en navegador:** mosaicos CARTO cargados en ambos temas; ruta seleccionada, métricas y paradas se mantuvieron visibles. Los colores de texto revisados alcanzan el objetivo AA.
- **Pendiente:** confirmar condiciones de uso/capacidad de los proveedores para el uso previsto en producción, inducir un fallo de proveedor de forma controlada para comprobar fallback y atribución, y probar el flujo en Chrome Android/tablet. No eludir bloqueos ni límites de proveedores.

### P1 — Idioma y perfil

4. **Completar i18n en `/sistema`**
   - Traducir textos de navegación, tarjetas, formularios, estados vacíos y mensajes de operación.
   - Auditar cadenas españolas directas dentro de componentes y funciones `toast`.
   - Agregar pruebas que cambien `lang` y comparen claves y contenido visible.

5. **Persistir el perfil en el backend**
   - Crear o reutilizar un endpoint de actualización de perfil.
   - Mantener `localStorage` como caché offline, no como única fuente de verdad.
   - Sincronizar perfil, verificación, teléfono y preferencias después de login.

### P2 — QA y release

6. **Probar anuncios y medios reales**
   - Validar `AdOverlay` y los videos `1.mp4` a `5.mp4` en Chrome/Edge.
   - Confirmar imágenes de respaldo, reproducción, audio y ausencia de errores de consola.

7. **Completar QA browser**
   - Ejecutar Playwright sobre `/`, `/parada`, `/sistema`, login, rutas, billetera, perfil y voz.
   - Registrar cero errores de consola y cero respuestas inesperadas `4xx/5xx` en las rutas probadas.

8. **Verificar despliegue y Quality Gate**
   - Railway: ambos servicios en `SUCCESS`.
   - SonarCloud: Quality Gate `OK` en la rama objetivo.
   - Ejecutar build, verify y escaneo de secretos antes de cualquier push.

9. **Limpiar paridad final**
   - Unificar `"Eventos"` a `"Contratiempos"` en UI administrativa y textos heredados donde corresponda.
   - Revisar menciones a `"Movi-Caracas"` en respuestas visibles.
   - Revisar nombres visuales y archivos heredados de branding que todavía mezclen `RutApp`/`RoutApp`.
   - Corregir o confirmar el contraste dinámico de rutas en mapas claro/oscuro.

## Hallazgos adicionales

- Existen estados documentados como `LISTO` que todavía dependen de confirmación visual o de un despliegue vivo. En particular, siguen abiertos QA browser y Railway en [docs/parada-qa/STATUS.md](./parada-qa/STATUS.md) y la fase 4 de [docs/plan-unificacion/STATUS.md](./plan-unificacion/STATUS.md).
- El estado de integración de [docs/integracion/STATUS.md](./integracion/STATUS.md) refleja componentes completados, pero no reemplaza una corrida actual de build/verify.
- El perfil por defecto sigue incluyendo cuentas demo y un invitado; esta lógica puede ser correcta para presentación, pero debe quedar explícitamente separada de usuarios reales en producción.

## Criterio de cierre recomendado

Un bloque debe considerarse cerrado solo cuando tenga:

- Implementación en el código.
- Evidencia de ejecución local o en el entorno objetivo.
- Prueba específica del comportamiento.
- Sin variables indefinidas ni errores de compilación.
- Build y verify en verde.
- Sin secretos nuevos.
- Confirmación visual, SonarCloud y Railway cuando corresponda.
