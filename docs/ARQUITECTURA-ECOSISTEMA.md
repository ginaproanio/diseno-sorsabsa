# Arquitectura del ecosistema SORSABSA

> 🗄️ **ARCHIVADO el 29-sep-2026.** Describe la infraestructura **hasta** ese día. El 29-sep:
> Supabase pausado con facturas impagas; Railway, GitHub y Meta sin pago.
> Todo lo que acá dice "en producción" ya no es necesariamente cierto —
> verificar antes de afirmar.
> Estado final de cada punto: [`CIERRE-ECOSISTEMA.md`](CIERRE-ECOSISTEMA.md). El resto del texto se
> conserva tal como estaba al archivarse.

Levantado el 2026-07-26 recorriendo repos, bases de datos y despliegues.

**Cada afirmación lleva su origen.** ✅ = comprobado en vivo (consulta SQL,
petición HTTP, lectura del código). ⚠️ = inferido de despliegues o commits, sin
abrir el código. ❓ = no verificado, solo se sabe que existe.

Este documento existe porque nada de esto estaba escrito, y cada sesión de
trabajo lo redescubría desde cero — a veces rompiendo algo en el intento.

---

## 1. Inventario

### Verticales (lo que un cliente compra)

| Producto | Repo | Plataforma | Estado verificado |
|---|---|---|---|
| Agente24Siete | `agente24siete` | Vercel | ✅ pila completa; canal WhatsApp baneado por Meta |
| DomusCRM | `crm_inmobiliario` (remoto: `domuscrm`) | Vercel | ⚠️ despliega; base pausada |
| CondoManager | `condomanager` | Vercel | ❓ solo se revisó su landing |
| JustiRed | `legaltech` | Vercel | ✅ SPA sano; su motor de OCR no vive aquí |
| SORSABSA Forensic | `sorsabsaforensic` | **Railway** | ✅ en `materializacion.sorsabsa.com`; 6 de 16 procesadores corriendo, cobro sin implementar (Fase 5) |

