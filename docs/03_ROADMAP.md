# 03 — ROADMAP
## PDC Analytics Center · Plan de Evolución

**Estado actual: v2.17 ESTABLE (Rutas) / v2.18 ESTABLE (Cash Today)** · Próxima versión objetivo: definir
**Última actualización:** 18/12/2026 (FASE 24 completada; antes 23/11/2026: FASE 23 completada; antes 16/11/2026: FASE 22 completada; FASE 19 en curso; FASE 20 etapa 1 lista para desplegar)

---

## ✅ FASE 24 — Cartas de Salida: módulo «Cliente No Pagó» (COMPLETADA · 18/12/2026)

- [x] Análisis de tendencia (año y mes en curso) de cartas por «Cliente No Pagó» para presentar a la FDV de Perú: KPIs, hallazgos, gráficos, ranking de clientes y rutas reincidentes
- [x] Filtros propios País / Período / Transporte; monto expuesto estimado deduplicado por factura (solo Perú, cobertura 72%)
- [x] Exportar PDF nativo (A4 horizontal, 3 hojas, encabezado repetido) solo admin y supervisor; Configuración exclusiva de admin
- [ ] Pendiente (recomendado): columnas Cliente/Factura/Monto/Vendedor en el Excel de origen para monto real y cobertura GT/ESV
- [ ] Pendiente (opcional): retirar sección antigua «Motivo: Cliente No Pagó» de Análisis; comparativo año contra año

---

## ✅ FASE 23 — Tableros: % Vigente por canal y país (COMPLETADA · 23/11/2026)

- [x] Mejora funcional solicitada por Charly: `% Vigente = (Universo − Vencidas) / Universo` en las fichas de Tableros (reemplaza el badge tautológico de 100%), universo mensual real desde `Total Rutas (Gral)` por país (Moneda), canal y Territorio (GLT/Tradicional)
- [x] RCA: numerador y denominador del badge salían del mismo conjunto de pendientes; el 1,660 de Detalle era la suma de 3 países (GT = 925 → 97.62%)
- [x] Corrección: las fichas con 0 pendientes (ESV Detalle) ahora se muestran con 100% vigente
- [x] Validado con el Excel real 19/11/2026 (parser vs seed 0 diferencias), `node --check`, verificación en `raw.githubusercontent.com`. Ver CHANGELOG 23/11/2026, §23 y REGLA #22
- [ ] Recomendación (no implementada): ficha de Distribuidores para ESV (universo 1 ruta) y sección de país cuando no hay pendientes en ningún canal
- [x] Umbrales del semáforo confirmados por Charly (23/11/2026): verde ≤2% de vencidas sobre universo (% Vigente ≥98%), amarillo ≤5% (≥95%), rojo >5% (<95%)

---

## ✅ FASE 22 — Exportar a Excel el Detalle de Rutas Pendientes (COMPLETADA · 16/11/2026)

- [x] Nueva funcionalidad solicitada por Charly: botón `📊 Exportar Excel` en la pestaña Detalle de `index.html`, visible para **todos los roles incluido consulta**
- [x] Respeta filtros activos (Mundo, toggles, búsqueda, orden) reutilizando el dataset que pinta la tabla; exporta todos los registros, con números/fechas reales y hoja de trazabilidad "Filtros aplicados"
- [x] Validado: `node --check`, simulación con SheetJS real, verificación byte a byte contra `raw.githubusercontent.com`. Ver CHANGELOG 16/11/2026
- [ ] Recomendación (no implementada): replicar la exportación en `historico.html` (hoy solo exporta PDF) si Charly lo requiere

---

## 🔄 FASE 19 — Hardening OWASP Top 10 (EN CURSO · abierta 29/10/2026)

**Hecho (29/10/2026):** XSS almacenado en chat · retiro de `js/users.js` · `supabase-js` fijado al archivo local · **Fase A** candado `profiles_guard` (aplicado y verificado) · **Fase B** `chat_messages` cerrado al público (código + SQL aplicados y verificados).

**Pendiente (orden sugerido):**
1. **Charly (Supabase):** tras unos días, confirmar con `ultimo_acceso` que las 5 cuentas reseteadas (29/10) ya cambiaron su clave (`force_password_change` debe pasar a `false`).
2. ~~Versionar `github-publish`~~ ✅ **Hecho 30/10/2026**: verificada (valida admin activo en `profiles` + allowlist) y versionada en `supabase/functions/github-publish/index.ts`.
3. ~~`?pdc_token` en `index.html`~~ ✅ **Eliminado 30/10/2026** (ninguna página lo generaba).
4. ~~Chart.js~~ ✅ vendorizado 30/10/2026 (`js/chart.umd.min.js`); SheetJS 0.20.0 ✅ vendorizado 30/10/2026 (`js/xlsx.full.min.js`) — **#3 cerrado**. Original: **SRI** en Chart.js 4.4.1 y SheetJS 0.20.0 con hashes calculados sobre los bytes reales servidos (o vendorizar como `js/supabase.min.js`).
5. **CSP** por página (hay scripts inline en todos los HTML; requiere hashes/nonce) — empezar con `analytics.html`, que ya tiene una.
6. **Exposición de datos (A01, arquitectónico):** mover los datos operativos fuera de HTML públicos hacia Supabase con RLS. Hasta entonces el repo debe seguir público.
7. ~~`signOut` en Salir~~ ✅ hecho 30/10/2026; pendiente: fijar GitHub Actions por SHA; política de contraseña (mín. 12 + MFA para admin); limpiar `console.log`; `try/catch` en el `JSON.parse` del puente de sesión de `index.html`.

