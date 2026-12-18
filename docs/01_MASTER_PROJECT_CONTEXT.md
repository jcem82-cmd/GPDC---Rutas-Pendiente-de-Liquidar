# 01 — MASTER PROJECT CONTEXT
## PDC Analytics Center · Estado Técnico Completo

**Versión vigente:** v2.16 | **Última actualización:** 23/11/2026 (Rutas · Tableros: % Vigente por canal/país — ver §23 y CHANGELOG 23/11/2026; antes 30/10/2026: gestión de usuarios etapa 3; antes: auditoría OWASP + parche XSS chat / retiro de users.js — ver CHANGELOG 29/10/2026) | **Estado:** Producción ✅

---

## 1. Visión del Proyecto

**PDC Analytics Center** es la plataforma corporativa de Business Intelligence del Grupo PDC. Centraliza todos los dashboards ejecutivos financieros y operativos bajo un único punto de acceso con autenticación unificada, diseño corporativo consistente y arquitectura escalable.

**Principio rector:** una plataforma, no dashboards individuales. Todo nuevo dashboard se integra sin modificar la arquitectura existente.

**Cambio de arquitectura más importante de esta versión:** se introdujo **`js/pdc_data_bridge.js`** (PDCBridge) — módulo compartido que convierte `index.html` en la **fuente única de verdad real** (no solo declarada) para todos los KPIs de Rutas. Antes, cada tarjeta y cada dashboard país tenía sus propios números escritos a mano; ahora se calculan en tiempo de ejecución leyendo `index.html` en vivo. Ver §7.

---

## 2. Arquitectura del Sistema

```
PDC Analytics Center
│
├── login.html              ← Autenticación única (Supabase Auth) · 12 usuarios · 3 roles
├── analytics.html          ← Portal Hub · cards con KPIs EN VIVO vía PDCBridge
│
├── index.html              ← Dashboard Liquidación de Rutas (fuente única de verdad) · filtro Mundos (Vikingo/PDC Brands) · AVON (Bodega=35030) clasificado en Brands + tarjeta propia (22/10/2026)
├── historico.html          ← Histórico de Rutas · solo lectura · filtro Mundos (Vikingo/PDC Brands) y clasificación AVON replicados
├── historico_index.json    ← Manifiesto de snapshots publicados (auto-regenerado por Action, NUEVO 10/08, automatizado 21/08)
├── vacaciones.html         ← Vacaciones del Equipo · multipaís GT/ESV/PE · datos en Supabase · trimestre automático · historial (NUEVO 24/11/2026, ver §25)
├── vacaciones_gt.html      ← Vacaciones Equipo GT · calendario de vacaciones y cobertura · solo lectura salvo admin (NUEVO 24/11/2026, ver §24)
├── cash_today.html         ← Dashboard Cash Today · dataset propio (no conectado a PDCBridge)
├── admin.html              ← Panel administrativo · chat Supabase
├── wrangler.jsonc          ← Config del espejo Cloudflare Workers (assets estáticos, NUEVO 06/08)
│
├── regional/index.html     ← Consolidado Regional · KPIs EN VIVO vía PDCBridge (GT·SV·PE)
├── peru/index.html         ← Dashboard Perú · KPIs EN VIVO vía PDCBridge
├── elsalvador/index.html   ← Dashboard El Salvador · KPIs EN VIVO vía PDCBridge (NUEVO 10/07)
├── honduras/index.html     ← Existe en el repo pero SIN tarjeta en portal (sin datos reales)
│
├── (externo) Sistema de Colas ← tarjeta `colas` en analytics.html; abre http://siscolas.grupopdc.com:3000/dashboard (red corporativa, login propio). Repo: jcem82-cmd/sistema-colas-pdc (privado)
│
├── js/
│   ├── pdc_data_bridge.js  ← Fuente única de verdad — fetch + cálculo de KPIs Rutas
│   └── auth.js   (huérfano desde 29/10/2026: users.js eliminado)
│
└── docs/
    ├── 01_MASTER_PROJECT_CONTEXT.md  ← este archivo
    ├── 02_CHANGELOG.md               ← historial detallado de Cash Today
    ├── CHANGELOG.md                  ← historial detallado de Rutas/PDCBridge/Hub
    ├── 03_ROADMAP.md
    ├── 04_PROJECT_RULES.md
    └── 05_README.md
```

> **Honduras:** eliminado por completo de `regional/index.html` (tarjeta, tabla "Resumen por País y Canal", sección "Por País") — no hay movimiento real de rutas para ese país. `honduras/index.html` sigue existiendo como archivo pero no tiene tarjeta de acceso en el portal.

### Flujo de sesión
```
login.html  →  sessionStorage[pdc_session] (TTL 8h)
    → analytics.html (portal hub)
        → sessionStorage[pdc_user] (legacy compat)
        → index.html / cash_today.html / regional / peru / admin.html
```

---

## 3. Repositorio y Despliegue

| Recurso | Valor |
|---|---|
| Repo | `jcem82-cmd/GPDC---Rutas-Pendiente-de-Liquidar` (branch: main) |
| Live Portal | https://jcem82-cmd.github.io/GPDC---Rutas-Pendiente-de-Liquidar/analytics.html |
| Despliegue | GitHub Pages · GitHub Actions (`.github/workflows/deploy.yml`) |
| Método | PUT directo vía GitHub REST API |
| Archivos grandes (>1MB, ej. `cash_today.html`) | Git Trees API → blob SHA → `GET /git/blobs/{sha}` con `Accept: application/vnd.github.raw` |

### Histórico de Rutas — visor de solo lectura (desde 10/08/2026)
Consulta snapshots pasados de `index.html` directamente del historial de commits de GitHub — no duplica almacenamiento, no toca la lógica en vivo. Replica el "Resumen General" con fidelidad (mismas fórmulas `RK()`/`RCC()`/`RC()`, mismo filtro `notLiq()`).

| Aspecto | Detalle |
|---|---|
| Acceso | Requiere `"historico"` en el arreglo `dashboards` del perfil del usuario en Supabase (no se agrega automáticamente a nadie) |
| Fuente de datos | `raw.githubusercontent.com/{sha}/index.html` por snapshot — NO la API de commits de GitHub (límite 60/hora sin auth, riesgo real con varios usuarios en la misma IP de oficina) |
| Índice de snapshots | `historico_index.json` — **auto-regenerado** por `.github/workflows/update-historico-index.yml` tras cada commit "Actualizacion..." a `index.html` (desde 21/08/2026; antes era mantenimiento manual, causó incidencia de 11 días desactualizado) |
| Filtros del detalle | País, Estado (Facturación), Estado Real (Despacho) — combinables |
| Exportar PDF | Incluye KPIs, tarjetas por país, gráficas (capturadas como imagen vía `Chart.js.toBase64Image()`) y detalle de rutas completo según filtros activos |

### Espejo de contingencia — Cloudflare Workers (desde 06-10/08/2026)
Motivado por el incidente de GitHub Actions/Pages del 06/08/2026 (~15:22–~00:05 UTC, publicaciones correctamente commiteadas al repo pero sin poder desplegarse en Pages durante varias horas). Cloudflare se conecta al mismo repo (`main`) vía GitHub App, con build propio e independiente de GitHub Actions — no depende de `deploy.yml`.

| Recurso | Valor |
|---|---|
| URL espejo | `https://pdc-analytics.jcem82.workers.dev` |
| Config | `wrangler.jsonc` (raíz del repo) — assets estáticos, sin build step |
| Acceso GitHub App | Restringido únicamente a este repositorio (mínimo privilegio) |
| Estado de seguridad | Subdominio público `workers.dev` — **NO compartir** hasta activar Cloudflare Access (pendiente, autorizado) |
| Actualización | Automática en cada push a `main` — mismo flujo de publicación de Excel de siempre, sin pasos adicionales para Charly |

### ⚠️ Incidencia conocida de CI/CD — GitHub Actions
El workflow usa `concurrency: {group:"pages", cancel-in-progress:true}`. Publicaciones cercanas en el tiempo pueden cancelar un deploy a medias y dejar el siguiente en estado inconsistente (falla rápida en el paso "Deploy to GitHub Pages"). **Recuperación:** disparar `workflow_dispatch` (ejecución nueva, no "rerun") vía API. Puede requerir 2-3 intentos si el problema es de fondo (backend de GitHub), no solo de Actions.
**Recomendación pendiente (no implementada):** cambiar `cancel-in-progress` a `false`.

### SHAs de producción (10/07/2026) ← ACTUALES
| Archivo | SHA |
|---|---|
| `index.html` | `2ff9029be8d9` |
| `analytics.html` | `6162f13a9992` |
| `login.html` | `0096f0b23f43` |
| `admin.html` | `58dfe775739a` |
| `regional/index.html` | `ec0156003e5a` |
| `peru/index.html` | `70588d72c6ba` |
| `elsalvador/index.html` | `b1a954c1a430` **← NUEVO** |
| `honduras/index.html` | `c2014b3adf9a` |
| `cash_today.html` | `700951b6b79d` |
| `js/pdc_data_bridge.js` | `174ac5c4cb3d` |
| `js/auth.js` | `451f86c4c443` |
| `js/users.js` | _eliminado 29/10/2026_ |
| `cash_summary.json` | `dbd36921d44a` |

### Sesión 10/07/2026
- **Restricción de acceso por país** implementada en `index.html` y `cash_today.html`: usuarios con `pais` asignado en `PDC_USERS` (GT/ESV/PE) ahora ven únicamente su país en los filtros de Rutas y Volumetría — antes veían todos los países pese a tener el campo `pais` en su perfil.
- **Fix de sesión en caché:** el Auth Bridge de `index.html` no aplicaba la restricción si el usuario ya tenía una sesión abierta antes del fix (sessionStorage persistente). Corregido con auto-reparación: si `pdc_user` existe pero le falta `pais`, se completa desde `pdc_session` sin exigir reinicio de sesión.
- **`elsalvador/index.html` (nuevo):** dashboard dedicado para El Salvador, replicando el patrón de `peru/index.html` (mismo esquema de tabs, KPIs, zonas). Antes, la tarjeta "El Salvador" del Hub apuntaba al mismo `index.html` genérico — ahora tiene su propio archivo, conectado a PDCBridge desde el inicio. `analytics.html` actualizado para apuntar ahí.
- `login.html`: estadísticas de landing (rutas/países/usuarios) conectadas vía PDCBridge + `PDC_USERS.length`. Mención a Honduras eliminada de la descripción del módulo Rutas.
- Eliminados 3 usuarios sin operación real: Carlos Reyes, Maria Funez, TEAM Honduras (`pais:'HN'`) de `PDC_USERS` en `login.html` y `analytics.html`.
- **`hub.html` eliminado del repositorio** — prototipo de Hub anterior a `analytics.html`, huérfano (sin enlaces activos, base de usuarios propia desactualizada).
- `analytics.html`: descripción de "Consolidado Regional" corregida (ya no menciona Honduras).

