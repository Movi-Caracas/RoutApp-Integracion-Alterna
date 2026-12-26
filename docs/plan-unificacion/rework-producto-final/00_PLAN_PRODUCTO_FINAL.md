# Plan Maestro de Producto Final — RoutApp (Ecosistema Único)

> **Propósito:** Elevar RoutApp (Parada Inteligente `/parada` + Movi-Caracas `/sistema`) al estándar de **producto final real para jurado estético y evaluación técnica de backend**, eliminando por completo vistas de prueba, simulaciones falsas, duplicaciones de búsqueda/IA y la visión de cámara 3D.

---

## 0. Reglas de Ejecución (Obligatorias)

- **Metodología vigente:** seguir `AGENTS.md` y las instrucciones aplicables de `.github/instructions/`. No fijar proveedor o modelo en este plan ni enviar código/secretos a servicios externos. Antes de delegar, comprobar el proxy local y usar el flujo autorizado vigente. Revisar la rama y los cambios existentes antes de editar; no sobrescribir trabajo ajeno.
- **Sin publicación no autorizada:** no hacer commit, push ni deploy sin aprobación explícita del usuario. La verificación de SonarCloud/Railway es evidencia de cierre, no autorización para publicar.
- **MCP `context7`:** Consultar antes de tocar React / Tailwind / Leaflet / Web Speech API cuando se requiera referencia actualizada.
- **Verificación tras cada bloque:** usar los comandos requeridos por las instrucciones vigentes; para frontend, `npm run build:app`; para E2E, iniciar primero el gateway y ejecutar `npm run verify`. No asumir un número fijo de pruebas: registrar el resultado observado.
- **Cierre de release:** navegador en las superficies y tamaños objetivo, Quality Gate de la rama objetivo y Railway deben tener evidencia actual. Si alguno no puede comprobarse, queda pendiente; no se sustituye con un estado anterior ni con una afirmación en un checklist.

---

## 1. Principios de Arquitectura del Producto Final

1. **Un Solo Ecosistema con Login Unificado (`/`):**
   - `es_parada = true` → **Superficie Tótem (`/parada`)**: interfaz adaptada a pantalla de parada inteligente (vertical `9:16` / kiosco `1280×800`).
   - `es_parada = false` → **App Nativa de Movilidad (`/sistema`)**: interfaz adaptada a usuario diario (pasajero) o conductor, sin marcos de teléfono simulados, sin barras de demo ni vista previa dividida (`split`).
2. **Estética Única (Identidad Visual de Parada en Toda la App):**
   - `/sistema` adopta exactamente el lenguaje visual de `/parada`: fondo del Ávila (`avila.webp`) + `AmbientBackground`, glassmorphism limpio (`--nx-surface` / `--rt-glass-bg`), paleta navy `#031844` · azul `#0073FF` · cielo `#3B9EFF`, tipografía `Space Grotesk` + `Inter`, contraste WCAG AA.
   - Vistas **compactas y simplificadas**, diseñadas como producto final comercial (sin tarjetas redundantes ni textos de depuración/demo); texto, iconos, badges y estados deben ser legibles en temas claro y oscuro, con WCAG AA cuando aplique, y sin perder las métricas ni acciones existentes.
3. **Laura Idéntica en Ambas Superficies (`apps/routapp/src/shared/laura/`):**
   - Reemplazar la hoja simplificada actual de `/sistema` (`LauraMobileSheet`) por la **misma interfaz y experiencia exacta de Laura en `/parada`** (`AiAuroraBlob`, `laura-stage` dock flotante + overlay de foco, voz STT + `/api/tts` + fallback español + entrada de texto + quick replies + acciones de UI), adaptada limpiamente a pantallas móviles y consciente de `surface: 'parada' | 'sistema'`.
   - En `/sistema`, las consultas de voz deben llegar a `locateAndGuide` o al motor de rutas consolidadas/flujo de `GlobalSearchBar`; los comandos `openTab`, `openPay`, `openContratiempos`, `openTerminales` y `openTour` no deben exigir datos que no utilizan.
   - Mantener el idioma elegido de la app en respuestas y voz; los chips frecuentes deben producir respuestas deterministas y útiles, no caer en una respuesta genérica por falta de un proveedor de IA.
   - Reutilizar el cliente de voz/TTS de Laura para las respuestas del sistema; no añadir llamadas paralelas directas a `speechSynthesis` en la app.