## 🔜 FASE 21 — MFA para administradores (PROPUESTA · Nueva funcionalidad · pendiente de aprobación de alcance)

TOTP nativo de Supabase (app Authenticator) obligatorio solo para rol `admin`: enrolamiento con QR en `login.html`, verificación del código al ingresar y comprobación del nivel de aseguramiento (AAL2) en `analytics.html`. Habilitar en al menos 2 admins (recuperación: otro admin desactiva el factor). Prerrequisitos cumplidos: mínimo de clave 12 (30/10/2026).

## 🔜 FASE 20 — Gestión de usuarios (PROPUESTA · Nueva funcionalidad · pendiente de aprobación de alcance)

Módulo de administración: alta de usuarios, asignación de rol/país/dashboards, inactivación y clave inicial generada por el sistema con cambio obligatorio en el primer ingreso. Requiere una Edge Function `admin-users` (con `service_role` solo server-side) que valide que quien llama es admin.

**Decisiones (29/10/2026):** mismos 3 roles · solo correos @grupopdc.com · sin Honduras · contraseña temporal visible una vez para el admin.
- [x] **Etapa 1 (30/10/2026):** Edge Function `admin-users` + `user_audit` — código y pruebas listos; **desplegada en Supabase el 30/10/2026** (`user_audit` creada; Verify JWT legacy desactivado, la función valida por sí misma). Verificación: llamada sin sesión → `401 No autenticado.` ✔. Pendiente: prueba autenticada como admin.
- [~] Etapa 2 (30/10/2026): maqueta `docs/mockups/etapa2_panel_usuarios.html` (Usuarios · Nuevo usuario · Roles y permisos · Auditoría) — **pendiente de aprobación**.
- [x] **Guardián de sesión (30/10/2026):** `js/pdc_guard.js` en 9 páginas; cierra la sesión de cuentas inactivas en ≤60 s. **Verificado en producción el 30/10/2026:** la cuenta `prueba.pdc` (inactiva) fue enviada al login al navegar.
- [~] Etapa 3 (30/10/2026): `js/user_admin.js` + montaje en `analytics.html` (respaldo: panel anterior). Código y pruebas listos; **verificado en producción 30/10/2026** (13 usuarios visibles, crear/restablecer/inactivar/auditoría con cuenta de prueba). Pendiente solo: confirmar ciclo Reactivar → login de la cuenta de prueba.

---

## ✅ FASE 18 — Seguridad y robustez de la publicación self-service de Rutas (COMPLETADA · 28/09–02/10/2026)

- [x] **Tokens de GitHub eliminados de `index.html`** — publicación migrada a la función Edge `github-publish` (token server-side); cierra el pendiente CRÍTICO del 20/07/2026 (28/09/2026)
- [x] **Verificación post-publicación del deploy** — `_pdcCheckDeployStatus()` refleja en el botón el estado real del workflow "Deploy Dashboard" (28/09/2026)
- [x] **`ALLOWED_PATHS` incluye `index.html`** — omisión de la migración inicial corregida (29/09/2026)
- [x] **Lectura de fuente con `index.html` >1MB** — `Accept: application/vnd.github.raw` + guarda de tamaño (Contents API devolvía `content` vacío → "Faltan campos requeridos") (02/10/2026)
- [x] **Caché HTTP del navegador** — `cache:'no-store'` en ambas lecturas de `publishToGitHub()` (02/10/2026)
- [x] **Publicación de Excel de Rutas restablecida** — confirmado por Charly (02/10/2026). Ver `01_MASTER_PROJECT_CONTEXT.md` §21 y `02_CHANGELOG.md`.

---

## ✅ FASE 12 — Histórico de Rutas (COMPLETADA · v2.11 · 10/08/2026)