### Sesión 20/07/2026
- **Multi-select de país (mejora funcional):** el filtro de país ahora permite seleccionar más de uno (ej. GT+ESV) en `index.html`, `cash_today.html` (filtro principal) y `cartas_salida.html`. **Regla de gate confirmada por Charly:** habilitado ÚNICAMENTE para usuarios SIN país asignado en sesión (admin/regionales) — usuarios con `pais` (GT/ESV/PE) conservan sin cambios la restricción de acceso del 09/07/2026.
- **Patrón de implementación (reutilizable para futuros filtros de país):** el `<select>` original se oculta vía `style.display='none'` pero permanece en el DOM — cero impacto en rutas de código legacy. Se inyecta un dropdown con checkboxes (`window._PDC_PAIS_MULTI` en `index.html`, `window._PDC_CT_PAIS_MULTI` en `cash_today.html`) con etiqueta dinámica. `cash_today.html` centraliza la comparación en dos helpers nuevos: `pdcPaisOk(sel,p)` (evalúa string legacy o array multi) y `pdcGetPais()`.
- `cartas_salida.html`: el widget tiene un gate adicional `paises.length>1` — hoy el dataset solo contiene GT, por lo que se activará automáticamente en cuanto se cargue el Excel multi-país (ESV/PE), sin requerir otro deploy.
- Fuera de alcance (decisión documentada, no pendiente): `vol-chart-pais` en Cash Today (su opción "Ambos países" ya cubre GT+ESV) y los selectores de módulo `cst-pais`/`pres-pais` (Costos/Presupuesto) — son selectores de módulo, no el filtro principal.
- Validado: `node --check` en los 11 bloques de script de los 3 archivos + prueba funcional en Node (12/12 aserciones, modo legacy y multi).
- **Extensión misma sesión:** multi-select en filtros Canal, Responsable y Rango de `index.html` — a diferencia del anterior, SIN gate de rol/país (aplica a todos los usuarios). Función genérica reutilizable `pdcInitMultiFilter()` — única fuente de verdad para los 3 filtros, deduplica opciones repetidas del `<select>` origen solo en la vista.

**Tokens de publicación (actualizado 20/07/2026):** `cash_today.html` migrado a Supabase Edge Function `github-publish` — ya NO tiene token embebido. **`index.html` (Rutas) SIGUE teniendo el token fine-grained fragmentado embebido en texto plano** (`_tR1`/`_t`) — pendiente de la misma migración, autorizado para próxima sesión. **[RESUELTO 28-29/09/2026 — ver §21]** No asumir que el token de `index.html` es seguro de dejar así por más tiempo del necesario.

### Sesión 29/10/2026 — Auditoría OWASP Top 10 (2025)
- **Hallazgos abiertos (ver ROADMAP FASE 19):** (1) los datos operativos viven embebidos en HTML públicos y el repo es público — el login protege la vista, no los datos (A01, arquitectónico); (2) `index.html?pdc_token=` acepta un JSON base64 sin verificar (A01/A07); (3) la Edge Function `github-publish` no está versionada en el repo, no se pudo verificar que exija rol admin (A06); (4) SRI pendiente en Chart.js/SheetJS; (5) CSP solo en `analytics.html`.
- **Gestión de usuarios (30/10/2026, FASE 20):** escrituras de usuarios SOLO por la Edge Function `admin-users` (`supabase/functions/admin-users/`; `service_role` únicamente en servidor; valida admin activo en BD; solo @grupopdc.com; sin Honduras; contraseña temporal una sola vez + `force_password_change`; inactivar = `activo=false` + bloqueo en Auth, nunca borrar). Bitácora inmutable `user_audit` (solo lectura admin). UI: `js/user_admin.js` montado en `analytics.html` (panel anterior como respaldo). Despliegue: `docs/sql/README_admin-users.md`.
- **Resuelto en BD (29/10/2026):** `chat_messages` ya NO es público (RLS para `authenticated`: usuario solo su conversación, admin todo; `cc_widget.js` envía la sesión del usuario); `profiles_guard` (trigger) impide que un no-admin cambie `rol`/`pais`/`sedes`/`dashboards`/`activo`/`email`/`nombre`; `anon` sin escritura en `profiles`. Modelo vigente de `profiles`: RLS con 4 políticas (admin lee/actualiza todo vía `is_admin()`; usuario lee su fila y actualiza solo flags). Scripts en `docs/sql/`.
- **Resuelto:** XSS almacenado en chat (admin.html, cc_widget.js, index.html), `users.js` retirado, `supabase-js` fijado al archivo local, `cc_widget.js` autenticado con la sesión del usuario.
- **Restricción de arquitectura:** el repo NO puede pasar a privado sin romper la plataforma (GitHub Pages en repo privado + lecturas sin token a `raw.githubusercontent.com`/API de GitHub). La salida es sacar los datos del repo (Supabase + RLS), no ocultar el repo.

---

## 4. Tecnologías (versiones canónicas)

| Capa | Tecnología | Versión |
|---|---|---|
| Frontend | HTML5 · CSS3 · JavaScript ES6+ vanilla | — |
| Gráficas | Chart.js · jsdelivr CDN | 4.4.1 |
| Excel/datos | SheetJS · cdn.sheetjs.com | 0.20.0 |
| Tipografía | Inter · Google Fonts | 300–800 |
| Chat soporte | Supabase | `pytsrgtcjytjztwdlvux.supabase.co` |
| Hosting | GitHub Pages | — |

---

## 5. Usuarios y Roles

**Arquitectura de autenticación (actualizada 20/07/2026):** migrada de `PDC_USERS` local (arreglo con contraseñas en texto plano, expuesto públicamente vía GitHub Pages) a **Supabase Auth + tabla `profiles`** con Row Level Security. 12 usuarios activos (3 removidos previamente por falta de operación real: Carlos Reyes, Maria Funez, TEAM Honduras).

- `login.html` valida contra `supabase.auth.signInWithPassword()`; ya no contiene ningún arreglo de usuarios ni contraseñas.
- `analytics.html` (panel de administración) lee/actualiza usuarios desde la tabla `profiles` vía cliente Supabase — ya no tiene copia local de usuarios. **La antigua Regla de sincronización dual `login.html`/`analytics.html` queda obsolecida**: ahora ambos archivos leen de la misma fuente (Supabase), no hay nada que sincronizar manualmente.
- Primer login post-migración: pantalla obligatoria de cambio de contraseña (`profiles.force_password_change`).
- `pdcToggleUser()` (activar/desactivar usuario) persiste en `profiles.activo` — efecto inmediato en cualquier dispositivo, ya no depende de `localStorage` del admin.
- Función `public.is_admin()` (SECURITY DEFINER en Supabase) evita recursión RLS en las políticas de admin.
- `js/supabase.min.js`: librería `@supabase/supabase-js` v2.110.7 vendorizada localmente en el repo (no CDN externo) — decisión tomada tras una caída confirmada de jsDelivr que rompió el login en producción durante la validación de esta migración.

**Pendiente — CRÍTICO:** `index.html` (dashboard Rutas) tiene el **mismo problema** que tenía `cash_today.html`: un token GitHub fine-grained embebido en texto plano (variables `_tR1` y `_t`, líneas ~3388/3416) para su propio botón de auto-publicación — mismo patrón, misma exposición pública vía GitHub Pages. Hallazgo del 20/07/2026, **NO resuelto** — autorizado por Charly para próxima sesión. Aplicar la misma corrección ya construida hoy: eliminar el token, agregar `index.html` a la allowlist de rutas de la Edge Function `github-publish` (ya existe y funciona), y actualizar el flujo de publicación de `index.html` para llamarla en vez de hacer PUT directo. **[RESUELTO 28-29/09/2026 — ver §21]**

---

## 6. Estado de Datos — Rutas (corte 30/06/2026, `index.html`)

| Indicador | Valor |
|---|---|
| Total RAW | 491 registros |
| Pendientes (activas) | 491 |
| Vencidas Facturación | 30 (6.1%) |
| Vencidas Despacho | 12 (2.4%) |
| +15 días vencidas | 1 |
| Valor total (USD equiv.) | $4.93M |

### Desglose por país (validado, fuente: PDCBridge en vivo)
| País | Activas | Vencidas Fact. | Vencidas Desp. | Monto USD |
|---|---|---|---|---|
| Guatemala | 273 | 4 (1.5%) | 3 (1.1%) | $3.31M |
| El Salvador | 66 | 3 (4.5%) | 2 (3.0%) | $763.7K |
| Perú | 152 | 23 (15.1%) | 7 (4.6%) | $851.7K |
| Honduras | — | — | — | Sin datos reales — eliminado del portal |

---

## 7. Motor de Cálculo — Fuente Única de Verdad (ACTUALIZADO v2.0)

### 7.1 Regla de negocio (sin cambios, validada exhaustivamente esta versión)
```javascript
notLiq = d => d['Estado (Facturación)'] !== 'Liquidada' && d['Estado Real'] !== 'Liquidada'
Vencidas (oficial) = d['Estado (Facturación)'] === 'Vencidas'   // coincide con panel de carga Excel
Vencidas Despacho  = d['Estado Real'] === 'Vencidas'            // metrica independiente, NO intercambiable
```

### 7.2 PDCBridge — arquitectura nueva (`js/pdc_data_bridge.js`)
Módulo compartido, reutilizable, que en tiempo de ejecución:
1. Hace `fetch()` de `index.html` (ruta resuelta vía variable `PDC_MASTER_PATH`, definida ANTES del `<script src="js/pdc_data_bridge.js">` en cada página — `'index.html'` en la raíz, `'../index.html'` en subcarpetas).
2. Extrae `RAW`, `KPI_TOTALS`, `FX_DEF` del HTML fuente (`FX_DEF` no es JSON válido — contiene expresiones tipo `1/7.63627` — se evalúa como literal JS controlado, no con `JSON.parse`).
3. Calcula KPIs por país con `PDCBridge.kpis(data, pais)`.

**Consumido por:**
- `analytics.html` — tarjetas `rutas`, `elsalvador`, `peru`, `regional` + hero KPIs regionales.
- `regional/index.html` — headline, tarjetas GT/SV/PE, tabla "Resumen por País y Canal" (desglose por `Canal2`), pestaña "Por País".
- `peru/index.html` — Resumen completo (7 KPIs), zonas, top transportistas, tabla Detalle, con refresco del punto actual en las series históricas de 6 meses (el histórico previo se conserva, no se recalcula — no hay fuente para reconstruirlo).

**⚠️ Bug ya corregido (no repetir):** la primera versión de `pdc_data_bridge.js` usaba `fetch('index.html')` con ruta fija — funcionaba en la raíz pero causaba auto-fetch (self-fetch) en subcarpetas. Corregido con `PDC_MASTER_PATH`.

### 7.3 Pendiente — no conectado aún a PDCBridge
- **✅ RESUELTO (21/08/2026):** los montos en USD de Cash Today en `regional/index.html` (KPIs de Resumen, 4 tarjetas de la pestaña Cash Today, tarjetas "Efectivo" de "Por País", gráficas de tendencia/donut, tabla "Detalle Mensual") ya están conectados a datos reales. `cash_summary.json` se amplió con 3 campos nuevos (`mes_actual`, `ytd`, `serie_mensual` por país) generados en cada publicación de `cash_today.html` — ver §8.4 y `docs/02_CHANGELOG.md` [21/08/2026]. La tabla "Detalle Mensual" ahora se reconstruye dinámicamente (antes 6 filas fijas Ene-Jun; hoy tantas filas como meses lleve el año).
- **`peru/index.html` y `regional/index.html` como dashboards completos** (más allá de los KPIs ya conectados): estos SÍ están conectados para sus KPIs principales, PERO la tabla "Resumen por País y Canal" de Regional y algunos gráficos de tendencia histórica de Perú aún usan datos parcialmente estáticos donde no hay fuente histórica disponible.
- **⚠️ Patrón de riesgo confirmado (21/08/2026):** cualquier página que mezcle contenido en vivo (vía PDCBridge) con contenido estático en la misma vista corre el riesgo de que un reemplazo de texto genérico (ej. reemplazar "Junio 2026" por el mes actual) se aplique también sobre las secciones estáticas, generando una mezcla fecha-viva/cifra-congelada — peor que dejarlo todo estático. Ver incidencia y corrección en `docs/02_CHANGELOG.md` [21/08/2026]. Regla a seguir en futuras integraciones: cualquier reemplazo de texto por mes/fecha debe delimitarse explícitamente (por selector de página/sección) a las zonas que realmente tienen datos en vivo detrás.