4. **Cero Simulaciones Falsas · 100% Datos Reales:**
   - Eliminar `SimClock`, `DemoSteps`, `SectionHint`, `DEMO_PAX`, `stepBuses`, `randomIncident`, `simulateMetroInc`, cuentas demo locales y banners de "Simulación / Vista previa".
   - Todo dato mostrado en UI (rutas, paradas, unidades GPS en vivo, ocupación/aforo, tasa BCV, chat IA, alertas) proviene exclusivamente de `services/gateway`.
5. **Módulo Conductor Consolidado en Una Sola Pestaña (Sin Visión por Cámara 3D):**
   - Eliminar por completo toda referencia y UI de cámara 3D (`DepthView`, `BusTopView`, `CapacityMatrix`, `CAMQ`, `simulateObject`, `simulateGroup`, conteo por cámara).
   - Unificar todo el apartado del conductor en **una sola pestaña limpia y operativa** con periféricos reales funcionando: GPS Bluetooth (`GpsBlePanel` / `BUS_GPS`), Validador QR HID (`QrHidValidator`), telemetría GPS real (`/api/gps/live`, `/api/gps/history/:id`) y aforo real (`/api/v1/unidades/:id/aforo`).
6. **Buscador Único Real de Movilidad Dentro de `/parada`:**
   - Extraer el motor completo de búsqueda y selección de rutas de Movilidad (`280 rutas + 2,619 paradas + /api/geocode + /api/routes/nearest` con tramo a pie + bus + mapa/rastreo GPS en vivo) a `apps/routapp/src/shared/geo/` y usarlo directamente en `/parada`, reemplazando el flujo limitado heredado.
   - La cartografía debe usar proveedores y URL compatibles con sus condiciones, conservar la atribución requerida y no evadir bloqueos ni límites. Ocultar cada mosaico fallido y disponer de un fallback atribuible para no presentar imágenes de error como un mapa válido.

---

## 2. Orden Estricto de Bloques

| Bloque | Nombre | Checklist | Dependencia |
| :---: | :--- | :--- | :--- |
| **1** | Laura Exactamente Igual en `/parada` y `/sistema` | [`CHECKLIST_BLOQUE_1_LAURA_UNICA.md`](./CHECKLIST_BLOQUE_1_LAURA_UNICA.md) | Ninguna |
| **2** | Estética Parada en `/sistema` + App Nativa Sin Vista Previa ni Demos | [`CHECKLIST_BLOQUE_2_ESTETICA_PARADA_Y_APP_NATIVA.md`](./CHECKLIST_BLOQUE_2_ESTETICA_PARADA_Y_APP_NATIVA.md) | Bloque 1 |
| **3** | Conductor en Una Sola Pestaña + Periféricos Reales + Cero Cámara 3D | [`CHECKLIST_BLOQUE_3_CONDUCTOR_PERIFERICOS_REALES.md`](./CHECKLIST_BLOQUE_3_CONDUCTOR_PERIFERICOS_REALES.md) | Bloque 2 |
| **4** | Buscador Real de Movilidad en `/parada` (Mismo Mecanismo y Mapa) | [`CHECKLIST_BLOQUE_4_BUSCADOR_UNIFICADO_PARADA.md`](./CHECKLIST_BLOQUE_4_BUSCADOR_UNIFICADO_PARADA.md) | Bloque 2 |
| **5** | QA Integral de Producto Final, Datos Reales y SonarQube | [`CHECKLIST_BLOQUE_5_QA_REAL_Y_SONAR.md`](./CHECKLIST_BLOQUE_5_QA_REAL_Y_SONAR.md) | Bloques 1–4 |

Los criterios de Laura, contraste y mosaicos de mapa se incorporan a los bloques 1, 2 y 4; el bloque 5 debe validar su integración sin reemplazar navegación, rutas, métricas, solicitud de unidad, paradas ni rutas cercanas.