- [x] Nueva funcionalidad solicitada por Charly: consultar el estado de las rutas en fechas pasadas sin afectar el dashboard en vivo
- [x] Arquitectura: reutiliza el historial de commits de GitHub ya existente (sin duplicar almacenamiento), lee snapshots vía `raw.githubusercontent.com`
- [x] `historico_index.json` como manifiesto — decisión deliberada de evitar la API de commits de GitHub desde el navegador (límite 60/hora sin auth, riesgo real con varios usuarios en la misma IP)
- [x] Réplica exacta de fórmulas del "Resumen General" (`RK()`/`RCC()`/`RC()`), incluyendo el filtro `notLiq()` — verificado cifra por cifra contra el dashboard en vivo
- [x] Filtros combinables: País, Estado (Facturación), Estado Real (Despacho)
- [x] Exportar a PDF: KPIs + tarjetas por país + gráficas (imagen) + detalle completo según filtros activos
- [x] Tarjeta nueva en el Hub (`analytics.html`), acceso controlado vía `profiles.dashboards` en Supabase

---

## ✅ FASE 13 — Filtro Mundos: Vikingo / PDC Brands (COMPLETADA · v2.12 · 20/08/2026)

- [x] Nueva funcionalidad solicitada por Charly: segmentar `index.html` en dos Mundos comerciales sin construir dashboards separados
- [x] Regla: Mundo Vikingo = GT+ESV excepto canal 29 DISTRIBUIDORES; Mundo PDC Brands = Perú + (GT+ESV solo canal 29 DISTRIBUIDORES)
- [x] Partición validada como exhaustiva y excluyente contra datos reales (636 rutas pendientes: 527 Vikingo + 109 Brands, 0 intersección, 0 huérfanas)
- [x] Barra de pestañas nueva arriba de los KPIs, aplica a todas las gráficas/tablas/tendencias vía `FD`
- [x] Anti-mezcla: opciones de País/Canal incompatibles con el Mundo activo se deshabilitan automáticamente
- [x] Visible solo para admin y supervisor (oculto para consulta, ampliable a futuro)
- [x] Replicado en `historico.html`: mismo Mundo, misma regla, KPIs/tarjetas/donuts/tabla conectados a `baseFD()` (20/08/2026)
- [x] Pendiente cerrado (22/10/2026): rutas AVON (`Bodega==='35030'`, columna AD de "General (seguimiento)") reclasificadas a Mundo PDC Brands sin importar Pais/Canal; tarjeta propia en `RCC()`/`renderCountryCards()` (desglose por moneda + total USD), excluida de las tarjetas de país para no duplicar conteos. Replicado en `historico.html`. Validado en producción: 225 rutas AVON (Guatemala/GTQ) correctamente clasificadas y mostradas tras recarga forzada del dashboard. Ver CHANGELOG 22/10/2026.

---

## ✅ FASE 14 — Automatización de historico_index.json (COMPLETADA · v2.12 · 21/08/2026)

- [x] Corrección de incidencia: `historico_index.json` (manifiesto de snapshots) llevaba 11 días sin regenerarse, 14 publicaciones reales de Excel invisibles en `historico.html`
- [x] RCA: manifiesto era de mantenimiento 100% manual desde su creación (10/08/2026)
- [x] Regeneración inmediata: 54 → 68 snapshots (fix puntual)
- [x] **Automatización permanente:** `.github/workflows/update-historico-index.yml` + `.github/scripts/update_historico_index.py`
  - Dispara en cada push a `index.html`
  - Filtra únicamente commits "Actualizacion..." que además modifican `index.html` (excluye commits de código: feat/fix/refactor/docs)
  - Regenera, ordena descendente y hace commit/push automático del manifiesto — `[skip ci]` evita rebuilds de Pages innecesarios
  - Permiso `default_workflow_permissions` del repo elevado a `write` (era `read`) — requisito técnico para que el GITHUB_TOKEN del Action pueda hacer commit
- [x] Validado con simulación local en git (repo temporal, manifiesto real de producción): publicación real se agrega correctamente, commit de código se ignora correctamente, re-ejecución del mismo push es idempotente (no duplica)
- [ ] Pendiente: confirmar en la próxima publicación real de Excel de Charly que el flujo end-to-end funciona en producción (primer disparo en vivo)

---

## ✅ FASE 15 — Corrección de fechas/períodos congelados en regional/index.html (COMPLETADA · v2.13 · 21/08/2026)

- [x] Corrección de incidencia reportada por Charly: header "Datos al/Rutas/Cash Today" congelado en Jun 2026
- [x] RCA ampliado (auditoría preventiva de todos los dashboards con sync en vivo): confirmado que `peru.html`, `elsalvador.html` y `analytics.html` NO tenían el bug
- [x] Conectadas las 5 etiquetas de fecha del header a datos reales (`KPI_TOTALS.report_date` + `cash_summary.json`)
- [x] Corregido hallazgo adicional de mayor riesgo: el reemplazo de mes se aplicaba también a la pestaña Cash Today (sin datos en vivo), generando mezcla fecha-viva/cifra-estática — ahora limitado explícitamente a `#page-resumen`/`#page-rutas`
- [x] Cubierto formato corto "Jun 2026" (hueco que ya se había corregido en Perú/El Salvador el 23/07 pero nunca se replicó en Regional)
- [x] Formato de mes corregido en pestaña "Por País" (antes mostraba `"2026-08"` crudo)
- [x] Pie de página conectado al rango real de fechas
- [x] Montos en USD de Cash Today conectados a datos reales — ver FASE 16 (completada el mismo día, autorizada por Charly)

