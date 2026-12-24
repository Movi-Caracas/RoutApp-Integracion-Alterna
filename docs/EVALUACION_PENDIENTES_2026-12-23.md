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

## Resumen ejecutivo

El proyecto tiene una base integrada amplia, pero la finalización todavía depende de cinco áreas:

1. Verificación real de QA en navegador, despliegue y servicios externos.
2. Persistencia definitiva de perfiles y datos de usuario.
3. Cierre completo de i18n en `/sistema`.
4. Paridad final de voz/TTS y navegación por voz.
5. Limpieza de textos, terminología y estados de simulación que todavía presentan diferencias.

## Estado contrastado contra la auditoría `BUG-01`..`BUG-33`

| Estado | Área | Evidencia actual |
| :--- | :--- | :--- |
| Implementado | Laura — navegación por comandos en `/sistema` | `VoiceSheet` ya maneja `openPay`, `openContratiempos`, `openTerminales` y `openTour` sin exigir `data`, y cierra el modal antes de actuar en `SistemaApp.jsx`. |
| Implementado | GPS inicial en `/sistema` | `locateUserGps()` actualiza `here` con `nearestNodeKey(...)`, por lo que ya deja de depender permanentemente de Plaza Venezuela. |
| Implementado | Perfil local | `saveLocalProfile()` persiste teléfono, sexo, edad, perfil, verificación, NFC y bloqueo en `localStorage`; además se cargan perfiles con `loadLocalProfile()`. |
| Parcial | Consulta por voz en `/sistema` | `query` usa `voiceQuery(data)`. `voiceQuery()` todavía tiene una ruta local basada en `parseTrip`/`raptor`; no se observó la integración completa con `locateAndGuide` o las rutas consolidadas. |
| Parcial | Voz femenina consistente | Laura comparte `speakLauraText()` y `resolveSpeechLang()`, pero `SistemaApp.jsx` conserva `speak(text, lang)` mediante la implementación local. Falta confirmar que todos los avisos usan TTS Laura y no `speechSynthesis` directo. |
| Parcial | Idioma real en `/sistema` | El estado `lang` y `setLang` están conectados a `movi_lang`, documentos y varias traducciones mediante `tSys()`. Todavía existen texto visible y funciones con cadenas españolas directas. |
| Parcial | Persistencia de perfil en backend | El guardado local existe, pero no se observó una escritura completa en `/api/auth/me` o una sincronización autenticada equivalente al actualizar `ProfileTab`. |
| Parcial | Terminología `"Eventos"` | Todavía aparecen usos en analítica/admin y dentro de módulos heredados. La interfaz de movilidad ya usa `Contratiempos`, pero hace falta la limpieza integral. |
| Pendiente de confirmación | QA visual `/parada` y `/sistema` | Hay scripts de verificación, pero faltan evidencias reales de Playwright: consola limpia, 4xx/5xx y renderizado de anuncios en navegador. |
| Pendiente de confirmación | Deploy Railway | El código y los documentos indican despliegue como objetivo, pero no se confirmó `SUCCESS` ni salud HTTP en esta evaluación. |
| Pendiente de confirmación | SonarCloud Quality Gate | No se confirmó un Quality Gate `OK` de la rama actual. |

## Pendientes por prioridad

### P0 — Experiencia y datos críticos

1. **Cerrar la consulta por voz real en `/sistema`**
   - Conectar `query` con `locateAndGuide`, búsqueda consolidada o el mismo flujo usado por `GlobalSearchBar`.
   - Confirmar que cierre el modal, cambia a `tab='rutas'` y muestra el recorrido completo.
   - Evitar depender solo del grafo estático local cuando existen rutas consolidadas disponibles.

2. **Unificar todas las respuestas y acciones de Laura**
   - Mantener las acciones sin `data` correctamente desconectadas de un requisito innecesario.
   - Verificar `openTab`, `query`, `openPay`, `openContratiempos`, `openTerminales` y `openTour` en móvil y escritorio.
   - Confirmar que el CSS compartido de Laura cubra `/parada` y `/sistema`.

3. **Confirmar la voz activa**
   - Sustituir o envolver todas las llamadas directas a `speechSynthesis` por el cliente compartido de Laura.
   - Verificar que se conserve voz femenina, idioma `es/en/pt/zh/ru/fa/tr` y cancelación al cambiar de idioma.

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