---

## 8. Cash Today — Arquitectura de Publicación (REESCRITO v2.0 — cambio crítico)

### 8.1 Naturaleza de los datos
**Cada Excel publicado es un export histórico COMPLETO, no incremental.** Confirmado con el propietario: cada corte diario re-exporta todo el histórico desde el inicio real de cada operación (Santa Tecla desde jun-2025, San Miguel desde jul-2025, CDA desde ene-2026).

### 8.2 `publishToGitHub()` — lógica actual (reescrita 07/07/2026)
```javascript
currentR = newRecs;  // reemplazo directo y completo — SIN fusión, SIN deduplicación
```

**Historial de por qué se llegó a esto (no volver a intentar "merge inteligente"):**
| Versión | Clave de identidad | Resultado |
|---|---|---|
| v1 (original) | cajero+fecha+ticket+**importe** | Corrección retroactiva de monto en JDE → registro viejo nunca se elimina → **sobre-conteo** |
| v2 | cajero+fecha+ticket (sin importe) | Ticket no es único de forma confiable (muchos en blanco, sobre todo El Salvador) → transacciones distintas colisionan → **pérdida silenciosa de datos** |
| **v3 (actual)** | — sin clave — | **Reemplazo total del dataset en cada publicación.** Elimina la categoría entera de bug. |

### 8.3 Estado de datos (corte 06/07/2026)
| Sede | Registros | Total GTQ/USD (ene-jul 2026) |
|---|---|---|
| CDA | — | Q79,320,976.47 |
| Xela | — | Q14,728,587.00 |
| Santa Tecla | — | $21,562,942.95 (incluye histórico desde jun-2025) |
| San Miguel | — | $4,651,735.48 (incluye histórico desde jul-2025) |
| **Total `_R`** | **39,417 registros** | — |

### 8.4 Lección operativa clave
Toda reconstrucción de `_R` vía Python (flujo alterno: usuario sube Excel a este chat) debe:
1. Usar `pd.notna()` en **cada campo**, no solo en el importe — un campo de texto vacío (`Nombre usuario`) serializado sin chequeo produce `NaN` literal (inválido en JSON estricto, aunque Python lo acepta silenciosamente vía `allow_nan=True`).
2. Validar con `json.dump(..., allow_nan=False)` para forzar un error si algo se escapa.
3. Validar el resultado final con `JSON.parse()` en **Node**, no solo con `json.loads()` de Python — Python es permisivo con `NaN`/`Infinity`, el navegador no.

### 8.5 `cash_summary.json` — esquema ampliado (21/08/2026)
Generado dentro de `publishToGitHub()` en `cash_today.html`, en cada publicación real (aislado en `try/catch`, nunca bloquea el dataset principal si falla). Esquema actual:
```json
{
  "report_date": "2026-08-20",
  "anio": 2026,
  "transacciones_anio": 35746,
  "sedes": 4,
  "modulos": 10,
  "mes_actual": { "ym":"2026-08", "mes_abr":"Ago", "GT_usd":1519520, "GT_txn":1515, "SV_usd":1142967, "SV_txn":1665, "total_usd":2662487 },
  "ytd": { "GT_usd":15974527, "SV_usd":15249210, "total_usd":31223737 },
  "serie_mensual": [ { "ym":"2026-01", "mes":"Ene", "GT_usd":802611, "SV_usd":2515432, "total_usd":3318043 }, "... un objeto por cada mes desde enero hasta el mes actual" ]
}
```
- **Consumidores:** `analytics.html` (campos base: `report_date`, `transacciones_anio`, etc. — sin cambios) y `regional/index.html` (todos los campos, vía `pdcApplyCashData()`).
- **Conversión GTQ→USD:** reutiliza `_TC_MENSUAL`/`tcGTQ` — la misma fuente única de tipo de cambio de todo el dashboard, nunca una segunda fuente.
- **`serie_mensual` es de longitud variable** (crece cada mes) — cualquier consumidor debe iterar el array, nunca asumir un número fijo de meses (la tabla "Detalle Mensual" de `regional/index.html` tenía 6 filas hardcodeadas antes de este cambio; ver incidencia en `docs/02_CHANGELOG.md` [21/08/2026]).
- **Regla para futuras ampliaciones de este archivo:** si se agregan campos nuevos, todo consumidor debe seguir el mismo patrón de degradación segura ya establecido (`if(!cashSummary || !cashSummary.campoNuevo) return;` — nunca asumir que el campo existe, el archivo puede quedar en una versión anterior del esquema si el deploy de `cash_today.html` falla parcialmente).

---

## 9. Reglas de Negocio Críticas (Rutas)

| Regla | Detalle |
|---|---|
| **notLiq** | Excluye Estado(Fac)=Liquidada OR Estado Real=Liquidada |
| **Vencidas (oficial/hub/cards/Detalle)** | `Estado (Facturación) === 'Vencidas'` (o `Estado Real`, según módulo — ver fila siguiente) |
| **Vencidas Despacho** | `Estado Real === 'Vencidas'` — métrica independiente, NO intercambiable |
| **Vencidas ≥15 días (antigüedad real)** | `Rango Real` ∈ {'15 +'} → `EFECT.mas15` (hoja "Efectividad" del Excel) — **NO es lo mismo que "Vencidas" de negocio**. Ver incidente 23/07/2026 (§12): un panel titulado "≥15 días" mostró por error el conteo de negocio (Estado Real) durante varias sesiones — confundir estos dos criterios fue la causa raíz de múltiples reportes de Charly. `KPI_HIST.vencidas` = antigüedad (mas15); `KPI_HIST.vencidas_real` = negocio (Estado Real, solo mes vigente; histórico usa mas15 como mejor aproximación) |
| **KPI_TOTALS.mes_actual_pais** | `{mes, Guatemala:{total,vencidas}, "El Salvador":{...}, "Perú":{...}}` — Total Rutas = `Total Rutas (Gral)` sheet (= `totalByMon`, NO la hoja "Total Rutas" a secas, que es una ventana móvil distinta); Vencidas = `Estado Real` por país. Solo mes vigente — histórico por país no existe en el Excel, requiere carga manual (ver §12) |
| **Parseo de filas sin Moneda** | Antes se descartaban silenciosamente (perdían Pendientes/Vencidas reales) — corregido 23/07/2026: solo se descarta si falta `Numero de Despacho`. Sin Moneda → `Pais:'Otro'`, pero cuenta en totales generales |
| **Usuarios vía Supabase** | `login.html`/`analytics.html` leen `profiles` en Supabase — ya no hay arreglo dual que sincronizar (obsoleto desde 20/07/2026). **`profiles.ultimo_acceso`** (columna agregada 23/07/2026): login exitoso la actualiza (no bloqueante); Gestión de Usuarios la lee — antes leía `localStorage`, que solo reflejaba el navegador de quien viera el panel |
| **Honduras** | Sin datos reales — eliminado de Regional; `honduras/index.html` existe pero sin tarjeta |
| **PDC_MASTER_PATH** | Obligatorio definir antes de incluir `js/pdc_data_bridge.js` en cualquier archivo fuera de la raíz |
| **REGLA #19 — Tableros: canal_totals.pend/all** (07/08/2026) | Se calculan desde `routes` ("General (seguimiento)") + criterio `notLiq`, NUNCA desde la hoja "Total Rutas (Gral)" + `Estatus Real`. Antes numerador y denominador venían de hojas distintas del Excel que podían desincronizarse, produciendo % >100% en el módulo Tableros (ver §18). Con esta regla, `tot_pend` es por construcción ≥ numerador — el % nunca puede superar 100% |
| **REGLA #20 — KPI_HIST es acumulativo, nunca se reconstruye** (07/08/2026) | `KPI_HIST` (Tendencias KPI) se parte del arreglo YA embebido en la página; solo se actualiza/agrega la entrada del mes vigente con cálculo en vivo (`Estado Real==='Vencidas'`). Un mes se congela (`closed:true`) permanentemente SOLO cuando el nombre del archivo subido contiene "Cierre" (`/cierre/i` sobre `filename`). Nunca reconstruir el arreglo completo desde `Efectividad` ni desde la hoja "KPI" — esa hoja es un paleativo de referencia de Charly, no la fuente de datos. Ver §19 |
| **REGLA #21 — Toda variable nueva en `processWorkbook()` debe declararse Y usarse en el mismo commit** (10/08/2026) | RCA: el refactor del Comparador (`80cbf94`, 08/08) dejó `wsKPI` y `efData` referenciadas sin declarar (`ReferenceError`), y `showParseError()` referenciada sin definir — el resultado combinado dejaba la UI congelada en "Procesando..." con **cualquier** Excel, sin mostrar error. Antes de publicar un cambio a `processWorkbook()`, verificar con `node --check` Y con una simulación real (no solo sintaxis) que cubra el `return` completo de la función — la sintaxis válida no garantiza que todas las variables referenciadas existan en tiempo de ejecución. Ver CHANGELOG 10/08/2026 |
| **REGLA #22 — Tableros: % Vigente y universo por país** (23/11/2026) | `% Vigente = (Universo − Vencidas) / Universo`, con `Vencidas` = Vencidas Fact. de la ficha y `Universo` = `canal_totals[mon][canal].univ` (+ `univ_glt`/`univ_trad` en Mayoristas por columna `Territorio`), calculado en `processWorkbook()` desde `Total Rutas (Gral)` (mes vigente, columnas `Canal`/`Territorio`, filtrado por `Moneda`). Campo ADITIVO: `all`/`pend` siguen bajo REGLA #19. **Nunca** usar un universo sumado entre países en la ficha de un país (el 1,660 de Detalle = GT 925 + SV 582 + PE 153; GT Detalle = 97.62%). Una ficha debe mostrarse aunque el canal tenga 0 pendientes si tiene universo (ESV Detalle = 100%). Helper único: `pdcVigente()`. Ver §23 |

---

## 10. Validación Obligatoria antes de cualquier deploy

1. Modificar el bloque necesario (quirúrgico, nunca reconstruir)
2. Extraer todos los `<script>...</script>` del HTML final
3. Ejecutar `node --check` sobre cada uno
4. Si el bloque contiene datos (`_R`, `RAW`, etc.), validar también con `JSON.parse()` estricto en Node
5. Obtener SHA fresco inmediatamente antes de cada PUT
6. Evitar deploys consecutivos muy próximos (riesgo de condición de carrera en Pages — ver §3). Si falla, usar `workflow_dispatch`, no "rerun".

---

## 11. Historial de versiones

| Versión | Fecha | Descripción |
|---|---|---|
| **v2.10** | **07/08/2026** | **index.html · Tendencias KPI: nuevo Comparativo Mensual y Anual de Total de Rutas (MoM/YoY por país + total, mes cerrado vs. mes en curso) — ver §20** |
| v2.9 | 07/08/2026 | index.html · Tendencias KPI: KPI_HIST pasa a acumulación incremental + congelamiento permanente vía archivo "Cierre", backfill único del histórico 2022–07/26 — ver §19 |
| v2.8 | 07/08/2026 | index.html · Tableros: corrección de % >100% (RCA — canal_totals recalculado desde General/seguimiento+notLiq en vez de Total Rutas Gral+Estatus Real) — ver §18 |
| v2.7 | 06/08/2026 | Cash Today · Volumetría: desglose por cajero individual (AMAT I / AMAT II) dentro de Billetes, alcance CDA — ver §17 |
| v2.6 | 05/08/2026 | Facturación Mensual: correcciones post-revisión (tesorería 4 filas, gráfica en neto) — ver §16 |
| **v2.3** | **23/07/2026** | **Perú/ESV/Regional: histórico real, KPI_HIST expuesto en PDCBridge (vencidas vs vencidas_real), mes_actual_pais por país, fix fila sin Moneda, fix filtro Vencida, Último Acceso vía Supabase — ver §12** |
| v2.1 | 20/07/2026 | Multi-select de país (gate por rol) + multi-select en Canal/Responsable/Rango (todos los usuarios) — index.html, cash_today.html, cartas_salida.html |
| v2.0 | 07/07/2026 | PDCBridge (fuente única de verdad Rutas) · Honduras eliminado de Regional · Cash Today: publicación por reemplazo total (fin del ciclo de bugs de deduplicación) · rotación de tokens |
| v1.8 | 03/07/2026 | Regla de validación `node --check` obligatoria tras incidente de SyntaxError |
| v1.5 | 25/06/2026 | Auditoría completa · datasets 18/06 · tarjeta HN→ESV |
| v1.0 | 20/06/2026 | Lanzamiento inicial |