---

## ✅ FASE 16 — Montos reales de Cash Today en regional/index.html (COMPLETADA · v2.14 · 21/08/2026)

- [x] Autorizado explícitamente por Charly: "todo debe de estar actualizado y en sintonia, nada congelado, procedamos"
- [x] `cash_summary.json` ampliado con `mes_actual`/`ytd`/`serie_mensual` por país (GT/SV), generado en cada publicación real de `cash_today.html` — ver esquema completo en `01_MASTER_PROJECT_CONTEXT.md` §8.5
- [x] Conversión GTQ→USD reutiliza `_TC_MENSUAL`/`tcGTQ` — sin segunda fuente de tipo de cambio
- [x] `regional/index.html`: nueva función `pdcApplyCashData()` conecta 2 KPIs de Resumen, 4 KPIs de Cash Today, 4 tarjetas de "Por País", 4 gráficas (2 antes con literales fijos) y la tabla "Detalle Mensual" (ahora reconstruida dinámicamente, ya no 6 filas fijas)
- [x] Degradación segura: si `cash_summary.json` no trae los campos nuevos, no rompe la vista — se conservan valores de referencia
- [x] Validado con simulación funcional contra los 47,265 registros reales de `_R` + simulación end-to-end con jsdom (DOM real, 29 elementos verificados uno por uno)
- [x] `cash_summary.json` republicado de inmediato con datos reales (no se esperó la próxima publicación de Charly para ver el efecto)
- [x] Cifras reales reveladas: Junio real GT USD 2,390,579 / SV USD 1,882,001 (vs. referencia estática USD 949,926 / USD 821,012) — YTD real a agosto USD 31,223,737 (vs. USD 21,678,140 de referencia)

---

## ✅ FASE 17 — Rebranding: identidad oficial Grupo pdc (COMPLETADA · v2.17/v2.18 · 21/08/2026)

- [x] Nueva funcionalidad/diseño solicitada y autorizada explícitamente por Charly, a partir del manual de marca corporativo oficial del Grupo (logos + guía de identidad visual)
- [x] Auditoría previa obligatoria: verificado que toda la documentación (`01_MASTER_PROJECT_CONTEXT.md` v2.14, `02_CHANGELOG.md`, `03_ROADMAP.md`) estaba sincronizada en GitHub antes de tocar código — sin pendientes congelados
- [x] Auditoría de código real (no asunciones): descubierto que el logo en producción ya era una imagen (ícono `pdc` + arco), no el fallback de texto que documentaba `07_DESIGN_SYSTEM.md` v1.0 — corregido en la documentación
- [x] Logotipo oficial "Grupo pdc" (con arco/sonrisa) desplegado en 9 archivos: `index.html` (header vivo + reporte PDF), `analytics.html`, `login.html`, `historico.html` (reporte PDF, antes texto `"PDC"` literal), `regional/`, `peru/`, `elsalvador/index.html`, `cash_today.html`, `cartas_salida.html`
- [x] Paleta alineada al manual oficial: `--navy:#002060→#00216f` (Pantone 2747C) · `--sky:#CFEEFC→#7dbfe6` (Pantone 637C) — validado contraste WCAG antes de aplicar (7.23:1–14.51:1, todo AAA)
- [x] Tipografía de marca: Museo Sans Rounded (oficial, de pago, no disponible) sustituida por **Poppins** (gratuita, geometría redondeada similar) — aplicada **solo a títulos/marca**, Inter se mantiene en cuerpo/tablas por legibilidad numérica ya validada
- [x] `node --check` en todos los bloques `<script>` de los 9 archivos antes de cada deploy (incluido el bloque de datos de 12.4MB de `cash_today.html`)
- [x] Verificación byte-a-byte contra `raw.githubusercontent.com` tras cada commit
- [x] Piloto validado primero en el Hub (`analytics.html`) antes de replicar al resto, por instrucción explícita de Charly
- [x] Excluidos deliberadamente: `honduras/index.html` (módulo huérfano, sin datos reales, sin tarjeta en portal), `admin.html` (widget de chat, sin header de marca)
- [x] `07_DESIGN_SYSTEM.md` actualizado a v1.1: logo real documentado, paleta oficial, decisión técnica de tipografía justificada
- [ ] **Pendiente documentado, NO implementado:** `cartas_salida.html` usa un sistema de color propio (`--navy:#0f2340`, paleta tipo Tailwind) distinto al resto de la plataforma — solo recibió el logo, su paleta no fue tocada (fuera del alcance autorizado). Recomendación: evaluar migración en sesión dedicada — ver `07_DESIGN_SYSTEM.md` §10.5

