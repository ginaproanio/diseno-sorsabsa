# Graph Report - diseno-sorsabsa  (2026-12-25)

## Corpus Check
- 113 files · ~170,304 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 5 file(s) not represented in the graph (top: (none) 4, .example 1)

## Summary
- 1261 nodes · 1802 edges · 92 communities (81 shown, 11 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 25 edges (avg confidence: 0.91)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `5b580275`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- conformidad.mjs
- BrandProvider.tsx
- Plan — SorsabsaForensic a la web (herramienta de perito + servicio público)
- 29.7 · Autoauditoría de esta tanda contra `ESTANDAR-DESARROLLO.md`
- Modelo de trabajo de JustiRed
- Contexto — Pericia QUITUMBE: adquisición del indicio USB
- showcase/package.json
- 🔴 CRÍTICO
- index.ts
- Auditoría — CondoManager como aplicación (más allá del portero)
- steps
- steps
- Icon
- costura.mjs
- Pendientes del ecosistema SORSABSA
- Auditoría — JustiRed (legaltech)
- Auditoría del portero — ¿valida por dónde entra?
- Almacenamiento del ecosistema: modelo, costos y cómo lo hacen otros
- Estándar de desarrollo — no parchear la arquitectura
- ToastProvider.tsx
- 21-bis. 🗄️ 🟠 Lo que bloquea el cobro del Convertidor — analizado y resuelto a medias, 16-ago-2026
- App.tsx
- Card.tsx
- ContrastReport.tsx
- 🟠 IMPORTANTE
- Plan — una persona en más de un condominio (CondoManager)
- DomusLanding.tsx
- compilerOptions
- Cierre del ecosistema SORSABSA — 29-sep-2026
- Costeo del Convertidor — la prueba de Miraflores
- compilerOptions
- 4-bis. Georreferenciación y R2 — estado real (verificado 2026-08-08)
- devDependencies
- NotificationBell.tsx
- Plan de desoldado del ecosistema SORSABSA
- Plan — Identificación de unidades configurable por condominio
- package.json
- @sorsabsa/ui — Sistema de diseño whitelabel de SORSABSA
- AppShell.tsx
- Arquitectura del ecosistema SORSABSA
- SinAcceso.tsx
- scripts
- graphify.yml
- 24. 🗄️ 🟡 El cobro del ecosistema quedó vivo — lo que falta después (21/22-ago-2026)
- Plan — Reordenar Configuración/Parametrización de CondoManager
- steps
- peerDependencies
- Estándar de UI del ecosistema SORSABSA
- Auditoría del grafo — 23-ago-2026
- Grafo de conocimiento (graphify) generado por CI
- deploy
- Button.tsx
- 4-quater. Mapa de repos y el grafo — ✅ levantado 22-ago-2026
- 4-ter. El cobro y el portero — ✅ verificado en vivo 22-ago-2026
- 7. Decisión de arquitectura (2026-07-26)
- Auditoría — geo-sorsabsa
- Auditoría — qa_sorsabsa
- Auditoría del Convertidor — hallazgos de uso real
- lib.ts
- PropertyCarouselDemo.tsx
- 3. Mapa de bases de datos — LA TRAMPA
- 25. ✅ La campana es LA MISMA en todos los productos (cerrado 22-ago-2026)
- 27. ✅ agente24siete ya se puede dar de alta — y el agujero que apareció al hacerlo (22-ago-2026)
- 30. 🗄️ 🟡 Las cuatro comprobaciones que sí encuentran cosas — y el grafo, que no (23-ago-2026)
- BrandPanel
- 23. 🗄️ ⬜ Consola del negocio y CRM de ventas de SORSABSA — anotado 16-ago-2026, aplazado a propósito
- 28. 🗄️ ⬜ PENDIENTE DE GINA — las pruebas en vivo que quedaron del 22-ago-2026
- 31. 🗄️ 🔵 El "quién soy" está escrito dos veces, y las copias ya divergieron — 23-ago-2026
- 32. 🗄️ ⬜ DECISIÓN DE ARQUITECTURA — ¿la app de IoT escribe sola en R2, o el respaldo es manual? (29-ago-2026)
- ButtonMatrix.tsx
- useBrand
- vercel.json
- 2. Los dos planos
- 6-bis. Plano de DNS y correo ✅ verificado 2026-07-26
- 9. Pendientes, en orden
- 🔴 CRÍTICO
- 26. 🗄️ 🔴 ¿Puede un usuario comprar y recibir lo que compró? (22-ago-2026)
- permissions
- NotImplemented.tsx
- TypingDotsDemo.tsx
- jobs
- react
- exports
- jest-environment-jsdom@^29.7.0
- @types/node@^26.2.0
- @types/react@^19.0.0
- @types/react-dom@^19.0.0

## God Nodes (most connected - your core abstractions)
1. `Icon` - 27 edges
2. `IconName` - 19 edges
3. `BrandPanel()` - 17 edges
4. `Wordmark()` - 14 edges
5. `compilerOptions` - 13 edges
6. `BrandProvider()` - 13 edges
7. `Button` - 13 edges
8. `compilerOptions` - 13 edges
9. `Card()` - 12 edges
10. `scripts` - 11 edges

## Surprising Connections (you probably didn't know these)
- `🟠-7 — 🔧 El portero no tenía estándar del lado del CONSUMIDOR: el mismo rechazo terminaba de seis maneras — encontrado 16-ago-2026` --references--> `SinAcceso()`  [INFERRED]
  docs/AUDITORIA-PORTERO-SSO.md → src/components/SinAcceso.tsx
- `5. Si un producto duplica, preguntar qué necesitaba` --references--> `useToast()`  [INFERRED]
  docs/ESTANDAR-UI.md → src/components/ToastProvider.tsx
- `Vestir la app con su marca` --references--> `IconName`  [INFERRED]
  README.md → src/icons/icon-paths.ts
- `auth-sorsabsa reapuntado — commit `212f8b9`, 07-ago-2026` --references--> `useBrand()`  [INFERRED]
  docs/PLAN-DESOLDADO.md → src/brand/BrandProvider.tsx
- `5. Roturas verificadas el 2026-07-26` --references--> `brandToCssVars()`  [INFERRED]
  docs/ARQUITECTURA-ECOSISTEMA.md → src/brand/BrandProvider.tsx

## Import Cycles
- None detected.

## Communities (92 total, 11 thin omitted)

### Community 0 - "conformidad.mjs"
Cohesion: 0.05
Nodes (36): __dirname, loadEnvLocal(), main(), parseArgs(), pollTask(), REPO_ROOT, safeJson(), sleep() (+28 more)

### Community 1 - "BrandProvider.tsx"
Cohesion: 0.08
Nodes (32): Color de marca y contraste, Componentes que ya lo aplican, Cuál usar, Cómo comprobarlo, La regla, Los cuatro tokens, @testing-library/react@^16.0.0, @testing-library/react (+24 more)

### Community 2 - "Plan — SorsabsaForensic a la web (herramienta de perito + servicio público)"
Cohesion: 0.05
Nodes (43): 10. Plazo real y calendario, 11. Dominio, 12. Decisiones pendientes, 1. Los dos perfiles y el modelo de negocio, 2. Lo que se reusa del ecosistema (regla dura del tracker), 3.a Navegación: gestión ≠ ejecución (pedido de Gina, 15-ago-2026), 3. Acceso al contenido de las plataformas — lo único que cambia en `core/`, 3.b Editor de texto enriquecido — requisito, no mejora futura (+35 more)

### Community 3 - "29.7 · Autoauditoría de esta tanda contra `ESTANDAR-DESARROLLO.md`"
Cohesion: 0.05
Nodes (41): 🟠-1 — ✅ CORREGIDO 10-ago-2026, commit `domuscrm@13d9176` — La pantalla de "sin empresa" no tiene marca — coincide con el reporte de "pantalla en blanco", 🟡-1 — ✅ CORREGIDO 10-ago-2026, commit `domuscrm@407c277` — Formulario "Crear mi cuenta": falta un campo de apellido separado, 🔴-1 — 🔧 Fix #1 CORREGIDO 10-ago-2026 · fix #2 etapa 1 CORREGIDA 15-ago-2026 (etapas 2-3 pendientes) — Dos gates independientes para "¿esta cuenta tiene acceso?" dan respuestas distintas para el mismo hecho, según el historial del navegador, 23-ago-2026 — Medido por primera vez: 7 modales del navegador y un tipo duplicado, 🟡-2 — ✅ CORREGIDO 10-ago-2026, commit `domuscrm@407c277` — "Las dos contraseñas no están en la misma fila": Gina tenía razón, no era caché ni mobile, 🟠-2 — 🔧 Parcialmente corregido 10-ago-2026 — Ver `AUDITORIA-PORTERO-SSO.md` 🔴-11, 🟠-3 — ✅ CORREGIDO 15-ago-2026, commit `auth-sorsabsa@bc38ca1` — Una falla de nuestra base de datos se le reportaba al usuario como "no pagaste", 🟠-4 — ✅ CORREGIDO 15-ago-2026, commit `domuscrm@479ea1b`; la pantalla pasa al componente compartido 16-ago-2026 (`domuscrm@449e7c3`) — El panel le decía "Iniciar sesión" a alguien que ya tenía la sesión iniciada (+33 more)

### Community 4 - "Modelo de trabajo de JustiRed"
Cohesion: 0.05
Nodes (40): 10. Reglas de trabajo que salieron de los defectos, 1. Inventariar — ✅, 1. Las unidades de trabajo, 2. Adquirir — ✅ separado el 17-ago-2026, 2. Clasificaciones que importan, 3. Cómo clasifican las empresas del sector, 3. Extraer — ✅ desde el 19-ago-2026, 4. El inventario (+32 more)

### Community 5 - "Contexto — Pericia QUITUMBE: adquisición del indicio USB"
Cohesion: 0.05
Nodes (38): 1. El caso, 2.1 DESCARTADO: bloqueo de escritura por registro de Windows, 2.2 NO hace falta comprar hardware, 2.3 CAMINO ELEGIDO: live USB forense, 2.4 Lo que sostiene la pericia es la cadena de hashes, 2.5 Reglas de orden — no son opcionales, 2. Decidido y verificado — no volver a discutir, 3.1 El ensayo — se puede hacer hoy, sobre un USB propio (+30 more)

### Community 6 - "showcase/package.json"
Cohesion: 0.07
Nodes (38): autoprefixer, postcss, tailwindcss, vite, @vitejs/plugin-react, dependencies, framer-motion@^11.11.0, lucide-react@^0.454.0 (+30 more)

### Community 7 - "🔴 CRÍTICO"
Cohesion: 0.05
Nodes (38): 🟠-10 — ⬜ CondoManager muestra un rechazo de negocio cuando lo que falló es la red — encontrado 16-ago-2026, 🔴-10 — ✅ Confirmar cuenta daba "No se pudo instalar la sesión" — RESUELTO 09-ago-2026, completa a 🔴-7, 🔴-11 — 🔧 DomusCRM y agente24siete corregidos 10-ago-2026; JustiRed corregido en código 15-ago-2026, pendiente de deploy — El portero está mal implementado en los 4 productos web, y de tres maneras distintas, 🔴-12 — ✅ RESUELTO Y VALIDADO EN VIVO 10-ago-2026 — agente24siete verificaba su sesión contra el proyecto Supabase equivocado — causa real del bucle que 🔴-1/🟠-3 nunca cerraron, 🔴-13 — ⬜ NO QUEDA UNA SOLA CUENTA EN `auth.users` DE NINGÚN PROYECTO DEL ECOSISTEMA — encontrado 26-ago-2026, 🔴-1 — ✅ Alta de usuarios no gobernada: el pipeline de registro de cada producto no sabe que identity existe — RESUELTO 09-ago-2026, 🟡-1 — ✅ Eliminación manual de cuentas reales vía SQL directo — reconocido, no repetir, 🟠-1 — ✅ Excepción hardcodeada `app === 'iot'` en /auth/complete — RESUELTO 08-ago-2026 (+30 more)

### Community 8 - "index.ts"
Cohesion: 0.11
Nodes (31): DATA, TableDemo(), Checkbox, CheckboxProps, SectionHeader(), SectionHeaderProps, SegmentedControl(), SegmentedControlProps (+23 more)

### Community 9 - "Auditoría — CondoManager como aplicación (más allá del portero)"
Cohesion: 0.08
Nodes (26): 🔵-1 — ✅ Artefactos compilados (`scratch/dist/**/*.js`) commiteados al repo — RESUELTO 09-ago-2026, 🟠-1 — ✅ Chequeo de rol/autorización reimplementado en al menos 13 rutas, sin fuente única — RESUELTO 09-ago-2026, 🟠-2 — ✅ `resolverPostLogin`: un error de consulta se trata igual que "usuario sin perfiles todavía" — RESUELTO 09-ago-2026, 🔵-2 — ✅ Unidad fantasma auto-creada en cada registro de admin — RESUELTO 09-ago-2026, 🔵-3 — ✅ `codigo_predial` sin garantía de unicidad — RESUELTO 09-ago-2026, 🔴-3 — ✅ `registros_pendientes` y `campanas_masivas` sin GRANT ni RLS — service_role no podía usarlas — RESUELTO 09-ago-2026, 🟠-3 — ✅ Ubicación y Contacto escribían las mismas columnas sin saberlo — pérdida de datos real — RESUELTO 09-ago-2026, 🔵-4 — ✅ `deudas.rubro_id`: UI decía "opcional", la base exigía `NOT NULL`, y un `LEFT JOIN` faltante lo hacía peor — RESUELTO 09-ago-2026 (+18 more)

### Community 10 - "steps"
Cohesion: 0.07
Nodes (27): runs-on, steps, EMAIL_AVISOS_INTERNOS, GH_ECOSISTEMA_TOKEN, RESEND_API_KEY, jobs, comprobar, name (+19 more)

### Community 11 - "steps"
Cohesion: 0.07
Nodes (26): runs-on, steps, EMAIL_AVISOS_INTERNOS, GH_TOKEN, RESEND_API_KEY, jobs, comprobar, name (+18 more)

### Community 12 - "Icon"
Cohesion: 0.15
Nodes (19): FormSection(), FormSectionProps, InputProps, MobileNav(), MobileNavItem, MobileNavProps, Placeholder(), PropertyListingCard() (+11 more)

### Community 13 - "costura.mjs"
Cohesion: 0.12
Nodes (25): aBarras(), cfg, descubrirLlamadas(), descubrirRutas(), entrada, ENV_SERVICIOS, esDir(), existe() (+17 more)

### Community 14 - "Pendientes del ecosistema SORSABSA"
Cohesion: 0.08
Nodes (25): 10. ✅ Login social: Google ✅ cerrado — Facebook ✅ funciona, Revisión de Meta APROBADA, 11. ✅ HECHO — agente24siete: login real en /portal + cascarón viejo borrado, 12. 🗄️ 🟡 R2 desplegado y verificado — falta el clic real de un residente, 13. ✅ HECHO — geo-sorsabsa/service desplegado, verificado y consumido por los dos periciales, 14. ✅ HECHO — iot consume el portero central (auth-sorsabsa), 15. 🗄️ 🔴 WhatsApp de agente24siete: TODAS las cuentas del portafolio, baneadas — dos pistas separadas, 16. 🗄️ 🟡 Estandarizar pagos/suscripciones/referidos en TODOS los productos — JustiRed sin nada, y una idea de "créditos de IA" todavía sin desarrollar, 17. 🗄️ 🟡 Gobernanza de correo masivo por tenant (activación de residentes, alícuotas) — diseño acordado, infraestructura sin construir (+17 more)

### Community 15 - "Auditoría — JustiRed (legaltech)"
Cohesion: 0.08
Nodes (24): 10-ago-2026 — Estado real, adónde debe llegar, y los transversales que esta auditoría todavía no cubrió, 15-ago-2026 — Qué se ejecutó, qué falta, 🟠-1 — ✅ Corregido en código 15-ago-2026 (ver `AUDITORIA-PORTERO-SSO.md` 🔴-11), 🔴-1 — ✅ RESUELTO 15-ago-2026 — El panel de Control de Calidad no hace nada: RLS bloquea la tabla para cualquier usuario, la UI lo esconde con un "éxito" falso, 26-ago-2026 — Las tres puertas que no existían, y el estado medido, 🔴-2 — 🔧 El portero central tiene a JustiRed registrada en un dominio que NO EXISTE: todo login termina en `justired.app` (NXDOMAIN), 🔴-3 — ✅ RESUELTO 15-ago-2026 — La cola de revisión no gateaba nada: toda ley capturada era pública desde el primer segundo, aprobada o no, Auditoría — JustiRed (legaltech) (+16 more)

### Community 16 - "Auditoría del portero — ¿valida por dónde entra?"
Cohesion: 0.08
Nodes (23): Análisis · Por qué deja pasar sin membresía, y qué cuesta, Auditoría del portero — ¿valida por dónde entra?, Convertidor: el costo-beneficio, medido, El desacuerdo entre los dos gates, El problema de negocio del Convertidor no es el freemium, Excepciones por producto en el portero, Google y Facebook: mismo camino, mismo resultado, Hallazgos (+15 more)

### Community 17 - "Almacenamiento del ecosistema: modelo, costos y cómo lo hacen otros"
Cohesion: 0.10
Nodes (21): 0 · Lo primero, porque cambia el planteo, 1 · Los tres tipos de almacenamiento — la pregunta de Gina, 2 · Método: dónde va cada cosa, y por qué, 3 · Cuánto cuesta — las cuentas hechas, 4 · Lo que sí puede doler: el que paga un mes y se va, 5 · Lo que hay que decidir, 6 · Qué hay que construir, en orden, 7 · El riesgo que no es de costo, y es el más grande (+13 more)

### Community 18 - "Estándar de desarrollo — no parchear la arquitectura"
Cohesion: 0.10
Nodes (21): Antes de cada fix — responder internamente, Criterio de aceptación, Criterio de aceptación de la parte II, Estándar de desarrollo — no parchear la arquitectura, Fuente única de verdad, "Funciona" no es lo mismo que "está bien diseñado", PARTE I — No parchear la arquitectura, PARTE II — Lo que existe y no funciona (+13 more)

### Community 19 - "ToastProvider.tsx"
Cohesion: 0.17
Nodes (15): 29.3 · El design system tiene `Toast` pero no cómo dispararlo, Toast(), ToastProps, TONE, Aviso, AvisoNuevo, Contexto, ContextoToast (+7 more)

### Community 20 - "21-bis. 🗄️ 🟠 Lo que bloquea el cobro del Convertidor — analizado y resuelto a medias, 16-ago-2026"
Cohesion: 0.12
Nodes (17): 1 · Síntoma, 21-bis. 🗄️ 🟠 Lo que bloquea el cobro del Convertidor — analizado y resuelto a medias, 16-ago-2026, 2 · Causa inmediata — cuatro cortes independientes en la misma cadena, 3 · Causa raíz, 4 · Componente responsable, 5 · Código afectado, 6 · Solución de raíz (no parche), 7 · Código a eliminar — ✅ hecho (+9 more)

### Community 21 - "App.tsx"
Cohesion: 0.19
Nodes (7): App(), BRAND_KEYS, AtomShowcase(), Section(), SummaryCard(), SummaryCards(), TypographyDemo()

### Community 22 - "Card.tsx"
Cohesion: 0.15
Nodes (14): CardStatusDemo(), SHADOW, TONES, CardDescription(), CardHeader(), CardHeaderProps, CardProps, CardTitle() (+6 more)

### Community 23 - "ContrastReport.tsx"
Cohesion: 0.24
Nodes (13): TOKEN_ORDER, ContrastReport(), LevelBadge(), channelLinear(), contrastRatio(), hexToRgb(), relativeLuminance(), rgbTripletToHex() (+5 more)

### Community 24 - "🟠 IMPORTANTE"
Cohesion: 0.12
Nodes (15): 🟠-1 — ✅ CORREGIDO 10-ago-2026, commit `agente24siete@c6f2578` — No existe botón de cerrar sesión en ningún panel — y la versión ingenua repetiría un bug ya corregido en CondoManager e identity, 🟡-1 — ⬜ El `refresh_token` se descarta: la sesión dura 60 minutos y se "renueva" con una vuelta completa por el portero. Encontrado 16-ago-2026, 🟠-2 — ✅ CORREGIDO 10-ago-2026, commit `agente24siete@c6f2578` — `LoginGate` valida presencia de token, nunca vigencia — deja pasar sesiones vencidas al shell completo, 🟡-2 — ✅ CORREGIDO 22-ago-2026, commit `agente24siete@d168078` — El portero se reejecutaba en CADA clic del menú, y mientras tanto la pantalla decía "Redirigiendo al acceso…" aunque no fuera a ningún lado, 🟡-3 — ⬜ No existe ningún registro de accesos NI de rechazos: el único rastro es un campo que se pisa. Encontrado 22-ago-2026, 🟠-3 — ✅ RESUELTO 10-ago-2026 (era la hipótesis (b): configuración) — ¿el mensaje de Gina fue realmente por vencimiento, o hay un problema de configuración?, 🟠-5 — ⬜ El `next` de agente24siete no apunta a su propio `/auth/callback`: el login solo termina por una cadena de fallbacks, con una vuelta entera de más por el portero. Encontrado 16-ago-2026, 🟠-6 — ✅ CORREGIDO Y ESTANDARIZADO 16-ago-2026 — La pantalla terminal encerraba a la persona: sin salir, sin volver a la web, sin poder pedir el alta (+7 more)

### Community 25 - "Plan — una persona en más de un condominio (CondoManager)"
Cohesion: 0.12
Nodes (16): Alcance real — corregido 09-ago-2026, Apéndice — utilidades de reset para la ronda manual, Causa raíz, Fase 0.5 — Gestión de asociaciones — ✅ RESUELTO 09-ago-2026 (`condomanager@8ebb812`), Fase 0 — Confirmado, no se repite, Fase 1 — Esquema — ✅ RESUELTO 09-ago-2026, Fase 2 — RLS y funciones SQL — ✅ RESUELTO 09-ago-2026 (Opción B), Fase 3 — "Condominio activo": un solo mecanismo — ✅ RESUELTO 15-ago-2026 (+8 more)

### Community 26 - "DomusLanding.tsx"
Cohesion: 0.25
Nodes (14): CTA(), DomusLanding(), DomusNav(), FEATURES, Features(), Footer(), Hero(), SOCIAL (+6 more)

### Community 27 - "compilerOptions"
Cohesion: 0.12
Nodes (15): compilerOptions, esModuleInterop, forceConsistentCasingInFileNames, isolatedModules, jsx, lib, module, moduleResolution (+7 more)

### Community 28 - "Cierre del ecosistema SORSABSA — 29-sep-2026"
Cohesion: 0.13
Nodes (15): 10 · JustiRed — lo que necesita para seguir trabajando, 1.1 · El respaldo de IoT del 29-sep, 1.2 · R2 y Resend — lo que siguen costando y guardando (medido el 29-sep), 1.3 · Railway — lo que cobra, proyecto por proyecto (medido el 29-sep), 1 · Datos reales — lo único de este cierre que es urgente, 2 · Trabajo pericial real — no es software, no se archiva con él, 3 · Lo que sí funcionó (verificado en su momento, no supuesto), 4 · Estado final de cada pendiente de `PENDIENTES-ECOSISTEMA.md` (+7 more)

### Community 29 - "Costeo del Convertidor — la prueba de Miraflores"
Cohesion: 0.13
Nodes (14): 1 · Qué se probó, 2 · El problema de negocio, en una línea, 3-bis · Lo que la prueba sintética NO mostraba, 3 · Qué se midió, y cómo, 4 · Lo que NO cuesta, 5 · Las opciones de precio, 6 · El detalle que no es de costeo pero salió de la misma prueba, A · Cambiar el modelo de visión (+6 more)

### Community 30 - "compilerOptions"
Cohesion: 0.13
Nodes (14): compilerOptions, esModuleInterop, forceConsistentCasingInFileNames, jsx, lib, module, moduleResolution, noEmit (+6 more)

### Community 31 - "4-bis. Georreferenciación y R2 — estado real (verificado 2026-08-08)"
Cohesion: 0.14
Nodes (14): 4-bis. Georreferenciación y R2 — estado real (verificado 2026-08-08), API tokens de R2 activos — ✅ dados por Gina 08-ago-2026, Auditoría del inventario de Railway, 10-ago-2026, Cómo conectarse a Cloudflare/R2 desde una sesión de Claude Code — ✅ SÍ SE PUEDE, verificado 15-ago-2026, El proyecto de Google Cloud (`sorsabsaecosystem`) — ✅ confirmado por Gina: Calendar de agente24siete, Geo: NO usa la API de Google Maps (la que factura), Herramientas de una sesión: qué se puede ejecutar y por dónde — verificado 19-ago-2026, Inventario de repositorios — dónde vive cada uno · levantado 29-ago-2026 (+6 more)

### Community 32 - "devDependencies"
Cohesion: 0.14
Nodes (13): devDependencies, jest@^29.7.0, @testing-library/jest-dom@^6.4.0, @testing-library/user-event@^14.6.6, ts-jest@^29.2.0, @types/jest@^29.5.12, typescript@^5.5.0, typescript (+5 more)

### Community 33 - "NotificationBell.tsx"
Cohesion: 0.16
Nodes (6): NotificationDemo(), NotificationBell(), NotificationBellProps, TYPE_COLOR, TYPE_ICON, useOnClickOutside()

### Community 35 - "Plan de desoldado del ecosistema SORSABSA"
Cohesion: 0.15
Nodes (13): auth-sorsabsa reapuntado — commit `212f8b9`, 07-ago-2026, ✅ Cerrado el 07-ago-2026 — login OIDC real, de punta a punta, token verificado, ✅ Cerrado el 07-ago-2026 — probado en proyecto vacío real, con dos bugs reales encontrados y arreglados, Estado — 07-ago-2026: la federación funciona; el criterio de "hecho" hay que leerlo con matices, Estado — hecho el 07-ago-2026, con un pendiente real, Lo que NO se hace (decidido, con razón escrita), Paso 0 — Sacar el plano ⛔ BLOQUEANTE, va primero, Paso 1 — Identity como emisor OIDC (+5 more)

### Community 36 - "Plan — Identificación de unidades configurable por condominio"
Cohesion: 0.15
Nodes (13): Causa raíz, `condominios`, Decisión de diseño (a partir de la corrección de Gina), Diseño de datos, Dónde se configura, Estado — 15-ago-2026, Fases, Inventario completo — los 23 archivos, categorizados (+5 more)

### Community 37 - "package.json"
Cohesion: 0.17
Nodes (12): dependencies, motion@^12.42.2, description, files, motion, license, main, name (+4 more)

### Community 38 - "@sorsabsa/ui — Sistema de diseño whitelabel de SORSABSA"
Cohesion: 0.15
Nodes (12): ⚠️ Bumpear la versión en cada cambio real (16 jul 2026, incidente real), ⚠️ Checklist del consumidor — Tailwind v3 vs v4 (incidente real, 16 jul 2026), Cómo funciona (la arquitectura de tokens), Instalación en un producto, ⚠️ La etiqueta tiene que ser ANOTADA, La regla ya NO depende de la memoria: hook pre-push, Pruebas, Publicar una versión (flujo desde 16 jul 2026 — sin copiar hashes) (+4 more)

### Community 39 - "AppShell.tsx"
Cohesion: 0.22
Nodes (10): AppShell(), AppShellProps, Avatar(), AvatarProps, getInitials(), SIZE, SIZE, Tag() (+2 more)

### Community 40 - "Arquitectura del ecosistema SORSABSA"
Cohesion: 0.17
Nodes (12): 1. Inventario, 2-bis. El equipo Vercel en plan Hobby (24-dic-2026) — TEMPORAL, 2-ter. pagos-sorsabsa de vuelta en Railway (25-dic-2026) — PayPhone en modo prueba, 4. Almacenamiento, 5. Roturas verificadas el 2026-07-26, 6. Lo que NO está verificado, 8. Por qué Vercel para la web y Railway para el resto, Arquitectura del ecosistema SORSABSA (+4 more)

### Community 41 - "SinAcceso.tsx"
Cohesion: 0.31
Nodes (8): 22-ago-2026 — el punto 9 se ejecutó por fin, seis días después, y el fix estaba a la mitad, 🟠-4 — ✅ CERRADO 22-ago-2026 en DOS pasos (`agente24siete@61760c5` + `agente24siete@628c84a`) — "Salir" no sacaba. Primero por la cookie; después, descubierto al ejecutar por fin el punto 9, porque borraba UNA de las DOS llaves de sesión. Encontrado 16-ago-2026, cerrado el 22-ago-2026, getBrand(), CardContent(), SinAcceso(), SinAccesoProps, salirDelEcosistema(), urlDeSalida()

### Community 42 - "scripts"
Cohesion: 0.18
Nodes (11): scripts, conformidad, conformidad:local, costura, costura:ecosistema, huerfanos, huerfanos:local, modales (+3 more)

### Community 43 - "graphify.yml"
Cohesion: 0.20
Nodes (8): concurrency, cancel-in-progress, group, name, on, push, workflow_dispatch, branches

### Community 44 - "24. 🗄️ 🟡 El cobro del ecosistema quedó vivo — lo que falta después (21/22-ago-2026)"
Cohesion: 0.20
Nodes (10): 24.10-bis · Por qué agente24siete no puede tener autoservicio, y qué haría falta, 24. 🗄️ 🟡 El cobro del ecosistema quedó vivo — lo que falta después (21/22-ago-2026), 🟠 Cobro incompleto, 🟡 Convertidor, 🟡 Datos que mienten, 🟡 Deuda del motor financiero, ✅ El aviso de vencimiento ya llega — en CondoManager (22-ago-2026), Lo que quedó funcionando ✅ (+2 more)

### Community 45 - "Plan — Reordenar Configuración/Parametrización de CondoManager"
Cohesion: 0.20
Nodes (10): Alcance real, verificado leyendo cada archivo (no asumido), Causa raíz, Decidido y ejecutado (ya no está pendiente), Fase 1 — ✅ RESUELTO 09-ago-2026 (`condomanager@5267329`), Fase 2 — ✅ RESUELTO 09-ago-2026 (`condomanager@e9dcf0f`), Fase 3 — ✅ RESUELTO 09-ago-2026 (`condomanager@2d9c0a9`) — Reagrupar el sidebar, Fase 4 — Verificación y cierre — 🔧 casi cerrada (15-ago-2026), Fases (+2 more)

### Community 46 - "steps"
Cohesion: 0.20
Nodes (10): steps, PYTHONHASHSEED, env, name, run, with, enablement, fetch-depth (+2 more)

### Community 47 - "peerDependencies"
Cohesion: 0.20
Nodes (10): framer-motion@^11.11.0, lucide-react@^0.454.0, react-dom@^19.0.0, framer-motion, lucide-react, react-dom, peerDependencies, framer-motion@>=11 (+2 more)

### Community 48 - "Estándar de UI del ecosistema SORSABSA"
Cohesion: 0.22
Nodes (8): 1. Prohibidos los diálogos del NAVEGADOR, 2. La campana de notificaciones, 3. El requisito de cuenta se pide para servir, no para cobrar, 4. Toda pantalla de acceso ofrece crear cuenta, 5. Si un producto duplica, preguntar qué necesitaba, Cómo se vigila esta regla (desde el 23-ago-2026), Estándar de UI del ecosistema SORSABSA, Qué se hace en su lugar

### Community 49 - "Auditoría del grafo — 23-ago-2026"
Cohesion: 0.22
Nodes (9): Auditoría del grafo — 23-ago-2026, 🟡 El 87 % de las aristas son estructura, no comportamiento, 🔴 El SQL no existe para el grafo, 🔴 La costura interfaz ↔ API no existe para el grafo, La regla que sale de esto, Lo que sí funciona (verificado, no supuesto), 🔴 No hay grafo del ecosistema, y el ecosistema es lo que importa, Qué haría falta, en orden de valor (+1 more)

### Community 50 - "Grafo de conocimiento (graphify) generado por CI"
Cohesion: 0.22
Nodes (9): Añadir Pages a un repo privado (opcional, requiere GitHub Pro), Bugs resueltos durante el piloto (lecciones), Convención de `.gitignore`, Cómo funciona, Cómo ver el grafo, Estado por repo, Grafo de conocimiento (graphify) generado por CI, Por qué CI y no un hook local (+1 more)

### Community 51 - "deploy"
Cohesion: 0.22
Nodes (9): environment, needs, runs-on, steps, name, url, deploy, id (+1 more)

### Community 52 - "Button.tsx"
Cohesion: 0.22
Nodes (6): ButtonProps, ButtonSize, CommonProps, SIZES, VARIANTS, PropertyCarouselProps

### Community 53 - "4-quater. Mapa de repos y el grafo — ✅ levantado 22-ago-2026"
Cohesion: 0.25
Nodes (8): 4-quater. Mapa de repos y el grafo — ✅ levantado 22-ago-2026, Cómo se REGISTRA alguien en un producto — la regla, para no volver a buscarla, Dónde vive el grafo de cada repo, y qué lo regenera, El destino del correo de confirmación: SIEMPRE al portero, El grafo de conocimiento — **consúmelo ANTES de investigar**, El patrón, cuando el producto registra, La dependencia que hay que dejar puesta, Producto ↔ carpeta ↔ repo ↔ rama

### Community 54 - "4-ter. El cobro y el portero — ✅ verificado en vivo 22-ago-2026"
Cohesion: 0.25
Nodes (8): 4-ter. El cobro y el portero — ✅ verificado en vivo 22-ago-2026, El catálogo de productos ✅ y lo que sigue pendiente, El circuito completo, cerrado el 22-ago-2026 ✅, El portero: `/auth/login` es un pasillo, no una pantalla, PayPhone: los cuatro hechos que cuestan un día si no están escritos, Quién cobra a quién — modelo fijado por Gina, 22-ago-2026, Railway: las variables selladas no se leen, ni desde la sesión, Un cobro fallido ya deja rastro — antes se evaporaba

### Community 55 - "7. Decisión de arquitectura (2026-07-26)"
Cohesion: 0.25
Nodes (8): 7. Decisión de arquitectura (2026-07-26), Objetivo de capacidad: ~3000 usuarios (no "por el momento"), Orden de migración, por urgencia, Por qué R2 y dos cubos, Railway y no un VPS pelado, Riesgos aceptados, Se elimina, Verificado 2026-07-28: qué base va a Railway y qué se queda en Supabase

### Community 56 - "Auditoría — geo-sorsabsa"
Cohesion: 0.25
Nodes (7): 🔵-1 — ✅ CORREGIDO 10-ago-2026 — El propio README del servicio decía que nadie lo consumía, dato desactualizado desde el 08-ago, 🔴-1 — 🟡 CORREGIDO EN CÓDIGO 15-ago-2026, FALTA DESPLEGAR — `/resolver` acepta cualquier URL, sin dominio permitido ni autenticación — SSRF real, sin control de abuso, Auditoría — geo-sorsabsa, 🔵 BAJO, 🔴 CRÍTICO, Pendiente de decidir con Gina antes de ejecutar, Resuelto, verificado, no tocar

### Community 57 - "Auditoría — qa_sorsabsa"
Cohesion: 0.25
Nodes (7): 🟠-1 — ✅ CORREGIDO 10-ago-2026 — La tabla de README.md no sumaba porque el conteo de DomusCRM estaba mal, 🟠-2 — ✅ CORREGIDO 10-ago-2026 — El bloque de estado de TODO.md describía un repo de hace 3 semanas, no el actual, 🟠-3 — ✅ CORREGIDO 10-ago-2026 — Un check de JustiRed aceptaba que el servidor reventara como resultado "válido", Auditoría — qa_sorsabsa, 🟠 MEDIO, Recomendación, no ejecutada — pendiente de que Gina decida, Verificado, sin hallazgos

### Community 58 - "Auditoría del Convertidor — hallazgos de uso real"
Cohesion: 0.29
Nodes (6): 🔴-1 — ⬜ El párrafo NO «vuelve a fluir»: buscar sobre la salida pierde hasta 2 de cada 3 apariciones, 🟡-2 — ⬜ Dos motores, dos formatos, en el mismo documento, 🔴-3 — ⬜ El motor DESCARTA páginas en silencio, y no todas están en blanco, Auditoría del Convertidor — hallazgos de uso real, ✅ Lo que sí funcionó, medido, Pendiente de medir

### Community 59 - "lib.ts"
Cohesion: 0.29
Nodes (4): IconCatalog(), NAMES, SHADOW, MOCK

### Community 60 - "PropertyCarouselDemo.tsx"
Cohesion: 0.33
Nodes (4): MOCK_PROPERTIES, MockProperty, PropertyCarouselDemo(), PropertyCarousel()

### Community 61 - "3. Mapa de bases de datos — LA TRAMPA"
Cohesion: 0.33
Nodes (6): 3-bis. NO HAY DATOS DE CLIENTES. Punto., 3. Mapa de bases de datos — LA TRAMPA, ⚠️ Acoplamiento que sigue vivo, El límite de 2 proyectos ya no existe — y la separación sigue sin hacerse, Estado ✅ verificado en SQL el 2026-07-30 — nombre y ocupantes actualizados 08-ago-2026, Qué cambió desde el 2026-07-26

### Community 62 - "25. ✅ La campana es LA MISMA en todos los productos (cerrado 22-ago-2026)"
Cohesion: 0.33
Nodes (6): 25. ✅ La campana es LA MISMA en todos los productos (cerrado 22-ago-2026), ✅ Cerrado el 22-ago-2026 — los cinco productos, Corrección del 22-ago-2026 y decisión de Gina, Lo hecho ✅, Lo que falta 🟡, Lo que había — auditado el 22-ago-2026

### Community 63 - "27. ✅ agente24siete ya se puede dar de alta — y el agujero que apareció al hacerlo (22-ago-2026)"
Cohesion: 0.33
Nodes (6): 27. ✅ agente24siete ya se puede dar de alta — y el agujero que apareció al hacerlo (22-ago-2026), El hueco: código escrito que nadie ejecutaba, Lo hecho ✅ — `app/admin/clientes`, Lo que la pantalla dice y el sistema antes se callaba, Lo que queda 🟡, 🔴 Y el agujero que apareció al leer los endpoints

### Community 64 - "30. 🗄️ 🟡 Las cuatro comprobaciones que sí encuentran cosas — y el grafo, que no (23-ago-2026)"
Cohesion: 0.33
Nodes (6): 30.1 · Por qué el grafo no se gana el puesto, 30.2 · Con qué se lo reemplaza, 30.3 · ✅ Triado — de 17 "rutas sin llamador" quedó UNA, y no era lo que dije, 30.4 · Lo que falta del lado de las herramientas, 30. 🗄️ 🟡 Las cuatro comprobaciones que sí encuentran cosas — y el grafo, que no (23-ago-2026), ⚠️ Corrección — lo que dije de `/api/pagos/consultar/[id]` estaba mal

### Community 65 - "BrandPanel"
Cohesion: 0.40
Nodes (4): BrandPanel(), ColorPalette(), FormDemo(), Input

### Community 66 - "23. 🗄️ ⬜ Consola del negocio y CRM de ventas de SORSABSA — anotado 16-ago-2026, aplazado a propósito"
Cohesion: 0.40
Nodes (5): 23. 🗄️ ⬜ Consola del negocio y CRM de ventas de SORSABSA — anotado 16-ago-2026, aplazado a propósito, Estado real, relevado el 16-ago-2026 (no supuesto), ⚠️ Este CRM NO es DomusCRM — no confundirlos nunca, Lo que se pierde mientras tanto — dicho y aplazado a conciencia, Orden sugerido cuando se retome

### Community 67 - "28. 🗄️ ⬜ PENDIENTE DE GINA — las pruebas en vivo que quedaron del 22-ago-2026"
Cohesion: 0.40
Nodes (5): 28.1 · CondoManager → EcoInmobiliaria (lo más cerca de valer dinero), 28.2 · agente24siete — el alta que antes no existía, 28.3 · Lo que arrastra de días anteriores, 28. 🗄️ ⬜ PENDIENTE DE GINA — las pruebas en vivo que quedaron del 22-ago-2026, Lo que NO está en esta lista, a propósito

### Community 68 - "31. 🗄️ 🔵 El "quién soy" está escrito dos veces, y las copias ya divergieron — 23-ago-2026"
Cohesion: 0.40
Nodes (5): 31. 🗄️ 🔵 El "quién soy" está escrito dos veces, y las copias ya divergieron — 23-ago-2026, ⚠️ Antes de unificarlo, mirarlo de cerca, Lo que se repite, medido, Qué es compartible y qué NO, Ya divergieron, que es el argumento de peso

### Community 69 - "32. 🗄️ ⬜ DECISIÓN DE ARQUITECTURA — ¿la app de IoT escribe sola en R2, o el respaldo es manual? (29-ago-2026)"
Cohesion: 0.40
Nodes (5): 32. 🗄️ ⬜ DECISIÓN DE ARQUITECTURA — ¿la app de IoT escribe sola en R2, o el respaldo es manual? (29-ago-2026), Las tres opciones, con lo que cuesta cada una, Lo que hay que decidir antes de escribir una línea, Lo que HOY existe, y sus límites, Lo que NO hay que discutir

### Community 70 - "ButtonMatrix.tsx"
Cohesion: 0.40
Nodes (4): ButtonMatrix(), SHADOW, VARIANTS, ButtonVariant

### Community 71 - "useBrand"
Cohesion: 0.50
Nodes (3): TokenAudit(), TOKENS, useBrand()

### Community 72 - "vercel.json"
Cohesion: 0.40
Nodes (4): buildCommand, framework, installCommand, outputDirectory

### Community 73 - "2. Los dos planos"
Cohesion: 0.50
Nodes (4): 2. Los dos planos, Plano de proceso — NO EXISTE ❌, Plano de proceso — YA EXISTE, parcialmente ✅ (corrección 2026-07-30), Plano web — Vercel ✅ correcto

### Community 74 - "6-bis. Plano de DNS y correo ✅ verificado 2026-07-26"
Cohesion: 0.50
Nodes (4): 6-bis. Plano de DNS y correo ✅ verificado 2026-07-26, Hostinger, Limitaciones y minas, Quién manda qué correo — reescrito 09-ago-2026, con los dos consumidores reales verificados

### Community 75 - "9. Pendientes, en orden"
Cohesion: 0.50
Nodes (4): 9. Pendientes, en orden, Abiertos, en orden, Cerrados el 2026-07-30, Reglas que ya no dependen de la memoria

### Community 76 - "🔴 CRÍTICO"
Cohesion: 0.50
Nodes (4): 🔴-1 — ✅ RESUELTO Y VALIDADO EN VIVO 10-ago-2026 — El portero de agente24siete es 100% client-side — sin `middleware.ts`, a diferencia del patrón ya estabilizado en CondoManager, 🔴-2 — ✅ CORREGIDO 22-ago-2026, commit `agente24siete@16ef1db` — Los 11 endpoints de `pages/api/admin/` llamaban a `autenticarAdmin` sin `await`: el `if (!usuario) return` nunca se cumplía y el cuerpo del handler se ejecutaba con la sesión rechazada, 🔴-3 — ✅ CORREGIDO 22-ago-2026, commit `agente24siete@bd3a7a6` — El producto nunca preguntaba QUIÉN SOS: decidía "administradora o clienta" mirando la URL pedida, y `usuarios`/`clientes` solo servían para rechazarte después, 🔴 CRÍTICO

### Community 77 - "26. 🗄️ 🔴 ¿Puede un usuario comprar y recibir lo que compró? (22-ago-2026)"
Cohesion: 0.50
Nodes (4): 26. 🗄️ 🔴 ¿Puede un usuario comprar y recibir lo que compró? (22-ago-2026), El estado real, producto por producto, La lección de método, que es la que se repitió todo el día, Lo que bloquea cada uno, en orden de cercanía a una venta

### Community 78 - "permissions"
Cohesion: 0.50
Nodes (4): permissions, contents, id-token, pages

### Community 81 - "jobs"
Cohesion: 0.67
Nodes (3): runs-on, jobs, build

### Community 82 - "react"
Cohesion: 0.67
Nodes (3): react@^19.0.0, react, react@>=18

### Community 83 - "exports"
Cohesion: 0.67
Nodes (3): exports, ./preset, ./tokens.css

## Knowledge Gaps
- **1 isolated node(s):** `./src/scripts/ecosistema.mjs`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 722 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **11 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Arquitectura del ecosistema SORSABSA` connect `Arquitectura del ecosistema SORSABSA` to `4-bis. Georreferenciación y R2 — estado real (verificado 2026-08-08)`, `CIERRE-ECOSISTEMA.md`, `4-quater. Mapa de repos y el grafo — ✅ levantado 22-ago-2026`, `4-ter. El cobro y el portero — ✅ verificado en vivo 22-ago-2026`, `7. Decisión de arquitectura (2026-07-26)`, `3. Mapa de bases de datos — LA TRAMPA`, `2. Los dos planos`, `6-bis. Plano de DNS y correo ✅ verificado 2026-07-26`, `9. Pendientes, en orden`?**
  _High betweenness centrality (0.119) - this node is a cross-community bridge._
- **What connects `./src/scripts/ecosistema.mjs` to the rest of the system?**
  _1 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `conformidad.mjs` be split into smaller, more focused modules?**
  _Cohesion score 0.0519774011299435 - nodes in this community are weakly interconnected._
- **Why does `brandToCssVars()` connect `BrandProvider.tsx` to `index.ts`, `ContrastReport.tsx`, `Arquitectura del ecosistema SORSABSA`?**
  _High betweenness centrality (0.091) - this node is a cross-community bridge._
- **Should `BrandProvider.tsx` be split into smaller, more focused modules?**
  _Cohesion score 0.07862679955703211 - nodes in this community are weakly interconnected._
- **Why does `Pendientes del ecosistema SORSABSA` connect `Pendientes del ecosistema SORSABSA` to `29.7 · Autoauditoría de esta tanda contra `ESTANDAR-DESARROLLO.md``, `21-bis. 🗄️ 🟠 Lo que bloquea el cobro del Convertidor — analizado y resuelto a medias, 16-ago-2026`, `CIERRE-ECOSISTEMA.md`, `24. 🗄️ 🟡 El cobro del ecosistema quedó vivo — lo que falta después (21/22-ago-2026)`, `25. ✅ La campana es LA MISMA en todos los productos (cerrado 22-ago-2026)`, `27. ✅ agente24siete ya se puede dar de alta — y el agujero que apareció al hacerlo (22-ago-2026)`, `30. 🗄️ 🟡 Las cuatro comprobaciones que sí encuentran cosas — y el grafo, que no (23-ago-2026)`, `23. 🗄️ ⬜ Consola del negocio y CRM de ventas de SORSABSA — anotado 16-ago-2026, aplazado a propósito`, `28. 🗄️ ⬜ PENDIENTE DE GINA — las pruebas en vivo que quedaron del 22-ago-2026`, `31. 🗄️ 🔵 El "quién soy" está escrito dos veces, y las copias ya divergieron — 23-ago-2026`, `32. 🗄️ ⬜ DECISIÓN DE ARQUITECTURA — ¿la app de IoT escribe sola en R2, o el respaldo es manual? (29-ago-2026)`, `26. 🗄️ 🔴 ¿Puede un usuario comprar y recibir lo que compró? (22-ago-2026)`?**
  _High betweenness centrality (0.090) - this node is a cross-community bridge._
- **Should `Plan — SorsabsaForensic a la web (herramienta de perito + servicio público)` be split into smaller, more focused modules?**
  _Cohesion score 0.046511627906976744 - nodes in this community are weakly interconnected._