> ### ⚠️ Convertidor — la decisión de 2026-07-30 quedó SUPERADA el 2026-08-16
>
> **Lo vigente es esto; el párrafo de abajo se conserva como historial.** Gina
> pidió ver la funcionalidad (*"yo necesito ver la funcionalidad, y ahora
> mismo no la veo"*) y, al no poder correr nada local —entrega la máquina—,
> se desplegó. **Hoy el Convertidor está arriba, público y con dominios
> propios:**
>
> | Qué | Dónde | Dominio propio | Estado |
> |---|---|---|---|
> | Web (Next.js) | **Vercel**, proyecto `convertidor`, root `frontend/` | `convertidor.sorsabsa.com` (A → `76.76.21.21`) | ✅ público, certificado válido |
> | Motor (FastAPI + Tesseract/EasyOCR) | **Railway**, proyecto `CONVERTIDOR` | `api.convertidor.sorsabsa.com` (CNAME → `d7ssiol5.up.railway.app`) | ✅ verificado, certificado válido |
>
> DNS en Hostinger, nameservers sin tocar. Las URLs genéricas
> (`convertidor-production-7ca8.up.railway.app`) se reemplazaron en el README
> del repo y en JustiRed (`scraper/.env.example`, `scraper/README.md`,
> `docs/biblioteca-legal.md`). **Falta**: el secret `CONVERTIDOR_API_URL` de
> GitHub Actions de `legaltech` (el `gh` de la sesión no tiene permiso sobre
> secrets — lo cambia Gina en Settings → Secrets and variables → Actions).
>
> **Por qué los 10/10 despliegues fallaban** (lo que el párrafo de abajo dejó
> anotado sin causa): dos motivos reales, los dos corregidos en
> `convertidor@606b07d5` — el `vercel.json` declaraba un servicio `backend`
> que es un contenedor Python con binarios, no una función serverless; y el
> repo tenía **154 archivos de build (`frontend/.next`) commiteados**, que el
> `.gitignore` ya excluía pero seguían trackeados (gitignore no destrackea lo
> que ya entró).
>
> **Tres defectos reales encontrados al probarlo, corregidos
> (`convertidor@fe5542bb`):** (1) había **dos motores** —el real en Railway y
> otro reimplementado en JavaScript dentro de la web, que corría en el camino
> por defecto y fallaba con PDFs que el real convierte bien—; (2) `force_ocr`
> **nunca llegaba** (el motor lo lee como parámetro de URL y la web lo mandaba
> en el cuerpo: el interruptor de OCR, que es la función que se cobra, no
> hacía nada); (3) `maxDuration` estaba declarado a la manera del Pages
> Router, ignorado en App Router, así que un escaneado grande se cortaba por
> timeout. Detalle completo en el mensaje de ese commit.
>
> **Sigue sin resolverse, anotado sin fingir que está hecho:** el servidor
> hacía `const isPro = forceOcr`, o sea el plan salía de una casilla que manda
> el navegador. Se eliminó esa suposición (queda un techo duro de 50MB), pero
> **la verificación real del plan contra `/api/entitlements` del lado del
> servidor no está escrita.**
>
> **Lo que falta para que sea el producto que Gina describe** (*"algo como
> ilovepdf.com"*): hoy la web expone **una sola herramienta** (PDF →
> Markdown), aunque el motor entrega `txt`/`md`/`csv`. No hay catálogo donde
> elegir qué hacer. Y falta integrar portero (su `signOut` es local, ver
> `AUDITORIA-PORTERO-SSO.md` 🟠-9), notificaciones y pagos —suscripción o pago
> único por archivo grande.
>
> **Cómo nombrar lo que es** (pregunta de Gina): es un producto **API-first**
> — un motor con API propia que consumen otros productos (JustiRed hoy;
> SorsabsaForensic como origen del caso de uso) *y* una app propia de cara al
> usuario que consume esa misma API. Transversal el motor, vertical la app.
> Mismo modelo que iLovePDF/iLoveAPI o Cloudinary.
>
> **Marca:** desde el 16-ago-2026 tiene la suya (`BRANDS.convertidor`,
> `@sorsabsa/ui` v0.1.51) — **misma paleta que SorsabsaForensic** por decisión
> de Gina, con wordmark propio. Aparece sola en el showcase.
>
> <details><summary>Historial — la decisión del 2026-07-30, ya superada</summary>
>
> **Convertidor — NO es producto hoy (decisión 2026-07-30).** Nació y sigue
> siendo herramienta interna para el trabajo forense/pericial (OCR de evidencia
> escaneada). Hay un frontend Next.js (tienda, plan Pro, pagos) construido con la
> idea *futura* de exponerlo como web pública tipo iLovePDF para traer tráfico —
> pero **falta mucho y hoy no se sostiene**. El proyecto Vercel `convertidor`
> llevaba 10/10 despliegues en ERROR (nunca sirvió una página), así que se elimina
> para no gastar cupo ni recibir correos de fallo. El código del front queda
> **aparcado, no muerto**, en el repo `ginaproanio/convertidor`; cuando se retome
> la idea se re-importa a Vercel apuntando a `frontend/` (y antes hay que sacar el
> servicio `backend` del `vercel.json`, que es lo que rompía el build). Hoy queda
> solo el backend OCR (§2), en contenedor (Railway) o local, invocado directo.
> **No re-desplegar en Vercel por ahora.**
>
> </details>

### Transversales (no se venden solos — cruzan todos los verticales)

Terminología fijada por Gina, 09-ago-2026: **vertical** = producto que un
cliente contrata (Agente24Siete, DomusCRM, CondoManager, JustiRed —
crecen agregando funciones DENTRO de su propio dominio). **Transversal**
= sistema que ningún vertical vende por sí solo, pero que TODOS
consumen igual (Pagos, Suscripciones, Notificaciones, SSO, Geo...) — un
cambio ahí afecta a todos los verticales a la vez, por eso vive fuera de
cualquiera de ellos. Antes tabulado como "Servicios compartidos"; mismo
contenido, nombre corregido para que quede claro que la relación es de
cruce (todo vertical depende de cada transversal), no de jerarquía.

| Servicio | Repo | Estado |
|---|---|---|
| Pagos | `pagos-sorsabsa` | ⚠️ 20/20 despliegues verdes; base propia en Railway (Postgres, proyecto `SORSABSA-DATA`) desde la migración del 30-jul-2026 (§3) — **ya no depende de CondoManager**, corregido 09-ago-2026 (afirmación vieja de esta misma fila) |
| Suscripciones | *(sin repo propio — hoy vive dentro de `pagos-sorsabsa`)* | ⚠️ Sistema **conceptualmente independiente** de Pagos — "¿quién tiene acceso a qué?" es una pregunta distinta de "¿cómo se procesó este cobro?" — aunque hoy comparten repo, base y schema Postgres (`pagos.suscripciones`, junto a `pagos.pagos`/`pagos.comercios`/`pagos.referido_*`). Expone su propio contrato HTTP (`/api/entitlements`, `/api/crear-trial`, `/api/extender-suscripcion`) que ya es, de hecho, un servicio aparte — solo falta que la infraestructura lo refleje. Ver `AUDITORIA-PORTERO-SSO.md` 🔴-6: el gap real hoy es que ningún producto (ni agente24siete) se integra con este sistema como un contrato propio — o lo ignora del todo, o lo trata como tablas internas de pagos-sorsabsa. **09-ago-2026, decisión de Gina: agente24siete SÍ debe tener suscripción real** (ver 🔴-6 actualizado) — en construcción. |
| Referidos | *(sin repo propio — hoy vive dentro de `pagos-sorsabsa`)* | ✅ **Verificado independiente de verdad**, 09-ago-2026: `pagos.referido_codigos`/`referido_invitaciones` usan `producto`/`sujeto` como strings opacos, sin FK ni CHECK hacia ningún producto — el propio código lo dice explícito ("este servicio sigue sin saber qué es un condominio"). Un producto nuevo lo adopta sin tocar una línea de `pagos-sorsabsa`, solo pidiendo su `PAGOS_API_KEY_<PRODUCTO>` (mismo costo de entrada que cualquier servicio autenticado — no es acoplamiento). El único acoplamiento real no está en el sistema, está en su premio: `recompensa_dias` asume que todo producto mide valor en "días de suscripción". **Corregido 10-ago-2026 — "le funciona a CondoManager/DomusCRM/JustiRed" no estaba verificado, y no es cierto para dos de los tres:** el premio se acredita al "convertir" (primer pago real, `referidos-registrar.js`: *"este endpoint NO acredita recompensas: eso ocurre al CONVERTIR"*), y ese disparo necesita un evento real de pago para engancharse. **DomusCRM: sin disparador** — `referrals/route.ts` solo llama a `referidos-resumen`/`referidos-invitar`, nunca a la conversión; verificado con grep completo, no existe ninguna ruta de upgrade-a-pago en todo el repo (mismo hueco ya documentado: DomusCRM no tiene página propia de suscripción/pago, ver `PENDIENTES-ECOSISTEMA.md`). **agente24siete: sin disparador**, por una razón de negocio distinta — sus clientes los da de alta un admin, no hay registro público con `?ref=` (ver `AUDITORIA-PORTERO-SSO.md` 🔴-6). **JustiRed: su suscripción de abogados SÍ llega a `pagos.suscripciones`** (vía `metadata.suscripcion` en `pagos-sorsabsa/api/iniciar` + `confirmar.js`, mecanismo genérico) **pero con un bug real** — manda como `sujeto` un id de transacción nuevo en cada pago, no una identidad estable del abogado, así que cada renovación mensual crea una fila nueva en vez de extender la existente (detalle en `AUDITORIA-PORTERO-SSO.md` 🔴-6). **Corrección sobre lo escrito hace un momento en este mismo documento: ningún producto tiene el premio de referidos conectado de punta a punta — no es un hueco por producto, es que el paso de "convertir" (acreditar `recompensa_dias`) nunca se construyó en `pagos-sorsabsa`.** `ls pagos-sorsabsa/api` (filtrado a "referido"): solo existen `referidos-codigo.js`/`referidos-invitar.js`/`referidos-registrar.js`/`referidos-resumen.js` — ninguno acredita la recompensa, `referidos-registrar.js` lo admite en su propio comentario ("eso ocurre al CONVERTIR") sin que ese paso exista en ningún archivo. Detalle completo en `AUDITORIA-PORTERO-SSO.md` 🔴-6. |
| Créditos / Saldo | *(no existe — hoy 100% local en `agente24siete`)* | ❌ **NO transversal, es el hueco real.** Verificado en `agente24siete/lib/saldo.js`: tabla `movimientos_saldo` vive en la base propia de agente24siete, keyed por `cliente_id` (concepto local, no el patrón opaco `producto`/`sujeto` del resto), con lógica de negocio propia mezclada adentro (`markup_uso` leído de `clientes`/`planes`). Si mañana otro producto necesita créditos prepagados (JustiRed ya lo insinuó, `PENDIENTES-ECOSISTEMA.md` #16 — "créditos de IA"), hoy tocaría reinventar esto o migrar agente24siete después — exactamente el riesgo de "desoldar" que este documento existe para evitar. **Propuesto, no construido:** generalizar a `pagos.creditos`/`pagos.movimientos_saldo` en `pagos-sorsabsa`, mismo patrón `producto`/`sujeto` que Suscripciones — `markup_uso` y cualquier regla de negocio se quedan en agente24siete (mismo patrón que `crearBotonPago`: el producto calcula el monto, el servicio compartido solo mueve el número). |
| SSO | `auth-sorsabsa` | ⚠️ 16/16 verdes; 6 apps registradas (domuscrm, condomanager, agente24siete, justired, convertidor, `iot` — este último desde 08-ago-2026, ver PENDIENTES-ECOSISTEMA.md #14). **Dato de arquitectura fijado 10-ago-2026 (`AUDITORIA-PORTERO-SSO.md` 🔴-12):** el proveedor OIDC de `sorsabsa-identity` (`gyqgorgfstffbgazhbnb`) está registrado como cliente de confianza **solo en `verticales_sorsabsa`** (`twkuidnjwhopbjnrhnxp`, el proyecto de CondoManager) — CondoManager, DomusCRM y JustiRed lo heredan gratis por ser schemas del mismo proyecto. **Cualquier producto con un proyecto Supabase PROPIO y separado** (hoy solo agente24siete, `nwcqaginlnzjlkgwifas`) recibe, al final del login, una sesión emitida por `verticales_sorsabsa` — nunca por su propio proyecto. Su verificación de JWT (`SUPABASE_URL`/`SUPABASE_JWKS_URL`) debe apuntar a `verticales_sorsabsa`, no a sí mismo — confundir esto costó una sesión entera de bucles en agente24siete. Si el ecosistema suma otro producto con proyecto propio (ej. un futuro IOT con Supabase dedicado), aplica la misma regla. |
| Notificaciones | `notificaciones-sorsabsa` | ❓ |
| Facturación electrónica | *(sin repo propio — vive dentro de `pagos-sorsabsa`, esquema `facturacion`, por decisión de Gina del 31-dic-2026)* | 🔨 Motor, paso 1, en la rama `modulo-facturacion` (no subido). **Es transversal y además vertical**, como el Convertidor: con el mismo motor SORSABSA factura las suscripciones de todos los productos, el comité factura sus servicios desde el módulo Facturación de CondoManager y, en el futuro, se vende solo. Separado de Pagos por regla (esquema, carpeta, rutas y contrato propios), para sacarlo a un servicio sin mover datos. Qué es y cómo se saca: `pagos-sorsabsa/lib/facturacion/README.md`. |
| Geo | `geo-sorsabsa` (`@sorsabsa/geo`) | ✅ v0.1.0, Leaflet + OpenStreetMap, sin API key — ver §4-bis |
| Design system | `diseno-sorsabsa` (`@sorsabsa/ui`) | ✅ **La versión vigente es la de `diseno-sorsabsa/package.json` — no se copia acá porque una versión escrita a mano envejece** (esta fila decía `v0.1.36` cuando ya iba por `v0.1.60`). **Consolidación cerrada el 23-ago-2026:** ningún producto mantiene un sistema de componentes en paralelo — JustiRed pasó de 48 componentes propios a 7 (build de 39 s a 10 s) y CondoManager de 9 a 7, ambos con **cero duplicados** según el check de conformidad. Lo que cada producto conserva es cola de integración legítima, no duplicación: el `Button` de CondoManager renderiza `next/link` y su `EstadoBadge` traduce estados del negocio a tonos. Detalle en `AUDITORIA-CONDOMANAGER.md` 🔵-6 y `AUDITORIA-JUSTIRED.md`. **Pendiente conocido:** el design system exporta `Toast` pero no un modo de dispararlo, y por eso JustiRed conserva el de shadcn (`PENDIENTES-ECOSISTEMA.md` §29.3). |
| QA cíclico (monitor, no producto) | `qa_sorsabsa` | ✅ Nunca documentado acá hasta 08-ago-2026 (Gina: "debería estar en el ecosistema"). Runner Node puro sin dependencias, cero IA/tokens en runtime — GitHub Actions cron cada 2h + push a main + botón manual, contra `condomanager.vip`, `domuscrm.app`, `agente24siete.app`, `justired.com`, `auth.sorsabsa.com`, `pagos-sorsabsa` en Railway. Al fallar: 1 reintento, evidencia a `evidence/` (artifact 14 días), issue automático (`qa-fallo`). README dice 18 checks/6 objetivos; `TODO.md` (su propio doc) quedó con la cabecera de una fase anterior — 12 checks, sin JustiRed — típico de un repo con dos documentos que no se actualizan juntos. **✅ Verificado en vivo 08-ago-2026 con `gh run list`: corriendo cada ~2h como está diseñado, 8/8 últimas corridas en verde**, última a las 14:24 UTC. |
| Generador de contenido (Facebook + YouTube) | `ginaproanio/news` (local: `sorsabsa-content`, en unidad `D:\` con poco espacio — no asumir que existe local, todo lo que importa ya está en el repo) | ✅ desplegado en Railway, proyecto `contenido-sorsabsa`. `ANTHROPIC_API_KEY` sigue pendiente de configurar en Railway (la del `.env` local está inválida y ese archivo no está en git a propósito). **Detalle de fases y estrategia en `docs/plan.md` y `docs/youtube.md` DENTRO del repo** (se movieron ahí el 2026-08-06 porque solo vivían en la unidad local sin respaldo). Banco de casos reales verificados por categoría de CPM (Finanzas/Gaming/Tecnología/Negocios/Cripto/Lujo) ya implementado en `main.py` (`HISTORIAS_BANCO`), con regla dura de no reclamar autoría de casos ajenos a SORSABSA. Pendiente: subida automática a YouTube (Fase 3, YouTube Data API v3 sin construir — hoy todo se sube manual), pipeline de video real con Motion (marca/logo ya preparados, esperando acreditación de pago), y persistencia/analítica de qué guion tuvo mejor rendimiento por categoría (no existe todavía, cada guion se genera al vuelo y no se guarda). |

---

## 2-bis. El equipo Vercel en plan Hobby (24-dic-2026) — TEMPORAL

**Qué pasó.** El equipo Vercel `sorsabsa` (`team_3QUwVfUlS7iLz3gECyhpqI7Z`) quedó
**suspendido** ("Paused"): la suscripción Pro figura *Canceled* desde que Gina dejó
de pagar (ver `CIERRE-ECOSISTEMA.md`). No hay deuda — la factura de octubre se pagó
el 24-dic — pero pagarla **no reactiva** la suscripción. Todos los dominios del
equipo responden **402**.

**Decisión de Gina (24-dic-2026).** CondoManager es la prueba de concepto de Punta
Blanca y **todavía no se vende**, así que no se paga Pro. No había otra cuenta a la
cual transferir: `sorsabsa` ES la cuenta personal de Gina (por eso el slug
`ginaproanio76-gmailcoms-projects`), pasada a Pro y renombrada. Billing solo ofrecía
"Reactivate Plan"; el **asistente de Soporte de Vercel** (vercel.com/help) ofreció
"Move to Hobby" y el equipo **completo** quedó en **Hobby** el 24-dic-2026, sin
transferir nada: proyectos, dominios y variables de entorno siguen donde estaban, y
`condomanager.vip` y `auth.sorsabsa.com` volvieron a responder 200. Hobby es para uso
no comercial; una prueba de concepto sin cobro cabe. Hobby admite un solo miembro.

**Qué cambió en el código.** Una sola cosa: el cron
`/api/cron/procesar-activaciones-masivas` de `condomanager/vercel.json` pasó de
`*/5 * * * *` a `0 9 * * *` (Hobby solo admite crons diarios). Efecto: las
activaciones masivas por censo salen **20 por día** (LOTE=20) en vez de 20 cada 5
minutos. El registro individual desde puntablancaecuador.com **no** depende del cron.

**Qué NO cambia.** Repos (GitHub personal `ginaproanio/*`), dominios
(`condomanager.vip`, `auth.sorsabsa.com`), Supabase, URLs de redirección del SSO,
la web de Punta Blanca.

**Límite de despliegues y regla de subida (25-dic-2026).** En Hobby el equipo
entero —todos los proyectos juntos— tiene un tope de 100 despliegues por día, y
cada push a `main` de un repo conectado es un despliegue. El 25-dic se agotó dos
veces y quedaron cambios terminados sin publicar: hasta las 09:57 lo gastaban
sobre todo los commits automáticos del grafo (apagados ese día, ver
`PENDIENTES-ECOSISTEMA.md` §30); después, subir cada commit por separado.
**Regla de Gina (25-dic-2026): durante la sesión se hacen commits locales y se
sube a `main` una sola vez, al cerrar la actualización del día** (un despliegue
por proyecto); Gina valida en vivo después. Los cambios de base de datos
(Supabase) y de Hostinger no pasan por Vercel: si el código nuevo depende de
uno, se aplica junto con la subida. Si algo urgente rompe producción, se le
pregunta antes de subir fuera de ese momento. Con Pro el tope es mucho mayor
(decide Gina).

**Cómo se revierte (cuando haya ingresos).**
1. Pasar el equipo `sorsabsa` a Pro (Settings → Billing).
2. Devolver el cron a `*/5 * * * *` en `condomanager/vercel.json`.
3. Volver a invitar a los miembros, si los hubiera.

---

## 2-ter. pagos-sorsabsa de vuelta en Railway (25-dic-2026) — PayPhone en modo prueba

**Historia corta.** El 24-dic se creyó que `pagos-sorsabsa` ya no existía (la URL
respondía *"Application not found"*) y CondoManager pasó a `sin_cobro` en el
portero. **Era falso a medias:** el proyecto `SORSABSA-DATA` seguía en Railway
con sus tres servicios (`pagos-sorsabsa`, `notificaciones-sorsabsa`, `Postgres`)
y el volumen de la base intacto; solo estaban sin desplegar por falta de pago.
Gina pagó la factura pendiente (USD 19) y el plan Hobby el 25-dic.

**Qué se hizo el 25-dic-2026 (verificado con peticiones reales):**

- `Postgres` redesplegado desde su imagen; recuperó la base sin errores.
  Respaldo previo a cualquier cambio: `C:\respaldos\railway\pagos-sorsabsa_2026-12-25.sql`.
- **Los datos eran de prueba** (Gina: *"nunca ingresó plata de verdad"*): se
  borraron pagos, suscripciones y avisos. Se conservaron las 6 filas de
  `productos`, que son configuración (a dónde avisar pagos y vencimientos).
- ⚠️ **Siempre `railway up --service <nombre>`** (27-dic-2026). Un `railway up` sin `--service` sube al
  servicio que esté enlazado en esa carpeta. `c:\pagos-sorsabsa` estaba enlazado a
  `notificaciones-sorsabsa` y lo pisó tres veces, con la campana caída del 25 al 27-dic (detalle en
  HOJA-DE-RUTA-LANZAMIENTO.md).
  - Antes de subir, comprobar que la raíz del servicio responde con su propio nombre (`{"service": "..."}`).
- `pagos-sorsabsa` desplegado con `railway up` (mismo dominio
  `pagos-sorsabsa-production.up.railway.app`, así que CondoManager y el portero
  no cambiaron de URL). Su `DATABASE_URL` apuntaba a un TCP proxy público que
  desapareció al redesplegar la base: ahora es la **red interna**,
  `${{Postgres.DATABASE_URL}}?options=-c%20search_path%3Dpagos` — privada, sin
  costo de salida y estable ante reinicios.
- `notificaciones-sorsabsa` (la campana) **también se levantó** más tarde el mismo
  25-dic: su `DATABASE_URL` apuntaba a un proxy público muerto; ahora es
  `${{Postgres.DATABASE_URL}}?options=-c%20search_path%3Dnotificaciones` (red
  interna). Los correos siguen saliendo directo por Resend desde CondoManager.
- Portero (`auth-sorsabsa/src/lib/apps.ts`): CondoManager vuelve a
  `cobro: { modo: 'entidad', resolver: 'public.resolve_condominio_for_user' }`.
- Cron diario de avisos (`pagos-sorsabsa/.github/workflows/avisos.yml`) reactivado.
- **Periodo de gracia, nuevo** (`pagos-sorsabsa/migraciones/20261225_dias_gracia.sql`):
  `productos.dias_gracia` — condomanager 7, el resto 0. Vencido el periodo, el
  acceso sigue hasta `corte = periodo_fin + dias_gracia`; `entitlements`
  responde `enGracia` y `corte`; el día que vence sale un aviso
  `suscripcion_en_gracia` con la fecha de corte.
- **PayPhone sigue en modo prueba** (la app CondoManager en PayPhone Developer):
  se cobra con dinero de juguete para validar la integración.
- **30-dic-2026, 19:35: primer cobro aprobado de un comité** (Capa 2, comité 46,
  app «PUNTA BLANCA» en Prueba). Faltaba autorizar el dominio de CondoManager
  en la app: ver §4-ter, hecho 5, y la tabla de la consola de PayPhone.

**Fuente única del estado de suscripción en CondoManager:**
`lib/pagos/estado-suscripcion.ts`. Las columnas `condominios.demo_expira` y
`suscripcion_activa` ya no se leen ni se escriben desde ningún flujo (lo que
`docs/PAGOS.md` decía desde julio y no era cierto: tres pantallas las seguían
leyendo).

**Ojo con el plan de Vercel.** El equipo está en Hobby (§2-bis), que no permite
uso comercial. Con PayPhone en prueba no hay problema; **antes del primer cobro
real hay que volver a Pro.**

---

## 2. Los dos planos

El ecosistema necesita **dos** tipos de plataforma. Hoy solo existe uno, y ese
es el origen de que lo pericial nunca haya salido a producción.

### Plano web — Vercel ✅ correcto

Agente24Siete · DomusCRM · CondoManager · SPA de JustiRed · auth.

Todo es petición → respuesta, sin binarios. Vercel es la herramienta adecuada.

> **Corregido el 2026-08-07:** esta lista traía `pagos` y `notificaciones`,
> desactualizado desde el cutover del 30-jul (§7): ambos se movieron **por
> completo** a Railway —API y base— y sus proyectos en Vercel ya no existen.
> No quedan en el plano web. `auth` sí sigue acá: su API (`auth-sorsabsa`) es
> Vercel, la base de identidad es Supabase — no tiene nada que ver con
> Railway (ver §9 pendiente y `PLAN-DESOLDADO.md`).

### Plano de proceso — YA EXISTE, parcialmente ✅ (corrección 2026-07-30)

> **El Convertidor ya está en Railway y su OCR funciona.** Verificado el
> 2026-07-30 con peticiones reales, no por lectura de repo:
>
> `https://convertidor-production-7ca8.up.railway.app`
> · `GET /` → `200 {"status":"online","service":"convertidor","version":"1.2.0"}`
> · `POST /convert` → `200 {markdown, pages, ocr_used, size}`
> · `POST /convert?force_ocr=true` → `ocr_used: true` — **Tesseract instalado en
> el contenedor**
> · `GET /health` → `404`: ese endpoint no existe, comprobar con `GET /`
>
> Con esto, el pendiente nº 1 de §9 —el único con fecha, por estar solo en la
> máquina vendida— **está cumplido**. El scraper de JustiRed sigue fuera de
> Railway; lo que le impide funcionar ya no es infraestructura sino cuatro
> defectos en su código, documentados en `legaltech/docs/biblioteca-legal.md`.
>
> **También están en Railway `pagos-sorsabsa` y `notificaciones-sorsabsa`**
> (proyecto `SORSABSA-DATA`), verificado el 2026-07-30: los dos responden 200 y
> comparten el Postgres del mismo proyecto. No fueron por binarios —son Node
> puro— sino para vivir **junto a su base** y dejar de depender del proyecto
> Supabase de CondoManager (§3).
>
> **Lección de método:** la primera versión de este análisis dedujo "no está
> desplegado" de la ausencia de `railway.toml` en el repo local. Railway se
> configura entero desde su panel, así que esa ausencia no prueba nada. **El
> estado de un servicio se comprueba con una petición, no con un `grep`.**

El resto de la sección describe el estado anterior a esa corrección:

### Plano de proceso — NO EXISTE ❌

Necesita contenedores (Railway, VPS, Fly): binarios, procesos largos,
navegadores headless, conexiones persistentes.

| Componente | Por qué no cabe en Vercel |
|---|---|
| Convertidor backend | `pytesseract` (binario Tesseract) + `easyocr` (arrastra PyTorch) ✅ |
| Scraper de JustiRed | `playwright` = Chromium, ~150MB ✅ |
| SORSABSA Forensic | `ffmpeg` + whisper/torch + `exiftool`; trabajos de más de una hora ✅ |
| IoT | conexiones persistentes ❓ |

> **SORSABSA Forensic ya NO es local (15-ago-2026).** Corre en Railway, en
> `materializacion.sorsabsa.com`, con volumen para los expedientes, R2 para el
> registro de peritos y el portero central para entrar. Es el caso que mejor
> demuestra por qué este plano tiene que existir: la imagen lleva ~0,9 GB de
> whisper y torch (CPU), y un WhatsApp real con 32 notas de voz transcribe
> durante más de una hora — nada de eso cabe en una función serverless.
> Detalle y estado por procesador en `PLAN-SORSABSAFORENSIC-WEB.md`.

**Se comunican por HTTP.** El frontend en Vercel llama al backend en el
contenedor. No hay que mover la capa web: hay que **añadir** la segunda.

---

## 3. Mapa de bases de datos — LA TRAMPA

Supabase, organización `SORSABSA_Corp` (`wzhfxbqvalgipuixcugg`), **plan Pro**
✅ comprobado por API el 2026-07-30.

### Estado ✅ verificado en SQL el 2026-07-30 — nombre y ocupantes actualizados 08-ago-2026

⚠️ **El proyecto de abajo YA NO se llama `condomanager` en el Dashboard.**
Gina lo renombró a **`verticales_sorsabsa`** el 08-ago-2026 — el `ref`
(`twkuidnjwhopbjnrhnxp`), la URL y las API keys no cambian, es solo el
nombre visible. El cambio refleja que dejó de ser "la base de
CondoManager con inquilinos": ya tenía tres productos antes (ver fila),
y ese mismo día se sumó un cuarto, `iot` (auth-only, sin schema propio —
detalle en pendiente #14 de `PENDIENTES-ECOSISTEMA.md`), sin que quedara
anotado acá en su momento. Si algún texto más abajo en este documento
todavía dice "proyecto de CondoManager", es narración histórica de
cuando ese era el nombre real — no se reescribió retroactivamente, pero
la fila de esta tabla es la que manda para el estado actual.

| Proyecto | Ref | Estado | Qué contiene |
|---|---|---|---|
| `verticales_sorsabsa` (antes `condomanager`) | `twkuidnjwhopbjnrhnxp` | ACTIVO | **TRES esquemas de producto: `public` (40 tablas, CondoManager) · `domus` (27, DomusCRM) · `justired` (6, JustiRed)** + `auth` (23 tablas, **4 usuarios + 2 de `iot`, sumados 08-ago-2026 — recuento sin reverificar**) + `storage` |
| `sorsabsa-identity` | `gyqgorgfstffbgazhbnb` | ACTIVO | **vacío**: `public` sin tablas, `auth` con **0 usuarios**. Creado el 2026-07-29 y nunca poblado |
| `agente24siete` | `nwcqaginlnzjlkgwifas` | ACTIVO | ✅ `public` (15), `auth`, `storage`. Un solo dueño |

**Son tres. No hay más.** Los proyectos `justired` (`jywrjkfamdtcoehlsiup`) y
`sorsabsa_ecosystem` (`tkkpqbelzwoenmeynjvw`) que listaba la versión anterior de
este documento ya no existen, y `domuscrm` (`owilvzdcdipmrzeaeznw`) **lo borró
Gina el 2026-07-30** — confirmado por API después del borrado. Si algún
documento, variable o memoria menciona alguno de esos tres refs, está viejo.

### Qué cambió desde el 2026-07-26

- ✅ **`pagos` y `notificaciones` salieron de aquí.** Contenedor y base están en
  Railway (§7). Los esquemas que quedaban en Supabase se borraron el 2026-07-30
  —migración `retirar_pagos_y_notificaciones_migrados_a_railway`— junto con los
  roles `pagos_runtime` y `notificaciones_runtime`. **El acoplamiento que dejó
  sin cobro ni avisos a los cuatro productos está roto.**

  > Comprobado antes de borrar: 0 FK entrantes, 0 vistas dependientes, 0
  > objetos propiedad de esos roles y ningún repo consultando esos esquemas
  > (los productos llaman por HTTP a `PAGOS_API_URL` / `NOTIFICACIONES_API_URL`).
  > Eso es lo que importaba: que nada apunte ahí.
  >
  > **Regla de método al informar: las filas se cuentan con `COUNT(*)`.**
  > `pg_stat_user_tables.n_live_tup` da **0 para todos los esquemas de esta
  > base** —incluidos `domus`, que tiene 262 filas, y `public`, que tiene 133—
  > porque autovacuum nunca corrió. Quien lo use va a decir "está vacío" de algo
  > que no lo está. No es riesgo de datos (§3-bis): es riesgo de afirmar
  > falsedades en un informe.
- ✅ **Se borró el proyecto `domuscrm` (`owilvzdcdipmrzeaeznw`).** Era el
  cascarón que DomusCRM dejó al migrar al schema `domus` del consolidado el
  9-jul-2026 (`crm_inmobiliario/backend/sql/006_consolidacion_sorsabsa.md`).
  Llevaba 21 días pausado, su host ni siquiera resolvía en DNS, y DomusCRM en
  producción respondía normal sin él. Causaba una sola cosa: confusión sobre
  cuál era la base viva. **La base viva de DomusCRM es el schema `domus` del
  proyecto de CondoManager.**
- ⚠️ **Entró `justired`.** JustiRed abandonó su proyecto propio y se consolidó
  como schema dentro del proyecto de CondoManager — `legaltech/.env:1` apunta a
  `twkuidnjwhopbjnrhnxp`. Se quitó un inquilino y se metió otro.

### ⚠️ Acoplamiento que sigue vivo

Dentro del proyecto de **CondoManager** conviven todavía tres productos
(`public`, `domus`, `justired`) **y la identidad de todo el ecosistema**
(`auth`, con los 4 usuarios). Pausar o romper ese proyecto tumba a la vez
CondoManager, DomusCRM, JustiRed y **el login de todos**.

Un servicio compartido por todos —la identidad— **no puede vivir dentro de un
producto**. Y ya no hay razón de plataforma para que siga ahí (ver abajo).

### 3-bis. NO HAY DATOS DE CLIENTES. Punto.

**Regla dura, dictada por Gina el 2026-07-30 tras tener que repetirla:**

> Ningún entorno del ecosistema tiene información de clientes. Lo que haya en
> cualquier base —CondoManager, DomusCRM, JustiRed, pagos, notificaciones— es
> **dato de prueba, dato basura**. Precisamente por eso se están haciendo ahora
> las migraciones y los movimientos: **este es el momento en que mover cosas no
> cuesta nada.**

**Consecuencias operativas, para no volver a discutirlo:**

- **No frenar una migración, un borrado de schema o el borrado de un proyecto
  por miedo a perder datos.** No hay nada que perder.
- **No proponer respaldos, restauraciones ni ventanas de retención** como paso
  previo a mover o borrar. Sobra.
- Lo que sí hay que verificar antes de borrar **no es el contenido, es el
  cableado**: que ninguna variable de entorno, ningún `DATABASE_URL`, ningún
  valor por defecto en el código y ninguna FK apunte a lo que se va a borrar.
  Ese es el riesgo real — romper un despliegue, no perder un registro.
- Esta regla caduca sola: **deja de valer el día que entre el primer cliente
  real** (Punta Blanca en CondoManager, EcoInmobiliaria en DomusCRM). Ese día
  hay que volver aquí y tacharla.

### El límite de 2 proyectos ya no existe — y la separación sigue sin hacerse

La consolidación original se hizo para caber en el límite de **2 proyectos
activos del plan gratuito**: activar agente24siete obligaba a pausar
CondoManager. Ese límite **ya no aplica**: la organización está en Pro.

Lo que cuesta ahora es el cómputo de cada proyecto adicional: **$10/mes por
proyecto nuevo** ✅ (cifra devuelta por la API de Supabase el 2026-07-30; el
costo base de la suscripción Pro no se verificó aquí).

**Pagar Pro no separa nada por sí solo.** Quita la restricción; mover cada
schema a su proyecto es trabajo manual (crear proyecto, migrar schema,
repuntar `DATABASE_URL`/llaves). Hoy la suscripción está pagada, el proyecto de
identidad `sorsabsa-identity` está **creado y vacío**, y los 4 usuarios siguen
dentro de CondoManager. **Se está pagando la capacidad de separar sin haber
separado** — ese es el estado real, y el pendiente nº3 del §9.

---

## 4. Almacenamiento

Los tres productos con subida de archivos usan **Supabase Storage**, ninguno
escribe en disco ✅ — correcto, en Vercel el sistema de archivos es efímero.

Los cinco cubos ✅ contados el 2026-07-30, todos en el proyecto consolidado
`twkuidnjwhopbjnrhnxp`:

| Cubo | Público | Objetos |
|---|---|---|
| `condomanager-certificados` | no | 1 |
| `property-media` (DomusCRM) | sí | 0 |
| `condomanager-firmas` | sí | 0 |
| `condomanager-inmuebles` | sí | 0 |
| `justired-legal-documents` | sí | 0 |

**Consecuencia del §3:** Storage vive DENTRO del proyecto. Pausar el proyecto de
CondoManager apaga las fotos y las firmas de los tres productos, no solo su base.

⚠️ **Cuatro de los cinco cubos son públicos**, incluidos `condomanager-firmas`
—firmas de directiva— y `justired-legal-documents`. Un cubo público sirve por
URL directa y adivinable. Cuando entre contenido real, firmas y documentos de
identidad tienen que estar en el cubo PRIVADO de R2 con enlace firmado (§7); hoy
no hay fuga porque están vacíos, pero la configuración ya está mal puesta.

### Defectos verificados

- ✅ `webs/src/app/api/upload/route.ts` limita a **4MB por archivo** (techo del
  cuerpo de una función en Vercel: 4.5MB). Una foto de celular pesa 5-12MB: en
  un CRM inmobiliario se rechaza buena parte de las fotos reales. El arreglo no
  es subir el límite, es que el navegador suba **directo a Supabase Storage**
  con URL firmada, sin pasar por Vercel.
- ✅ Ese mismo archivo cae por defecto a `twkuidnjwhopbjnrhnxp` (CondoManager)
  si falta `NEXT_PUBLIC_SUPABASE_URL`. En producción está puesta, así que no
  dispara — pero en previews escribiría en el proyecto equivocado.

---

## 4-bis. Georreferenciación y R2 — estado real (verificado 2026-08-08)

Gina preguntó por qué esto no estaba documentado, viendo abierto en el
navegador `console.cloud.google.com/apis/library?project=sorsabsaecosystem`.
Se revisó código, no se adivinó — esto es lo que hay:

### Geo: NO usa la API de Google Maps (la que factura)

`@sorsabsa/geo` (`geo-sorsabsa`) es el paquete compartido de mapas — mismo
patrón de publicación que `@sorsabsa/ui` (source `.tsx` crudo, consumido por
tag de GitHub). ✅ Verificado leyendo su código: usa **Leaflet +
OpenStreetMap**, explícito en su propio README (`<LocationPicker>`, *"sin API
key, sin facturación"*).

**Quién lo consume hoy:** solo `crm_inmobiliario/webs` (DomusCRM, ubicación de
inmuebles en la web pública) tiene `@sorsabsa/geo` en su `package.json`.
CondoManager **no** lo consume todavía.

### SorsabsaForensic SÍ usa Google Maps — pero no la API pagada, y es un módulo aparte

Repo real: `ginaproanio/sorsabsaforensic`, local en `c:/sorsabsa/SorsabsaForensic`
(no confundir con la carpeta `Sorsabsa2`, que está vacía y ni es un repo git —
error propio en esta misma sesión, corregido antes de escribir esto).

`core/processors/georeferencia/processor.py` (✅ leído completo) es un módulo
de georreferenciación forense real y sofisticado: resuelve enlaces cortos de
Google Maps registrando CADA salto de redirección, extrae coordenadas del
lugar (no del encuadre — distinción deliberada, con caso real citado en el
código), captura con Playwright las vistas de mapa/satélite/calle con hash
SHA-256 de cada una, y mide distancia+rumbo entre puntos (haversine, radio
declarado) para sostener afirmaciones de proximidad en un informe pericial.

Es **independiente de `@sorsabsa/geo`** — no podría ser de otra forma:
`@sorsabsa/geo` es un paquete React/TypeScript (`import` de npm) y
SorsabsaForensic es Python/PyQt5, no puede consumirlo directo. Y usa las URLs
**públicas y documentadas** de Google Maps (`developers.google.com/maps/documentation/urls`),
sin clave — el propio código lo declara: *"para que cualquiera pueda
reconstruirlas"*. No pasa por la API de pago (Maps JavaScript / Geocoding /
Places), que es la que se habilita y factura desde Cloud Console.

✅ Comprobado con grep en todo `SorsabsaForensic`: cero referencias a
`GOOGLE_MAPS_API_KEY`, `GEOCODING_API` ni `maps.googleapis.com` (el dominio de
la API con clave; las URLs que usa son `google.com/maps/...`, sin `api`).

### El proyecto de Google Cloud (`sorsabsaecosystem`) — ✅ confirmado por Gina: Calendar de agente24siete

**Dos correcciones seguidas sobre este párrafo, ambas por especular en vez de
encontrar el repo correcto primero — queda anotado para no repetirlo:** la
primera versión decía que probablemente era para el login de Google
(pendiente #10); la segunda, que era para la Static Maps API de `iot`.
Las dos eran suposiciones. **Gina lo confirmó directo: es "Sorsabsa Bot -
Calendar"** — la agenda de citas de agente24siete.

✅ Verificado en código después, no antes: `agente24siete/lib/calendar.js`
usa el paquete `googleapis` contra **Google Calendar API v3**, autenticado
por **cuenta de servicio** (`GOOGLE_SERVICE_ACCOUNT_JSON`, JWT — no OAuth de
usuario) con scope `calendar`. Es lo que le permite a agente24siete agendar
citas reales (horario comercial Ecuador UTC-5, `HORARIO_COMERCIAL` por día).
Esto es lo que había detrás de "Sorsabsa Bot": el nombre de la cuenta de
servicio.

**Nota aparte, no relacionada con `sorsabsaecosystem`:** al buscar esto se
encontró que `iot` (`c:/iot/iot`, producción Railway
`iot-production-d29b.up.railway.app` — repo no listado antes en este
documento) SÍ usa `GOOGLE_MAPS_API_KEY` contra la Static Maps API
(`report_service.py`, confirmado configurado en Railway por `todo.md:25`).
Puede ser el mismo proyecto de Cloud Console con dos APIs habilitadas, o uno
distinto — **no verificado, no asumir**. Nombre engañoso: **"IOT" es
"Inspección Ocular Técnica"**, un producto pericial, no dispositivos
IoT/sensores (el §2 de este documento lo mencionaba junto a "conexiones
persistentes" dando a entender lo segundo — corregir si se retoma esa
sección).

**Un tercer uso, sumado 08-ago-2026:** Gina decidió reusar este mismo
proyecto (`sorsabsaecosystem`) para el login con Google del pendiente #10
(`PENDIENTES-ECOSISTEMA.md`) — un ID de cliente OAuth nuevo ahí, sin tocar
la Calendar API que ya tiene. Facebook, en cambio, no puede compartir este
proyecto: es una plataforma de Meta, no de Google, necesita su propia app en
developers.facebook.com. Detalle completo del alta de los dos proveedores
en `PENDIENTES-ECOSISTEMA.md` #10.

✅ **Revisión de Meta de la app "Sorsabsa Identity" — APROBADA.** Enviada
08-ago-2026, aprobada el mismo día a las 18:55 GMT-5 ("Solicitud aprobada —
Completamos la revisión y se aprobaron las solicitudes y la configuración
de la app"), muy por debajo de los ~20 días estimados. App ID
`1851084815870458`. Con esto el login social (Google + Facebook) de
`sorsabsa-identity` queda en producción para cualquier usuario, no solo
administradores/testers. Detalle completo en `PENDIENTES-ECOSISTEMA.md` #10
— **no confundir con la revisión, aparte y todavía en curso, de la app
"Sorsabsa Asistente"** (WhatsApp de agente24siete, `PENDIENTES-ECOSISTEMA.md`
§ "En curso, 08-ago-2026").

### Tres implementaciones de geo independientes, una de ellas duplicada dos veces

Encontrado a partir de la pregunta de Gina de si el grafo cubría
`geo-sorsabsa` y de si debía "estandarizarse en base a lo que SorsabsaForensic
necesita, con los demás consumiéndolo" — y la evidencia le da la razón:

1. **`@sorsabsa/geo`** — picker de mapa (Leaflet/OSM, sin clave). Consumido
   por DomusCRM. Es un widget de UI, nada de cómputo geográfico.
2. **SorsabsaForensic** (`core/processors/georeferencia/processor.py`) —
   resuelve enlaces de Google Maps (cadena completa de redirecciones),
   extrae coordenadas del lugar, calcula distancia+rumbo (haversine). Sin
   clave, URLs públicas documentadas. El más completo y riguroso de los tres.
3. **`iot`** (`report_service.py::_maps_replace`) — **repite la misma
   extracción de coordenadas** que SorsabsaForensic (`regex @(-?\d+\.\d+),(-?\d+\.\d+)`
   sobre un enlace de Google Maps), pero de forma más simple, sin la cadena de
   redirecciones ni la distinción lugar-vs-encuadre que SorsabsaForensic sí
   hace (y que su propio código explica que importa: un error de decenas de
   metros). Escrita de forma independiente — cero código compartido con
   SorsabsaForensic pese a resolver el mismo problema.

**Por qué esto es un riesgo real, no solo duplicación:** SorsabsaForensic y
`iot` son los dos productos periciales — sus informes sostienen afirmaciones
ante un tribunal (`processor.py` cita una causa real, 096-2026-TCE). Si sus
dos extracciones de coordenadas divergen para el mismo enlace, dos informes
sobre el mismo caso podrían reportar ubicaciones distintas. Eso no es un
defecto de estilo, es un riesgo de que un informe sea impugnable.

**Por qué la solución no puede ser un paquete npm más (como `@sorsabsa/ui`):**
SorsabsaForensic e `iot` son Python; `@sorsabsa/geo` es React/TypeScript. Un
paquete de código fuente compartido (el patrón de `@sorsabsa/ui`/`@sorsabsa/geo`)
no cruza esa frontera de lenguaje. El patrón que sí lo resuelve ya existe en
el ecosistema: **un servicio HTTP en Railway** (el mismo molde de
`pagos-sorsabsa`/`notificaciones-sorsabsa`) — cualquier lenguaje lo llama por
HTTP. Propuesta, sin empezar a implementar todavía:

- Extraer de SorsabsaForensic (la versión más rigurosa) la resolución de
  enlaces + extracción de coordenadas + distancia/rumbo a un servicio
  `geo-sorsabsa` en Railway.
- SorsabsaForensic e `iot` pasan a LLAMARLO en vez de tener su propia copia —
  `iot` deja de repetir una versión más débil de la misma lógica.
- `@sorsabsa/geo` (el paquete npm) sigue existiendo tal cual, sin tocar: es
  un widget de UI, un problema distinto, no necesita este servicio.
- Si conviene, el mismo servicio puede centralizar la llave de
  `GOOGLE_MAPS_API_KEY` (hoy solo en `iot`) para que no quede repetida si
  algún otro producto también necesita imagen estática de mapa.

**✅ Arrancado 08-ago-2026** — `geo-sorsabsa` commit `09cf93d`
(`geo-sorsabsa/service/`). Escrito, probado, sin desplegar todavía:

- `geo_core.py` porta `resolver_enlace` + `datos_del_enlace` +
  `distancia_y_rumbo` de SorsabsaForensic (no la captura con Playwright ni
  la resolución en navegador de enlaces por CID — gaps documentados en el
  README del servicio, no silenciosos).
- FastAPI, mismo molde que `convertidor/backend` (Dockerfile + `serve.py`
  con `$PORT`).
- Probado: 8/8 tests unitarios sin red + en vivo contra Google real
  (extracción de coordenadas correcta sobre una URL real, cadena de
  redirecciones de 2 saltos real). **Bug real encontrado y arreglado en el
  camino**: una URL con tilde/ñ sin percent-encoding (copiar la barra de
  direcciones directo, plausible en Ecuador) tumbaba `urllib` con
  `UnicodeEncodeError` — no estaba en el original, y no se portó de vuelta a
  SorsabsaForensic todavía (decisión aparte, ese repo no se tocó).

**✅ Desplegado y verificado en vivo, 08-ago-2026** —
`https://geo-sorsabsa-production.up.railway.app` (proyecto Railway
renombrado a `geo-sorsabsa` el 10-ago-2026 — nació como `passionate-grace`,
el nombre autogenerado de Railway, sin renombrar; corregido al auditar el
inventario real de Railway contra lo documentado aquí), root directory
`service/`. `/`, `/distancia` y
`/resolver` responden bien en producción, incluido el caso real con tilde
sin codificar. Tropiezo real en el despliegue: el puerto indicado al
generar el dominio público (`8010`, el de la Dockerfile) no coincidía con
el `$PORT` real que Railway asigna en runtime (`8080`, que el código sí lee
bien vía `os.getenv`) — 502 hasta corregirlo. Diagnosticado con
`railway logs` (CLI instalada y con sesión iniciada).

**✅ Cerrado del todo, 08-ago-2026** — SorsabsaForensic (commit `f40b08d`) e
`iot` (commit `49548dd`) ya llaman al servicio, probados contra producción
real. Detalle completo en `PENDIENTES-ECOSISTEMA.md` #13. Hallazgo real en
el camino, no solo deduplicación: la extracción vieja de `iot` tomaba el
centro del encuadre (`/@`) en vez de la coordenada del lugar (`!3d/!4d`) —
~22 metros de diferencia en la URL de prueba. `iot` reportaba la posición
equivocada; ya no.

**Pendiente, confirmado por Gina 10-ago-2026:** DomusCRM también debería
consumir `geo-sorsabsa` — hoy no lo hace, solo `SorsabsaForensic` (en
`c:/sorsabsa`) e `iot`. No construido — queda anotado como pendiente real,
no como bug (DomusCRM nunca tuvo esta necesidad hasta ahora).

### Auditoría del inventario de Railway, 10-ago-2026

Pedido de Gina: *"el inventario de railway coincide con el ecosistema
registrado?"* Verificado con `railway list` + `railway status` por
proyecto (CLI, no supuesto) — 6 proyectos reales en la cuenta:

| Proyecto Railway | Servicio(s) | Estado |
|---|---|---|
| `geo-sorsabsa` (ex `passionate-grace`, renombrado hoy) | `geo-sorsabsa` | ✅ coincide |
| `SORSABSA-DATA` | `pagos-sorsabsa`, `notificaciones-sorsabsa`, Postgres | ✅ coincide |
| `CONVERTIDOR` | `CONVERTIDOR` | ✅ coincide (ya documentado "no es producto hoy") |
| `PERITAJES-IOT` | `iot` | ✅ coincide — sistema de Inspección Ocular Técnica de Susana y Patricio (confirmado por Gina; usuarios reales ya documentados en `AUDITORIA-PORTERO-SSO.md`) |
| `contenido-sorsabsa` | `contenido-sorsabsa`, Postgres | ✅ coincide |
| `ALTITUD-WEB` | `Altitudcatering` (`altitud.group`) | ⬜ **NO es SORSABSA — confirmado por Gina: es la web de un cliente aparte.** No requiere ninguna acción; se deja anotado acá para que una futura auditoría de Railway no lo vuelva a marcar como huérfano. |

**Abierto, sin resolver — no confirmado por Gina todavía:**
`voz-agente24siete.up.railway.app` (referenciado en
`agente24siete/.env.example`, `VOZ_SERVER_URL`, el servidor de voz/Twilio)
**no existe en ningún proyecto de esta cuenta de Railway** — probado en
vivo, responde `404` de la propia Railway (ninguna app con ese nombre). O
se dio de baja y el código quedó con la referencia vieja, o vive en otra
cuenta — sin confirmar, no se asume ninguna de las dos.

### Inventario de repositorios — dónde vive cada uno · levantado 29-ago-2026

Faltaba y se pidió varias veces. **Medido**, no recordado: `remote.origin.url`
de cada carpeta y acceso comprobado con `gh api repos/…`.

| Carpeta local | Remoto en GitHub | Visibilidad |
|---|---|---|
| `c:/diseno-sorsabsa` | `ginaproanio/diseno-sorsabsa` | pública |
| `c:/iot/iot` | `ginaproanio/iot` | **privada** |
| `c:/sorsabsa/SorsabsaForensic` | `ginaproanio/sorsabsaforensic` | **privada** |
| `c:/legaltech` | `ginaproanio/legaltech` | — |
| `c:/condomanager` | `ginaproanio/condomanager` | — |
| `c:/crm_inmobiliario` | **`ginaproanio/domuscrm`** ← el nombre local NO coincide | — |
| `c:/agente24siete` | `ginaproanio/agente24siete` | — |
| `c:/auth-sorsabsa` | `ginaproanio/auth-sorsabsa` | — |
| `c:/convertidor` | `ginaproanio/convertidor` | — |
| `c:/geo-sorsabsa` | `ginaproanio/geo-sorsabsa` | — |
| `c:/pagos-sorsabsa` | `ginaproanio/pagos-sorsabsa` | — |
| `c:/notificaciones-sorsabsa` | `ginaproanio/notificaciones-sorsabsa` | — |
| `c:/qa_sorsabsa` | `ginaproanio/qa_sorsabsa` | — |

**Dos trampas que costaron tiempo el 29-ago-2026:**

1. **`crm_inmobiliario` se llama `domuscrm` en GitHub.** La carpeta y el repo no
   coinciden; buscar por el nombre de la carpeta no lo encuentra.
2. **Los tokens de acceso personal *fine-grained* se conceden repo por repo.**
   El token en uso alcanzaba diez repos pero no `iot` ni `sorsabsaforensic` —los
   dos privados—, y `git push` moría con `403 Write access not granted` mientras
   `gh api` devolvía `404 Not Found`. **Un 404 sobre un repo que existe no
   significa que no exista: significa que el token no lo alcanza**, porque
   GitHub oculta los privados fuera de alcance. Resuelto el 29-ago poniendo
   ambos tokens (`analisis` y `token-IA-acciones`) en *All repositories*.

**Qué comprueba el acceso, sin adivinar:**

```
gh api repos/ginaproanio/<repo> --jq '.permissions.push'
```

`true` = se puede empujar · `404` = el token no alcanza ese repo.

### R2: quién ya migró y quién no

El §7 documenta la DECISIÓN (R2 reemplaza Supabase Storage). Esto es el
ESTADO REAL producto por producto, que la tabla de cubos del §4 no cuenta
porque solo lista los cubos de Supabase:

| Producto | Qué sube | Dónde vive HOY |
|---|---|---|
| CondoManager, `unidad_fotos` | fotos de unidad (residente) | ✅ **R2**, cubo `condomanager-inmuebles` — migrado 08-ago-2026 (pendiente #12), presign+PUT directo del navegador |
| CondoManager, certificados/firmas | `condomanager-certificados`, `condomanager-firmas` | Supabase Storage, sin migrar |
| DomusCRM, `webs/api/upload` | fotos de inmueble (público) | Supabase Storage (`property-media`) — sigue con el tope de 4MB del §4; el patrón R2 existe en `backend/src/lib/storage.ts` pero ese backend no sirve tráfico real todavía |
| JustiRed, scraper | PDFs de leyes | ✅ **R2** directo (`legaltech/scraper/r2.py`, boto3) — esto NO es nuevo de hoy, ya funcionaba antes de este documento. El cubo Supabase `justired-legal-documents` (§4, 0 objetos) parece un cascarón sin usar |
| SorsabsaForensic | expedientes periciales, cubo `sorsabsa-expedientes` (privado) | ✅ Backup completo viejo (2296 archivos/1.62GB, desactualizado — ver `PENDIENTES-ECOSISTEMA.md` #7) + `informes-finales/2026/<caso>.pdf` (11 PDF, ~103MB, subido 15-ago-2026 — solo el último informe entregado por caso, no la evidencia cruda) |

### Cómo conectarse a Cloudflare/R2 desde una sesión de Claude Code — ✅ SÍ SE PUEDE, verificado 15-ago-2026

**No repetir "no puedo conectarme a Cloudflare" — se puede, y así es:**
no hay MCP de Cloudflare instalado en estas sesiones (a diferencia de
GitHub/Supabase/Vercel, que sí tienen conector), pero **`wrangler` (el CLI
oficial de Cloudflare) ya está instalado y autenticado por OAuth** con la
cuenta `gina.proanio76@gmail.com` — mismo principio que `gh` con GitHub, no
hace falta pedirle a Gina ninguna llave de API. Confirmado con
`wrangler whoami` (token con scopes de R2, D1, Workers, etc.) y usado en
vivo para subir y verificar archivos reales en `sorsabsa-expedientes`.

Comandos que sí funcionan (probados, no supuestos):

```bash
wrangler r2 bucket list                    # lista los cubos de la cuenta
wrangler r2 bucket info <bucket>           # object_count/bucket_size — OJO: estas dos
                                            # cifras se actualizan con RETRASO, no en vivo;
                                            # no usarlas para confirmar que una subida
                                            # funcionó, usar `object get` para eso.
wrangler r2 object put <bucket>/<key> --file=<ruta> --content-type=<mime> --remote
wrangler r2 object get <bucket>/<key> --file=<ruta-destino> --remote
wrangler r2 object delete <bucket>/<key> --remote
```

> ### 🔴 `--remote` NO ES OPCIONAL, y olvidarlo FALLA EN SILENCIO — 29-ago-2026
>
> Los ejemplos de arriba ya lo llevaban, pero no decían qué pasa al omitirlo, y
> eso es lo peligroso:
>
> ```
> $ wrangler r2 object put iot-expedientes/miraflores/texto/README.md --file texto/README.md
> Use --remote if you want to access the remote instance.
> Creating object "miraflores/texto/README.md" in bucket "iot-expedientes".
> Upload complete.          ← MENTIRA: no salió nada de la máquina
> ```
>
> **Sin `--remote`, wrangler escribe en un cubo LOCAL simulado (Miniflare) y
> responde `Upload complete` igual.** El aviso va en la primera línea, se pierde
> entre la salida, y el mensaje de éxito es idéntico al de una subida real.
>
> **Cómo se comprueba que algo se subió de verdad** — no con `bucket_info`, que
> se actualiza con retraso y marcaba `0 B` con objetos ya dentro:
>
> ```bash
> wrangler r2 object get <bucket>/<key> --remote --pipe | head -3
> ```
>
> Si devuelve el contenido, está en R2. Si no, no está. Y un `get` **sin**
> `--remote` tampoco sirve como prueba: lee del cubo local y devuelve
> exactamente lo mismo que acabas de escribir ahí.
>
> Se descubrió respaldando el expediente Miraflores. De no haberlo verificado,
> se habría reportado un respaldo que no existía — el mismo patrón de fallo
> silencioso que `AUDITORIA-CONVERTIDOR.md` 🔴-3 documenta en el Convertidor.

**Límite real, no cosmético:** `wrangler r2 object` NO tiene subcomando
`list` (solo `get`/`put`/`delete`, confirmado con `--help`) — para saber
qué claves existen dentro de un cubo hay que conocerlas de antes (por
convención de ruta) o llevar un índice aparte; no hay forma de "explorar"
el cubo a ciegas con wrangler solo. Si hace falta listado real, la
alternativa es boto3 (S3-compatible, como usa `legaltech/scraper/r2.py`)
con credenciales de token de API — eso sí soporta `list_objects_v2`.

#### Lo que wrangler NO puede hacer: crear el token que necesita un contenedor

Distinguir dos cosas que se confunden fácil (Gina, 15-ago-2026: *"para mí
ya hay un r2, ¿me estás pidiendo otro?"* — no, no era otro cubo):

| | Qué es | Quién lo puede crear |
|---|---|---|
| **Cubo** (`sorsabsa-expedientes`) | Dónde viven los objetos | `wrangler r2 bucket create` ✅ |
| **Token de API S3** (`R2_ACCESS_KEY_ID` + `R2_SECRET_ACCESS_KEY`) | La credencial para leer/escribir **desde un servidor** | **Solo el panel de Cloudflare** ❌ |

El OAuth de `wrangler` sirve para que una sesión opere el cubo, pero **no
se puede convertir en la credencial que un contenedor necesita en runtime**,
y `wrangler` no tiene comando para emitirla (el scope del token OAuth no
incluye crear tokens de API). Un servicio en Railway tiene solo dos caminos:

1. **Token de API S3** con alcance a UN cubo — se crea a mano una vez, en
   *R2 → Manage API tokens*, y se guarda en las variables del servicio con
   los nombres ya estándar del ecosistema: `R2_ACCOUNT_ID`,
   `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET`.
2. **Un Worker con binding de R2** delante del cubo (el Worker no necesita
   token: Cloudflare le da acceso por `[[r2_buckets]]`). Se puede desplegar
   desde la sesión —el OAuth sí tiene `workers (write)`—, pero agrega un
   componente que mantener y necesita su propio secreto de servicio.

Por defecto, la opción 1: menos piezas.

#### Regla dura: un token por producto — no se comparten

**Cada producto usa su propia credencial de R2, con alcance a su propio
cubo.** No se reutiliza el token de otro producto "porque ya existe".

Nace de un error concreto (15-ago-2026): se propuso que SorsabsaForensic
usara el token de R2 de CondoManager. Gina lo paró: *"no tienes por qué
tocar ni mezclar productos, mañana un producto se da de baja y jodes otro,
ni siquiera el negocio de informática forense tiene algo que ver con
condomanager ni con justired"*. Tiene razón y es exactamente lo que
`PLAN-DESOLDADO.md` existe para eliminar: rotar esa credencial o dar de
baja CondoManager habría tumbado el peritaje, sin ninguna relación de
negocio entre los dos.

**Lo único que se comparte entre productos son los transversales**, y son
estos, no otros: `auth-sorsabsa`, `pagos-sorsabsa`,
`notificaciones-sorsabsa`, `geo-sorsabsa` y el `Convertidor`. Todo lo
demás —cubos, bases, credenciales, dominios— es de un solo producto.

Cubos reales en la cuenta (`wrangler r2 bucket list`, 15-ago-2026):
`condomanager-inmuebles`, `justired-registros-oficiales`,
`sorsabsa-expedientes`.

### API tokens de R2 activos — ✅ dados por Gina 08-ago-2026

Esto es la vía alternativa (boto3/S3, para servicios como
`legaltech/scraper/r2.py` que corren fuera de una sesión de Claude Code,
en Railway) — no la única vía, ver arriba. Vistos directo en el dashboard
de Cloudflare (a mano, no con wrangler):

| Token | Aplicado a | Permiso | Emitido | Estado |
|---|---|---|---|---|
| `sorsabsaforensic-railway` | `sorsabsa-expedientes` | Object Read & Write | 15-ago-2026 | Active |
| `condomanager-vercel` | `condomanager-inmuebles` | Object Read & Write | 08-ago-2026 | Active |
| `R2 Account Token` | `justired-registros-oficiales` | Object Read & Write | 31-jul-2026 | Active |

✅ El segundo coincide exacto con el default de código:
`legaltech/scraper/r2.py:89` — `os.getenv("R2_BUCKET", "justired-registros-oficiales")`.
No es el mismo bucket que `justired-legal-documents` de la tabla de Supabase
Storage del §4 (ese es el cascarón vacío sin usar); son dos cubos distintos,
uno por plataforma.

Tres tokens activos, uno por consumidor real (SorsabsaForensic, CondoManager,
JustiRed) — ninguno de más pagando sin uso, al menos en R2. DomusCRM no tiene
token todavía porque no ha migrado (arriba).

**Corrección 16-ago-2026:** esta tabla decía "solo dos tokens" y listaba dos.
Gina mostró la pantalla real de Cloudflare y hay **tres**: faltaba
`sorsabsaforensic-railway`, emitido el 15-ago-2026 sobre `sorsabsa-expedientes`
— el mismo día en que se decidió que SorsabsaForensic NO usara el token de
CondoManager (la regla de arriba). O sea: la regla se aplicó y el token se
emitió, pero el registro se quedó sin actualizar. `wrangler` no sirve para
detectarlo: puede listar cubos, no tokens.

**Convertidor no tiene cubo ni token en R2** (verificado el 16-ago-2026 con
`wrangler r2 bucket list` y contra la pantalla de tokens): los cubos son
`sorsabsa-expedientes`, `condomanager-inmuebles` y
`justired-registros-oficiales`, y nada más. Hoy no lo necesita —convierte en
memoria y no guarda nada—, pero sí lo necesita el alojamiento que se está
evaluando: ver [`ALMACENAMIENTO-COSTOS.md`](ALMACENAMIENTO-COSTOS.md).

**Conclusión:** R2 no es "un plan futuro sin empezar" — tres de cinco flujos
ya corren ahí. Lo que falta es DomusCRM (el de mayor volumen esperado, ~3000
usuarios subiendo fotos de lotes — objetivo del §7) y los dos cubos de
CondoManager que quedaron atrás.

### Token de GitHub Actions — acceso de lectura para este asistente

Dado por Gina el 08-ago-2026 para que las sesiones de Claude Code puedan
consultar corridas de CI/CD (`gh run list`, `gh run view`) sin pedírselo a
ella cada vez — así se verificó en vivo, por ejemplo, que `qa_sorsabsa`
corre cada ~2h como está diseñado (arriba, tabla de servicios compartidos).

| Dato | Valor |
|---|---|
| Nombre | `token-IA-acciones` |
| Tipo | Personal Access Token de grano fino (`gh auth login --with-token`) |
| Alcance | **Actions: Read-only**, habilitado para **todos los repositorios** de la cuenta `ginaproanio` |
| Emitido | 08-ago-2026 |
| Expira | 07-sep-2026 |

**El valor del token NO se guarda en ningún archivo de ningún repo** —vive
solo en la sesión donde `gh auth login` lo consumió (config local de `gh`
CLI, fuera de git). Este documento registra que existe y su alcance, no el
secreto. Al expirar (07-sep-2026) hay que pedirle uno nuevo a Gina si
todavía hace falta consultar Actions desde una sesión.

### Herramientas de una sesión: qué se puede ejecutar y por dónde — verificado 19-ago-2026

Gina, 19-ago-2026: *"cuando me dijiste, encontré por dónde ejecutar los SQL; por
favor especifícalo en arquitectura, ahí deberían estar todas las herramientas que
usamos y cuándo las usamos"*.

Escrito porque **se perdió tiempo por no saberlo**: durante semanas ella pegó a
mano cada migración en el editor SQL de Supabase, con el ida y vuelta que eso
implica, mientras la sesión sí podía aplicarlas. Nadie estaba equivocado; nadie
lo había comprobado.

| Herramienta | Para qué | ¿La sesión puede? | Cómo |
|---|---|---|---|
| **MCP de Supabase** | Consultar y **aplicar SQL/DDL** en el proyecto central | ✅ Sí | `execute_sql` (consultas y DDL) · `apply_migration` (DDL con registro de versión) · `list_tables`, `list_migrations`, `get_advisors` |
| **CLI de Supabase** (`supabase`) | Desplegar Edge Functions | ✅ Sí | `supabase functions deploy <nombre> --project-ref <ref>` — **no** typechequea: pasar `deno check` antes |
| **`gh` CLI** | Leer corridas de CI | ✅ Solo lectura | `gh run list`, `gh run view --log` |
| **`gh` CLI** | **Disparar** un workflow | ❌ **No** | 403. El token es *Actions: Read-only* (arriba). Lo lanza Gina: Actions → workflow → *Run workflow* |
| **`wrangler`** | Cloudflare R2 | ✅ Sí, ya autenticado | Ver §4, "Cómo conectarse a Cloudflare/R2" |
| **`railway`** | Contenedores y binarios | ✅ Sí | Ver §2, plano de proceso |
| **Correr scripts del repo** (scraper, reparaciones) | Procesar, reparar, medir | ❌ **No en local** | Gina entrega la máquina: **todo va a la nube**. Un script que hay que correr necesita su modo en un workflow, o no existe |

**Dos reglas que nacen de defectos reales:**

1. **Un script sin modo en un workflow es un script que nadie puede ejecutar.**
   `reparar_inventario.py` vivió dos días en el repo sin que ningún modo lo
   llamara —y encima roto—, igual que `Inventario.marcar_adquirido()`, que
   existió meses sin que nadie la invocara. Si se escribe una reparación, se
   escribe su modo en el mismo commit.
2. **Aplicar DDL desde la sesión no exime de dejar el archivo de migración.**
   El SQL se guarda siempre en `supabase/migrations/` con su fecha y su porqué;
   aplicarlo es un paso aparte. La base ejecuta, el repo explica.

**Desfase conocido:** el historial de migraciones de Supabase
(`list_migrations`) se detiene el 16-ago-2026, porque desde entonces todo se
aplicó a mano por el editor SQL. Los archivos del repo son la verdad; ese
historial no. **No correr `supabase db push`** contra el proyecto sin resolver
antes ese desfase: intentaría reaplicar migraciones ya aplicadas.

Al 30-dic-2026 (`supabase migration list --linked`): 113 registradas, la última
`20261225222523`, y 72 archivos del repo sin registro aunque varios están
aplicados. Cómo se aplica hoy: archivo por archivo, en orden, con
`npx supabase db query --linked -f` y el archivo envuelto en `begin;` …
`commit;` (si algo falla, no queda nada a medias). Después, las pruebas de
`supabase/pruebas`, cada una entre `begin;` y `rollback;`.

---

## 4-ter. El cobro y el portero — ✅ verificado en vivo 22-ago-2026

Esta sección existe porque **nada de lo de abajo estaba escrito**, y averiguarlo
costó dos días de sesión. Cada punto se derivó contra el sistema real; ninguno
es deducible leyendo el código.

### PayPhone: los cinco hechos que cuestan días si no están escritos

1. **El `storeId` NO es el "Identificador" de la aplicación.** La consola de
   PayPhone muestra *Identificador*, *Id Cliente*, *Clave secreta*,
   *Contraseña de codificación* y *Token para \<RUC\>*. Ninguno de esos es el
   `storeId`: es un GUID aparte, el de la **tienda**. El de SORSABSA es
   `d6856129-d615-4a9c-9ec6-7a9ab7ae05ad`. Con el Identificador (que además es
   un GUID de .NET en base64, y decodificarlo tienta) PayPhone responde
   `404 "The associate store does not exist"`. **CondoManager tiene el suyo**
   — Capa 2, tabla `comercios`.
2. **PayPhone valida la credencial ANTES que el cuerpo.** Un token inválido da
   401 con cuerpo vacío, con cuerpo bien formado y sin cabecera `Authorization`.
   Sobre eso está construido `/api/salud-pasarela`: manda `{}` y mira si la
   respuesta es 401 — comprueba la credencial **sin crear ningún cobro**.
3. **El enlace de pago exige `Referer`; el cobro exige, además, el dominio
   autorizado.** Pegar el `payUrl` en la barra del navegador da *"No
   autorizado — intenta la compra de nuevo desde la página de origen"*. Con
   cualquier `Referer` la página **carga**. El 22-ago se probó con
   `condomanager.vip` y `justired.com`, que no estaban en la lista. La página
   cargó, y aquí se escribió que la lista de «Dominios autorizados» no
   restringía. **Era falso** (corregido el 30-dic-2026): la página carga, pero
   la transacción **no se crea** si el dominio desde donde se abre el botón no
   está autorizado en la app del comercio (hecho 5). Que la página cargue no
   prueba nada: la prueba es un cobro aprobado. Corolario: no se puede probar
   un cobro pegando el enlace; hay que entrar desde el producto.
4. **De los dos ambientes de PayPhone, el código solo habla con producción.**
   `PAYPHONE_API_BASE` (nuevo, 21-ago-2026) permite apuntar a otro; sin la
   variable, produce el mismo comportamiento de siempre. Un token de una app en
   **Prueba** contra producción da 401 — fue la causa raíz del cobro caído.
   **30-dic-2026: no se reprodujo.** El token de la app «PUNTA BLANCA» (comité
   46, app en **Prueba**) contra producción, con cuerpo vacío, dio **400**: la
   credencial pasó y faltaba el cuerpo. No se creó ningún cobro. Con app en
   Prueba, PayPhone exige además al menos un **probador** invitado.
5. **Cada app de PayPhone debe autorizar el dominio del producto que cobra.**
   Fue la causa del cobro caído en agosto de 2026: unos 15 días sin resolverlo,
   y el proyecto quedó parado. Volvió a pasar el 30-dic-2026 y se resolvió en
   una hora. La app «PUNTA BLANCA» del comité 46 solo autorizaba
   `https://puntablancaecuador.com/`, porque se creó para la tienda en
   WordPress. El botón se abre desde `https://www.condomanager.vip`.
   - **Síntoma exacto, para reconocerlo:**
     - `Prepare` responde bien: la fila del pago existe con su
       `clientTransactionId`.
     - La página de PayPhone carga y la persona llega a pagar.
     - PayPhone la devuelve a la `responseUrl` **sin `id` ni
       `clientTransactionId`**.
     - `GET /api/Sale/client/{clientTransactionId}` responde `404`,
       `errorCode 20`, *«La transacción no existe»*.
     - No se cobra nada.
     - Ser probadora no lo arregla: el intento de las 19:18 del 30-dic, ya
       como probadora, falló igual.
   - **Arreglo:** en PayPhone Developer → la app → Configuración → *Dominio
     web*, agregar `https://www.condomanager.vip/` y `https://condomanager.vip/`
     sin quitar los que ya estaban, y Guardar. Con la barra final funcionó.
   - **Verificado el 30-dic-2026 a las 19:35:** primer cobro aprobado de un
     comité, transacción 95382017 por $1,00. Coinciden las tres partes:
     - PayPhone: `statusCode 3`, *Approved*.
     - El motor: `APROBADO`.
     - CondoManager: la deuda quedó pagada, se emitió el recibo y se entregó el
       correo al propietario. La campana avisó al propietario y al
       administrador.

#### Lo que pide la consola de PayPhone, campo por campo (para cada comercio nuevo)

| En la app de PayPhone Developer | Qué es | Qué se pone |
|---|---|---|
| *Token* (aparece como «Token para» y el RUC) | la credencial de la app | va a la bóveda (`pagos.comercios`, cifrado) desde *Medios de pago* del producto |
| ID de la **tienda** (un GUID) | el `storeId` | también a la bóveda. **No** es el *Identificador* de la app (hecho 1) |
| *Tipo de aplicación* | | **Web** (botón de pago por redirección) |
| *Dominio web* (dominios autorizados) | desde dónde se abre el botón | el del producto que cobra. CondoManager: `https://www.condomanager.vip/` y `https://condomanager.vip/`. Otro producto, su propio dominio, el mismo día que empiece a cobrar |
| *Url de respuesta* | adónde vuelve la persona si el cobro no trae la suya | no se toca: el motor manda en cada cobro la `responseUrl` del producto, y PayPhone usa esa. Verificado el 30-dic: la app tenía la de WordPress y volvió a CondoManager |
| Modo **Prueba** | solo pagan los **probadores** invitados en la consola (*Probadores*, por número de teléfono; llega una invitación por correo). **No se mueve dinero:** las transacciones se aprueban sin pasar por el banco ([PayPhone, configuración de ambiente](https://docs.payphone.app/configuracion-de-ambiente-y-credenciales), leído el 31-dic-2026). En **Producción** sí, y cada prueba con tarjeta real es un cobro real | invitar al probador antes de probar; los pagos de prueba se ven en *Probadores → Transacciones* |
| *Plataforma* | la app «PUNTA BLANCA» dice WordPress | no impidió el cobro |

Diagnóstico sin ver credenciales: desde el contenedor del motor (`railway ssh
--service pagos-sorsabsa`), un script lee el token del comercio en la bóveda y
consulta `GET /api/Sale/client/{clientTransactionId}`, imprimiendo solo
`statusCode`, `transactionStatus`, `transactionId` y `amount`.

### Railway: las variables selladas no se leen, ni desde la sesión

`PAYPHONE_TOKEN`, `PAYPHONE_STORE_ID`, `COMERCIOS_MASTER_KEY` y
`PAGOS_API_KEY_DOMUSCRM` estaban **selladas** (22-ago; desde el 30-dic la llave
de la bóveda es nueva y sin sellar, y la de DomusCRM ya no existe — ver la nota
de abajo). `railway variables` devuelve el
literal `[SENSITIVE]` (11 caracteres, idéntico en las cuatro — parece un
placeholder y no lo es), y **`railway run` tampoco las inyecta**: un script
local recibe la máscara, no el valor. Solo el contenedor desplegado las ve. Se
pueden **escribir** (`railway variables --set`), no leer.

`DATABASE_URL` y `PAGOS_API_KEY` **no** están selladas y sí llegan a
`railway run` — por eso los diagnósticos contra la base funcionan así.

> **⚠️ 30-dic-2026 — la máscara quedó escrita como valor en tres variables.**
> Al levantar los servicios el 25-dic, `COMERCIOS_MASTER_KEY` y
> `PAGOS_API_KEY_DOMUSCRM` (pagos) y `NOTIFICACIONES_API_KEY` (notificaciones)
> quedaron con el texto literal `[SENSITIVE]` **dentro del contenedor**: se
> copió la máscara, no el valor. `PAYPHONE_TOKEN` y `PAYPHONE_STORE_ID` se
> salvaron (`/api/salud-pasarela` = ok).
> - **Síntoma:** «Error al guardar credenciales de PayPhone» en Medios de Pago
>   del comité 46. Registro de pagos: *«COMERCIOS_MASTER_KEY debe ser
>   exactamente 32 bytes en base64»*. La bóveda (`pagos.comercios`) no pudo
>   guardar ninguna credencial desde el 25-dic (0 filas, también en el respaldo).
> - **Hueco de seguridad:** `lib/auth.js` de pagos y de notificaciones aceptan
>   una clave por igualdad de texto, así que `Authorization: Bearer [SENSITIVE]`
>   entraba como producto válido. Comprobado en vivo: pagos 200 y notificaciones
>   400 (pasó la puerta, faltaban datos), contra 401 con una clave inventada.
>   Riesgo: extender suscripciones, registrar un PayPhone ajeno en un comité,
>   enviar avisos falsos a la campana. No había credenciales en la bóveda, así
>   que lo segundo no llegó a pasar.
> - **Arreglo (aprobado por Gina, 30-dic):** borradas las dos claves con máscara;
>   `COMERCIOS_MASTER_KEY` nueva, al azar, de 32 bytes (creada sin mostrarse; no
>   está sellada, se ve en el panel de Railway); `railway redeploy` de los dos
>   servicios (mismo código, no `railway up`). Verificado: `[SENSITIVE]` → 401 en
>   ambos; la clave de CondoManager → 200 en pagos y pasa la puerta de
>   notificaciones (`NOTIFICACIONES_API_KEY_CONDOMANAGER`); llave = 32 bytes.
> - **Pendiente:** DomusCRM ya no tiene clave para pagos (ningún producto tiene
>   `clave_hash` en `pagos.productos`): darle una nueva por la tabla, nunca
>   reponer la variable. JustiRed usaba la `NOTIFICACIONES_API_KEY` histórica.
>   Propuesto: que `auth.js` ignore la máscara y las claves cortas, y que
>   `salud-pasarela` informe si la bóveda puede cifrar, para que `qa_sorsabsa`
>   lo vea.
> - **Regla:** nunca copiar valores desde `railway variables`; para saber qué ve
>   el servicio, medir **dentro** del contenedor con `railway ssh` (largo y
>   formato, nunca el valor).

> Nota de shell: `railway run bash -c 'psql "$DATABASE_URL" -f archivo.sql'`
> falla en Git Bash — psql ignora el `-f` al cruzar el puente MSYS. Con
> redirección (`< archivo.sql`) funciona.

### Un cobro fallido ya deja rastro — antes se evaporaba

Hasta el 21-ago-2026, `api/iniciar.js` llamaba a PayPhone **antes** de insertar
la fila: si la pasarela fallaba, el intento no existía en ninguna parte salvo
los logs del contenedor. `pagos.pagos` informaba **0 filas** mientras el
ecosistema entero llevaba semanas sin poder cobrar. Hoy el intento se registra
primero y, si la pasarela lo rechaza, queda **`FALLIDO`** con el motivo textual
— estado nuevo, distinto de `RECHAZADO` (que significa "PayPhone evaluó el pago
y lo declinó"; mezclarlos haría que la tasa de rechazo culpara a las tarjetas
de los clientes de un error de configuración propio).

Y el monitor que faltaba: los dos únicos checks de `qa_sorsabsa` que tocaban
pagos comprobaban que la puerta **rechazara** sin clave — y siguieron en verde
todas esas semanas, porque no hay cobro que se pueda intentar sin credencial.
Su mitad positiva ya existe: *"Pagos · la caja PUEDE cobrar"*.

### Quién cobra a quién — modelo fijado por Gina, 22-ago-2026

| Producto | Capa 1 (SORSABSA cobra) | Capa 2 (la entidad cobra a SUS clientes) |
|---|---|---|
| CondoManager | por condominio | condominio → residente (alícuotas) |
| DomusCRM | por inmobiliaria | inmobiliaria → sus clientes (publicaciones) |
| Convertidor | sí | — |
| JustiRed | sí | — |
| Forensic | sí | — |

**Estado real:** Capa 1 verificada viva el 22-ago-2026 (credencial, `storeId` y
creación del botón). **Capa 2 no existe todavía en datos**: `pagos.comercios`
está vacía, así que ningún condominio ni inmobiliaria puede cobrar aún.
**DomusCRM y Forensic no tienen código de cobro** — no es un problema de
credenciales.

### El portero: `/auth/login` es un pasillo, no una pantalla

**Esto costó una ronda entera de trabajo en el lugar equivocado.**

`auth-sorsabsa/src/app/auth/login/page.tsx` **se redirige sola al cargar**
(`void handleContinue()` en su `useEffect`): solo inicia la federación OIDC
contra identity. El usuario no la ve el tiempo suficiente para pulsar nada —
cualquier enlace o botón que se le añada parpadea y desaparece.

**La única pantalla de acceso que el usuario ve de verdad es
`/oauth/consent`**: ahí escribe correo y contraseña. Toda intervención de UI
sobre el acceso va ahí. Es donde ya vivía "¿Olvidaste tu contraseña?" y donde
se añadió, el 22-ago-2026, **"Crear cuenta"** — que no existía en **ninguna**
pantalla del ecosistema pese a que `/auth/register` estaba escrito desde
siempre. Un visitante sin cuenta llegaba desde cualquier producto, veía un
formulario de acceso y no tenía salida: podía recuperar una contraseña que
nunca creó, pero no crear la cuenta. Lo destapó el Convertidor
("Suscribirse por $9" → login → callejón), pero el hueco era del portero.

Al saltar a identity **solo sobrevive `authorization_id`**; ningún otro
parámetro cruza. La marca ya viajaba por `sessionStorage`
(`sorsabsa_pending_app`) y desde el 22-ago-2026 el destino también
(`sorsabsa_pending_next`), para que quien se registre desde una compra vuelva a
esa compra y no a la pantalla por defecto del producto.

**Onboarding por producto:** `/auth/register` decide solo — las apps con
`registerUrl` en `lib/apps.ts` (hoy `domuscrm` y `condomanager`) van a SU
onboarding; las demás (`convertidor`, `justired`, `agente24siete`) usan el
formulario genérico del portero. Es dato, no rama de código.

### El circuito completo, cerrado el 22-ago-2026 ✅

`Prepare → pago → Confirm → suscripción acreditada`, verificado con un pago
real de $9 del Convertidor: `APROBADO`, `transaction_id 90384096`, y
`suscripciones.ultimo_pago_id` apuntando a ese pago. **Es el primer cobro
confirmado del ecosistema.**

Lo que faltaba no era la pasarela sino el último eslabón del producto:
`/pagos/callback` del Convertidor leía un solo parámetro —`?status=success`,
que ponemos NOSOTROS en el `responseUrl`— y anunciaba "¡Pago confirmado!"
**porque la URL lo decía**. PayPhone devuelve `id` y `clientTransactionId` en
esa redirección y la página los ignoraba los dos; nada en todo el repo llamaba
nunca a confirmar. Consecuencia verificada en la base antes de arreglarlo: dos
pagos de $9 con su botón creado, los dos en `PENDIENTE`, sin acreditar — y
PayPhone reversa el cobro si no se confirma en ~5 min. **El cliente pagaba,
veía el mensaje de éxito y se quedaba sin nada: peor que no cobrar.** Al
integrar un producto nuevo, ese es el paso que hay que comprobar primero.

### El catálogo de productos ✅ y lo que sigue pendiente

`pagos.productos` existe desde el 22-ago-2026 (`producto`, `clave_hash`,
`callback_url`, `callback_vencimiento_url`, `activo`): **dar de alta un
producto es un INSERT**, ya no editar el motor financiero. Absorbió el mapa
`CALLBACKS_POR_PRODUCTO` que estaba escrito a mano en `api/confirmar.js`.
Junto con él llegaron `avisos_vencimiento`, `/api/avisar-vencimientos` y su
cron diario en GitHub Actions.

**Las claves NO se migraron y es deliberado:** las "Sensitive" de Vercel y las
selladas de Railway no se pueden releer (`PAGOS_API_KEY_DOMUSCRM` es una), así
que moverlas a ciegas cortaría en producción al producto que las usa.
`lib/auth.js` acepta las dos fuentes; un producto **nuevo** ya no obliga a
tocar código.

**El aviso de «pago aprobado» llega DENTRO de la confirmación** (25-dic-2026,
leído en `pagos-sorsabsa/api/confirmar.js`). Cuando un producto llama a
`/api/confirmar` y el pago se aprueba en esa llamada, pagos-sorsabsa avisa al
`callback_url` del producto y **después** le responde: el producto recibe su
propio aviso mientras espera la respuesta. Se suma el aviso directo de PayPhone,
si está configurado. **Regla para todo producto que cobre con pagos-sorsabsa:**
la aprobación se aplica en la base del producto con el pago bloqueado, y el
estado cambia solo si hace falta. El comprobante, los avisos y lo que se
acredite salen solo de la llamada que lo cambió, nunca de lo que se leyó antes
de llamar.

**Un error no es un rechazo.** `/api/confirmar` contesta 200 también cuando
falla (para que PayPhone no reintente sin fin) y lo dice en el campo `error`.
El producto **no** debe leer esa respuesta como rechazo: deja el pago como
estaba y le dice al cliente que todavía no se pudo confirmar. Rechazar solo
cuando la respuesta trae `aprobado: false` sin `error`.

- Lo cumple: CondoManager (Recaudación), desde el 25-dic-2026
  (`confirmar_pago_tarjeta`, migración `20261226210000`; antes duplicaba avisos
  y comprobantes). Un `error` es `ConfirmacionPendiente` (`0e8ae6e`); antes lo
  tomaba como rechazo.
- Lo cumple: pagos-sorsabsa mismo, desde el 25-dic-2026 (`05edb11`). El pago
  pasa a aprobado solo si no lo estaba, y en la misma transacción se extiende
  la suscripción; solo esa llamada avisa al producto. Prueba: `npm test` (con
  el código anterior fallan 4 de 5).
- Sin revisar: agente24siete (`api/portal/webhook-recarga.js`, archivado) y el
  Convertidor.

La lista completa de lo que queda —el receptor del aviso de vencimiento, la
Capa 2 sin comercios, DomusCRM y Forensic sin cobro, las suscripciones
huérfanas— vive en [`PENDIENTES-ECOSISTEMA.md`](PENDIENTES-ECOSISTEMA.md) §24.

- **`pagos-sorsabsa` no despliega desde GitHub.** Entre sus variables no hay
  ninguna `RAILWAY_GIT_*`, que es lo que Railway inyecta cuando el servicio
  está conectado a un repo: hoy se despliega subiendo la carpeta con
  `railway up` desde la máquina. Conectarlo al repo es pendiente.

---

## 4-quater. Mapa de repos y el grafo — ✅ levantado 22-ago-2026

Esta sección existe porque **cada sesión volvía a descubrir lo mismo**: que
DomusCRM vive en una carpeta llamada `crm_inmobiliario`, que el Convertidor
está en `master` y no en `main`, que el grafo usa `links` y no `edges`. Nada de
eso estaba escrito, así que cada vez se investigaba de nuevo — con el costo de
tokens que eso tiene. **Si algo de aquí hay que averiguarlo otra vez, es que
esta tabla está incompleta: se corrige aquí, no se re-investiga.**

### Producto ↔ carpeta ↔ repo ↔ rama

El nombre de la carpeta local, el del repo en GitHub y el del producto **no
coinciden** en tres casos. Verificado con `git remote` el 22-ago-2026.

| Producto | Carpeta local | Repo GitHub | Rama |
|---|---|---|---|
| CondoManager | `c:\condomanager` | `ginaproanio/condomanager` | `main` |
| **DomusCRM** | **`c:\crm_inmobiliario`** ⚠️ | `ginaproanio/domuscrm` | `main` |
| **JustiRed** | **`c:\legaltech`** ⚠️ | `ginaproanio/legaltech` | `main` |
| Agente24Siete | `c:\agente24siete` | `ginaproanio/agente24siete` | `main` |
| **Convertidor** | `c:\convertidor` (app en `frontend/`) | `ginaproanio/convertidor` | **`master`** ⚠️ |
| Portero (SSO) | `c:\auth-sorsabsa` | `ginaproanio/auth-sorsabsa` | `main` |
| Pagos | `c:\pagos-sorsabsa` | `ginaproanio/pagos-sorsabsa` | `main` |
| Notificaciones | `c:\notificaciones-sorsabsa` | `ginaproanio/notificaciones-sorsabsa` | `main` |
| Design system | `c:\diseno-sorsabsa` | `ginaproanio/diseno-sorsabsa` | `main` |
| QA | `c:\qa_sorsabsa` | `ginaproanio/qa_sorsabsa` | `main` |
| Geo | `c:\geo-sorsabsa` | `ginaproanio/geo-sorsabsa` | `main` |

> **DomusCRM tiene su app en el subdirectorio `webs/`** — su `package.json`,
> su grafo y sus builds viven ahí, no en la raíz del repo.

#### Dónde vive el grafo de cada repo, y qué lo regenera

**Esta tabla existe porque su ausencia costó dos hallazgos falsos el
23-ago-2026.** El check de conformidad informó *"Convertidor: SIN GRAFO,
fuera del grafo de conocimiento"* — mentira: el Convertidor tiene grafo, en
`frontend/`, y el check miraba la raíz. Y el workflow de modales clonó
`crm_inmobiliario`, que en GitHub no existe. Los dos datos estaban a mano; lo
que faltaba era que estuvieran **acá**, en un solo sitio, en vez de repetidos
a mano en cada herramienta.

Verificado en disco el 23-ago-2026, no supuesto:

| Repo | Grafo vigente | ¿Quién lo regenera? |
|---|---|---|
| `condomanager` | `graphify-out/graph.json` | `graphify.yml` |
| `domuscrm` | **`webs/graphify-out/graph.json`** ⚠️ | `graphify.yml` |
| `legaltech` | `graphify-out/graph.json` | `graphify.yml` |
| `agente24siete` | `graphify-out/graph.json` | `graphify.yml` |
| `auth-sorsabsa` | `graphify-out/graph.json` | `graphify.yml` |
| `convertidor` | **`frontend/graphify-out/graph.json`** ⚠️ | **NINGUNO** 🔴 |
| `pagos-sorsabsa` | `graphify-out/graph.json` | `graphify.yml` |
| `notificaciones-sorsabsa` | `graphify-out/graph.json` | `graphify.yml` |
| `qa_sorsabsa` | `graphify-out/graph.json` | `graphify.yml` |
| `diseno-sorsabsa` | `graphify-out/graph.json` | `graphify.yml` |
| `geo-sorsabsa` | **no tiene** | — |

**Los dos únicos casos que hay que recordar** son los marcados: el grafo de
DomusCRM cuelga de `webs/` y el del Convertidor de `frontend/`, porque ahí
viven sus apps. Cualquier herramienta que busque `graphify-out/graph.json` en
la raíz de esos dos **no encuentra nada y concluye que están fuera del grafo**.

🔴 **El Convertidor no tiene workflow de graphify.** Su grafo existe pero
nadie lo reconstruye: la última corrida de Actions en ese repo es de julio.
O sea que está en el grafo con el código de julio, que es peor que no estar,
porque parece cubierto. Pendiente en `PENDIENTES-ECOSISTEMA.md` §29.2.

**`geo-sorsabsa` no tiene grafo** y tampoco lo necesita hoy: es una librería
de mapas sin pantallas propias (1 solo `.tsx` en todo el repo).

> **Estos datos NO se copian a mano en cada herramienta.** Viven en
> `diseno-sorsabsa/src/scripts/ecosistema.mjs`, que es la única lista, y una
> prueba (`ecosistema.test.mjs`) compara esa lista contra la tabla "Carpeta
> local / Repo GitHub" de arriba y **falla si divergen**. Si se agrega un
> producto acá y no allá, salta.

> **`diseno-sorsabsa` tiene un hook de pre-push** que bloquea el push si
> cambiaste `src/` o `package.json` sin subir la versión: los consumidores lo
> instalan por tag (`github:ginaproanio/diseno-sorsabsa#v0.1.x`) y sin bump
> **nunca verían el cambio**. Flujo: `npm version patch` y luego
> `git push --follow-tags`.

### Cómo se REGISTRA alguien en un producto — la regla, para no volver a buscarla

**Esta sección existe porque no existía.** Cada vez que hizo falta saber cómo
funciona el registro hubo que ir a leer el código de CondoManager, y esa
pregunta se repitió tantas veces que Gina la marcó: *"esta misma pregunta haces
100 veces"*. La respuesta vive acá desde el 23-ago-2026.

**La cuenta SIEMPRE nace en identity** (`sorsabsa-identity`,
`gyqgorgfstffbgazhbnb`). Nunca en el proyecto de un producto. Es lo que hace que
la misma cuenta sirva para los seis productos.

**Lo que cambia es QUIÉN muestra el formulario:**

| | quién registra | cómo |
|---|---|---|
| Producto **con** onboarding propio | el producto | declara `registerUrl` en `auth-sorsabsa/src/lib/apps.ts` y el portero **se aparta** |
| Producto **sin** onboarding propio | el portero | su formulario genérico `/auth/register` (nombre, apellido, correo, contraseña) |

Lo dice el propio portero en `auth/register/page.tsx`: *"el registro real del
producto (crea la empresa/condominio, no solo la cuenta) vive en el producto;
este formulario genérico queda solo para apps sin onboarding propio"*.

**Quién lo declara hoy (verificado 23-ago-2026):**

| producto | `registerUrl` |
|---|---|
| DomusCRM | `https://domuscrm.app/register` |
| CondoManager | `https://www.condomanager.vip/register` |
| JustiRed · agente24siete · Convertidor · IoT | **no lo declaran** |

> ⚠️ **Un producto que tiene su propio formulario y NO declara `registerUrl`
> termina con DOS registros para un mismo acto**: el suyo y el genérico del
> portero, pidiendo el nombre dos veces. Le pasó a JustiRed el 23-ago-2026.

#### El patrón, cuando el producto registra

Referencia real: `condomanager/app/api/registro-admin/route.ts`.

1. **`identity.auth.admin.createUser({ email, password, email_confirm: false })`**
   — la cuenta nace en identity, con la `service_role` **de ese proyecto**.
2. **`identity.auth.admin.generateLink({ type: 'signup' })`** — la API
   administrativa **NO manda el correo de confirmación sola**, a diferencia del
   `signUp()` público. Sin este paso la cuenta queda bloqueada para siempre
   (*"Email not confirmed"*, sin forma de reenviarlo desde ninguna pantalla).
3. **Las filas del producto** (condominio y perfil; abogado o cliente; lo que
   corresponda), en la misma operación.
4. **Rollback** si algo falla después del paso 1: media cuenta es peor que
   ninguna.

#### El destino del correo de confirmación: SIEMPRE al portero

`redirectTo` va a **`https://auth.sorsabsa.com/auth/login?app=<producto>`**,
nunca al `/auth/callback` del producto.

Motivo, y costó un bug real el 09-ago-2026: el enlace de confirmación trae
**tokens de identity en crudo**, que nunca pasaron por la federación OIDC. El
`/auth/callback` de un producto instala la sesión con el cliente **de su propio
proyecto** y no sabe qué hacer con ellos. Solo `auth.sorsabsa.com/auth/login`
sabe instalar una sesión de identity cruda **antes** de arrancar la federación.

#### La dependencia que hay que dejar puesta

El producto necesita la **`service_role` del proyecto de identidad**, que es un
proyecto distinto del suyo:

- En un producto Next.js va como variable de entorno (CondoManager:
  `lib/supabase-admin-identity.ts`).
- En un producto sin servidor propio —una SPA como JustiRed— va como **secreto
  de sus Edge Functions**, porque no hay otro lugar donde pueda vivir sin quedar
  expuesta al navegador.

---

### El grafo de conocimiento — **consúmelo ANTES de investigar**

Cada repo publica `graphify-out/graph.json`, reconstruido por su workflow
`graphify.yml` en cada push a la rama principal (`pip install graphifyy`,
`python -m graphify update .`, `PYTHONHASHSEED=0` para que el clustering sea
determinista) y commiteado de vuelta con `[skip ci]`.

**Regla:** antes de salir a leer archivos o hacer `grep` sobre un repo,
preguntarle al grafo. Investigar lo que el grafo ya sabe es trabajo pagado dos
veces.

**Esquema real** (verificado 22-ago-2026 — no es el que uno supondría):

```
{ directed, multigraph, graph, nodes[], links[], hyperedges[], built_at_commit }
```

- **`links`, NO `edges`.** Un `g.edges` devuelve `undefined` y parece un grafo
  vacío.
- **Nodo:** `id`, `label`, `_callable`, `_callable_class`, `_origin`,
  `community`, `community_name`, `file_type`, `norm_label`, **`source_file`**,
  **`source_location`** (ej. `"L135"`).
- **Arista:** `source`, `target`, **`relation`**, `_origin`, `confidence`,
  `confidence_score`, `context`, `source_file`, `source_location`, `weight`.
  El tipo está en `relation`; no hay campo `type`.
- **Relaciones que existen:** `contains`, `imports`, `imports_from`,
  `re_exports`, `calls`, `references`, `extends`, `indirect_call`.

**Qué responde bien** (sin leer una línea de código):

- Qué símbolos define un repo y **en qué archivo y línea** — `nodes[].label` +
  `source_file`. Base del check de conformidad (`src/scripts/conformidad.mjs`).
- Quién llama a qué **dentro** del repo (`relation: "calls"`).
- La estructura de imports **internos** (`imports`, `imports_from`).

**Qué NO responde — límite verificado, no supuesto:**

> Para paquetes **externos** el grafo solo registra la dependencia del
> `package.json`. `@sorsabsa/ui` aparece como un nodo suelto
> (`package_dependencies_sorsabsa_ui → sorsabsa_ui`, desde `package.json` L17)
> y **no hay aristas de qué archivo importa qué símbolo de él**. Así que
> *"¿quién usa el componente compartido?"* **no se puede contestar con el
> grafo** — eso sí exige leer los imports. Es la razón por la que el check de
> conformidad detecta "este repo redefine `Button`" pero no detecta "este repo
> reimplementó la campana suelta dentro de un `<header>`", que fue justamente
> el caso de CondoManager.

**Consulta mínima:**

```js
const g = JSON.parse(fs.readFileSync("graphify-out/graph.json", "utf8"));
g.nodes.filter(n => n.label === "NotificationBell");        // ¿lo define?
g.links.filter(l => l.relation === "calls" && l.target === id);
```

**Dos repos están FUERA del grafo** (sin `graphify.yml` y sin `graph.json`):
**`convertidor`** y **`geo-sorsabsa`**. Sobre ellos ninguna comprobación basada
en el grafo dice nada — el silencio no es "está limpio".

---

## 5. Roturas verificadas el 2026-07-26

| Dónde | Qué | Estado |
|---|---|---|
| agente24siete | 5 fallos de compilación del commit `0a37c9f`; producción sirvió un build viejo 5 días | ✅ arreglado |
| agente24siete | `Textarea` importado de `@sorsabsa/ui` — no existe; `/admin/negocios` reventaba en runtime | ✅ arreglado |
| agente24siete | Landing con 98px de desborde horizontal en móvil | ✅ arreglado |
| agente24siete | Conmutador de tema que guardaba preferencia y no cambiaba nada | ✅ eliminado |
| DomusCRM | Landing: 3 defectos de maquetación y 6 fallos de contraste AA | ✅ arreglado |
| `@sorsabsa/ui` | `brandToCssVars` colapsaba los 3 tokens de sombra a uno | ✅ arreglado v0.1.36 |
| `@sorsabsa/ui` | Suite de tests inejecutable: 0 pruebas corrían | ✅ arreglado, 17 pasan |

### Pendientes conocidos

- `agente24siete/next.config.mjs`: `typescript.ignoreBuildErrors: true`. Es la
  razón de que un fallo de tipos no detenga el build.
- Dos portales en agente24siete: `/api/portal` (HTML a mano, 598 líneas, **con
  login real y 8 pantallas**) y `/portal` (React, con el design system, **sin
  login**: pide pegar un token). La landing enlaza al primero.
- Ningún repo usa despliegues de **preview**. Todo va directo a `main`. Ver
  `agente24siete/docs/FLUJO-DE-TRABAJO.md`.
- Versiones de `@sorsabsa/ui` dispersas: agente24siete `^0.1.6`, condomanager
  `^0.1.10`, justired `^0.1.23`, domuscrm `v0.1.35`. La última es `v0.1.36`.

---

## 6. Lo que NO está verificado

Para que nadie —incluida una sesión futura de Claude— dé por auditado lo que
no lo está:

- CondoManager: solo se miró su landing. No se probó su ingreso ni su panel.
- DomusCRM: se rediseñó la landing y se comprobó que compila. **No se probó el
  panel, el registro, el multi-tenant, las alianzas MLS ni la publicación en
  redes.**
- JustiRed: solo se comprobó que el SPA no contiene OCR.
- pagos-sorsabsa y auth-sorsabsa: solo historial de despliegues. **Nunca se
  comprobó que cobren ni que autentiquen de verdad.** Un despliegue verde solo
  dice que compiló.
- notificaciones-sorsabsa: sin revisar.
- geo-sorsabsa: ✅ revisado 2026-08-08, ver §4-bis.
- SORSABSA Forensic: solo se revisó su módulo de georreferenciación (§4-bis).
  El resto (`core/orchestrator.py`, procesadores de imagen/video/redes) sigue
  sin revisar.

---

## 6-bis. Plano de DNS y correo ✅ verificado 2026-07-26

Funciona y no hay que tocarlo. Se documenta porque no estaba en ninguna parte.

```
Hostinger   →  DNS de sorsabsa.com
                 CNAME  auth          → cname.vercel-dns.com  (el SSO en Vercel)
                 TXT    resend._domainkey.auth                (DKIM, verificado)
                 MX/TXT send.auth      → feedback-smtp.sa-east-1.amazonses.com
                                                               (SPF, verificado)
Cloudflare  →  DNS de agente24siete.app, domuscrm.app, condomanager.vip
                 + buzones de ENTRADA por negocio (contactenos@, notificaciones@)
Resend      →  SALIDA de correo transaccional desde auth.sorsabsa.com
                 región sa-east-1 (São Paulo). Receiving deshabilitado.
```

**Entrada por Cloudflare, salida por Resend.** División correcta, no se pisan.

### Quién manda qué correo — reescrito 09-ago-2026, con los dos consumidores reales verificados

- **Resend NO lo usa `notificaciones-sorsabsa`.** Ese servicio es la campana
  dentro de la app (`crear`, `listar`, `marcar-leida`); sus únicas variables
  son `NOTIFICACIONES_API_KEY` y `DATABASE_URL`. No manda correo.
- **`DomusCRM`, `agente24siete`, `JustiRed`: ninguno tiene su propia
  `RESEND_API_KEY`, y está bien así — no la necesitan.** Verificado por
  código, no supuesto: ninguno de los tres tiene una sola llamada a Resend
  en su repo. Todo su correo (si lo tienen) pasa por el consumidor #1 de
  abajo.
- **Dos consumidores reales, cada uno con su propia `RESEND_API_KEY` — la
  MISMA key, en dos proyectos Vercel distintos, deliberadamente:**
  1. **`auth-sorsabsa`** (`src/app/api/auth-hook/send-email/route.ts`) —
     el **Send Email Hook** de Supabase Auth (Authentication → Hooks, no
     es SMTP plano como decía esta sección antes). Diseñado para estar
     configurado en **los dos** proyectos Supabase (`sorsabsa-identity` y
     `verticales_sorsabsa`, mismo `SEND_EMAIL_HOOK_SECRET` en ambos): cuando
     cualquiera de los dos necesita mandar un correo automático de Auth
     (recovery, confirmación de signup, magic link), Supabase deja de usar
     su plantilla genérica y llama a este endpoint, que arma el correo con
     la marca del producto correcto y lo manda por Resend. Es el remitente
     de *"Restablece tu contraseña"*/*"Confirma tu cuenta"* para **todo** lo
     que pasa por identity — o sea, todos los productos.
     ⚠️ **Estado en vivo, no de diseño — ver `AUDITORIA-PORTERO-SSO.md`
     🔴-8:** confirmado con captura de pantalla real (09-ago-2026) que en
     `sorsabsa-identity` este hook **nunca se creó** — Authentication →
     Auth Hooks está vacío. No es que se haya desactivado; nunca existió
     ahí. Todo correo automático de identity sale con `mail_from:
     noreply@mail.app.supabase.io`, sin marca, desde siempre — no desde
     hoy. Sin verificar todavía si `verticales_sorsabsa` sí lo tiene.
  2. **`condomanager`** (`lib/email/resend.ts` + `lib/email/service.ts`) —
     su **propio** envío directo, para correo de negocio que el hook de
     arriba no cubre porque no es un evento automático de Supabase Auth:
     bienvenida al admin (`registro-admin`), confirmación de residente
     (`registro-residente`), aprobación/rechazo de residente, invitación
     de activación masiva (`PENDIENTES-ECOSISTEMA.md` #17), notificaciones
     internas. Es el único producto con este segundo canal — DomusCRM y
     agente24siete no lo tienen porque no arman correo propio hoy.

Son dos planos distintos y ambos están vivos: campana en la app,
correo del hook de identity, correo propio de condomanager.

**Incidente real, 09-ago-2026 — por qué esto importa:** las dos
`RESEND_API_KEY` (auth-sorsabsa y condomanager) se vencieron/rotaron por
separado, en momentos distintos, y **cada una falló en silencio** — el
API devolvía éxito genérico igual, Resend nunca veía el intento (rechazo
por key inválida no deja rastro en el dashboard de Resend), y nadie se
enteraba hasta que un usuario real decía "no me llegó el correo". Las dos
quedaron alineadas a la misma key hoy. **No hay alerta automática si
alguna vuelve a vencerse** — sigue siendo un pendiente, ver
`PENDIENTES-ECOSISTEMA.md` #17 (que también cubre la idea de un dashboard
de consumo por producto/cliente, todavía sin construir).

### Limitaciones y minas

- **Un solo dominio verificado en Resend, y está bien así.** Todo sale desde
  `auth.sorsabsa.com`, pero el SSO **marca el mensaje segun el producto**: un
  reseteo en CondoManager llega como CondoManager, uno en DomusCRM como
  DomusCRM (`auth-sorsabsa/lib/apps.ts` + `BRANDS`). Un dominio verificado con
  N plantillas marcadas es mejor que N dominios con N juegos de DNS que
  mantener. **No hay que verificar los dominios de producto.**
- ⚠️ `auth.sorsabsa.com` es un CNAME. Resend puso SPF y MX en `send.auth`, un
  nombre aparte, precisamente por eso. **Poner un MX directamente sobre
  `auth.sorsabsa.com` rompería el SSO**: un CNAME no admite otros registros en
  el mismo nombre.
- ✅ `agente24siete/pages/api/lead-web.js` avisa de los leads **por WhatsApp**
  (`ADMIN_WHATSAPP_NUMBER`), canal baneado, y el fallo se traga con `.catch()`.
  Un lead entra en `leads_web` y nadie se entera. Debe salir por correo.

### Hostinger

El plan compartido está pagado por un año y **sí cumple una función**: es la
autoridad DNS de `sorsabsa.com`, o sea de la capa de identidad de la que
dependen los cinco productos. No es un gasto muerto. Lo que no puede hacer es
correr binarios ni servir Next.js con soltura — para eso está Railway (§7).


## 7. Decisión de arquitectura (2026-07-26)

Cuatro piezas. El objetivo es dejar de pagar planes que además imponen los
límites que hoy rompen el ecosistema.

```
Vercel          →  los 5 frontends
Railway         →  Postgres gestionado
                   + Convertidor (Tesseract, EasyOCR)
                   + scraper de JustiRed (Playwright)
                   + procesamiento pericial e IoT
Cloudflare R2   →  cubo PÚBLICO: fotos de inmuebles
                   cubo PRIVADO: peritajes, cédulas, contratos, firmas
Supabase        →  SOLO identidad (el SSO que ya funciona)
```

### Verificado 2026-07-28: qué base va a Railway y qué se queda en Supabase

El "Supabase = SOLO identidad" de arriba tiene un recorte que la evidencia
obliga. Se clasificó cada componente por su acoplamiento a `auth.users` / RLS
(leído del código, no de memoria):

| Componente | Usos de RLS / `auth.uid()` / `auth.users` | Acceso a la base | Hogar |
|---|---|---|---|
| auth (identidad) | ES Supabase Auth | — | **Supabase** |
| CondoManager | **89** (12 archivos con `supabase-js`) | supabase-js + RLS | **Supabase** |
| pagos | 0 | Postgres crudo (`DATABASE_URL`) | **Railway** |
| notificaciones | 0 | Postgres crudo (`DATABASE_URL`) | **Railway** |
| JustiRed | 0 | — | **Railway** |
| agente24siete | 1 (trivial) | Postgres crudo (psql pooler) | **Railway** |
| DomusCRM | 3 (uno es doc, uno SQL) | leve | **Railway** |

**Principio que gobierna:** lo que tiene llaves foráneas a `auth.users` o usa
RLS con `auth.uid()` está casado con Supabase Auth y no puede salir sin
reescribir su autorización. Lo que no las tiene, es libre y se muda a Railway
cambiando su `DATABASE_URL`.

**CORRECCIÓN 2026-07-28 (verificada en SQL):** una primera versión de esta
sección dijo que auth estaba "soldado a CondoManager por RLS" y que debían
quedar juntos. **Es falso.** El SQL de CondoManager tiene:

```
FK duras (REFERENCES auth.users):  0
Referencias a la tabla auth.users:  0
auth.uid()  [lee del JWT, no de la tabla]: 20
```

CondoManager NO tiene ninguna llave foránea a `auth.users`. Su RLS usa
`auth.uid()`, que lee del **token JWT**, no de la tabla. Por lo tanto **auth NO
tiene que vivir dentro de CondoManager y debe salir a su propio proyecto.**

**Regla corregida — identidad es su propio proyecto aislado.** auth (el SSO de
todo el ecosistema) va a un **proyecto de identidad propio**: no depende de
ningún producto, y todos dependen de él. Que CondoManager —el producto— pegue o
no, deja de tocar el login de nadie.

Hoy todo está mal metido en `twkuidnjwhopbjnrhnxp`: auth + CondoManager + pagos
+ notificaciones + `domus` (DomusCRM). Deben separarse: **auth a su proyecto de
identidad; pagos/notificaciones/domus fuera; CondoManager a su propio proyecto.**

**Requisito para separar auth — ⛔ CORREGIDO el 2026-07-30.** La versión
anterior de este documento decía que el requisito único era *"compartir el
secreto del JWT, es config y no reescritura"*. **Eso era falso** por la vía que
se intentó (llave asimétrica compartida). Sigue siendo cierto que no hay FK que
romper ni migración de esquema forzada; lo que no es cierto es que baste alinear
la firma.

En una frase: **Supabase asigna el `kid` él mismo y valida estricto por `kid`**,
así que dos proyectos no pueden compartir una llave asimétrica (probado: 401
`No suitable key`), y Third-Party Auth solo admite Clerk/Firebase/Auth0/Cognito/
WorkOS — no Supabase→Supabase. Quedan dos caminos: **HS256 compartido**
(deprecado) o **verificación server-side** por producto (refactor).

📍 **El detalle vivo, la evidencia con códigos y timestamps, el estado medido y
el método del próximo intento están en
[`PENDIENTES-ECOSISTEMA.md`](PENDIENTES-ECOSISTEMA.md) § 1.** Ese es el documento
que manda sobre este tema; aquí solo se corrige la frase que era falsa, para que
nadie vuelva a planificar sobre ella. **No duplicar el detalle en este archivo:**
dos copias divergen y esto ya costó una vez.

**Por qué importa con carga real (no es teoría):** entran ~600 lotes en 5
condominios (Asociación Punta Blanca) a CondoManager, publicados en la aliada
EcoInmobiliaria (DomusCRM). Con el cableado actual, pausar `condomanager` —que
el plan gratuito OBLIGA a hacer— tumba a la vez el **cobro** (pagos), el
**login** (auth) y los **avisos** (notificaciones) de los cuatro productos. Con
clientes dentro, sería no poder operar. Sacar pagos+notificaciones de ese
proyecto elimina la caída en cadena.

### Objetivo de capacidad: ~3000 usuarios (no "por el momento")

El requisito real no es que funcione hoy, sino que **resista ~3000 personas
vendiendo sus lotes** en EcoInmobiliaria (DomusCRM), con Punta Blanca (~6000 de
comunidad) gestionada en CondoManager. Esto NO es negociable a nivel de tier:

1. **Base de datos de PAGO, obligatorio.** El plan gratuito (500MB, CPU
   compartida, auto-pausa) no sostiene 3000 usuarios. No hay camino gratis a
   esa escala — es la primera realidad de costo a asumir.
2. **Pooler de conexiones obligatorio** (Supavisor en Supabase / PgBouncer en
   Railway). 3000 usuarios sin pooler agotan las conexiones directas.
3. **Fotos de lotes → R2 en subida DIRECTA del navegador** (enlace firmado),
   nunca por una función de Vercel (tope 4.5MB rechaza fotos de celular). Con
   3000 vendedores subiendo imágenes, este es el golpe de carga principal.
4. **Frontends en Vercel**: escalan solos, sin cambio.
5. **Validación por prueba de carga ANTES del lanzamiento.** Simular la
   concurrencia esperada; si revienta, se ajusta antes de meter gente, no
   después. Es la única forma de afirmar "resiste" sin adivinar.

**Secuencia, menor riesgo primero:**
1. ~~`pagos` + `notificaciones` → Railway~~ ✅ **HECHO** (verificado 2026-07-30):
   ambos corren en el proyecto Railway `SORSABSA-DATA` contra su Postgres
   (`tokaido.proxy.rlwy.net:31720`, base `railway`, `search_path` por servicio),
   responden 200, y sus proyectos en Vercel **ya no existen**. Los esquemas
   vacíos que quedaban en Supabase se borraron (§3). Acoplamiento mortal, muerto.
2. JustiRed, agente24siete, DomusCRM → Railway cuando toque. **JustiRed va en
   dirección contraria**: hoy es un schema dentro del proyecto de CondoManager.
3. **auth → `sorsabsa-identity`, su propio proyecto.** El proyecto ya existe
   (creado 2026-07-29) pero está **vacío**: los 4 usuarios siguen en el proyecto
   de CondoManager. Requisito único: compartir el secreto del JWT (arriba).
4. CondoManager → se queda en Supabase. Ese proyecto debe estar **siempre
   activo**.

> **Sobre el plan Pro.** El paso 3 ya no está bloqueado por plataforma: la
> organización está en Pro ✅ (comprobado 2026-07-30) y el límite de 2 proyectos
> activos desapareció. Un proyecto adicional cuesta **$10/mes** de cómputo ✅
> (API de Supabase, 2026-07-30). La versión anterior de este documento decía
> "pasa a Pro cuando la carga lo justifique, no antes": **Pro ya está pagado**,
> así que lo que queda no es una decisión de gasto sino trabajo pendiente. Pagar
> el plan no mueve ningún schema — mientras no se ejecute el paso 3, se paga la
> capacidad de separar sin separar.

### Railway y no un VPS pelado

La primera versión de esta decisión decía "VPS de ~€5/mes" y descartaba
Railway por redundante. **Se revisó el mismo día**: optimizaba coste cuando la
restricción real es otra.

Con un VPS pelado, la administración es propia: parches del sistema,
cortafuegos, TLS y su renovación, Docker, respaldos, vigilar el disco. Con cero
clientes, vendiendo el equipo de trabajo y sin margen, esa carga no es
asumible — y un servidor desatendido con expedientes periciales dentro es un
riesgo, no un ahorro.

Railway cuesta del orden del doble (~$10-20/mes frente a ~€7) y a cambio da
contenedores **sin dar un servidor**: mismas imágenes Docker, mismos binarios,
pero actualizaciones, seguridad y TLS son suyos, y se despliega con `git push`.

Su **Postgres gestionado reemplaza las bases de Supabase**, con lo que
desaparece el límite de 2 proyectos activos, se acaba el prender/apagar para
trabajar, y `pagos` deja de vivir dentro de CondoManager (§3).

### Se elimina

- **Supabase como base de datos de producto**: queda solo para identidad.
- **Supabase Storage**: lo reemplaza R2.
- **Amazon S3**: descartado. Cobra egress, y el modelo de negocio es gente
  mirando fotos repetidamente en sitios públicos. R2 no cobra egress.

R2 sigue haciendo falta aunque haya Railway: los expedientes y las fotos no van
en el disco de la aplicación.

### Por qué R2 y dos cubos

Los objetos no son homogéneos y no pueden compartir cubo:

- **Público**: fotos de listados. URL directa, cacheada, egress gratis.
- **Privado**: expedientes periciales, documentos de identidad, contratos,
  firmas. **Nunca URL pública** — enlaces firmados con caducidad. Un documento
  de identidad con URL adivinable es una fuga de datos personales.

Subir del navegador directo a R2 con enlace firmado elimina además el tope de
4.5MB del cuerpo de las funciones de Vercel (§4).

### Orden de migración, por urgencia

1. ~~**Convertidor a Railway.**~~ ✅ **HECHO** (verificado 2026-07-30, §2):
   `https://convertidor-production-7ca8.up.railway.app`, con Tesseract dentro.
   Salvado el motor pericial. La biblioteca de JustiRed sigue sin llenarse, pero
   ya no por esto → `legaltech/docs/biblioteca-legal.md`.
2. ~~**`pagos` fuera de CondoManager** a su propia base (§3).~~ ✅ **HECHO**
   (verificado 2026-07-30): `pagos` y `notificaciones` en el Postgres de
   Railway; los esquemas vacíos de Supabase, borrados.
3. **`auth` a `sorsabsa-identity`** — el proyecto está creado y vacío (§3).
   Es el acoplamiento que queda, y el único que tumba el login de todos.
4. **Objetos a R2.**
5. **El resto de bases**, un producto por vez.

### Riesgos aceptados

- Los respaldos de datos siguen siendo propios (Railway cubre el sistema, no el
  contenido). Mitigación: `pg_dump` diario por cron hacia R2.
- Punto único de fallo. Aceptable sin clientes; se revisa cuando los haya.
- **Pericial**: si la cadena de custodia exige control físico de los originales
  o jurisdicción concreta, es una decisión legal, no técnica. Sin resolver.
- Los precios citados son de memoria y **están sin confirmar**.

---

## 8. Por qué Vercel para la web y Railway para el resto

Pregunta legítima y recurrente: *¿por qué no consolidar todo en Railway?* Se
puede — Railway corre Next.js sin problema. La razón de no hacerlo es coste y
encaje, no dogma:

| | Vercel | Los 5 frontends en Railway |
|---|---|---|
| Coste | **$0** hoy | 5 contenedores encendidos, ~1GB RAM: +$10-20/mes |
| Next.js | plataforma de referencia | funciona, pero sin CDN, sin optimización de imágenes, ISR a mano |
| `*.domuscrm.app` | SSL comodín automático | configuración manual |
| Sitios públicos de inmuebles | servidos desde el borde | desde una sola región |

Los frontends son ligeros y de lectura: Vercel los sirve gratis y escala a
cero. Railway cobraría por tenerlos encendidos para hacer lo mismo peor.

**El argumento a favor de consolidar existe** —una factura, un panel, un modelo
mental— y es legítimo si la dispersión pesa más que el coste. Pero conviene
separar dos cosas: el daño real de este ecosistema no vino de usar dos
plataformas, sino de **cuatro esquemas conviviendo en una base sin que nadie lo
supiera** (§3). Eso lo arregla el Postgres de Railway, no mudar los frontends.

---

## 9. Pendientes, en orden

### Cerrados el 2026-07-30

- ✅ **Convertidor a un contenedor** — en Railway con OCR funcionando (§2). Lo
  que queda de la biblioteca legal de JustiRed son defectos de su scraper, no de
  infraestructura: `legaltech/docs/biblioteca-legal.md`.
- ✅ **`pagos` y `notificaciones` fuera del proyecto de CondoManager** (§3):
  contenedor y base en Railway, esquemas borrados de Supabase, proyectos de
  Vercel eliminados. Era el acoplamiento que dejó a los cuatro productos sin
  cobro ni avisos el 2026-07-26.
- ✅ **Proyecto Supabase `domuscrm` (`owilvzdcdipmrzeaeznw`) borrado** — cascarón
  de la migración del 9-jul, solo generaba confusión sobre cuál era la base viva
  de DomusCRM (§3).

### Abiertos, en orden

1. **Sacar `auth` a `sorsabsa-identity`** (§3, §7). El proyecto está creado
   desde el 2026-07-29 y **vacío**; los 4 usuarios siguen dentro del proyecto
   de CondoManager, así que romper CondoManager sigue tumbando el login de
   todos. Ya no hay límite de plataforma que lo impida: la organización está
   en Pro, y no hay FK que migrar. ⛔ **Pero ya NO es "el más barato de
   arreglar": la vía de la llave compartida está bloqueada** (§7, corrección
   del 2026-07-30). Antes de mover un usuario hay que elegir entre el puente
   HS256 y la verificación server-side, y esa segunda opción es un refactor de
   CondoManager. **Bloqueado a la espera del soporte de Supabase.**
2. **Reponer el aislamiento por rol en el Postgres de Railway.** `pagos` y
   `notificaciones` entran hoy como `postgres` (superusuario) y solo los separa
   el `search_path`, que **no es una frontera de seguridad** — basta calificar
   el nombre (`pagos.pagos`) para cruzarla. En Supabase tenían roles
   `*_runtime` con permisos solo sobre su schema; eso se perdió en la
   migración. ✅ verificado el 2026-07-30: `current_user = postgres` en ambos.
3. **Decidir la casa de `justired`.** Se consolidó como schema dentro del
   proyecto de CondoManager (`legaltech/.env:1`): un producto viviendo dentro de
   otro, el mismo patrón que causó el problema de §3.
4. **Objetos a R2**, dos cubos (§7). Arregla de paso el tope de 4MB en las
   fotos de inmuebles y los **cuatro cubos públicos** que hoy incluyen firmas y
   documentos legales (§4).
5. **Aviso de leads por correo.** `agente24siete/pages/api/lead-web.js` avisa
   por WhatsApp, canal baneado, y el error se traga con `.catch()`: el lead se
   guarda y nadie se entera. Resend ya está montado y el whitelabel por
   producto funciona (§6-bis) — es reusar lo que hay.
6. **Subir agente24siete de `^0.1.6` a la última.** Son más de 30 versiones de
   deriva: merece rama y preview antes de main
   (`agente24siete/docs/FLUJO-DE-TRABAJO.md`).
7. **Quitar `typescript.ignoreBuildErrors: true`** de agente24siete cuando
   compile limpio. Es lo que dejó pasar un build roto cinco días.
8. **Unificar los dos portales de agente24siete** (§5). Sin prisa: el que
   funciona con login real es el HTML, y el React sigue sin autenticación.

### Reglas que ya no dependen de la memoria

- `docs/COLOR-Y-CONTRASTE.md` — la identidad no se paga con accesibilidad.
- `README.md` §Publicar — las etiquetas deben ser anotadas o no se suben.
- `.githooks/pre-push` — bloquea publicar `src/` sin subir versión.
- `agente24siete/docs/FLUJO-DE-TRABAJO.md` — previews antes de main.

## Regla de identidad del ecosistema — Gina, 01-ene-2027

1. **Un correo es UNA identidad en todo el ecosistema**: la del portero
   (`auth.sorsabsa.com`). Nunca se crea una segunda.
2. **Con esa misma identidad** la persona prueba y compra varios productos.
3. **Dentro de cada producto** el correo no se repite: una ficha por producto.

Consecuencia para todo registro de producto: si la identidad ya existe, se crea
**solo la ficha del producto**; si no existe, se crea la identidad una vez y
después la ficha. Primer caso encontrado que la incumple: el alta de abogado de
JustiRed (`legaltech/supabase/functions/justired-registro`), que siempre crea
identidad — detalle y arreglo en `legaltech/docs/referentes-lexis-y-edle.md`.