---

## 📅 AGENDADO — Lunes 24/08/2026: Unificación de diseño/arquitectura de `cartas_salida.html`

**Clasificación preliminar:** Refactorización visual (no de lógica de negocio) — requiere confirmación de alcance exacto al inicio de esa sesión, según protocolo estándar.

**RCA del hallazgo (21/08/2026):** `cartas_salida.html` fue construido con un sistema de diseño propio, independiente del resto de la plataforma:

| Aspecto | `cartas_salida.html` (actual) | Resto de la plataforma (estándar) |
|---|---|---|
| Navy | `--navy:#0f2340` | `--navy:#00216f` (oficial, post-rebranding) |
| Sky/celeste | No existe la variable | `--sky:#7dbfe6` (oficial) |
| Semánticos | `--blue:#2563eb` `--red:#dc2626` `--green:#16a34a` `--amber:#d97706` (nomenclatura propia) | `--rb/--gb/--yb` + `--rbg/--gbg/--ybg` (nomenclatura compartida) |
| Tipografía | Stack de sistema (`-apple-system, Segoe UI, Roboto...`), sin fuente web | Inter (cuerpo/tablas) + Poppins (títulos, post-rebranding) |
| `border-radius` / `shadow` | `10px` / sombra propia | `12px` / `--sh`/`--shl` compartidas |
| Logo | ✅ Ya actualizado al oficial (21/08/2026) | ✅ |

**Por qué no se corrigió el 21/08:** cambiar nomenclatura de variables (`--blue`→`--sky` o equivalente) implica tocar cada uso individual en un archivo de 3.4MB con datos reales de GT+ESV+PE — no es un simple swap de valor hex como en los demás archivos. Requiere RCA completo y mapeo variable-por-variable antes de escribir una sola línea (REGLA de mínima modificación no aplica igual aquí: es refactorización real, mayor riesgo).

**Alcance propuesto para el lunes (a confirmar con Charly al inicio de la sesión):**
- [ ] Mapear cada variable propia (`--blue`, `--red`, `--green`, `--amber`, `--navy`, `--navy2`) a su equivalente en el esquema estándar, o decidir cuáles quedan (algunas pueden no tener equivalente 1:1 — p.ej. no hay `--amber` en el esquema estándar, existe `--yb`/`--ybg`)
- [ ] Unificar tipografía: agregar Inter (cuerpo) + Poppins (títulos), igual que el resto
- [ ] Unificar `border-radius`/`shadow` a `--r`/`--rl`/`--sh`/`--shl`
- [ ] `node --check` + simulación funcional contra datos reales de Cartas de Salida (GT+ESV+PE) antes de cualquier deploy — riesgo de romper visualización de estados/semáforos si un color semántico queda mal mapeado
- [ ] Validar contraste WCAG de cada combinación nueva antes de aplicar (mismo criterio usado el 21/08)

---

## 🔜 PENDIENTE — Sesión de arquitectura (próxima semana, autorizada por Charly)

- [ ] Ramas `main` / `develop` / `feature-*` (código de plataforma; publicaciones diarias de Excel siguen escribiendo directo a `main`)
- [ ] Respaldo automático programado del repositorio (posible destino: Supabase Storage)
- [ ] Versionado semántico formal (`v1.0`, `v1.1`, `v2.0`) vía git tags, vinculado a CHANGELOG
- [ ] Cloudflare Access sobre el espejo `pdc-analytics.jcem82.workers.dev` (autenticación previa) antes de considerarlo apto para compartir ampliamente
- [ ] Dominio propio para el espejo de Cloudflare
- [ ] **Editor de permisos de dashboards en el panel de administración** (`analytics.html`) — hoy solo se pueden ver los `dashboards` asignados por usuario, no editarlos; requiere entrar directo a Supabase Table Editor. Recomendación surgida durante el lanzamiento de Histórico de Rutas (10/08/2026)
- [ ] Automatizar la regeneración de `historico_index.json` en cada publicación de Excel (integrarlo en `publishToGitHub()` de `index.html` — requiere autorización explícita por tocar archivo sensible)

---

## ✅ FASE 11 — Comparativo Mensual y Anual de Rutas (COMPLETADA · v2.10 · 07/08/2026)

- [x] Nueva funcionalidad solicitada por Charly: incremento/decremento MoM y YoY de rutas, por país y total
- [x] Ubicado dentro de Tendencias KPI (sin pestaña nueva), fuente tabla "Total Rutas" de hoja "KPI"
- [x] Mockup presentado y aprobado por Charly antes de implementar (mostrar mes cerrado y mes en curso lado a lado)
- [x] 4 tarjetas por bloque (GT/SV/PE/Total) con flechas y variación MoM/YoY + grafico de barras comparativo
- [x] Reutiliza el sistema de diseño existente — sin colores ni componentes nuevos fuera de paleta