---

## 12. Sesión 23/07/2026 — Corrección integral Perú/ESV/Regional + Usuarios (v2.3)

### 12.1 Resumen ejecutivo
Sesión larga de corrección iterativa disparada por reportes reales de Charly tras publicar Excel. Los hallazgos se fueron descubriendo en cascada — cada fix reveló el siguiente problema. Detalle completo en `docs/02_CHANGELOG.md` (14 entradas del 23/07/2026); aquí solo el resumen arquitectónico permanente.

### 12.2 Etiquetas de período dinámicas (Perú, El Salvador, Regional)
Encabezados/período/tabla "Resumen Histórico" eran texto **100% estático** ("Junio 2026" fijo, nunca vinculado a datos). Se agregaron helpers `pdcMesInfo()`/`pdcReplaceTxt()` (duplicados en cada archivo, no en PDCBridge — arquitectura de módulos independientes) que recalculan el mes/año en runtime desde `KPI_TOTALS.report_month`, sin tocar HTML/CSS.

### 12.3 Historial mensual — de sobrescritura a acumulación real
Antes: el último mes se sobrescribía cada publish, perdiendo el mes anterior. Ahora: si `MESES[último] !== mesVigente` → `push()` (nueva posición); si es el mismo mes → update in-place. Aplicado en `peru/index.html`, `elsalvador/index.html`, `regional/index.html`.

### 12.4 KPI_HIST expuesto en PDCBridge (campo aditivo)
`js/pdc_data_bridge.js` ahora extrae también `KPI_HIST` de `index.html` (antes solo `RAW`/`KPI_TOTALS`/`FX_DEF`). Fuente: hoja "Efectividad" del Excel → array histórico desde 2022 con `{mes, vencidas, vencidas_real, total, pct}`.
- `vencidas` = antigüedad real (`EFECT.mas15`, columna "Rutas ≥15 días")
- `vencidas_real` = Estado Real='Vencidas' (regla de negocio), solo mes vigente; histórico usa `mas15` como aproximación
- **Regional/index.html** consume `KPI_HIST.vencidas` (antigüedad) para el panel "Tendencia Rutas Vencidas (≥15 días)"
- **index.html** (gráfica interna `cTend`, "Total Rutas vs Vencidas al Cierre") consume `KPI_HIST.vencidas_real` (negocio)
- **Nunca usar el mismo campo para ambos propósitos** — fue la causa de dos incidentes seguidos en esta sesión (ver CHANGELOG).

### 12.5 `KPI_TOTALS.mes_actual_pais` — Total Rutas/Vencidas por país (solo mes vigente)
Agregado a `index.html`. Fuente correcta (confirmada por Charly tras un primer intento fallido): `Total Rutas (Gral)` sheet (= `totalByMon`, la misma que ya alimentaba `total_by_moneda`) — **NO** la hoja "Total Rutas" a secas (ventana móvil de ~5 semanas, sin relación con la tabla dinámica real del Excel). Vencidas por país: `routes.filter(Pais=X && Estado Real==='Vencidas')`.
Consumido por `peru/index.html`/`elsalvador/index.html` para refrescar el mes vigente de sus históricos (con fallback al backlog pendiente en vivo si el campo no existe — Excel/versión anterior).

### 12.6 Parseo de Excel — fila con Moneda vacía ya no se pierde
`processWorkbook()` descartaba filas sin `Moneda` aunque tuvieran `Numero de Despacho` válido — causaba desfases de -1 en Pendientes/Vencidas (caso real: despacho 30302). Corregido: solo se descarta si falta `Numero de Despacho`. Sin Moneda → `Pais:'Otro'`, cuenta en agregados generales pero no en desgloses por país.

### 12.7 Histórico real Perú/ESV (Ene-Jun 2026)
`D.rutasTotal`/`D.rutasVencidas`/`D.efectividad`/`D.montoPEN` de ambos dashboards reemplazados con datos reales provistos por Charly (antes: placeholders idénticos y ficticios en ambos países). Efectividad histórica se **calcula**, no se carga: `(Total-Vencidas)/Total*100` — Charly confirmó que no requiere dato externo. Julio en adelante se autoactualiza vía `mes_actual_pais`.
**Pendiente:** histórico de Efectividad/Monto para Guatemala — no existe dashboard país dedicado para GT donde insertarlo.

### 12.8 Detalle de Rutas — filtro "Vencida" corregido
`bucket()` (en `peru/index.html`/`elsalvador/index.html`) clasificaba "Vencida" por `Rango Real` (antigüedad) en vez de `Estado (Facturación)`/`Estado Real` (criterio oficial) — el filtro podía mostrar 0 resultados aun con vencidas reales. Corregido para usar el mismo criterio que el resto de la plataforma.

### 12.9 Usuarios — Último Acceso real (Supabase)
`profiles.ultimo_acceso` (columna nueva, migración ejecutada por Charly vía SQL Editor). `login.html` la actualiza tras login exitoso (no bloqueante, sin `await`, con `.then(null,fn)`). `analytics.html` la lee en vez de `localStorage['pdc_access_log']` (que solo reflejaba el navegador de quien viera el panel — nunca el de otros usuarios).

---

## 13. Consolidación de Documentación (08/07/2026)

Existían **dos sets paralelos de documentación** (`docs/00-07_*.md` numerado y `docs/*.md` sin numerar) creados por sesiones distintas que no sabían de la existencia del otro. Diagnóstico y resolución:

| Par | Resultado |
|---|---|
| `MASTER_PROJECT_CONTEXT.md` vs `01_...md` | Mismo alcance (duplicado) → sin numerar marcado obsoleto |
| `CHANGELOG.md` vs `02_...md` | **Contenido único en ambos** → fusionados en `02_CHANGELOG.md` (40 entradas, cronológico) → sin numerar marcado obsoleto |
| `ROADMAP.md` vs `03_...md` | Idénticos (0 diferencias) → sin numerar marcado obsoleto |
| `PROJECT_RULES.md` vs `04_...md` | Numerado es superset (tiene Regla #14 adicional) → sin numerar marcado obsoleto |
| `README.md` vs `05_...md` | Numerado es superset (tiene mapa de docs adicional) → sin numerar marcado obsoleto |

**A partir de ahora, el set numerado (`docs/00-07_*.md`) es el único vigente.** Los archivos sin numerar se conservan solo por trazabilidad de Git, con una nota de obsolescencia en cada uno.

---

## 14. Sesión 29/07/2026 — Cartas de Salida: seguridad + correcciones + nueva funcionalidad

**Contexto:** `cartas_salida.html` presentaba el mismo patrón de riesgo de token embebido ya resuelto en `index.html` (06/07) y pendiente de confirmación desde la sesión del 23/07 — se resolvió en esta sesión junto con 2 bugs de datos encontrados durante la validación de una publicación de prueba, y 1 nueva funcionalidad solicitada.

### 14.1 Self-publish migrado a Edge Function (mismo patrón que `cash_today.html`)
`_CS_GH_TOKEN` (fine-grained PAT embebido, revocado por Secret Scanning — `401 Bad credentials`) eliminado por completo. Lecturas de GitHub sin token (repo público); PUT final delegado a `github-publish` (Supabase Edge Function, token custodiado server-side) vía JWT de sesión. Requirió que Charly agregara `'cartas_salida.html'` al `ALLOWED_PATHS` del Edge Function desde el Dashboard de Supabase (fuera del alcance de acceso de Claude, que solo cuenta con la publishable key).

### 14.2 Bug de zona horaria en `anio`/`mes` (mismo patrón ya corregido en `cash_today.html` v2.1-CT)
`new Date(fe).getFullYear()/.getMonth()` sobre un string ISO se interpreta como medianoche UTC; los getters locales (GT/SV = UTC-6) retroceden la fecha, reclasificando toda carta del día 1 de cualquier mes al mes anterior. Corregido derivando `anio`/`mes` directo del string (`fe.split('-')`), sin pasar por `Date`.

### 14.3 Detección de país por nombre de archivo (no por nombre de hoja)
`_csDetectPais()` solo miraba el nombre de la hoja interna del Excel; la convención real de Charly usa el nombre del archivo (`...ESV.xlsx`, `...Perú.xlsx`, sin sufijo = GT). Corregido: detección primero por `file.name`, con fallback a la lógica histórica por hoja para compatibilidad.

### 14.4 Multi-archivo (1 a 3, no limitante)
Input con `multiple`; `handleCSFile()` procesa cada archivo (país por nombre de archivo) y consolida en un único dataset antes de publicar. Prueba real: 3 archivos → 20,032 registros (GT 14,118 · ESV 5,584 · PE 330).

### 14.5 Sección "Motivo: Cliente No Pagó"
KPI + tendencia mensual + tabla de detalle en tab Análisis, con filtro que ignora el dropdown de Motivo (siempre visible). Validado contra datos reales: exclusivo de Perú, 106/330 cartas (32.1%).

**Archivos modificados en toda la sesión:** únicamente `cartas_salida.html` (4 deploys independientes, cada uno validado con `node --check` y verificado post-deploy vía Git Blob API).

---

## 15. Sesión 31/07/2026 — Cartas de Salida: parseo, trazabilidad y sincronización del Hub

### 15.1 Matching de motivo normalizado (no depender de capitalización)
Los países escriben el mismo motivo con capitalización distinta (`'Cliente No Pagó'` en PE vs `'Cliente no Pagó'` en GT). El match por texto exacto excluía 60 registros de GT en silencio. Se agregó `_csNormalize()` (minúsculas + `NFD` sin diacríticos) y el módulo agrupa **todos** los índices de `meta.motivos` que normalicen igual. **Regla general:** nunca comparar categorías capturadas manualmente por igualdad exacta de texto entre países.

### 15.2 `_csFindCol()` — coincidencia exacta debe ganar sobre parcial (bug estructural de parseo)
La función mezclaba en una sola pasada la comparación exacta y la parcial (`indexOf`). Con la columna `MOTIVO ABREVIADO` situada antes de `MOTIVO` en el Excel, buscar `MOTIVO` matcheaba la primera por substring y **nunca alcanzaba la columna real**. Consecuencia: `motivoTxt` duplicó el motivo abreviado en todas las publicaciones históricas — el texto narrativo del capturista jamás se cargó al dataset.
Corregido con dos pasadas: exacta primero sobre todos los encabezados, parcial solo como respaldo. **Aplica a cualquier par candidato-corto / columna-más-específica**, no solo a MOTIVO — revisar este patrón antes de agregar nuevos candidatos de columna.

### 15.3 Columna "Detalle" — decisión deliberada de no extraer campos por regex
El requerimiento original pedía Cliente / Factura / Responsable / Autorizó en columnas separadas. El análisis de casos reales mostró narrativa libre sin formato consistente entre GT y PE (nombres en roles variables, facturas presentes solo en parte de los casos). Se descartó la extracción forzada: habría producido celdas incompletas o mal atribuidas con apariencia de certeza. Se optó por una columna única con el texto íntegro (`----` cuando no hay detalle). **Principio aplicable a futuro:** ante texto sin estructura garantizada, preferir mostrar el dato crudo completo sobre inferir campos.

### 15.4 `cartas_summary.json` — tercera tarjeta del Hub sincronizada en vivo
Los KPIs de la tarjeta "Cartas de Salida" estaban escritos a mano en el array `DASHBOARDS` de `analytics.html` y quedaban congelados tras cada publicación. Se replicó el patrón `cash_summary.json`: `cartas_salida.html` genera un JSON liviano (~200 bytes) tras cada publish (aislado en `try/catch`, no bloqueante) y `analytics.html` lo consume con fallback silencioso.
**Estado resultante:** las 3 tarjetas principales del Portal (Rutas vía PDCBridge, Cash Today y Cartas de Salida vía sus respectivos JSON) están sincronizadas en vivo. Ninguna depende ya de valores manuales.

### 15.5 Edge Function `github-publish` — allowlist actual
`['cash_today.html', 'cash_summary.json', 'cartas_salida.html', 'cartas_summary.json']` (+ `'index.html'` desde el 29/09/2026, ver §21.2). Cualquier archivo nuevo que deba escribirse desde el navegador requiere agregarse aquí (acción manual de Charly en el Dashboard de Supabase — Claude no tiene acceso a Edge Functions vía API).

**Archivos modificados:** `cartas_salida.html`, `analytics.html`. Nuevo artefacto generado por la aplicación: `cartas_summary.json`.

---

## 16. Instrucciones para nuevo chat

1. **Pegar este documento** al inicio del chat
2. **Tokens:** NO asumir que un token de una sesión anterior sigue vigente — han rotado varias veces por revocación de GitHub. Verificar contra la API antes de usar; si da 401, pedir uno nuevo.
3. **NUNCA reconstruir código** — solo modificaciones quirúrgicas. Documentación (este archivo, CHANGELOG) sí se reescribe completa cuando hay cambios de arquitectura.
4. **Siempre leer el archivo de producción fresco** antes de editar (SHA + contenido)
5. **`node --check` + `JSON.parse()` estricto** antes de cualquier deploy con datos
6. **Usuarios en Supabase (tabla `profiles`), no en código** — `login.html`/`analytics.html` ya no tienen arreglos de usuarios que sincronizar
7. **Cash Today: publicación = reemplazo total.** No reintroducir lógica de merge/deduplicación.
8. **Self-publish de Rutas (`index.html` >1MB):** leer la fuente con `Accept: application/vnd.github.raw` + `cache:'no-store'`; el JSON de la Contents API no trae `content` (ver §21.3). Si "Publicar en GitHub" muestra "Faltan campos requeridos" o "Fuente leida vacia o incompleta", revisar primero esa lectura.
9. **Al conectar un archivo nuevo a la función Edge `github-publish`, actualizar `ALLOWED_PATHS` es obligatorio** (paso omitido el 28/09/2026 — ver §21.2).

---
*PDC Analytics Center · Grupo PDC · Departamento Financiero · v2.5 · 31/07/2026*

---

# §16 — MÓDULO FACTURACIÓN MENSUAL (sesión 05/08/2026 · v2.6)

## 16.1 Naturaleza del módulo

Módulo de `cash_today.html`, ubicado después de Presupuesto. Calcula el **cobro mensual del proveedor de transporte de valores** para El Salvador y Guatemala.

**Decisión arquitectónica central:** el módulo **NO lee ninguna pestaña de facturación del Excel**. La pestaña `Facturación` existió únicamente como *modelo de referencia* para documentar la fórmula del proveedor y está congelada. La plataforma calcula la facturación por sí misma desde las hojas operativas, de modo que el módulo se actualiza solo con cada publicación de datos.

Fuente única de verdad: **hojas operativas** (`CDA`, `XELA`, `ESV - STA TECLA`, `ESV - SN MIGUEL`) + **hoja `metas`** (todos los parámetros).

## 16.2 Reglas de negocio

**Asimetría fundamental entre países** — verificada empíricamente, las cifras solo cuadran así:

- **El Salvador factura sobre transacciones tipo `Recogida`.**
- **Guatemala factura sobre transacciones tipo `Depósito`.**

| Concepto | País | Base | Cupo (metas) | Tarifa (metas) |
|---|---|---|---|---|
| Monto transportado | ESV | Σ Importe recogidas | `Valor Contratado` | `Excedente variable` / 1000 |
| Visitas adicionales | ESV | conteo de recogidas | `Visitas Contratadas` | `Visita adicional (Costo)` |
| Tesorería / millar | ESV | Σ Piezas recogidas | `Cupo Mensual` | `Millar por moneda procesada` |
| Excedente sobre cupo | GT | Σ Importe depósitos | `Valor Contratado` | `Excedente variable` / 1000 |

Fórmula general: `excedente = MAX(base - cupo, 0)` → `cobro = excedente × tarifa`.

**Composición del bloque Tesorería ESV:** cargo de transporte de los 2 cajeros de *billetes* + millar de moneda de las 2 *monederas*. El cargo de transporte aparece **también** en Recolección. Esto **no es duplicidad** — son servicios distintos (transporte vs. conteo), confirmado por Charly el 05/08/2026. No "corregir" en el futuro.

**Impuestos:** ESV IVA 13% + IVA retenido 1%. GT IVA 12% (se muestra también el neto). Parametrizados en el bloque inferior de `metas` (A30–A36) → `_IMP` / `IMPUESTOS`.

**Consolidaciones GT:** AMATITLÁN I + II = un solo cupo (Q8MM + Q8MM = **Q16MM**) y visitas 6 + 6 = **12 unificadas**. La división en dos filas de `metas` es contable, no operativa.

**Visitas de Monederas ESV:** anuladas por defecto — el proveedor no las cobra hoy. Interruptor `facToggleVisitasMonedera()` en la barra del módulo para cuando la condición cambie.

**Mes en curso:** se incluye y se marca con badge `PARCIAL`, dando visibilidad del costo proyectado al cierre.

## 16.3 Componentes

| Componente | Rol |
|---|---|
| `buildFacturacionFromRecs()` | Motor. Índice `cajero\|ym\|tipo` en una pasada; genera todos los meses ≥ `_FAC_YM_MIN`. Llamado en `autoFilter()` |
| `_facNum()` | Parser numérico robusto para `metas` (formato %, moneda, separador de miles) |
| `_facMeta(caj, ind)` | Lookup en `METAS` por cajero + indicador |
| `_FAC_GT_GRUPOS` | Mapa de agrupación GT (consolidaciones). Un grupo sin transacciones se omite automáticamente |
| `_FACTURACION_MENSUAL` | Resultado **calculado en runtime** — NO se persiste |
| `renderFacturacionMensual()` | Vista: KPIs, tablas ESV/GT, gráfica de tendencia (≥2 meses) |

## 16.4 REGLA PERMANENTE — persistir `_M` e `_IMP` en toda publicación

**REGLA #18 (05/08/2026).** El flujo de publicación self-service debe persistir `_M` (metas) e `_IMP` (impuestos) junto a `_R`, `_TC_MENSUAL` y `_COSTOS`.

**Origen:** `dlHTML()` sí regrababa `_M`, pero la publicación vía Edge Function nunca lo hizo. Las metas embebidas quedaron congeladas y divergieron del Excel (excedente variable 1.0 vs. 0.35; cupo AMAT 9MM vs. 8MM). Mientras `metas` solo alimentaba semáforos el impacto era cosmético; con un motor de facturación dependiente de esos parámetros habría producido **cobros errados** (×2.86 en el excedente de PDC Comercial).

**Principio general:** todo bloque `const` embebido que alimente lógica de negocio debe persistirse en la publicación. De lo contrario diverge silenciosamente de su fuente.

## 16.5 Validación

Motor ejecutado en Node contra el Excel real (44,584 registros): **10/10 cifras exactas** vs. modelo del proveedor para julio 2026 — TOTAL ESV a pagar **$347.6939**, GT neto **Q130.8717**. `node --check` sobre los 6 bloques `<script>`: 0 errores.

**Protocolo de regresión:** ante cualquier cambio futuro en el módulo, reejecutar la comparación contra julio 2026 antes de desplegar.


## 16.6 Presentación del módulo (definida 05/08/2026)

- **Tesorería ESV se muestra en 4 filas**, no 2. El desglose incluye el *millar procesado* de los cajeros de billetes (conteo sobre monto transportado) además del *millar de moneda procesada* de las Monederas. Etiquetas diferenciadas para que la distinción transporte-vs-conteo sea visible en pantalla.
- **Subtotales ligados a la estructura de datos**, nunca recalculados en la vista (ver REGLA 16). `Subtotal tesorería` → `esv.resumen.tesoreria.valor`.
- **Gráfica de tendencia en valores NETOS sin IVA.** ESV y GT tienen tasas distintas (13% + 1% retenido vs. 12%); graficar montos con impuestos distorsiona la comparación entre países. Etiquetas explícitas: *"Total ESV neto ($, sin IVA)"* / *"Total GT neto (Q, sin IVA)"*.
- **Totales explícitos por país** en ambas tablas (`🇸🇻 TOTAL EL SALVADOR`, `🇬🇹 TOTAL GUATEMALA`). El total ESV expone valor, IVA, IVA retenido, monto total y total a pagar.
- **Sin nota al pie.** El módulo no lleva texto explicativo (decisión de Charly, 05/08/2026).

## 16.7 Estado de los datos embebidos

`_M` e `_IMP` fueron regrabados el 05/08/2026 desde el Excel vigente. Valores de referencia para detectar regresiones:

| Parámetro | Valor vigente |
|---|---|
| `excv` PDC Comercial / San Miguel | **0.35** (→ 0.035%) |
| `excv` cajeros GT | **0.40** (→ 0.04%) |
| `cvn` visitas ESV | **$20.00** |
| `cupoMes` Monedera STA Tecla / San Miguel | **80,000 / 22,857** |
| `millar` ambas Monederas | **1.00** |
| Cupo AMATITLÁN I / II | **Q8,000,000** c/u (Q16MM consolidado) |
| Impuestos | ESV 13% + 1% ret. · GT 12% |

**Cifras de control — julio 2026** (reejecutar ante cualquier cambio en el módulo):

| Concepto | Valor |
|---|---|
| Excedente por monto transportado | $20.2483 |
| Visitas adicionales | $120.00 |
| Tesorería (millar procesado + moneda) | $170.1927 |
| Recolección — a pagar | $157.0781 |
| Tesorería — a pagar | $190.6158 |
| **TOTAL EL SALVADOR a pagar** | **$347.6939** |
| GT neto / IVA / total | Q130.8717 / Q15.7046 / **Q146.5763** |

---

# §17 — VOLUMETRÍA: DESGLOSE POR CAJERO INDIVIDUAL (sesión 06/08/2026 · v2.7)

## 17.1 Naturaleza del cambio

**Clasificación:** Mejora funcional (no corrección de error).
**Archivo modificado:** únicamente `cash_today.html`, función `renderVolumentria()` (sub-funciones `aggBySM()`, `buildTable()`, `volToggleDrill()`).
**Solicitud de origen:** Charly reportó que el drill-down de sede en Volumetría mostraba "Billetes" como bucket consolidado (suma de todos los cajeros no-Monedera), sin visibilidad del cajero individual.

## 17.2 Comportamiento anterior vs. nuevo

| | Antes | Ahora |
|---|---|---|
| Drill-down CDA | Billetes (consolidado I+II) · Monedas | Billetes (subtotal) → ↳ PDC AMATITLÁN I → ↳ PDC AMATITLÁN II SDM500 · Monedas |
| Otras sedes (Xela, Sta. Tecla, San Miguel) | Billetes · Monedas | **Sin cambio** — cada una tiene un solo cajero de Billetes |

## 17.3 Alcance — decisión explícita de Charly (06/08/2026)

El desglose por cajero se activa **únicamente para `s==='CDA'`** (gate `if(r.s==='CDA')` en la acumulación y en el render), por ser la única sede con más de un cajero de Billetes activo hoy. Preguntas de alcance resueltas antes de codificar:

1. ¿Aplicar a todas las sedes o solo CDA? → **Solo CDA**.
2. ¿Reemplazar la fila "Billetes" o mantenerla como subtotal? → **Mantener como subtotal**, con los cajeros indentados debajo.
3. ¿Cómo tratar la métrica Visitas (lógica de días únicos, no de conteo)? → **Cada cajero muestra sus propios días únicos de recolección; el total de sede sigue siendo la unión de días** (sin duplicar si ambos cajeros recogieron el mismo día).

## 17.4 Implementación técnica

- Nueva propiedad `detalle[sede][mes].porCaj = {}` — objeto `{ nombreCajero: valor }`, poblado solo cuando `r.s==='CDA' && !isMonedera(r.c)`.
- Aplica a las 4 métricas del selector: `monto`, `txn`, `piezas` (acumulación directa por registro) y `visitas` (Set de días únicos por cajero, vía estructura `vCaj`).
- Los nombres de cajero se descubren dinámicamente desde los datos (`r.c`), no están hardcodeados — si en el futuro aparece un tercer cajero de Billetes en CDA, se desglosará automáticamente sin tocar código.
- El toggle de expandir/colapsar (`volToggleDrill`) se extendió con una clase CSS `${drillId}-child` para mostrar/ocultar las filas de cajero junto con Billetes/Monedas, sin alterar la lógica existente de esas dos filas (que siguen referenciadas por `id`).
- El botón de exportación a Excel (`volExportExcel`) **no fue modificado** — queda fuera del alcance solicitado; sigue exportando el consolidado Billetes/Monedas como hasta ahora.

## 17.5 Validación previa al deploy

- `node --check` sobre los 2 bloques `<script>` del archivo — sin errores.
- Prueba funcional simulada en Node replicando `aggBySM()` con dataset sintético: confirmó que CDA desglosa correctamente por cajero (AMAT I + AMAT II = subtotal Billetes) y que Xela **no** genera `porCaj` (alcance respetado).
- Verificación post-deploy contra `raw.githubusercontent.com` — cambio presente en producción.

## 17.6 Extensibilidad futura (recomendación, no implementada)

Si otra sede llega a operar con más de un cajero de Billetes, el mismo patrón se puede extender quitando el gate `s==='CDA'` (2 puntos en el código: acumulación en `aggBySM()` y render en `buildTable()`). No se implementó en esta sesión por decisión explícita de alcance — queda documentado como mejora futura, sujeta a autorización cuando aplique.

---

# §18 — TABLEROS: CORRECCIÓN % >100% (sesión 07/08/2026 · v2.8)

## 18.1 Síntoma reportado por Charly

En el módulo Tableros de `index.html`, el badge "pend/total canal" mostraba porcentajes imposibles: GT 190040 Detalle 101%, GT 190070 Distribuidores **155%**, PE Mayoristas+Distribuidores 102%. Ninguno debería poder superar 100% por definición (pendientes ⊆ total del canal).

## 18.2 RCA — causa raíz confirmada

El % se calculaba como `numerador / denominador` proveniente de **dos hojas y dos criterios distintos del mismo Excel**:

| | Fuente (antes) | Criterio |
|---|---|---|
| Numerador (`p_rows.length`) | `FD` — hoja "General (seguimiento)", en vivo | `notLiq` |
| Denominador (`canal_totals[...].pend`) | Hoja "Total Rutas (Gral)", snapshot | `Estatus Real` ∈ {60,63,67} |

**Prueba decisiva:** al aplicar ambos criterios (`notLiq` y `Estatus Real{60,63,67}`) sobre la MISMA hoja ("General (seguimiento)"), los resultados coincidieron exactamente en los 5 pares país/canal probados. Esto descartó el criterio de negocio como causa — el problema era puramente de origen de datos: "Total Rutas (Gral)" no reflejaba el mismo universo de filas que "General (seguimiento)" para ciertos canales (GT Distribuidores: 49 vs. 76 reales, +27 rutas de diferencia).

Charly corrigió posteriormente el error de datos en el Excel fuente y republicó — validado que con el dataset corregido los 9 pares país/canal daban 100% exacto, confirmando el diagnóstico.

## 18.3 Corrección aplicada (salvaguarda permanente)

`processWorkbook()`, bloque de construcción de `canalTotals` (antes ~línea 2837): `canal_totals[mon][canal].pend/all` ahora se calculan desde `routes` (mismo array que alimenta `RAW`/`FD`, hoja "General (seguimiento)") filtrando por `Canal2` + el mismo predicado `notLiq` que usa Tableros para el numerador — ver **REGLA #19** (§9). `totalByMon`/`total_by_moneda` (usado en el KPI global "% del mes") no se tocó — no presentaba el bug.

**Efecto matemático:** el numerador es ahora un subconjunto por construcción del denominador — el % de Tableros no puede volver a superar 100%, sin importar futuras desincronizaciones entre hojas del Excel.

## 18.4 Alcance — decisión explícita de Charly

- Único archivo afectado: `index.html`, función `processWorkbook()`.
- No se tocó `renderTableros()`, `buildCard()`, `buildCardMay()` ni ningún HTML/CSS.
- Migración del split GLT/Tradicional/Mayoristas a la columna `Territorio` (propuesta por Charly en la misma sesión) — **evaluada y descartada**: el campo `Canal 3` de "General (seguimiento)" ya contiene los mismos valores categóricos que `Territorio` en "Total Rutas (Gral)" (verificado: replica exacto el 71 GLT / 24 Tradicional ya mostrado). No había nada que migrar.
- Rediseño visual del módulo Tableros — evaluado contra `07_DESIGN_SYSTEM.md`: el componente ya usa las variables y patrones canónicos (navy header, semáforo `--gb`/`--yb`/`--rb`, card shadows, acordeón con acento navy). Charly confirmó dejarlo tal como está — no se aplicó ningún cambio de diseño.

## 18.5 Validación previa al deploy

- Simulación en Python replicando la lógica JS contra el `RAW` embebido: confirmó que con la fórmula nueva, numerador = denominador exacto en los 9 pares país/canal (100%, sin excepción).
- `node --check` sobre los 5 bloques `<script>` del archivo — sin errores.
- SHA fresco obtenido inmediatamente antes del PUT.
- Verificado post-deploy contra `raw.githubusercontent.com` — cambio presente en producción (commit `b7e9b9b`).

---

# §19 — TENDENCIAS KPI: ACUMULACIÓN INCREMENTAL + CONGELAMIENTO EN "CIERRE" (sesión 07/08/2026 · v2.9)

## 19.1 Síntoma reportado por Charly

En "Tendencias KPI" (gráfica "Tendencia de Cierre Mensual"), jun-26 mostraba 1 vencida en vez de 12; jul-26 mostraba 0 en vez de 3.

## 19.2 RCA

`KPI_HIST` se reconstruía **desde cero en cada publicación**, no se acumulaba. Todos los meses recibían `vencidas_real = mas15` (antigüedad ≥15 días, hoja "Efectividad") como aproximación, con una única excepción: el último mes del arreglo (mes vigente al momento de publicar) recibía el conteo real de negocio (`Estado Real==='Vencidas'`). En cuanto ese mes dejaba de ser vigente, la siguiente publicación volvía a sobreescribirlo con `mas15` — el dato real se perdía para siempre, mes tras mes.

Charly señaló que la hoja "KPI" tiene una tabla ya calculada ("Tendencia de Rutas / Cierre Mensual", cols Mes|Vencidas|Total rutas|%) con el Vencidas de negocio correcto — validado exacto contra sus cifras (jun=12, jul=3). **Aclaración explícita de Charly:** esa tabla es solo su paleativo/referencia manual — el dashboard NO debe depender de leerla en cada publicación; debe calcular por su cuenta (igual que ya hace con el mes vigente) y el resultado debería coincidir con la tabla como validación.

## 19.3 Rediseño de arquitectura (instrucción explícita de Charly)

`KPI_HIST` pasa de "reconstruir todo cada vez" a **acumulación incremental**:

1. Se parte del arreglo `KPI_HIST` **ya embebido en la página** (variable global disponible en memoria al momento del self-publish) — nunca se recalcula desde `Efectividad` ni desde la hoja "KPI".
2. Solo se actualiza/agrega la entrada del **mes vigente** (`reportMonth`), con cálculo en vivo (`Estado Real==='Vencidas'`, mismo criterio que el resto del dashboard).
3. Los meses anteriores quedan intactos — **nunca se recalculan**.
4. Un mes queda **permanentemente congelado** (`closed:true`) únicamente cuando el **nombre del archivo subido contiene "Cierre"** (`/cierre/i` sobre `filename`). Esa publicación es la definitiva para ese mes.
5. Si se sube después, por error, un archivo viejo (no-Cierre) cuyo mes máximo ya está marcado `closed:true`, ese mes queda protegido — no se sobreescribe.
6. Publicaciones intermedias durante el mes en curso (sin "Cierre" en el nombre) sí actualizan la cifra en vivo, mostrando avance, pero no lo congelan.

## 19.4 Backfill único (esta sesión, no repetible)

El histórico ya embebido (2022-01 a 2026-07) tenía valores incorrectos (mas15 en vez de negocio) por el diseño anterior. Se corrigió **una sola vez** usando la tabla de la hoja "KPI" del Excel subido por Charly como fuente de verificación puntual, marcando esos 55 meses como `closed:true`. El mes vigente (2026-08) se dejó con su valor ya calculado en vivo (152/1042), `closed:false`. A partir de este backfill, el mecanismo de acumulación incremental es autosuficiente — no se requiere ni se debe repetir este backfill manual.

## 19.5 Incidente durante la sesión — sobrescritura accidental (transparencia)

Al desplegar el primer intento de este fix, Claude usó un archivo local que no reflejaba la republicación más reciente de Charly (commit `8448864597`, hecha entre turnos de conversación) y la sobrescribió por ~4 minutos (commit `19f19771`). Se detectó de inmediato al revisar el historial de commits, se recuperó el contenido correcto desde Git (`git show 8448864597:index.html`), se reaplicó el fix sobre esos datos, y se redesplegó (commit `a99bd842`) antes de continuar con el rediseño de arquitectura. **Lección aplicada:** cuando el flujo de self-publish del cliente puede generar commits fuera de la sesión de Claude, no basta con "SHA fresco antes del PUT" — antes de reescribir un archivo grande con una copia local, se debe verificar el commit history reciente (`git log --oneline -5 -- <archivo>`) para descartar cambios externos entre turnos.

## 19.6 Validación

- Simulación en Python de la extracción de la tabla "Tendencia de Rutas / Cierre Mensual" contra el Excel real — coincide exacto con las cifras reportadas por Charly (jun=12, jul=3).
- `node --check` sobre los 5 bloques `<script>` — sin errores, en cada uno de los 3 deploys de la sesión.
- Verificado post-deploy vía API de GitHub (blob directo, sin caché de CDN) y luego vía `raw.githubusercontent.com` tras expirar la caché — ambos coinciden.

---

# §20 — COMPARATIVO MENSUAL Y ANUAL DE RUTAS (sesión 07/08/2026 · v2.10 · nueva funcionalidad)

## 20.1 Solicitud de Charly

Mostrar en el dashboard el incremento/decremento de rutas mensuales: mes actual vs. mes anterior (MoM) y mes actual vs. mismo mes año anterior (YoY), por país y total. Fuente indicada: hoja "KPI" del Excel, tabla "Total Rutas" (Mes | GTQ | HNL | PEN | USD | Total general), con historial desde 2024. Charly delegó explícitamente en Claude la decisión de módulo y el diseño visual ("como arquitecto... realiza una visualización perfecta").

## 20.2 Decisión de arquitectura

**Ubicación:** dentro de la pestaña **Tendencias KPI** existente (no se creó pestaña nueva) — mantiene el histórico de rutas en un solo lugar. Nueva sección `.tend-card` insertada arriba de la gráfica "Tendencia de Cierre Mensual" ya existente.

**Fuente de datos:** tabla "Total Rutas" de la hoja "KPI", localizada dinámicamente (búsqueda de encabezados "Mes"+"GTQ", igual patrón que la tabla de Vencidas de §19) — no asume posición fija de filas/columnas. **HNL se excluye** (Honduras sin datos reales, ya eliminado de Regional — ver §9).

**A diferencia de `KPI_HIST` (§19), esta tabla SÍ se reconstruye completa en cada publicación** (no requiere acumulación incremental ni congelamiento por "Cierre"): el conteo de rutas totales por mes es un dato estable una vez cerrado el mes — no sufre el problema de "Estado Real" que pierde precisión al liquidarse una ruta.

## 20.3 Punto de diseño resuelto con Charly — mes en curso parcial

Comparar un mes en curso (ej. Ago-26 con 1 día transcurrido) contra un mes completo (Jul-26 o Ago-25) produce una variación falsa y engañosa (~-86%). Se presentó un mockup con dos alternativas a Charly, quien eligió: **mostrar ambos lado a lado** — mes cerrado (oficial) a la izquierda, mes en curso (parcial, con etiqueta explícita y borde punteado ámbar) a la derecha. El gráfico de barras usa únicamente el mes cerrado para no distorsionar la escala.

## 20.4 Implementación

- Nuevo parser en `processWorkbook()`: extrae `totalRutasHist` (array `{mes, GTQ, PEN, USD, total}`) desde la tabla "Total Rutas" de la hoja "KPI".
- Nueva constante embebida `TOTAL_RUTAS_HIST`, reemplazada en ambos flujos de self-publish (botón manual y automático) junto a `RAW`/`KPI_HIST`/`EFECT`/`KPI_TOTALS`.
- Nuevas funciones JS: `shiftMonth()`, `mesLbl()`, `cmpDeltaHTML()`, `cmpBuildCards()`, `renderComparativo()` — cálculo de MoM/YoY vía aritmética de fechas sobre claves `YYYY-MM`, sin asumir contigüidad de meses.
- Nuevas clases CSS (`.cmp-cols`, `.cmp-card`, `.cmp-delta`, etc.) reutilizando variables del sistema de diseño (`--navy`, `--gb`, `--yb`, `--rb`, `--bg`, `--sh`) — sin introducir colores nuevos fuera de paleta.
- `renderComparativo()` se invoca dentro de `initTrendYrBtns()`, junto a `RTend()`/`REf()`, al abrir la pestaña Tendencias KPI.

## 20.5 Validación

- Simulación en Node de la lógica real (`shiftMonth`, cálculo de deltas) contra los datos reales del Excel — MoM/YoY del mes cerrado (Jul-26) coincidieron con el mockup presentado y aprobado por Charly.
- `node --check` sobre los 5 bloques `<script>` — sin errores, tanto en el archivo de trabajo como en el contenido efectivamente desplegado (verificado post-deploy).
- Verificación de ausencia de commits externos antes del deploy (lección aplicada de §19.5) — sin conflictos.

## 20.6 Mejora funcional posterior (misma sesión) — selector de mes + historial completo

Charly reportó que el Comparativo solo mostraba mes actual/anterior sin poder elegir mes/año ni ver tendencia. Se agregó:
- **Selector `<select id=\"cmpMesSel\">`**: lista todos los meses de `TOTAL_RUTAS_HIST` (excepto el mes en curso), permite recalcular MoM/YoY y el gráfico de 3 barras para cualquier mes histórico seleccionado. La columna "mes en curso (parcial)" no se ve afectada por el selector — siempre refleja el mes real vigente.
- **Gráfico `#cCmpHist`**: barra por mes con `Total Rutas`, con botones de año (`cmpSetAllYrs()`/`cmpToggleYr()`, mismo patrón que `setAllYrs('tend')`/`toggleYr('tend',...)` de §19), independiente del filtro de años de la gráfica de Vencidas.
- `renderComparativo(selectedMes)` ahora acepta parámetro opcional; sin argumento usa el último mes cerrado por defecto (comportamiento original preservado).

Commit: `ae76c31`.

## 20.7 Rediseño (misma sesión) — patrón BASE(B)/COMPARATIVO(A) tipo Cash Today

Charly señaló que el selector de "mes de referencia" seguía limitado a mes anterior/mes en curso — no permitía, por ejemplo, Jul-26 vs Jul-25 directo. Solicitó replicar el patrón del Comparador de Cash Today (BASE/COMPARATIVO con selects independientes + botón "Comparar períodos").

**Cambios:**
- Reemplazados `#cmpMesSel` + columnas fijas por `#cmpSelB`/`#cmpSelA` (ambos poblados con el historial completo de `TOTAL_RUTAS_HIST`, más reciente primero) + botón `#cmpRunBtn`.
- `renderComparativo()` ya no acepta parámetro de mes — lee directamente `selB.value`/`selA.value` al momento de ejecutarse.
- Tarjetas ahora muestran valor de B + delta vs A (una sola comparación, no MoM+YoY fijos).
- Nuevo panel `#cCmpPct` — barras de variación % por país, coloreadas verde/rojo (patrón "Variación % por Cajero" de Cash Today).
- Si B o A corresponde al mes en curso, se marca "(parcial)" en el select y en las etiquetas del gráfico/leyenda.
- Gráfico de historial completo (§20.6) sin cambios.

Validado en Node con el caso exacto reportado por Charly (Jul-26 vs Jul-25): GT -15.8%, SV -5.3%, PE +8.8%, Total -10.9%.

Commit: `80cbf94`.

---

# §21 — PUBLICACIÓN SELF-SERVICE DE RUTAS (sesiones 28/09 → 02/10/2026)

## 21.1 Migración de `index.html` a la función Edge `github-publish` (28/09/2026)
Cierra el pendiente CRÍTICO del 20/07/2026 (§3 y §5): los dos tokens fine-grained embebidos en `index.html` (`_tR1`/`_t`) fueron eliminados. `publishToGitHub()` llama a `_pdcCallPublishFunctionRutas(path, contentB64, sha, message)`, que obtiene el token de sesión de Supabase (`auth.getSession()`) y hace POST a la función Edge `github-publish`; esta exige sesión válida + `profiles.rol === 'admin'` y escribe a GitHub con el secret `GITHUB_TOKEN` (server-side). Nueva verificación post-publicación `_pdcCheckDeployStatus()` (polling cada 8s, máx. ~3 min, sobre el workflow "Deploy Dashboard"). Commit `c65f4c778c26a605e1944f98db583d1660cbf99`. Los tres dashboards con self-publish (Rutas, Cash Today, Cartas de Salida) usan ahora el mismo patrón.

## 21.2 Allowlist server-side (29/09/2026)
La migración omitió `index.html` en `ALLOWED_PATHS` de la función Edge → error `Ruta no permitida: index.html`. Corregido agregándolo (allowlist actual: `cash_today.html`, `cash_summary.json`, `cartas_salida.html`, `cartas_summary.json`, `index.html`). **Regla:** al conectar un archivo nuevo a este patrón, actualizar `ALLOWED_PATHS` es un paso obligatorio del checklist (acción manual de Charly en el Dashboard de Supabase).

## 21.3 Lectura de la fuente con `index.html` >1MB (02/10/2026)
- La función Edge responde "Faltan campos requeridos" cuando `path`, `content_base64`, `sha` o `message` llega vacío.
- **Causa 1:** `index.html` superó 1MB (≈1.17MB). La Contents API (JSON) devuelve `content: ""` para archivos >1MB → `publishToGitHub()` construía `content_base64` vacío. **Fix:** leer el cuerpo con `Accept: application/vnd.github.raw` (el `sha` se sigue tomando del JSON) y abortar con mensaje claro si la fuente llega vacía o <100,000 caracteres.
- **Causa 2:** la caché HTTP del navegador devolvió a la segunda llamada (misma URL, otro `Accept`) el JSON cacheado de la primera. **Fix:** `cache:'no-store'` en ambas lecturas (también evita SHA obsoleto → 409).
- **Reglas:** (a) toda lectura de un archivo que pueda superar 1MB vía Contents API usa `Accept: application/vnd.github.raw`; (b) dos llamadas a la misma URL con distinto `Accept` requieren `cache:'no-store'` (o URLs distintas); (c) mantener la guarda de tamaño — mejor un aborto explícito que publicar una fuente vacía.
- Validado: `node --check` en los 5 bloques `<script>`; archivo en `main` idéntico byte a byte al validado (1,173,385 → 1,173,544 bytes); workflows en `success`; publicación de Excel confirmada por Charly.
- Pendiente (recomendación, no implementada): separar el dataset embebido (`RAW`, `KPI_HIST`, `EFECT`, `KPI_TOTALS`, `TOTAL_RUTAS_HIST`) a un JSON aparte; auditar `cartas_salida.html`/`cash_today.html` frente al límite de 1MB y la caché HTTP.
- Detalle completo: `02_CHANGELOG.md`, entrada 02/10/2026.

---

# §22 — EXPORTAR A EXCEL EL DETALLE DE RUTAS PENDIENTES (sesión 16/11/2026 · nueva funcionalidad)

- **Dónde:** `index.html`, pestaña Detalle ("Detalle Completo de Rutas Pendientes"). Botón `#btnXlsDet` (`.xls-btn`) junto al buscador `#srchM`.
- **Permisos:** visible para admin, supervisor y **consulta** (decisión de Charly). No usa `admin-visible`; el PDF de Resumen sigue siendo solo admin/supervisor.
- **Fuente de datos:** `RM()` publica `window._PDC_DET_EXPORT` (dataset filtrado + ordenado = el mismo que pinta la tabla). `exportarDetalleExcel()` lo consume — no duplica la lógica de filtros (REGLA de única fuente de verdad). Si se cambia el filtro de `RM()`, el Excel lo hereda solo.
- **Salida:** `Detalle_Rutas_Pendientes_AAAA-MM-DD.xlsx` con hojas `Detalle Rutas` (21 columnas, valores numéricos y fechas reales, autofiltro) y `Filtros aplicados` (fecha de datos, Mundo, toggles, búsqueda, registros, total USD, TC).
- **Librería:** SheetJS local `js/xlsx.full.min.js` v0.20.0 (sin dependencias nuevas). Sin estilos de celda (la edición comunitaria no los escribe).
- Detalle: `02_CHANGELOG.md`, entrada 16/11/2026.

---

# §23 — TABLEROS: % VIGENTE POR CANAL Y PAÍS (sesión 23/11/2026 · mejora funcional)

## 23.1 Solicitud y RCA

Charly pidió reflejar en las fichas de Tableros el % de rutas liquidadas/vigentes sobre el universo real del mes (hoja `Total Rutas (Gral)`, col. M Mes, N Canal, O Territorio). RCA: el badge "pend/total canal" era tautológico (24 de 24 = 100%): numerador y denominador salían del mismo conjunto de pendientes; el 92% de vencidas era sobre pendientes, no sobre el universo. `canal_totals.all` (hoja "General (seguimiento)") tampoco es el universo mensual.

## 23.2 Definición acordada

`% Vigente = (Universo − Vencidas) / Universo` (misma lógica de Efectividad). Decisión de Charly: reemplazar el badge de 100% por el % Vigente (también en la barra de progreso). Semáforo (decisión de Claude, ajustable): vencidas ≤2% del universo verde, ≤5% amarillo, >5% rojo.

## 23.3 Hallazgo de datos

El 1,660 citado para Detalle es el universo de **los 3 países** (GT 925 + SV 582 + PE 153); las 24 pendientes / 22 vencidas son solo de GT. Universo por país (Moneda) → GT Detalle = (925 − 22)/925 = **97.62%**. Validado contra el Excel real del 19/11/2026.

## 23.4 Implementación (solo `index.html`)

- `processWorkbook()`: tras `canalTotals`, campos aditivos `univ`, `univ_glt`, `univ_trad` desde `currRows` (Total Rutas Gral, mes vigente). Se propagan solos a `KPI_TOTALS` en cada publicación. `KPI_TOTALS` embebido sembrado con los mismos valores para efecto inmediato.
- `pdcVigente(nVenc, univ)` (única fuente de verdad; `null` sin universo → la ficha conserva el comportamiento previo; si vencidas > universo, tope 0% + `console.warn`).
- `buildCard()` / `buildCardMay()` reciben `univ` (Perú suma Mayoristas + Distribuidores). GLT y Tradicional muestran su % vigente por Territorio.
- Corrección posterior (mismo día): `buildCountrySection()` omitía la ficha si el canal tenía 0 pendientes (ESV Detalle). Las 4 condiciones ahora incluyen el universo → ESV Detalle = "0 pend. de 582 · 100.00%".

## 23.5 Validación

Parser vs seed embebido: 0 diferencias; render GT Detalle = 24 pend. de 925 · 97.62% · 22 venc. (92%); `node --check` en todos los `<script>`; `assert count==1` en cada reemplazo; verificado en `raw.githubusercontent.com`. Commits `2f9e906` y `0ca2292`.

## 23.6 Fuera de alcance (recomendaciones, no implementadas)

- Distribuidores de ESV nunca ha tenido ficha (diseño: solo GT); su universo es 1 ruta.
- Un país sin pendientes en ningún canal no muestra su sección (`renderTableros()` exige `p_rows.length`); hoy no ocurre.
- Encabezado del país y KPI globales ya calculaban contra `Total Rutas (Gral)` por Moneda; no se tocaron.

---

# 24. Vacaciones Equipo GT — calendario de vacaciones y cobertura (24/11/2026)

## 24.1 Qué es
`vacaciones_gt.html` (dashboard id `vacaciones_gt`, tarjeta 🌴 en `analytics.html`). Calendario de vacaciones del equipo de Liquidación de Rutas GT, periodo 23/11/2026–04/01/2027. Vistas: Calendario y Tabla por persona; KPIs (días de vacaciones, próxima ausencia, cobertura); detalle por día con cobertura cada 30 min; exportar CSV/JSON; imprimir. Solo HTML + JS vanilla (sin librerías); diseño según `07_DESIGN_SYSTEM.md` (logo oficial, Poppins/Inter).

## 24.2 Reglas de negocio (confirmadas por Charly)
- Equipo y turnos: T1 Yazmin Marroquin 06–13 · T2 Betzy Estrada 13–20 · T3 Oscar Benavente 08–17 (**no labora sábados**) · T4 Marlon Cuco 17–00.
- Vacaciones: 24/12 y 31/12 cuentan **1 día** para el equipo y **½ día para Oscar**. Total del periodo: 12,5 días (Yazmin 3 · Betzy 4 · Oscar 4,5 · Marlon 1).
- 25/12 y 01/01: feriado, sin operación.
- Ventanas operativas especiales: **24/12 y 31/12: 06:00–13:00**; sábados **28/11, 26/12 y 02/01: cierre 22:00**. La atención fuera de ventana se computa como **hora extra**.
- Horarios especiales por fecha: 28/11 y 26/12 (Yazmin 06–15, Marlon 15–22) · 02/01 (Betzy 06–15, Marlon 15–22) · 31/12 (Betzy y Marlon 06–13) · 04/01 (Oscar 06–13, Betzy 13–20, Marlon 17–00).
- Resultado con estas reglas: **0 días con brechas de cobertura**.

## 24.3 Control de acceso (Auth Bridge v2.0)
- Sin sesión → `login.html`. Se exige `vacaciones_gt` en `dashboards` del perfil **y** (rol `admin`, o rol `supervisor`/`consulta` con país `GT`); si no → `analytics.html`. Aprobado por Charly: administradores, supervisores GT y consulta GT. Edición (botón «Editar este día»): solo `admin`; el resto, solo lectura. Los ajustes manuales del admin viven en `localStorage` de su navegador (no se comparten).
- La sesión se lee al iniciar sesión: un cambio de accesos en el panel de usuarios se refleja **en el siguiente inicio de sesión**.
- **Limitación:** el control es del lado del cliente y los datos están en el HTML del repo público; protege la navegación, no la lectura directa del archivo. Recomendación (no implementada): mover la programación a una tabla de Supabase con RLS si los datos deben ser privados.

## 24.4 Incidencia y lección: «Lista de dashboards inválida»
Al asignar el acceso desde el panel de usuarios, la Edge Function `admin-users` rechazó `vacaciones_gt` porque valida contra una lista fija (`DASHBOARDS` en `supabase/functions/admin-users/core.ts` e `index.bundle.ts`). Corregido agregando el ID y **re-desplegando la función** en Supabase (Edge Functions → `admin-users` → pegar `index.bundle.ts` → Deploy).
**Regla para todo dashboard nuevo del hub:** (1) entrada en `PDC_DASHBOARDS` de `analytics.html`, (2) ID en `DASHBOARDS` de `admin-users` (`core.ts` + `index.bundle.ts`) y re-despliegue, (3) asignación por usuario en el panel, (4) los usuarios cierran e inician sesión.

## 24.5 Actualizar la programación
Los datos están en el bloque `DATOS FUENTE` del script (`VAC_RAW`, `LAB_RAW`, `HORARIO_ESP`, `VENTANA_ESP`, `NOTAS_DIA`, `FERIADOS`). Cambiar fechas ahí y publicar; actualizar también los KPIs de la tarjeta en `analytics.html` (hoy 12,5 días · 4 colaboradores · 0 días sin cobertura).

---

# 25. Vacaciones del Equipo — multipaís, trimestre automático e historial (24/11/2026)

## 25.1 Qué es
`vacaciones.html` (dashboard id `vacaciones`, tarjeta 🌴 «Vacaciones del Equipo»). Sucesor de `vacaciones_gt.html` (§24): mismo motor de cobertura y diseño, pero **los datos viven en Supabase**. Muestra el trimestre en curso y permite navegar a otros; pestañas Calendario · Tabla · Análisis (4 gráficas Chart.js) · Historial (resumen por trimestre y, solo admin, bitácora con «Revertir»). El admin ve un selector de país; supervisores/consulta ven solo su país (`regional` ve los tres).

## 25.2 Modelo de datos (`docs/sql/2026-11-24_vacaciones_multipais.sql`)
- `vac_paises` (ventana operativa en minutos, `sab_auto`) · `vac_personas` (turno base, `sab`: todos/no/alterno + `sab_ancla`) · `vac_horarios` (turno y horas por rango de fechas: así rota ESV mes a mes) · `vac_dias` (**solo excepciones** al patrón: V vacaciones, valor 1 ó 0.5, L labora/cubre, D descanso; con horario opcional) · `vac_reglas` (feriado, ventana especial por fecha, nota) · `vac_historial` (bitácora por trigger).
- Patrón: lunes–sábado turno regular; domingo y feriado descanso; sábado según `sab`. Todo lo demás es una fila en `vac_dias`.
- **RLS:** lectura `vac_puede_ver(pais)`; escritura solo `is_admin()`; `vac_historial` solo lectura para admin. La seguridad es de base de datos: aunque alguien manipule el HTML, no puede leer otro país ni escribir.

## 25.3 Cómo actualizar (sin GitHub)
Admin → abrir el dashboard → «Cargar vacaciones» (por rango o pegando filas de Excel: `fecha;colaborador;tipo;valor;inicio;fin`), clic en un día → «Editar este día» (estado, medio día, horario especial, feriado, ventana, nota), «Equipo y horarios» (turnos, sábados alternos, altas/bajas). Cada cambio queda en la bitácora. Al avanzar el calendario, el trimestre en curso cambia solo.

## 25.4 Dependencia de GitHub
Ya no se necesita para actualizar vacaciones. GitHub solo se usa para cambios de **código** (nuevas funciones); si la sesión de Claude no tiene permiso de escritura, se entrega el archivo y se sube por la web de GitHub.

## 25.5 Supuestos pendientes de validar (editables desde la pantalla)
Feriados de ESV/PE: solo 25/12, 01/01 y 08/12 (PE). Ventana operativa ESV 10:00–20:00 y PE 07:00–22:00 (unión de turnos). Sin vacaciones cargadas para ESV/PE. PE: turnos numerados 1 y 2. Rotación ESV extendida hacia atrás desde 01/2026 con el mismo patrón. Feriados de GT posteriores a 01/01/2027 por cargar.

## 25.6 Alta de un dashboard nuevo — regla vigente
(1) `PDC_DASHBOARDS` en `analytics.html`; (2) ID en `DASHBOARDS` de `admin-users` (`core.ts` + `index.bundle.ts`) y re-despliegue; (3) asignación por usuario; (4) reinicio de sesión del usuario; (5) si usa tablas nuevas: ejecutar su SQL con RLS antes de publicar.

---

# 26. Cartas de Salida — módulo «Cliente No Pagó» (18/12/2026)

## 26.1 Alcance y ubicación
Pestaña `💳 Cliente No Pagó` (`#page-cnp`) en `cartas_salida.html`. Motivo identificado con `_csNormalize()` (sin tildes ni mayúsculas; dos índices de motivo que difieren solo en mayúsculas). Mes de referencia = `meta.corte`, no el reloj del navegador. Comparativo del mes contra el **mismo período** del mes anterior; proyección lineal del cierre.

## 26.2 Datos y límites
El dataset (`DATA`) no trae columnas de cliente ni monto (el parser lee solo A–J del Excel). Para **Perú** los textos son plantillados y se extrae cliente, factura y monto; el monto se **deduplica por factura** (clave de factura; si no hay, cliente+monto) conservando el máximo. Es un **piso estimado**. GT/ESV: texto no estructurado, sin monto. Para volverlo exacto: agregar columnas Cliente/Factura/Monto/Vendedor al Excel y extender el parser.

## 26.3 Roles
Exportar (PDF/CSV) → `admin` y `supervisor`; Configuración y carga/publicación → solo `admin` (pestaña oculta y funciones protegidas). Rol leído de `window._PDC_ROL` (falla cerrado). Usuario con país asignado: filtro País fijo.

## 26.4 Impresión
`window.print()` con `@media print` (A4 horizontal), bloque escalado (`zoom`), 3 hojas `.cnp-sheet` cada una con encabezado propio. Topes de filas en PDF: 4 transportes, 6 clientes, 6 rutas, 7 cartas del mes. Si se agregan bloques, medir alto por hoja (útil ≈ 718 px) para no generar una 4.ª hoja.