---

## ✅ FASE 10 — Tendencias KPI: acumulación incremental (COMPLETADA · v2.9 · 07/08/2026)

- [x] RCA: KPI_HIST se reconstruía desde cero en cada publicación, perdiendo la cifra real de Vencidas de negocio apenas un mes dejaba de ser vigente
- [x] Rediseño: acumulación incremental (nunca se reconstruye) + congelamiento permanente solo con archivo nombrado "Cierre"
- [x] Backfill único del histórico 2022–07/2026 (55 meses) usando la tabla de la hoja KPI como referencia de validación puntual
- [x] Confirmado por Charly: la tabla de la hoja KPI es un paleativo, no la fuente — el dashboard calcula por su cuenta
- [x] Incidente de sobrescritura accidental durante la sesión, detectado y corregido en el momento — documentado con transparencia en §19.5

---

## ✅ FASE 9 — Tableros: corrección % >100% (COMPLETADA · v2.8 · 07/08/2026)

- [x] RCA: numerador y denominador del % "pend/total canal" venían de dos hojas distintas del Excel ("General (seguimiento)" vs "Total Rutas (Gral)") que podían desincronizarse
- [x] Prueba decisiva descartó el criterio de negocio como causa — confirmado problema de origen de datos (GT Distribuidores: 49 vs 76 filas reales)
- [x] Salvaguarda permanente: canal_totals.pend/all recalculado desde la misma hoja/criterio que el numerador (REGLA #19) — el % ya no puede superar 100% matemáticamente
- [x] Evaluada migración GLT/Tradicional/Mayoristas a columna Territorio — descartada, Canal 3 ya es equivalente
- [x] Evaluado rediseño visual del módulo — ya alineado con 07_DESIGN_SYSTEM.md, Charly confirmó dejar tal como está

---

## ✅ FASE 8 — Facturación Mensual (COMPLETADA · v2.16 · 05/08/2026)

- [x] Módulo **Facturación Mensual** en `cash_today.html`, ubicado después de Presupuesto
- [x] Motor `buildFacturacionFromRecs()` — calcula desde `RECS` + `METAS`, **sin depender de la pestaña `Facturación`** del Excel
- [x] Modelo 100% parametrizado desde la hoja `metas` (cupos, excedente variable, costo de visita, cupo mensual de piezas, millar por moneda, impuestos)
- [x] ESV factura sobre **recogidas**; GT sobre **depósitos**; AMATITLÁN I + II consolidados
- [x] IVA GT 12% con neto visible · IVA e IVA retenido ESV
- [x] Interruptor de visitas adicionales de Monederas ESV
- [x] Mes en curso incluido y marcado `PARCIAL` (costo proyectado al cierre)
- [x] Histórico automático desde julio 2026 · gráfica de tendencia (≥2 meses)
- [x] **FIX RCA:** persistencia de `_M` e `_IMP` en la publicación self-service
- [x] Regrabado de `_M` e `_IMP` desde el Excel vigente (el fix de persistencia no repara datos ya embebidos)
- [x] Desglose de Tesorería con las 4 filas del modelo del proveedor · subtotal ligado a `resumen.tesoreria.valor`
- [x] Gráfica de tendencia en valores netos sin IVA · totales explícitos por país · nota al pie eliminada
- [x] Reglas permanentes 14, 15 y 16 incorporadas a `04_PROJECT_RULES.md`

---

## 🔜 PENDIENTES DERIVADOS DE LA SESIÓN 05/08/2026

### Prioridad media

- [ ] **`Monedera - XELA` se activará sola.** El grupo ya está declarado en `_FAC_GT_GRUPOS` con su meta (`PDC XELA (Monedera)`, cupo Q35,000), pero no tiene transacciones. Aparecerá automáticamente en el módulo cuando el cajero empiece a operar — **no requiere cambio de código**.
- [ ] **Visitas adicionales de Guatemala no se facturan.** La hoja `metas` sí tiene el costo (Q290 normal / Q440 día festivo) para los cajeros GT, pero el modelo del proveedor no las cobra hoy. Si eso cambia, el parámetro ya está disponible (`cvn` / `cvf`) y el módulo `Festivos` podría alimentar la distinción normal vs. festivo.

### Prioridad baja — deuda técnica documentada

- [ ] **Criterio de conteo de visitas.** Hoy se cuenta el **número de transacciones de recogida**. En julio 2026 coincide exactamente con los días únicos con recogida (27 y 9), por lo que ambos criterios son indistinguibles con los datos actuales. Si algún mes registra dos recogidas el mismo día, los criterios divergirán — confirmar con el proveedor cuál aplica.
- [ ] **`tcVal` en el bloque `_TC_MENSUAL`** (~línea 2784) sigue usando el patrón antiguo `.replace(',','.')`. Riesgo vigente si cambia el formato de la celda de tipo de cambio. `_facNum()` ya resuelve este patrón y podría reutilizarse.

---

## ✅ FASE 0 — Fundación (COMPLETADA · v1.0)

- [x] Autenticación unificada `login.html` — 11 usuarios iniciales · roles admin/supervisor/consulta
- [x] Portal hub `analytics.html` — cards ejecutivas filtradas por rol/país
- [x] Auth Bridge v2.0 en `index.html` y `cash_today.html`
- [x] Toast notification system (reemplaza todos los `alert()`)
- [x] Session watcher (banner + toast a 15 min · `pdcRenewSession()`)
- [x] Panel administración en `analytics.html`

---

## ✅ FASE 1 — Consolidado Regional (COMPLETADA · v1.1–v1.2)

- [x] `regional/index.html` v1.0 — Consolidado Regional 4 países
- [x] Semáforo de cupo por cajero en `cash_today.html` módulo Resumen
- [x] `?tab=` URL param en `cash_today.html` y `index.html`
- [x] Nombre usuario en header de todos los dashboards
- [x] Timestamp-dated snapshot filenames
- [x] Last-access display en hero section
- [x] Remember-email en `login.html`
- [x] Bloqueo 3 intentos login (30s countdown)

---

## ✅ FASE 2 — Expansión Regional + Cash Today (COMPLETADA · v1.3–v1.4)

- [x] **Alinear librerías:** Chart.js 4.4.1 + SheetJS 0.20.0 en todos los dashboards (cdn.jsdelivr.net / cdn.sheetjs.com)
- [x] **Dashboard Perú v1.0** — `peru/index.html` · 4 módulos · PEN · paleta pe1/pe2 · 3 usuarios HN
- [x] **Dashboard Honduras v1.0** — `honduras/index.html` · 4 módulos · HNL · paleta hn1/hn2 · 3 usuarios HN
- [x] **Módulo Presupuesto vs Real** — `cash_today.html` · `_PRESUPUESTO` 24 filas · KPIs + gráfica dual + tabla semáforo sede×mes
- [x] **Export PDF ejecutivo** — `index.html` · `exportarPDF()` · ventana A4 · `window.print()` · visible solo tab Resumen
- [x] **TC histórico 2025** — `_TC_MENSUAL` expandido Jun 2025→Jun 2026 (13 meses) · 10,507 registros corregidos

---

## ✅ FASE 3 — Mejoras Operativas (COMPLETADA · v2.13 · 22/06/2026)

- [x] **Análisis de festivos** — tab 🗓 Festivos expuesto en nav · `renderFestivos()` conectada · datos `hol` activos
- [x] **Alertas semáforo en Resumen** — `renderAlertasPresupuesto()` 85%/70% ya funcional dentro de `renderResumen`
- [x] **Export PDF Cash Today** — `exportarPDF_CT()` implementado · botón en header · visible solo en Resumen (admin)
- [x] **TC histórico 2024** — `_TC_MENSUAL` 25 meses Ene 2024 → Jun 2026 · aplicado por transacción vía `usd(r)`

---

## ✅ Sesión 31/07/2026 — Cartas de Salida: parseo, trazabilidad y sincronización del Hub

- [x] Fix matching de motivo insensible a mayúsculas/acentos (60 registros GT que se excluían silenciosamente)
- [x] **Fix crítico de parseo:** `_csFindCol()` leía la columna equivocada por colisión de substring (`MOTIVO` capturaba `MOTIVO ABREVIADO`) — el detalle narrativo del capturista nunca se había cargado al dataset
- [x] Columna "Detalle" en tabla Cliente No Pagó (texto completo de MOTIVO; `----` si no hay detalle)
- [x] `cartas_summary.json` + sincronización en vivo de la tarjeta del Hub — elimina el desfase permanente de KPIs/fecha en `analytics.html`

**Nota de deuda técnica resuelta:** las 3 tarjetas principales del Portal (Rutas, Cash Today, Cartas de Salida) quedan ahora sincronizadas en vivo. Ninguna depende ya de valores escritos a mano.

---

## ✅ Sesión 29/07/2026 — Cartas de Salida: seguridad + correcciones + nueva funcionalidad

- [x] Migración de self-publish de `cartas_salida.html` a Edge Function `github-publish` (token embebido eliminado — confirma y cierra el pendiente de la sesión 23/07 sobre este mismo archivo)
- [x] Fix bug de zona horaria en derivación `anio`/`mes` (cartas del día 1 de cualquier mes)
- [x] Fix mislabeling de país — detección ahora por nombre de archivo, no por nombre de hoja
- [x] Soporte multi-archivo (1 a 3, no limitante) en carga de Excel
- [x] Sección dedicada "Motivo: Cliente No Pagó" (KPI + tendencia mensual + tabla de detalle)

---

## 🟡 PENDIENTES — Sesión 23/07/2026 (ver docs/01_MASTER_PROJECT_CONTEXT.md §12 y docs/02_CHANGELOG.md para detalle completo)

- [ ] **Histórico real de Efectividad/Monto para Guatemala** — no existe dashboard país dedicado (`peru/index.html`/`elsalvador/index.html` sí ya tienen su histórico real Ene-Jun 2026; GT queda pendiente de definir dónde correspondería)
- [ ] **Tablas "Resumen Histórico"/"Detalle Mensual" de Cash Today en `regional/index.html`** — siguen siendo 100% estáticas/de referencia, sin conexión a ningún dato real publicado (Hallazgo 3, identificado pero deliberadamente diferido — requiere diseño de pipeline de persistencia mensual)
- [ ] **Cobertura de etiquetas de período abreviadas en `regional/index.html`** — extendida parcialmente; quedan pendientes las fechas con día específico ("24 Jun 2026") ligadas al módulo Cash Today, mezcladas con el punto anterior
- [ ] **Migración de seguridad Supabase Auth** (mencionada en sesiones previas) — confirmada como YA IMPLEMENTADA (`login.html`/`analytics.html` leen `profiles` en Supabase desde el 20/07/2026); pendiente verificar si el token de GitHub embebido en `cash_today.html` (self-publish) ya fue rotado como parte de ese esfuerzo

---

## 🟠 FASE 4 — Automatización y Datos (v1.6)

- [ ] **Script Python standalone** — genera HTML actualizado sin subir a Claude
- [ ] **Validación automática de totales** al cargar Excel (Cash Today)
- [ ] **Detección de nuevas sedes/cajeros** sin modificar código
- [ ] **Módulo Presupuesto actualizable** — conectar hoja `Presupuesto` del Excel fuente a `_PRESUPUESTO`
- [ ] **Alertas vía Teams** — rutas vencidas por umbral configurable
- [ ] **Separar el dataset de `index.html` a un JSON aparte** *(recomendación, pendiente de autorización — 02/10/2026)* — `index.html` (~1.17MB) crece con cada corte porque embebe `RAW`, `KPI_HIST`, `EFECT`, `KPI_TOTALS` y `TOTAL_RUTAS_HIST`. Mover los datos a un archivo independiente (con su entrada en `ALLOWED_PATHS`) elimina la dependencia de tamaño del HTML en el flujo de publicación. Requiere fase propia: toca `publishToGitHub()`, `processWorkbook()` y todo consumidor de `RAW` (incl. `PDCBridge`)
- [ ] **Auditar `cartas_salida.html` y `cash_today.html` frente al límite de 1MB de la Contents API y la caché HTTP** *(recomendación, no verificado)*
- [ ] **`cancel-in-progress: false` en `.github/workflows/deploy.yml`** *(recomendación vigente, no implementada)*

---

## 🔴 FASE 5 — Plataforma Avanzada (v2.0 · Largo plazo)

- [ ] **Admin Dashboard** — métricas de uso de plataforma, sesiones activas
- [ ] **Push notifications** — Teams/email por umbral de KPIs
- [ ] **Modo oscuro** — toggle en header, persistido en localStorage
- [ ] **PWA** — Progressive Web App, installable en móvil
- [ ] **IA predictiva** — flujo de efectivo, tendencias de vencimiento
- [ ] **APIs bancarias** — saldos en tiempo real
- [ ] **Power BI** como capa de visualización alternativa

---

## 🏗 ARQUITECTURA DE MÓDULOS (regla permanente)

Todo nuevo dashboard = módulo independiente en carpeta propia.
`analytics.html` = Hub exclusivo de navegación y auth.

```
repo/
├── analytics.html          ← Hub central (auth + navegación)
├── login.html              ← Auth unificada (14 usuarios)
├── index.html              ← Rutas v12 + Export PDF
├── cash_today.html         ← Cash Today v2.8 + Presupuesto
├── regional/index.html     ← Consolidado Regional v1.0
├── peru/index.html         ← Perú v1.0 (PEN)
├── honduras/index.html     ← Honduras v1.0 (HNL)
└── docs/
```

**Paletas por país:**
| País | Color 1 | Color 2 |
|---|---|---|
| Guatemala | `#002060` | `#00B8D9` |
| El Salvador | `#E6501E` | `#FFAB00` |
| Perú | `#8B1A1A` | `#E8A020` |
| Honduras | `#003F8A` | `#009E60` |
| Regional/Global | `#5B2D8E` | `#A78BFA` |

---

*PDC Analytics Center · v2.15 · 31 Jul 2026*
