# Hoja de ruta del ecosistema — lanzamiento 1-ene-2027

> **Documento vivo.** Se actualiza en cada sesión de trabajo: lo hecho pasa a
> «Hecho» con su commit; lo nuevo que aparece entra en «Pendiente».
> El ecosistema se archivó el 29-sep-2026 (`CIERRE-ECOSISTEMA.md`) y se retomó
> el 24/25-dic-2026 **solo para CondoManager** (Comité Pro Mejoras de Punta
> Blanca Sector 46). Infraestructura vigente: `ARQUITECTURA-ECOSISTEMA.md`
> §2-bis y §2-ter. Detalle por fases del producto: `condomanager/docs/ROADMAP.md`.

Última actualización: 1-ene-2027.

## Meta

**1-ene-2027:** el comité opera CondoManager con sus propietarios: entran,
ven su deuda, pagan (manual o con tarjeta) y reciben comprobante y avisos.

**Alcance (decisión de Gina, 25-dic; Firmas, 30-dic).** El 1-ene sale la base (Recaudación,
Comunicados, Mensajes y Notificaciones) con el **marketplace de módulos** y
**Reservas**. **Firmas** queda para enero:

- **Marketplace:**
  - el comité prueba un módulo, lo desactiva si no le sirve y lo reactiva;
  - el superadmin lo desactiva por mantenimiento;
  - el módulo se cobra prorrateado por los días de uso, por módulo o por usuario, con PayPhone.
- **Reservas:** el comité registra sus áreas (canchas, áreas verdes) y cobra lo
  que tiene costo, como el arbitraje.
- **Firmas:** módulo nuevo (B18). Entraba el 1-ene; **Gina lo pasó a enero, como primera
  prioridad, con la gestión documental de la administración** (30-dic: «esto es para la demanda;
  en prioridades en enero lo pondría primero»). Se construyó el 31-dic: la fase 1 (la imagen de la
  firma) y la fase 2 (la firma electrónica con el `.p12`) están en producción, activas solo en
  Condominio Demo (B18).
- **Quedan fuera** Contabilidad, Control Acceso y RRHH. Nunca se
  construyeron y siguen inactivos en el catálogo: no se activan. **Caja Chica**, paso 1,
  se construyó el 31-dic a pedido de Gina y se subió esa noche: activa solo en Condominio Demo
  (sección C).

Hasta el 25-dic esta hoja solo tenía recaudación. El marketplace, Reservas y
Firmas se agregaron ese día.

## Qué está en línea hoy

| Pieza | Dónde | Estado |
|---|---|---|
| CondoManager | Vercel (equipo en **Hobby**, §2-bis) — condomanager.vip | ✅ en línea |
| Portero / SSO | Vercel — auth.sorsabsa.com | ✅ en línea |
| pagos-sorsabsa | Railway (`SORSABSA-DATA`) | ✅ en línea — PayPhone **en modo prueba** |
| notificaciones-sorsabsa (campana) | Railway (`SORSABSA-DATA`) | ✅ en línea desde el 25-dic (base por red interna) |
| Correo | Resend, dominio auth.sorsabsa.com (SPF, DKIM y DMARC configurados) | ✅ entrega; Hotmail lo manda a «no deseado» (reputación) |
| Base | Supabase `twkuidnjwhopbjnrhnxp` | ✅ |

## Hecho desde la retoma (24 y 25-dic-2026)

Todos los commits son de `condomanager` salvo que se indique otro repo.

- Carga de los 4.351 lotes y sus propietarios a partir del listado del Municipio; activación por cédula (`FLUJO-PUNTA-BLANCA.md`).
- Recaudación a escala de comité: generar deuda masiva o individual, estado de cuenta, morosos y reportes calculados en la base.
- **Deuda solo a lotes con propietario activo**, es decir con cuenta (`1b819a7`; GENERACION-DEUDAS §10-bis).
- Buscador de lotes en Generar Deuda (`15ec4a5`).
- **Morosidad configurable** por el comité: días de gracia, interés diario y recordatorios automáticos (`0b66204`).
- **Pagos manuales**: el propietario reporta una transferencia o un depósito y el administrador la verifica; el administrador registra el efectivo recibido. Probado en real con un pago de $10,07 y su comprobante n.º 1 (`de93fbb`, `49144eb`).
- pagos-sorsabsa vuelto a levantar en Railway, con periodo de gracia de la suscripción (repo pagos-sorsabsa; §2-ter).
- Campana: notificaciones-sorsabsa levantado en Railway (25-dic). Comprobado el 25-dic a las 13:40 UTC: crea y lista avisos. Se dejó un aviso de prueba en la campana de las dos cuentas de Gina.
- Revertir un pago manual aprobado (`360e379`).
- **Alícuota automática** por comité: Parametrización → Alícuota (rubro, tarifa normal, vencimiento, generación cada mes). Cron diario; un lote activado a mitad de mes debe desde ese mes (`d01fa12`; GENERACION-DEUDAS §12).
- **Tarifas reducidas**: tercera edad (65+), discapacidad y menor de edad, configurables por comité. El propietario la pide en Mis Pagos y el administrador la aprueba en Recaudación → Tarifas reducidas (`2a2636a`).
- **Correos con un solo diseño**, asunto propio por aviso y remitente con el nombre del comité (`496bd75`).
- **Pago adelantado dentro de la vigencia de la tarifa**: el administrador registra «Tarifa vigente hasta» (ej.: octubre de 2027, cuando la asamblea puede revisar el valor) y el propietario adelanta solo hasta ese mes. La alícuota mensual se sigue generando aunque la vigencia termine (`6fe45ca`, `a8adac4`; GENERACION-DEUDAS §12).
- **Cron sin puerta abierta** (`2d26b7a`, 25-dic, en local). Antes, si faltaba `CRON_SECRET`, las 4 rutas de cron quedaban abiertas a cualquiera; ahora rechazan la llamada. En Vercel la variable existe (Production y Preview, comprobado el 25-dic), así que en producción nada cambia.
- **Vercel sin despliegues duplicados**: el robot del grafo (graphify) quedó apagado en los 9 repos, solo a mano. Su commit hacía que Vercel volviera a publicar el sitio en cada cambio (PENDIENTES-ECOSISTEMA §30).
- **Domus**: quitado el comodín `*.domuscrm.app` de Vercel. Avisaba «mal configurado» porque el DNS está en Cloudflare. ecoinmobiliaria.domuscrm.app sigue registrada aparte y en línea. **⚠️ Domus se ofrece al público y su portada promete «tu web con subdominio propio se genera sola»: hoy una agencia nueva da error 525 hasta registrar su subdominio en Vercel** (probablemente ya pasaba con el comodín, que nunca tuvo certificado). Procedimiento y opciones en `domuscrm/webs/docs/DOMINIOS-Y-CERTIFICADOS.md`; pendiente en `PENDIENTE-NEGOCIO.md` §0. Resolver antes de vender a otra agencia.
- Herramientas de comandos con sesión de Gina en esta computadora: **Vercel** (25-dic, permite cambiar claves y ajustes) y **gh** de GitHub (el código del 25-dic venció sin autorizarse; no hace falta para trabajar: git sube con el administrador de credenciales de Windows).
- **Publicar un lote en EcoInmobiliaria desde CondoManager funciona de punta a punta** (25-dic, probado con 046-114-014 a $5.500). El propietario, en Mis unidades, elige «En venta» o «En arriendo», pone el precio y sube fotos. Al guardar se publica solo, con:
  - ciudad y sector del comité;
  - el punto del lote, con mapa en la ficha;
  - el área del terreno;
  - las fotos.
- Commits:
  - condomanager `9f31229` (sin ciudad de relleno) y `29d6f99` (ubicación y áreas);
  - domuscrm `d0e6706` (webhook), `8711151` (mapa) y `ff4a949` (fotos de R2).
- **Coordenadas de los lotes del Sector 46 cargadas en CondoManager.**
  - Fuente: KML del mapa del comité (`capas con codigo`).
  - 4.326 lotes con punto.
  - 25 lotes quedaron sin punto, entre ellos 3 códigos con dos puntos distintos que no se cargaron: 046-001-001, 046-004-004 y 046-209-018.
  - Lote a lote, el administrador puede completarlos.
- Defecto de Domus corregido (`c51527a`): editar un inmueble **reemplazaba** sus atributos en vez de fusionarlos.
  - Borraba el enlace con CondoManager, y la siguiente sincronización creó un duplicado.
  - El duplicado quedó dado de baja (`deleted_at`, recuperable).
  - El defecto también borraba características al editar desde el panel.
- Plantilla pública de Domus arreglada (`861c82b`):
  - faltaba el contenedor, así que todo quedaba pegado al borde;
  - con una sola propiedad, la tarjeta ocupaba toda la pantalla;
  - sin foto, la portada era un bloque azul del 85 % de la pantalla.
- **Falta en el perfil de EcoInmobiliaria (lo llena la inmobiliaria):** logo, teléfono, WhatsApp y dirección. Sin eso el visitante no tiene cómo contactarla.
  - Facebook de Eco cargado el 25-dic (dato de Gina): https://www.facebook.com/ecoinmobiliariaec/ — sale en el pie de la web pública; en línea se ve tras la subida del día. Instagram también cargado el 25-dic: https://www.instagram.com/ecoinmobiliariaec/
  - Logo oficial horizontal de Eco cargado el 25-dic (en Storage de Domus); la cabecera de la web muestra solo el logo, sin repetir el nombre con otra letra (`b3c0427`). Favicon de Eco hecho del isotipo oficial (la casita con «ECO»), cargado en `branding.favicon_url`; se cambia desde Perfil → «Ícono de la pestaña (favicon)» (`229393c`). El teléfono y el WhatsApp de Eco quedan fuera **a propósito** hasta que Gina habilite la línea (25-dic); no cargar ninguno de los números viejos del Drive. Mientras tanto, los anuncios de CondoManager llevan el celular del propietario.
- **Plantillas de Domus (25-dic):** catálogo único y nueva plantilla «Contemporánea» con estructura de portal (crm_inmobiliario `0befcb7`, `3593413`). Tiene barra de filtros, fichas horizontales y contacto directo con el propietario. **La elige el administrador de Eco** en Perfil → «Plantilla de tu web pública»; no se le asigna desde aquí. Gina eligió Contemporánea (en vivo). Vista previa de cualquiera: `/vista/<plantilla>`.
  - Las otras tres rehechas con dirección de arte propia (`22dad8c`): Editorial (revista, portada a pantalla completa), Buscador (portal con buscador central y filtros laterales) y Minimalista (catálogo de galería). Revisadas en escritorio y celular con 1 y 4 inmuebles.
  - En ningún título se parte el código predial en dos líneas (web y panel).
  - Elegir plantilla o cambiar el perfil se ve al instante (antes tardaba hasta 5 min por la caché, `9dbaa6a`).
  - El extracto de la descripción borraba todas las «s» («e critura»); corregido (`02e20f0`).
- **El propietario que publica queda como cliente de Eco (25-dic):** condomanager `50949f4` + crm_inmobiliario `f55aae8`. Comprobado con el 046-114-014: aparece en Clientes como LEAD-00001 (Propietario · Vendedor), con nombre, correo y celular, ligado al inmueble. Nunca viaja la cédula. No envía correos ni avisos.
- **Registro de propietarios (25-dic):** el lote se busca escribiendo el código (`46 114 14`, `046114014`…) en vez de elegirlo entre 4.300 (condomanager `9ee59e7`; también en el alta de residentes y en Recaudación individual).
- **Vercel (plan gratuito):** el 25-dic se llegó al límite de 100 despliegues por día; se reanudó solo al liberarse la ventana de 24 h. Si vuelve a pasar: esperar, o Vercel Pro (decide Gina).
- **Anuncio del propietario (25-dic):**
  - El título va por **código predial** y sin el nombre del comité: «Terreno de 250 m² en Punta Blanca · código predial 046-114-014» (condomanager `e1095b9`).
  - WhatsApp y llamada van al celular del propietario (`eea5a03`).
  - Editar la descripción, el precio o el área republica el anuncio.
- **Panel de Domus (25-dic):**
  - La fila del inventario estaba rota: el selector de estado se comía la fila. Corregido de raíz (`9f3f9a4`).
  - Menú claro con el isotipo, decisión de Gina (`710c0f0`; marca en diseno-sorsabsa v0.1.68).
  - El panel quedaba más ancho que la ventana (barra horizontal, menú escondido, «Nuevo inmueble» cortado): la columna principal se estiraba hasta el título más largo. Corregido para todas las páginas del panel (`229393c`).
- **Red de alianzas de Domus (25-dic, plan A aprobado por Gina; crm_inmobiliario `ac9cca9`, ya en GitHub):**
  - Perfil → Provincia y Ciudad de la agencia; el Directorio filtra por país, provincia y ciudad. Migración `20261225150000_ubicacion_agencia.sql` **ya aplicada** (columna nueva y vacía, no afecta lo que está en línea).
  - «Mis alianzas» separa Recibidas (Aceptar/Rechazar) de Enviadas (Cancelar solicitud); un mensaje por tarjeta; el Buscador muestra la ciudad y no un código.
  - Probado de punta a punta con las reglas de seguridad de la app dentro de una transacción deshecha (ROLLBACK): no quedó ningún dato de prueba. Detalle en `domuscrm/webs/docs/PENDIENTE-NEGOCIO.md` §3.
  - **La red no sirve hasta que entre una segunda inmobiliaria**: Eco es la única.
  - **Decidido por Gina:** Eco pasó a «Solo las que marque en cada inmueble» (cambiado en la base el 25-dic). Los lotes de los propietarios de CondoManager ya no van solos a las aliadas.
- **Compartir en redes de Domus (25-dic; crm_inmobiliario `fd35ce1`, ya en GitHub):**
  - Inventario → Compartir → «Instagram (foto y texto)». En el celular abre la hoja de compartir con la foto y el texto; en la computadora descarga la foto y copia el texto. Probado en computadora; **en el celular lo valida Gina al cierre**.
  - «Copiar enlace» de la ficha.
  - Los avisos de éxito del panel salían en rojo, como errores; ahora salen en verde.
- **Publicar en Facebook e Instagram de Eco (25-dic; crm_inmobiliario `f175757`, `50eddb9`, `380894c`, ya en GitHub) — construido, falta la primera prueba real:**
  - App de Meta **DomusCRM** creada en el portafolio Sorsabsa Servicios, sin revisión de Meta (Domus tiene un solo cliente). Configuración de inicio de sesión «Publicar en redes». En Vercel están las 4 variables (`META_APP_SECRET` la cargó Gina).
  - **Corrección del 25-dic: hay que publicar la app (modo «Activo»).** En modo desarrollo, lo que publica solo lo ven las personas con rol en la app. Publicarla no es la revisión; Meta exige antes ícono, categoría y política de privacidad. Se publica solo con el «sí» de Gina.
  - Política de privacidad (`/privacidad`, LOPDP art. 12: responsable SORSABSA, Quito, 098 0324 475, `contactenos@domuscrm.app`) y página para eliminar datos (`/eliminar-datos`) construidas (`50eddb9`). En Meta quedaron guardados la categoría, el dominio y el correo de contacto. **El ícono lo rechaza el servidor de subida de Meta (error 1357032) con cualquier imagen**: lo reintenta Gina arrastrando `domuscrm/webs/docs/meta-icono-1200.png`.
  - Perfil → «Publicar en Facebook e Instagram»: conectar la página de Eco y elegirla en la misma tarjeta. Inventario → Compartir → «Publicar en tus redes»: foto, texto editable, confirmación en línea e historial con enlace. «Desconectar» ahora borra la credencial.
  - Probado en local con las respuestas de Meta simuladas (capturas). **Después de la subida del día:** cargar en Meta las direcciones de `/privacidad` y `/eliminar-datos`, y publicar la app con el «sí» de Gina. Recién ahí Gina entra al panel de Eco y conecta con **su** cuenta de Facebook (la que tiene rol en la app). **La primera publicación real va solo con su «sí»**, y se mira desde una cuenta sin rol para confirmar que es pública. Pasos en `domuscrm/webs/docs/META-REDES-SOCIALES.md`.
  - De paso, corregido en todo el panel: los botones `<Button>` salían sin color (el reinicio de estilos les ganaba), y las casillas y opciones se estiraban a todo el ancho.
- **puntablancaecuador.com → Beneficios (25-dic):** banner «Publica gratis la venta de tu lote», con el logo oficial de EcoInmobiliaria y enlace al registro de propietarios. Se quitaron los espacios vacíos de la página. Respaldo previo en el hosting: `~/respaldos/beneficios-4635-2026-12-25.html`.

## Pendiente para el 1-ene

### Subida del día (con Gina, ARQUITECTURA §2-bis)

**Subida del 1-ene, hacia las 02:00 (hecha, con el «adelante con todo» de Gina): el recibo, los intentos con tarjeta, la firma de la factura y las librerías de pagos-sorsabsa.**
- **Base real, antes de subir:** `20270101210000_pago_con_tarjeta_no_completado`, aplicada. `confirmar_pago_tarjeta.sql` da OK 36 en la base real con rollback, en el ensayo y otra vez con la migración ya aplicada.
- **condomanager `51fd88b`**, READY en Vercel: el recibo se espera antes de responder, y los intentos con tarjeta que nadie termina quedan «No completado» (ver «Encontrado en la revisión del cobro»). Producción comprobada: la tarea nueva `/api/cron/pagos-no-completados` pide autorización (401), y Vercel no registró errores desde la subida.
- **Los dos intentos del 30-dic del Sector 46 se cerraron una vez a mano**, después del READY, con la misma función de la tarea diaria: quedaron 2 «No completado» y 0 pendientes. El pago aprobado con tarjeta no se tocó.
- **pagos-sorsabsa `01b1eae` y `f8cf95e`**, en GitHub y en Railway (SUCCESS; su dirección pública responde): la firma XAdES-BES del motor de facturación, que ninguna ruta usa todavía, y la actualización de librerías.
- ✅ **Librerías de pagos-sorsabsa** (`f8cf95e`): `npm audit` marcaba tres avisos en librerías que trae express (uno crítico, uno alto y uno moderado), anteriores a node-forge. Con `npm audit fix` en dos pasadas, sin `--force`, express pasó de 4.22.2 a 4.22.3 y quedan 0 avisos; `npm test` 31/31. Solo cambió `package-lock.json`.
- **diseno-sorsabsa:** `10f3111`, `bf971fe` y este registro, con `npm version patch`.

**Segunda subida del 1-ene, hacia las 07:15 (hecha, con el «si» de Gina): la facturación de SORSABSA por el motor y la factura de prueba.** Se hizo en este orden:

1. **Base de Railway:** `pagos-sorsabsa/migraciones/20270101_facturacion_esquema.sql`, aplicada en su propia transacción. Antes no existía el esquema `facturacion`. Quedaron sus 5 tablas (`emisores`, `firmas`, `secuencias`, `comprobantes` y `respuestas_sri`) y las 2 funciones de numeración. No toca `pagos`.
2. **Railway, servicio pagos-sorsabsa:** `FACTURACION_MASTER_KEY`, creada. Se generó en el equipo y pasó directo a Railway, sin escribirse en ningún lado ni mostrarse; solo se comprobó que mide 32 bytes. Se creó sin redesplegar, porque el paso 3 despliega. Si se pierde, hay que volver a subir las firmas.
3. **pagos-sorsabsa `b748f09`, `bb419ed` y `d330f6b`**, en GitHub y en Railway (SUCCESS). El registro de Railway muestra montadas las seis rutas `api/facturacion-*`. Desde fuera, las seis rechazan a quien no trae llave (401); una ruta que no existe da 404.
4. **condomanager `cc6b3a0`**, READY en Vercel, subido después de Railway. Llega al motor con `PAGOS_API_URL` y `PAGOS_API_KEY`, las mismas variables de la bóveda de PayPhone, que el 30-dic se comprobó que entra. Producción comprobada: las tres rutas de Superadmin (`facturacion`, `firma` y `facturacion/prueba`) piden sesión (401), la pantalla de Configuración lleva a iniciar sesión, y Vercel no registró errores desde la subida.
5. **diseno-sorsabsa:** `22a3332`, `4428975` y este registro, con `npm version patch`.

**Lo probó Gina en Superadmin → Configuración el 1-ene: la factura de prueba salió autorizada por el SRI a las 07:48** (ver «Facturación electrónica»). Los pasos fueron:

1. En «Datos y Parámetros», revisa los datos (son los que CondoManager guardaba) y pulsa «Guardar Parámetros»: pasan al motor.
2. En «Firma Electrónica Plataforma», vuelve a subir la misma `.p12` con su contraseña. El motor la revisa y la guarda, y CondoManager borra su copia; la pantalla lo avisa antes.
3. En «Factura de prueba», pulsa «Emitir factura de prueba». Debe salir «Autorizada por el SRI», con número 002-101-000000001 y su número de autorización. Si sale «Recibida», se pulsa «Consultar otra vez» en unos minutos. Si sale «Devuelta» o «No autorizada», la pantalla muestra lo que dijo el SRI.

- **Primer intento de Gina (1-ene, 07:34): su pestaña seguía con la pantalla de antes de la subida.** Al guardar salió «new row violates row-level security policy for table "global_config"», porque la pantalla vieja guardaba directo en la base; la nueva guarda por el servidor y el motor. La firma que subió desde ahí no llegó al motor. Se comprobó que nada cambió: el motor sigue con 0 emisores, 0 firmas y 0 facturas, y los datos de CondoManager son los de la noche anterior. Se resuelve recargando la página (Ctrl+Shift+R). La aplicación no guarda páginas en el navegador: no tiene service worker y la página se sirve con `max-age=0`.

**Tercera subida del 1-ene, hacia las 08:36 (hecha, con el «si» de Gina): el trabajo programado y el PDF de la factura.** Se hizo en este orden:

1. **pagos-sorsabsa `d9a4d90`, `3f92bfa`, `bad31a7` y `5fe0f9b`**, en GitHub y en Railway (SUCCESS), después de `npm test` (78/78). No hubo migración ni variable nueva; Railway instaló `pdf-lib` al construir.
   - El registro de Railway muestra montadas las siete rutas `api/facturacion-*`, con la nueva `facturacion-ride`, y la línea «facturación: retoma las facturas pendientes cada 2 minutos».
   - La primera vuelta del trabajo programado corrió sin errores. No había facturas pendientes: la única que hay está autorizada.
   - Sin llave, las rutas responden 401; una ruta que no existe, 404.
2. **condomanager `080e177` y `61bc7fe`**, READY en Vercel, subidos después del motor porque el botón del PDF pide a su ruta nueva.
   - `080e177`: el ejemplo del correo de facturación dice `facturacion@condomanager.vip`; decía `.com`, un dominio que no es nuestro. Gina creó esa dirección el 1-ene en el reenvío de correo de Cloudflare.
   - `61bc7fe`: en «Factura de prueba», la factura autorizada se descarga también en PDF.
   - Producción comprobada: la descarga de la factura de prueba, en PDF y en XML, pide sesión (401). La pantalla de Configuración lleva a iniciar sesión, y Vercel no registró errores desde la subida.
3. **diseno-sorsabsa:** `cd18fca`, `b53d800`, `feac131`, `f7fecf3`, `071ef42` y este registro, con `npm version patch`.

**Cuarta subida del 1-ene, hacia las 09:33 (hecha, con el «si ya puedes subir» de Gina): el logo de la factura y la factura de prueba como la pidió Gina** (ver «Facturación electrónica»). Se hizo en este orden:

1. **Base de Railway:** `pagos-sorsabsa/migraciones/20270101_facturacion_logo.sql`, aplicada en su propia transacción. Quedó la tabla `facturacion.logos`, vacía, con sus reglas: un logo por emisor, solo PNG y hasta 64 KB. Antes, la prueba `tests/sql/facturacion-logo.sql` pasó 7 de 7 en una transacción que se deshizo.
2. **pagos-sorsabsa `b16d1f7` y `57557f7`**, en GitHub y en Railway (SUCCESS).
   - El registro de Railway muestra montadas las ocho rutas `api/facturacion-*`, con la nueva `facturacion-logo`, y no tiene errores.
   - Sin llave, las rutas responden 401; una ruta que no existe, 404.
3. **condomanager `7ea66ab`**, READY en Vercel, subido después del motor porque la sección del logo pide a su ruta nueva.
   - Producción comprobada: la ruta del logo y la del emisor piden sesión (401), la pantalla de Configuración lleva a iniciar sesión, y Vercel no registró errores desde la subida.
4. **diseno-sorsabsa:** `dccf0df` y este registro, con `npm version patch`.

**Lo que Gina hizo después de la cuarta subida (1-ene):** subió el logo de SORSABSA (quedó guardado a las 09:45) y descargó la factura de prueba 002-101-000000003, autorizada a las 09:50.

**Quinta subida del 1-ene, hacia las 10:20 (hecha, con el «SI» de Gina): la anulación dentro del plazo** (ver «Facturación electrónica»). Se hizo en este orden:

1. **Base de Railway:** `pagos-sorsabsa/migraciones/20270101_facturacion_anulacion.sql`, aplicada en su propia transacción. Quedaron el estado ANULADA, sus tres columnas (`anulada_el`, `motivo_anulacion` y `anulacion_registrada_en`) y sus reglas. Las 3 facturas de prueba siguen AUTORIZADA. Antes, `tests/sql/facturacion-anulacion.sql` pasó 12 de 12 en una transacción que se deshizo.
2. **pagos-sorsabsa `50245cc`**, en GitHub y en Railway (SUCCESS); `b697dd7`, solo documentos, en GitHub.
   - El registro de Railway muestra montadas las nueve rutas `api/facturacion-*`, con la nueva `facturacion-anulacion`. El trabajo programado arrancó y no hay errores.
   - Sin llave, las rutas responden 401; una ruta que no existe, 404.
3. **condomanager `fe085f9`**, READY en Vercel, subido después del motor porque «Factura de prueba» lee su respuesta nueva.
   - Producción comprobada: la portada responde, la pantalla de Configuración lleva a iniciar sesión, las rutas de facturación piden sesión (401), y Vercel no registró errores desde la subida.
4. **diseno-sorsabsa:** `d8513ee` (el campo «Punto del facturador del SRI» se queda con su nombre), `0bbdccf` y este registro, con `npm version patch`.

**Para probar ahora (Gina):** en Superadmin → Configuración → «Factura de prueba», pulsar «Consultar la última factura de prueba». Debajo de los datos de la factura debe salir «¿Se puede anular? No. Es del ambiente de pruebas: no tiene validez tributaria y el SRI solo anula en producción. No hace falta anularla.» Si la pantalla no lo muestra, recargarla con Ctrl+Shift+R.

**Cobrar de verdad: los módulos y la factura de cada pago (1-ene, tarde; subido el mismo día).** Gina: «necesito poder cobrar» y «como que la suscripción no emite factura! debe emitarla».

- **Hecho y probado:**
  - **El pago cobra también los módulos.** El pago de la suscripción cobra el plan **y los
    módulos**, según lo acordado con cada comité: por módulo o por usuario activado, prorrateado
    por días y sin cobrar la prueba. Suscripción muestra el detalle, y el total de cada plan ya
    incluye los módulos.
  - **Cada pago aprobado emite su factura electrónica**: de SORSABSA, punto 002-101, a nombre del
    comité (RUC y razón social de Legales).
    - Lleva «Consumo de CondoManager», el plan, el período y una línea por módulo.
    - Forma de pago: tarjeta de crédito 19, débito 16, otro medio 20.
    - El comité la descarga en Suscripción → «Pagos y facturas».
  - **Sin factura no se cobra.** Antes de cobrar se revisa que la factura se pueda emitir y que
    sume lo mismo. Sin RUC del comité, sin emisor o con la firma vencida, el pago no empieza.
  - Los módulos pagados quedan contratados hasta el fin del período.
  - **El plan actual ya se puede renovar** («Renovar mi plan»). Antes el botón estaba apagado y un
    comité no podía pagar su mismo plan al vencer.
  - Dónde quedó (todo subido el 1-ene, ~16:05):
    - condomanager `25cc71c`, `8f95f89`, `c32b83f`, `22ad2e6` y `2ab91f3`; las migraciones
      `20270101233000_cobro_de_la_suscripcion.sql` y `20270101234500_la_base_de_cada_plan.sql`
      están aplicadas y registradas en Supabase;
    - pagos-sorsabsa `3a6d1b0` y `98e64c4`, en Railway; la migración `20270101_factura_de_los_pagos.sql`
      está aplicada (el aviso de pago a CondoManager quedó apuntando a su dirección).
    - Pruebas: 101/101 en pagos-sorsabsa, 11/11 nuevas en condomanager, y las dos de la base OK,
      deshechas al terminar.
- **Para cobrar dinero real, lo que solo Gina puede hacer:**
  1. **Renovar la firma electrónica antes del 30-ene-2027.** Vencida, no sale factura y **no se
     cobra ninguna suscripción**.
  2. PayPhone en producción (hoy en pruebas).
  3. El emisor en producción: Superadmin → Facturación → Datos y Parámetros → Ambiente. Hasta
     entonces las facturas salen en el ambiente de pruebas del SRI, sin validez tributaria.
  4. Vercel Pro: el plan Hobby no permite uso comercial.
- **Decidido (Gina, 1-ene): cada plan tiene una base.** Es lo que trae todo plan más lo que trae ese plan (condomanager.vip: el Premium trae Caja chica y Contabilidad; el Profesional y el Premium, la Facturación SRI). Funciona por tener el plan pagado, sin activarla. Lo que el plan no trae se contrata aparte, aunque venga en otro plan; si el comité sube a un plan que lo trae, deja de cobrarse. La factura lleva el plan, en cero su base y con su valor lo contratado aparte. El botón debajo de cada plan en la web fija ese plan desde el registro (Inicial, Profesional y Premium; el del Premium decía «Contactar Ventas» y ahora dice «Comenzar Demo Gratis» y abre su registro); los «Solicitar Demo» de la portada, el verde de arriba y el blanco del final, no son de un plan y van con el Inicial, y su enlace lo dice. En Suscripción, ese plan sale como «Tu plan · demo». **Construido, probado y subido (1-ene).** Falta: lo que el comité prueba solo se cobra al precio que eligió, desde el pago que sigue al fin de la prueba, con la compra desde el marketplace.
- **Falta:**
  - mandar la factura por correo al comité (hoy se descarga);
  - los meses de mora que el comité tolera antes de que un usuario deje de contar;
  - el alcance por módulo (solo la directiva o toda la comunidad);
  - la compra de módulos desde el marketplace con el precio elegido, y el aviso 7, 3 y 1 días antes de que termine una prueba;
  - ⚠️ **Lo que los planes prometen en la web y falta construir** (revisado el 1-ene, noche, contra condomanager.vip y el catálogo; Gina: «si acaso falta algun modulo que se ofrece en los planes lo pones en la hoja de ruta para desarrollarlo»). Primero lo que impide vender un plan:
    1. ✅ **Facturación Electrónica SRI (Profesional y Premium): en el catálogo desde el 1-ene** (migración `20270102040000`, condomanager `27e3351`). Incluida en Profesional y Premium. El Inicial la compra aparte por módulo a **$12 al mes más IVA** (Gina: «actualiza el precio que acordamos para facturacion»; migración `20270102050000`, condomanager `ad95d07`); Gina sigue revisando el mercado y lo cambia desde la ficha. La Demo ya cobra servicios; ningún comité real la tiene contratada.
    2. **Contabilidad, «Mapeo avanzado de cuentas contables» (Premium).** Está en borrador y no tiene pantallas, pero el Premium la cuenta entre lo que trae. Base: `condomanager/docs/CONTABILIDAD-Y-TRIBUTACION.md`.
    3. **La conciliación rápida, de «Control de caja y conciliación rápida» (Premium).** La caja chica existe (paso 1, 31-dic); cruzar los pagos con el estado de cuenta del banco no existe.
    4. ✅ **La multi-firma salió de la web (1-ene).** Gina: «multi firma es firmas o que se entiende por multi-firma? … sino para retirarlo del plan». No estaba definida en ninguna parte: cada comité firma sus facturas con una sola firma, y Firmas es el módulo de documentos, que se vende aparte. «Facturación SRI ilimitada» sigue en la web hasta el análisis de costos (punto 7).
    5. **El tope de usuarios de cada plan y su recargo.** Gina: «el tope se debería incrementar otro campo, por ejemplo inicial 50 pero pasa de 50 cuanto sube en %». Cada plan tendrá su tope y un segundo campo: cuánto sube el precio, en %, al pasarlo (el Inicial, 50 usuarios activos). Hoy el tope no se aplica. **Propuesta completa en `condomanager/docs/precios-y-topes.md`** (1-ene): rangos por plan con % por bloque (Inicial +20 % cada 25 usuarios sobre 50), una tabla de rangos por módulo (Pequeño, Mediano, Grande y A medida, cada uno con su propia medida), lo que consume cada módulo, el espacio del comité por plan, la opción de su propio Google Drive y ejemplos de cotización. Los valores son provisionales: el precio base de cada cosa es su costo más su utilidad (punto 7).
    6. ✅ **Soporte 24/7 y consultoría salieron de la web (1-ene).** Gina: «Soporte 24/7 y consultoría quita esto que no se ofrezca desde la web». También del resumen del Premium en Suscripción.
    7. **Análisis de costos para los topes (documento hecho el 1-ene; falta el monitor de costos).** Gina: «los topes necesito analizar costos, cuanto me representa en mb, espacio, base, servicios resend, cloudeflare, por ahora pendiente». Cuánto cuesta cada comité en archivos (MB), base de datos, correos (Resend) y Cloudflare. De ahí salen el tope de cada plan, su recargo y si el Profesional tiene tope de facturas. **Hecho como documento:** `diseno-sorsabsa/docs/COSTOS-DEL-ECOSISTEMA.md` trae los precios de hoy de cada proveedor, cómo se reparte el gasto por producto y cuánto cuesta un comité. Falta el **monitor de costos**: se conecta a cada proveedor y da el gasto del ecosistema por producto, y dentro de CondoManager por comité y módulo. Gina: «esos precios base son lo que se gasta, mas la utilidad que se debe tener por cada cosa, pero viene del artefacto de consumo del ecosistema» y «que todavia no se ha desarrollado».
    - Mientras falten 2 y 3 (Contabilidad y conciliación), el Premium da menos de lo que dice la web: construirlos antes de venderlo, o que Gina ajuste el texto de la web.
    - Lo demás que prometen los planes existe: administración de residentes, pagos con PayPhone, recaudación, comunicados, mensajería, morosidad y reportes. RRHH y Visitantes están en borrador: no se ofrecen en el marketplace y ningún plan los promete.
  - lo que la web anuncia desde el Profesional y el sistema da a todos los planes: mensajería directa, recaudación automática y morosidad, centro de reportes.
- **Para probar (Gina), ya en producción:**
  1. En el Condominio Demo, registra un RUC y la razón social en Configuración → Legales.
  2. Ve a Suscripción y paga un plan (PayPhone en pruebas).
  3. Vuelve a Suscripción: en «Pagos y facturas» descarga la factura (del ambiente de pruebas).
  4. En Suscripción, cada plan dice «Trae sin costo: …» y, aparte, lo contratado con su valor; en el Premium, Caja chica y Contabilidad salen entre lo que trae.
  5. En la web, al pasar el ratón por el botón de cada plan, abajo a la izquierda debe verse condomanager.vip/register?plan=inicial, ?plan=profesional y ?plan=premium; el verde de la portada y el blanco «Solicitar Demo Gratis» del final muestran ?plan=inicial. Tras registrarse desde un plan, Suscripción lo marca «Tu plan · demo».

  Para ver un módulo en el cobro: Superadmin → Activar por Condominio → Condominio Demo → un módulo
  por módulo o por usuario.

**Sexta subida del 1-ene (hecha, con el «sube todo» de Gina): las respuestas a los correos del comité le llegan al comité.** condomanager `193de3c`, READY en Vercel. Sin migraciones. Producción comprobada: la portada responde y Perfil del condominio pide iniciar sesión.
- Qué cambia: la confirmación del registro, la invitación a activar, la aprobación o el rechazo del residente y los avisos (pago confirmado, mora, reservas) llevan «Responder a» al correo del comité, el «Email» de Perfil del condominio → Contacto. El pie dice adónde llega la respuesta.
- Sin ese correo, el pie dice «Este correo no recibe respuestas», y la respuesta no se desvía a otra dirección. De los tres comités, dos tienen correo escrito; el Demo, sí.
- El aviso de cuenta eliminada responde a soporte@condomanager.vip, la dirección que el mismo correo ya indica.
- Pruebas: `test:correo-del-comite` 6/6, nuevo, con 12 de 12 mutaciones detectadas; `registro-y-salida` 3/3 y `eliminar-cuenta` 6/6; tsc limpio. Detalle: `CORREO-DE-CADA-CONDOMINIO.md` §2.
- **Para probar (Gina):** en el Demo, como administración, aprobar o registrar un pago del lote de la cuenta de propietaria. En el correo «pago aprobado» que le llega, pulsar «Responder»: el destinatario debe ser el correo del Demo, y el pie debe decir «Si respondes este correo, tu respuesta le llega a Condominio Demo». En Perfil del condominio → Contacto, debajo de «Email», sale la explicación.
- **Decide Gina:** a qué dirección responden los correos de la plataforma: la bienvenida del administrador y los avisos de la suscripción, que dicen «respóndenos este correo». Recomendado: soporte@condomanager.vip, que ya reenvía Cloudflare y es la del responsable de los datos.

**Subidas con tope: fotos de la unidad y logo del comité (1-ene, noche; subido).** Gina: «de una vez aprovechemos mejorando el error de la subida de archivos por tamaño?» y «revisaste en todo condomanager en donde nomas esta habilitado para subir? logo, firma, fotos, archivos, etc». Se revisaron los 16 selectores de archivo; la tabla de cada uno, con su tope y quién lo hace cumplir, está en condomanager/docs/precios-y-topes.md §6.
- ⚠️ **Las fotos de la unidad no funcionaban**: la tabla nunca tuvo el permiso base, así que nadie veía, subía ni borraba una foto, ni siquiera el dueño. Arreglado: el dueño ve y borra las de su lote, la administración las ve, otro vecino no. Ahora la foto se achica antes de subir, el tope es de 5 MB y la registra el servidor después de comprobar que llegó completa (cambio de base 20270102060000).
- El logo del comité entraba de cualquier peso dentro de la ficha del comité; ahora se achica a 512 píxeles y hasta 100 KB, y la base no acepta otro (20270102070000). El logo de la factura usa la misma función.
- El cubo viejo «condomanager-inmuebles» de la base (público; cualquier cuenta podía subir y borrar) quedó cerrado.
- Dos pruebas de la base que fallaban desde el 1 y el 2-ene: la columna del plan de la demo sin permiso de lectura (20270102080000) y la de Firmas, que esperaba borrar el .p12 al terminar la prueba gratis; con la regla del 2-ene el módulo queda contratado y el .p12 sigue.
- **Queda para Gina:** el cubo «property-media» de DomusCRM es público, sin tope, y cualquier cuenta del ecosistema puede subir ahí. No se tocó: es de otro producto.
- **Probar:** como propietario, en Mis unidades, subir una foto grande del celular: se achica y queda guardada; un PDF muestra el aviso. Como administración, en Configuración → Perfil, subir un logo: se achica y sale en la vista previa.

**Costos del ecosistema, lo que consume cada módulo y la regla del precio base (1-ene, noche; subido).** Gina: «ahora no hay informacion que ayude a cotizar, estamos poniendo por poner, asi sea que tomemos del mercado, no significa que sea lo que tengamos que cobrar porque nuestros servicios de pronto o valen mas o valen menos pero sin tener esas cifras como establecer precios».

- **Hecho (documentos).**
  - `diseno-sorsabsa/docs/COSTOS-DEL-ECOSISTEMA.md` (nuevo) trae lo que pagamos al mes a cada proveedor, con los precios leídos hoy, cómo se reparte por producto, cuánto cuesta un comité y el monitor de costos que falta.
  - `condomanager/docs/precios-y-topes.md` (condomanager `b8036a4`) trae los rangos de cada módulo, lo que consume cada uno (revisado en el código), el espacio del comité por plan y la opción de su propio Google Drive.
- **La regla de precios sigue como la dejó Gina el 26-dic** (`condomanager/docs/modulos.md` §15), y la pantalla la cumple. El vendedor vende con el precio base del catálogo y no baja de él. El superadministrador fija las condiciones de cada condominio en Marketplace → Por condominio, nunca menores que la base. Gina, 1-ene: «esos precios base son lo que se gasta, mas la utilidad que se debe tener por cada cosa».
- **⚠️ Lo que no sirve, encontrado al revisar:**
  1. Resend está en el plan gratis: 100 correos al día para todo el ecosistema. Un comunicado a más de 100 personas pierde el resto del día. Arreglo: Resend Pro, $20 al mes (Gina).
  2. Caja chica no guarda el respaldo de cada gasto; solo anota el tipo y el número del comprobante.
  3. Los comprobantes de Recaudación (hasta 10 MB cada uno), los PDF de Firmas (hasta 25 MB) y las fotos de las unidades no cuentan en ningún tope. Las fotos de las unidades tampoco tienen tope de tamaño.
  4. Los correos no se anotan por condominio, y sin eso no se sabe cuánto consume cada uno.
  5. El precio del plan no se puede ajustar por condominio, porque está fijo en el código. Queda además en la base la función vieja `fijar_precio_acordado`, que no revisa el mínimo; la pantalla ya no la usa.
- **El catálogo no tiene este detalle.** Gina: «pero si te das cuenta que este nivel de parametrizacion no tiene el catalogo de modulos?».
  - Hoy cada módulo tiene dos precios planos (el mínimo por módulo y el mínimo por usuario) y su espacio, pero no tiene medida, rangos, costo, utilidad ni consumo.
  - Los planes no están en el catálogo: están escritos en el código y, aparte, en la web.
  - Diseño del catálogo completo: `condomanager/docs/precios-y-topes.md` §6.
- **Por construir, en orden:**
  1. la ficha del módulo con medida, rangos, costo, utilidad y consumo, con el peso máximo de cada tipo de archivo (Gina: «un comprobante de pago de caja chica no puede pesar mas alla de un valor especifico en md»). Hoy esos pesos están fijos en el código, y las fotos de las unidades no tienen ninguno (unos 2 días);
  2. el catálogo de planes (1 a 2 días);
  3. el rango y el plan en «Por condominio», y su cobro en la suscripción (2 a 3 días);
  4. la medición (correos por comité y módulo, y que cuenten todos los archivos) y el monitor de costos, con el detalle que pide Gina: «el ecosistema cuesta $67 al mes, solo condomanager gastó $16 y solo el sector 46 consumio de los $67 apenas $3». Cuatro niveles (ecosistema, producto, cliente y módulo), y después el resto del ecosistema (`COSTOS-DEL-ECOSISTEMA.md` §4);
  5. el espacio del comité por plan;
  6. el respaldo de Caja chica;
  7. su propio Google Drive, si Gina lo aprueba;
  8. quitar la función vieja `fijar_precio_acordado`.
- **Decide Gina:**
  - la hora de la gente, las horas de soporte por comité y la comisión;
  - la utilidad de cada plan y módulo;
  - cuándo pasar a Resend Pro, Vercel Pro y Supabase Pro;
  - los GB de cada plan;
  - si se construyen el monitor y el Google Drive propio.

**Facturación en el catálogo y la web sin lo que no existe (1-ene, noche; subido).** Gina: «si facturacion ya tenemos por que no se incluye en el catálogo?», y que la multi-firma, el soporte 24/7 y la consultoría no se ofrezcan si no están claros.

- **Hecho.** Facturación electrónica entró al catálogo, incluida en Profesional y Premium. La web y el resumen del Premium ya no ofrecen multi-firma, soporte 24/7 ni consultoría. Detalle en «Lo que los planes prometen en la web y falta construir», puntos 1, 4 y 6. condomanager `27e3351`, migración `20270102040000`, aplicada y registrada.
- **Corregido de paso.** Las pruebas de reservas (cobro de servicios, reservas con cobro, políticas y reservas en la base) fallaban desde la regla del marketplace de hoy, que pide condiciones de cobro a todo módulo activo. Vuelven a pasar: 7, 35, 26 y 24 comprobaciones.
- **Para probar (Gina).** Como administradora del Sector 46 → Marketplace: «Facturación electrónica» aparece sin precio. En condomanager.vip, el Premium ya no dice soporte 24/7, consultoría ni multi-firma.
- **Precio aplicado.** $12 al mes más IVA, por módulo, en el Inicial (migración `20270102050000`). Los topes y su recargo: propuesta en `condomanager/docs/precios-y-topes.md`, a decidir después del análisis de costos.

**La ficha del módulo dice en qué planes viene (1-ene, noche; subido).** Gina: «debería haber un campo que diga en que planes se incluye para saber en cuales están» y «ademas es un formulario largo, debe ser optimizado».

- **Cómo queda.** La ficha de cada módulo en el Superadmin va en dos columnas: «El módulo» y «Cómo se vende». La segunda trae «Incluido en los planes» (Inicial, Profesional, Premium) y, debajo, las condiciones de venta. Arriba, «Incluido en» resume lo guardado, y el botón de guardar queda siempre a la vista. Al marcar un plan se marcan los de arriba, porque lo que trae un plan lo traen también los de arriba (la base ya lo exigía). Las dos listas del catálogo dicen «Incluido en Premium». La ficha de módulo nuevo es la misma.
- **Corregido de paso.** La ficha rechazaba la clave «caja_chica» (solo aceptaba guiones), así que ningún módulo con guion bajo se podía guardar. Al editar, la clave ya no se cambia, porque el sistema reconoce el módulo por ella. Eliminar un módulo ya no abre una ventana encima.
- **El aviso naranja de «Módulo base».** Gina: «la alerta naranja de que condominio viene? porque si esta activo se desactiva para que se organice bien, de pronto esta alerta es porque se activo en la construccion?». Era el Condominio Demo, activado el 1-ene gratis por la cuenta de demostración (todos los módulos, para capacitar a ventas), no un resto de la construcción: no se desactiva. Como la Demo tiene todos los módulos, el interruptor quedaba trabado en todos. Ahora la ficha dice «Dónde está activo: Condominio Demo (demostración)», y «Módulo base» se traba solo por comités de verdad, nombrándolos. Regla nueva `uso_del_modulo`, solo del superadmin (migración `20270102030000`, aplicada y registrada; pruebas de la base 4/4). condomanager `8c2cb0f`.
- **Comprobado.** Pruebas del marketplace 10/10: la escalera de planes contra la regla de la base en todos los casos, caja_chica, una sola ficha y nada de ventanas encima. Rompiendo a propósito cada regla, las pruebas lo detectan (4 de 4). condomanager `c660fc8`.
- **Para probar (Gina).** Abrir la ficha de Caja Chica (la de tu captura): arriba dice «Incluido en: Premium», a la derecha Premium está marcado, y «Guardar cambios» guarda.

**El marketplace se compra (1-ene, noche; subido).** Gina: «planes y modulos a prueba, los modulos se facturan en la facturación del mes siguiente, un modulo extra a un plan es cobrado, solo su negociación puede "cambiar" las condiciones de cobro del modulo». Lo que manda: `condomanager/docs/modulos.md` §15, «El marketplace se compra».

- **Cómo opera.**
  1. Lo que trae el plan está activo y va en cero en la factura.
  2. Un módulo extra se compra en «Marketplace», la primera entrada del menú del administrador: elige por usuario activado o por módulo, al precio del catálogo, y antes de activarlo ve su prueba, desde cuándo se factura y cuánto sería hoy.
  3. Al terminar la prueba, el módulo sigue funcionando y entra completo en el pago siguiente. Ningún día de prueba se cobra.
  4. 7, 3 y 1 días antes de ese pago la administración recibe el aviso por la campana y el correo; si lo desactiva antes, no entra.
  5. Solo una negociación registrada cambia las condiciones (otro precio, o gratis con su motivo).
- **Lo corregido.** Expediente (sectores 45 y 46) y Reservas (46) estaban «gratis» por una migración del 30-dic que citaba un contrato de la asociación que no existe. Volvieron a prueba desde el día en que se activaron, por usuario al precio del catálogo: Expediente hasta el 29-ene ($0,50), Reservas hasta el 25-ene ($0,15). Los módulos que tenían 0 días de prueba quedaron con 30.
- **Comprobado.** Pruebas de la base con el cambio, deshechas al terminar: marketplace 33, cobro 17, base de cada plan 4, condiciones de venta 17, solo lectura 7. Se detectan cuatro fallas metidas a propósito. tsc limpio; pruebas de la aplicación 6/6, 13/13, 5/5 y 3/3. Aplicado en la base y verificado. Subido en condomanager `f2a0f54` y `881dc88`.
- **Para probar (Gina).** Entrar como administradora del Sector 46 → Marketplace (primera entrada del menú). Expediente y Reservas dicen «Prueba hasta…». Un módulo no activado muestra «Por usuario» y «Por módulo» con su precio, y pregunta antes de activarlo.
- **Decide Gina.** El precio de Gestión documental y de Firmas: sin precio en el catálogo, el administrador las ve y no puede comprarlas.
- **Límite conocido.** Quien desactiva un módulo antes del pago y lo reactiva después lo usa sin pagar hasta el pago siguiente. Cerrarlo pide cobrar los días desde la reactivación.
- **Corregido el mismo día** (condomanager `d2415b7`): el mensaje del bloqueo, el enlace para pagar y el aviso antes de facturar decían «Configuración → Suscripción», que no existe en el menú. Ahora dicen «el Marketplace».

**El bloqueo, la cuenta de demostración y el gratis con motivo (1-ene, noche; subido).** Gina: «construye el bloqueo»; «condominio demo debe tener una excepción, este sirve para capacitar al personal de ventas así que además de estar en plan inicial se le activa todos los módulos gratis»; «para darlo gratis es porque había una negociación».

- **Inventario al 1-ene** (motor de pagos y base de CondoManager):
  - 3 comités, todos en prueba del Inicial y sin ningún pago.
  - Sector 46: su prueba termina el 9-ene; si no paga, se bloquea el 17-ene, pasada la gracia de 7 días.
  - Sector 45: su prueba termina el 14-ene; si no paga, se bloquea el 22-ene.
  - Condominio Demo: no se bloquea.
  - Módulos aparte: Reservas por usuario en el Sector 46 ($0,15 × 2 usuarios); Expediente gratis en el 45 y el 46, con el motivo «Incluido en el contrato de la asociación (Gina, 30-dic-2026)».
  - Ingreso posible si los dos sectores pagan el Inicial: $58,30 al mes sin IVA ($67,05 con IVA).
- **Construido y subido** (condomanager `bd617f7`, migración `20270102000000_solo_lectura_y_demostracion.sql`, aplicada; detalle en condomanager `docs/modulos.md` §15):
  - **Solo lectura.** Vencida la prueba o el plan sin pagar (pasada su gracia) o suspendida la suscripción, el comité ve y descarga lo suyo, pero no crea ni cambia nada. Pagar desbloquea en el acto. El panel lo avisa arriba, con el enlace a Suscripción. Un cron diario trae el estado del motor de pagos.
  - **Cuenta de demostración.** El Condominio Demo sigue en el Inicial, con todos los módulos publicados gratis, y lo que se publique después le llega solo. No se bloquea y no se paga.
  - **Gratis solo con motivo.** En Superadmin → Marketplace, al elegir «Gratis» hay que escribir quién lo negoció y por qué; sin motivo no se activa.
- **Para probar (Gina):**
  1. Superadmin → Marketplace → un comité → un módulo → «Gratis»: pide el motivo, y sin motivo no deja activarlo.
  2. En el Condominio Demo, su Marketplace muestra todos los módulos activos. En Suscripción, «Pagar y activar» responde que la cuenta de demostración no se paga.
  3. El bloqueo se verá cuando venza el primer comité sin pagar: el Sector 46, el 17-ene.
- **Pendiente (Gina, 1-ene):**
  - **El CRM de ventas.** Gina: «el crm debe empezar a ser pulido, construido, gestionado para que pueda ser usado por el equipo comercial sobre los productos del ecosistema»; «el crm nos hubiese dicho que se vendió, quién vendió y si estaba ligado a una negociación»; «que además era un producto transversal y también pueda venderse de forma independiente». Hasta que exista, el motivo del gratis es el registro de la negociación. Lo ya anotado del CRM (vendedores, cartera, comisiones) está en `PENDIENTES-ECOSISTEMA.md`.
  - **Probar un módulo con el plan activo y quedárselo.** Gina: «tengo un plan activo y se me ocurre probar expedientes, me gusto y me lo quedo el siguiente mes se me factura, previo a facturarme me anticipa que será facturado en x fecha, esto le da la oportunidad de desactivar el modulo si acaso no quizo contratarlo y por ende no entra en la factura del mes». Hoy la prueba existe, pero al terminar el módulo se apaga, y no hay aviso. Es la «compra desde el marketplace».
  - **Precios del catálogo que faltan.** Gestión documental y Firmas solo se pueden dar gratis: el catálogo no les tiene precio. Expediente, Caja chica, Gestión documental y Firmas tienen 0 días de prueba. Los fija Gina en Superadmin → Marketplace.

**Trabajo en paralelo del 1-ene** (Gina: «si ves que puedes poner a otros agentes a trabajar pues hazlo o si crees que puede haber sesiones a la par avanzando algo hazlo»). Cada agente trabaja en su propia copia, sin subir ni juntar nada. Al terminar, la sesión principal revisa, junta lo que sirva y anota aquí lo que encontraron.
- **Gestión documental:** expedientes, las tres etapas del archivo, el índice descargable y retirar un archivo subido por error. Copia `C:\condomanager-documentos`, rama `documentos-expedientes`.
- **Facturación:** corregir y reenviar una factura DEVUELTA con la misma clave. Copia `C:\pagos-sorsabsa-devuelta`, rama `facturacion-devuelta`.
- **Sin copia, solo informe:**
  - los plazos legales de conservación de cada serie documental (tributario, civil, propiedad horizontal y protección de datos);
  - cómo verificar que quien se registra es dueño, y su celular (Gina, 1-ene: «cualquiera puede ingresar sin ser dueño»; «me interesa tener en la base propietarios antes que familiares y por las personas que entraron ya vimos que ingresó un familiar»);
  - lo que promete la web frente a lo que hace el producto, con el circuito comercial completo (Gina, 1-ene: «ya podemos vender la solucion sin problema y el circulo comercial estaría completo, asi que no estaría faltando a la verdad de lo que se dice en la web de condomanager.vip»).
- **Claude Desktop** prueba el Condominio Demo en el navegador de Gina. Sus instrucciones no le dejan tocar otro comité, pagar ni enviar avisos. Gina trae su reporte.
- Las dos copias tienen `node_modules` enlazado a la copia principal: antes de borrar una copia, quitar primero ese enlace.

**Hallazgos del 1-ene (informes de los agentes).** Completos en esta carpeta: `INGRESO-SOLO-DUENOS.md`, `AUDITORIA-WEB-Y-PRODUCTO.md` y `CONSERVACION-DOCUMENTOS-LEY.md`.
- 🔴 **Urgente: con solo la cédula de un dueño del listado se toma su ficha.** No hace falta saber el lote: basta marcar «Mi lote no aparece».
  - La ficha queda aprobada sin revisión, con el nombre que escribió la persona, y el dueño real ya no puede registrarse (`condomanager/app/api/registro-residente/route.ts`, camino 3, regla R5 «autoservicio» de FLUJO-PUNTA-BLANCA.txt).
  - Quien entra ve las deudas, los pagos y los comprobantes del lote, y con Expediente, la escritura, el gravamen y la copia de la cédula.
  - El Sector 46 tiene cargada la cédula de 2.008 de sus 2.027 dueños.
  - **Decide Gina:** que la activación por cédula pase por Pendientes.
- **Cómo entró un familiar como dueño:**
  - el formulario trae marcado «Propietario»;
  - Pendientes no muestra qué dijo ser la persona, ni su cédula, ni si coincide con el dueño del lote;
  - aprobar asigna siempre el lote como propietario.
  Sin revisar a fondo: una regla de la base no mira el estado, y alguien pendiente o rechazado que ya entró una vez conservaría acceso a los datos del lote.
- **Fase 1, sin costo (recomendada):**
  - registro abierto solo para dueños, sin opción marcada;
  - familiar e inquilino entran solo invitados por el dueño aprobado;
  - Pendientes muestra lo declarado y si la cédula coincide;
  - no se reemplaza el nombre del listado;
  - aprobar respeta lo declarado;
  - la base exige APROBADO;
  - el Expediente se abre solo con un documento verificado.
- **Cédula y celular, después:**
  - webservices.ec no sirve: solo da el nombre y si la persona vive. No recomendado.
  - El Registro Civil oficial cuesta de $0,08 a $0,30 por consulta y exige contrato y una sociedad con RUC.
  - El SMS cuesta de $0,023 a $0,39 por código.
  - La foto del rostro es un dato biométrico (LOPDP arts. 4 y 26) y obligaría a cambiar /privacidad.
- 🟠 **La firma `.p12` del comité:** su titular y su cédula se guardarían en `condominios.configuracion`, que toda cuenta puede leer. Además, la pantalla dice «Conectado SRI» sin ninguna conexión. Hoy ningún comité la tiene guardada (comprobado el 1-ene), así que no hay nada expuesto. Arreglar antes de que un comité la suba.
- **Para vender sin faltar a la verdad, cinco bloqueos:**
  1. la portada promete la factura electrónica del SRI, cifras (+100 condominios, 12k unidades, 99,9 %) y tres testimonios inventados;
  2. no se puede cobrar de verdad: PayPhone está en modo prueba y Vercel Hobby no admite uso comercial;
  3. SORSABSA cobraría el IVA sin emitir la factura (Fase 2 pendiente), y su firma vence el 30-ene-2027;
  4. no hay términos ni contrato, y el registro del comité no pide aceptar nada;
  5. los planes no cambian nada dentro del producto, y ningún módulo se puede pagar (B17).
- **Otras fallas:**
  - el corte por falta de pago solo ocurre al iniciar sesión;
  - el registro del comité pide la fecha de nacimiento y la descarta;
  - 21 rutas devuelven el error de la base, a veces en inglés;
  - hay textos en inglés: «Contratado (Add-on)», «Email», «Login:»;
  - «Mensajes» figura incluido y a la vez con precio;
  - Reservas no puede cobrar un área con costo;
  - el mapa del sitio tiene una ruta que no existe;
  - un comité no puede darse de baja ni llevarse sus datos;
  - sorsabsa.com/productos ofrece productos archivados;
  - la prueba del Demo vence el 15-ene.
- **La ley de conservación choca con la Gestión documental** en dos frases: «nunca se eliminan» y «nada se borra». La LOPDP pide guardar solo lo necesario y borrar al vencer el plazo (arts. 10, 15 y 18). Plazos por serie:
  - actas, convocatorias, resoluciones e institucional: mientras exista el comité (Reglamento de la LPH, arts. 43, 54 y 60);
  - oficios, ingresos, circulares, certificados e informes: 10 años (CC art. 2415);
  - mora y convenios: 10 años desde el pago total o el último reconocimiento de la deuda (CC arts. 2414, 2415 y 2418);
  - facturas y retenciones: 7 años (Reglamento de Comprobantes art. 41; CT art. 55).
  Un archivo subido por error se destruye, y queda solo un registro sin datos personales (resolución SPDP-SPD-2025-0030-R). La LOPDP se leyó en resúmenes: confirmar con el texto completo antes de construir.
- **Decide Gina:**
  - la activación por cédula (R5);
  - si un familiar ve la deuda, paga y reserva;
  - qué documentos se piden a herederos y apoderados;
  - quién paga los SMS y las verificaciones;
  - si se corrige ya la portada o se construye primero lo que promete;
  - cuándo pasar PayPhone a producción y Vercel a Pro;
  - los términos, el acuerdo de encargo y la casilla para aceptarlos;
  - tres planes, o por usuario más módulos;
  - extender la prueba del Demo;
  - qué productos muestra sorsabsa.com;
  - cambiar «nada se borra» por la regla de la LOPDP.
- **Hasta dónde llegaron. Se retoman la próxima semana o cuando Gina lo pida** (Gina, 1-ene: «deja guardando en la hoja de ruta hasta donde llegaron y que seguiran avanzando la siguiente semana o cuando lo pida»). Se detuvieron para cuidar sus tokens.
  - **Expedientes de la Gestión documental:** el agente se detuvo mientras escribía la prueba de la pieza 1.
    - Dejó un borrador sin probar del cambio en la base y de su prueba: `20270101231500_documentos_expedientes.sql` y `supabase/pruebas/documentos_expedientes.sql`.
    - Está guardado en la rama `documentos-expedientes` (commit `da5c2e7`), subida a GitHub el 1-ene sin juntarla a main: es un borrador sin probar y sin pantallas; publicarlo así podía romper la Gestión documental, que funciona.
    - Falta terminar y probar la pieza 1 (expedientes) y hacer las piezas 2 a 5: las tres etapas del archivo; el índice descargable; retirar un archivo subido por error, ahora con la regla de la ley (se destruye el contenido); y los documentos.
  - **Reenviar una factura DEVUELTA:** el agente se detuvo antes de escribir nada.
    - La rama `facturacion-devuelta` (`C:\pagos-sorsabsa-devuelta`) está igual que `main`.
    - Se empieza de cero: `pagos-sorsabsa/lib/facturacion/README.md` §3 y la ficha técnica 2.35, §5.10 y nota 1 de §11.
  - **Los tres informes:** terminados y guardados en esta carpeta.
  - **La prueba del Demo con Claude Desktop:** la hace Gina, y trae la parte «No funciona» de su reporte.
  - **Hecho el 1-ene:** la rama `documentos-expedientes` está en GitHub. Revisadas todas las carpetas con git de esta computadora: nada queda sin subir. Para borrar una de las dos copias, quitar primero su enlace de `node_modules`.

**Subida del 31-dic, hacia las 08:00 (hecha, con el «si» de Gina): privacidad, eliminar mi cuenta y cada quien ve lo suyo.** Iba para el 1-ene; se adelantó para que Gina la pruebe hoy y el 1-ene ya esté probada. Es condomanager `dd8a5d2` (privacidad), `d9099f3` (eliminar mi cuenta) y `dacc61b` (cada quien ve lo suyo), READY en Vercel.
- **Base real, en este orden:** `20261231110000_datos_sensibles_con_autorizacion`, `20261231130000_eliminar_cuenta_con_plazo` y `20261231140000_cada_quien_ve_lo_suyo` antes de subir; `20261231120000_quitar_datos_sensibles_de_residentes` después del READY (las cuatro columnas estaban vacías). Antes se respaldaron las funciones, las reglas y las vistas.
- **Pruebas en la base real, con rollback:** 22 de 23 pasan con las migraciones. `modulos_activacion.sql` falla igual que antes, porque le falta una cuenta de propietario en el comité de su administrador (ver la pendiente de «Cada quien ve lo suyo»).
- **Producción comprobada:** `/eliminar-datos` tiene el texto nuevo. `/privacidad` tiene la fecha del 31-dic, nombra la fecha de nacimiento y la discapacidad, y ya no dice «No tratamos datos de salud». `/register` y `/cuenta/reactivar` responden. El cron `/api/cron/eliminar-cuentas` rechaza a quien no está autorizado.
- **Segunda subida del 31-dic (hecha, con el «adelante con todo» de Gina): los datos del representante legal.** condomanager `303e74d` (la prueba de datos sensibles acepta la columna ya quitada) y `649ccaa` (la cédula y el correo del representante legal, solo para la administración; ver «Cada quien ve lo suyo»), READY en Vercel.
  - Base real, en este orden: `20261231150000_representante_solo_administracion` antes de subir; `20261231160000_condominios_sin_datos_del_representante` después del READY. Antes se respaldaron los permisos de `condominios`.
  - Pruebas en la base real, con rollback: 23 de 24 pasan, entre ellas `representante_solo_administracion.sql` (OK 11). `modulos_activacion.sql` falla igual que antes.
  - Producción comprobada: el registro en Demo y el ingreso cargan sin errores, y las opciones del registro responden.
- **Tercera subida del 31-dic (hecha, con el «ya podemos empezar» de Gina): el recuadro de la firma sale de la ficha del propietario.** condomanager `91fbe8f` (pendientes de enero en `QUIEN-VE-QUE.md`) y `a8f92b7`, READY en Vercel. Gina: «ese recuadro es el que se debe activar solo cuando el módulo firmas se active, entonces se debería quitar para que nadie los suba».
  - Las pantallas Nuevo, Editar y Ver residente ya no tienen la sección «Firma Electrónica».
  - Base real, después del READY: `20261231170000_firmas_carpeta_cerrada`. La carpeta `condomanager-firmas` era pública y sus 6 reglas dejaban a cualquier cuenta subir, reemplazar o borrar; quedó privada y sin reglas. Nunca tuvo archivos. Antes se respaldaron las 6 reglas.
  - Pruebas: `supabase/pruebas/firmas_carpeta_cerrada.sql` OK 5 en la base real; `tests/firmas-solo-con-modulo.test.ts` 3/3.
- **Cuarta subida del 31-dic (hecha, con el «si, adelante» de Gina): Firmas, fase 1, en borrador.** condomanager `7eac792` y `12ffff8`, READY en Vercel. Nadie lo ve todavía: el módulo está en borrador en el catálogo y ningún comité lo tiene.
  - Base real, antes de subir: `20261231180000_modulo_firmas`. Quedaron 4 tablas vacías, el módulo en borrador y 3 avisos nuevos.
  - Pruebas en la base real, con rollback: 25 de 26 pasan, entre ellas `firmas.sql` (OK 34). `modulos_activacion.sql` falla igual que antes. Pruebas del código: 71 de 71.
  - Producción comprobada: sin sesión, la pantalla de Firmas lleva al ingreso y «enviar» responde «No autorizado». Mi firma responde «El almacenamiento de firmas no está configurado»: falta la carpeta privada de documentos en Cloudflare, la misma del expediente.
  - **Hecho el 31-dic (noche):** Cloudflare, desde Claude escritorio con el sí de Gina en cada paso: cubos privados `condomanager-expedientes` y `condomanager-comprobantes` con CORS para www.condomanager.vip; el token `condomanager-vercel` ampliado a los dos (misma clave); `S3_BUCKET_EXPEDIENTES` y `S3_BUCKET_COMPROBANTES` en Vercel Production y producción redesplegada. Comprobado: `/api/firmas/mi-firma` y `/api/expediente/subir` ya no dicen «no configurado» (piden sesión). Firmas publicado en el catálogo solo a pedido (ACTIVO, sin prueba, gratis por contrato) y activado **solo para Condominio Demo** con `asignar_modulo`.
  - **Falta, lo prueba Gina:** en Demo, guardar su firma, redactar y emitir un documento en Gestión documental y pedir las firmas desde él (desde el 31-dic, noche, Firmas ya no redacta); y en el 46, adjuntar la foto de un comprobante. Para pedirle la firma a otra persona, Demo necesita un miembro de la directiva que sea propietario con cuenta.
  - **Cloudflare tiene un saldo vencido de $0,70:** lo paga Gina en Facturación, para que no se corte el almacenamiento.
- **Subida del 31-dic (noche, con el «si» de Gina): numeración de documentos y Gestión documental, paso 1.** condomanager `ccd251c` y `d1441de`. Gina (31-dic): «pero enero es mañana, necesito mañana presentar, hoy se debe corregir». Lo decidido está en `condomanager/docs/gestion-documental.md` §4 (qué hace cada pieza y cómo se vende) y §7 (numeración).
  - Base real, antes de subir: `20261231200000_gestion_documental`. Quedaron 11 tipos de documento en cada uno de los 3 comités y el módulo «Gestión documental» (clave `documentos`) en el catálogo, solo a pedido. Activado gratis **solo en Condominio Demo** con `asignar_modulo`. No hay documentos todavía.
  - Qué se ve: **Operación → Documentos**, en todos los comités, para la administración: siglas, formato del número con piezas y «Así sale», tipos con su prefijo y su próximo número, vuelta a 1 cada año y la historia de cambios. En Demo, el menú **Gestión documental**: borrador sin número, referencia, emitir con número, imprimir en A4 con líneas de firma y anular. Manual: `condomanager/docs/MANUAL-ADMIN.md` §7-ter-bis.
  - Pruebas en la base real, con rollback: 27 de 28 pasan, entre ellas `gestion_documental.sql` (OK 26) y `firmas.sql` (OK 34). `firmas.sql` había empezado a fallar al activar Firmas en Demo, porque suponía que ningún otro comité lo tenía; ahora elige un comité sin el módulo (`d1441de`). `modulos_activacion.sql` falla igual que antes. Pruebas del código: `test:documentos-numeracion` 7/7, más las de Firmas, mora y permisos.
  - Precisión a una regla escrita: el próximo número no baja del último emitido en el período (antes decía «solo sube»). Así se corrige un número mal escrito antes de emitir el primero, y lo emitido nunca se repite.
  - **Lo prueba Gina en Demo:** primero las siglas en Operación → Documentos (sin siglas no se emite); después un documento nuevo, emitirlo e imprimirlo.
  - **Siguió esa misma noche:** los pasos 2 y 4 se subieron (entrada siguiente). Falta el paso 3: la presentación con el escaneo de la fe de presentación y lo que llega al comité (Ingreso). Después, en enero: expedientes (EX), índice descargable y plazos de conservación.
- **Subida del 31-dic (noche, con el «si» de Gina): Gestión documental, pasos 2 y 4. Firmas solo firma lo emitido y se contrata junto con Gestión documental.** condomanager `ecdcd57`, READY en Vercel. Gina (31-dic): «me siento mezclando cosas de gestion documental en firmas», y «si» al paquete. Detalle: `condomanager/docs/gestion-documental.md` §7 («pasos 2 y 4») y `condomanager/docs/firmas.md` §7.
  - Base real, antes de subir: `20261231210000_firmas_sobre_documento`. No había documentos de Firmas ni de Gestión documental (0 y 0): no se tocó nada existente. Firmas requiere Gestión documental (`modulos.requiere`); Condominio Demo ya tiene los dos.
  - Qué se ve en Demo: en un documento emitido de Gestión documental, «Pedir firmas» (quiénes, hasta qué fecha; firma primero quien pide, con su firma guardada). El pedido sigue en Firmas con su tipo y su número. El documento muestra cuántos firmaron, y su historia anota «Se pidieron firmas» y «Firmado por todos». En Firmas ya no está «Nuevo documento». En el Marketplace, Firmas no se activa sin Gestión documental, y Gestión documental no se quita con Firmas activo.
  - Producción comprobada: `/api/firmas/pedir` pide sesión, y la ruta vieja de envío ya no existe (404).
  - Pruebas en la base real, con rollback: `firmas.sql` OK 39 (falla sin la migración) y `gestion_documental.sql` OK 26. Código: tsc y eslint limpios; `test:firmas-solo-con-modulo` 3/3, `firmas-modulo` 5/5, `firmas-editor` 6/6, `documentos-numeracion` 7/7, y las de permisos y mora.
  - **Lo prueba Gina en Demo:** siglas (Operación → Documentos), documento nuevo, emitir, «Pedir firmas» (si no tiene su firma guardada, «Mi firma» aparece ahí mismo), y ver el pedido en Firmas e imprimirlo con las firmas.
  - **Sigue esta misma noche:** el paso 3, la entrega (fecha, ante quién, número de trámite y quién lo entregó) con la foto o el escaneo de la fe de presentación, y lo que llega al comité (Ingreso, IN) con «En respuesta a…».
- **Subida del 31-dic (noche, con el «si» de Gina), una sola para tres trabajos: Gestión documental paso 3, Firmas fase 2 (la firma electrónica con el `.p12`) y Caja Chica paso 1.** condomanager `71c63c9`, READY en Vercel. Gina (31-dic): «recuerda que vercel no puede llegar a 100 en un dia», «antes de subir para hacer una sola subida», y que Caja Chica esperaba para subir junto. Junta `142f23e` (paso 3), `409e581` (Firmas fase 2) y la rama `caja-chica` (`c8ea5c0`, `03ba3a2`). Detalle: `condomanager/docs/gestion-documental.md` §7, `condomanager/docs/firmas.md` §8 y `condomanager/docs/caja_chica.md`.
  - Base real, antes de subir: `20261231220000_documentos_entrega_y_recibidos` y `20261231230000_firmas_electronica`, en una sola transacción. La de Caja Chica (`20270101090000`) ya estaba aplicada. Ninguna de las tres toca lo de las otras (revisado).
  - Qué se ve en Demo:
    - Gestión documental: dónde se presentó cada documento, con su fe de presentación; lo recibido, con su número de ingreso; «Contestarlo».
    - Firmas: al pedir las firmas se elige con qué se firma, la imagen o la firma electrónica (no viene marcada ninguna). Con firma electrónica, firma primero quien pidió; cada persona firma con su `.p12` en su navegador (la clave no sale de ahí), cada firma se suma al mismo PDF y se descarga «el PDF firmado», que se comprueba en FirmaEC. «Mi firma electrónica» guarda el `.p12` si la persona quiere; la clave, nunca.
    - Caja Chica: en el catálogo «solo a pedido», como Firmas (sin prueba, gratis por contrato), y activa **solo en Condominio Demo** con `asignar_modulo`, después del READY.
  - Producción comprobada: las rutas nuevas de la firma electrónica (preparar, firmar, descargar el PDF, «Mi firma electrónica») piden sesión, y la página de Caja Chica manda al inicio de sesión.
  - Pruebas en la base real, con rollback: `firmas_electronica.sql` OK 41, `firmas.sql` OK 39, `documentos_entrega.sql` OK 38, `gestion_documental.sql` OK 26 y `caja_chica.sql` OK 40 (también después de activarla en Demo). Código: tsc y eslint limpios; `test:firmas-electronica` 6/6, `caja-chica` 4/4 y las otras 8.
  - ⚠️ **Para probar la firma electrónica en Demo hace falta una cuenta con ficha y cédula.** La única cuenta de Demo es la de administración, sin ficha de residente, y la firma se acepta solo si el certificado trae la cédula de la ficha de quien firma. Gina: registrarse en Demo como propietaria con su cédula (con otro correo), aprobarse y sumarse a la Directiva desde la administración, y con esa cuenta pedir las firmas y firmar.
  - **Lotes de prueba en Demo (31-dic)**, por pedido de Gina: «puedes cargar unos 10 lotes del sector 46 en demo, para probar».
    - Son 10 lotes baldíos del Sector 46, mz 1 lotes 2 a 11, copiados con su código predial, sus medidas, sus coordenadas y su peso (1 cada uno, como en el Sector 46).
    - No se copió nada de personas: ni propietarios, ni residentes, ni precios, ni descripción. Así ningún aviso de una prueba puede llegar a gente real.
    - Con esto el registro de Demo ya pide lote.
    - Demo es propiedad horizontal y el Sector 46 no, así que en Demo la mora sigue la regla fija de propiedad horizontal.
  - **Decidido por Gina el 31-dic** («si a tus dos preguntas») **y construido**. Subido el 31-dic a las 22:55 con el «si» de Gina (condomanager `7edbe1c` y `857d389`, READY en Vercel); la migración `20270101200000` se aplicó en la base antes de subir:
    - la cuenta de administración firma con firma electrónica: en «Mi firma electrónica» registra la cédula de la persona que la usa (las sesiones no la leen) y después guarda su `.p12`. Gina lo había visto en Demo: el `.p12` de la administración no se guardaba («su cédula tiene que estar en su ficha del comité»);
    - el `.p12` guardado se borra cuando el comité ya no tiene Firmas (pausado, retirado, prueba terminada) o la persona ya no tiene cuenta ahí, con aviso por campana y correo. Revisión diaria `/api/cron/firmas-p12-sin-modulo` (16:00 UTC) y en el borrado de cuentas. Si SORSABSA pone Firmas en mantenimiento, no se borra nada. Detalle: `condomanager/docs/firmas.md` §5 y §8.
    - La migración se numeró `20270101200000` porque la sesión de facturación usó `20270101110000`, el mismo número que tenía la de Firmas.
    - Pruebas en la base real, con rollback: `firmas_electronica.sql` OK 53 (secciones 10 y 11 nuevas), `firmas.sql` OK 39, `documentos_entrega.sql` OK 38, `gestion_documental.sql` OK 26, `caja_chica.sql` OK 40. Código: tsc y eslint limpios; `test:firmas-electronica` 7/7 y las demás.
    - ✅ `representante_solo_administracion.sql` fallaba en la base real por las columnas de facturación (`naturaleza_juridica`, `naturaleza_verificada`, `personeria_*`), que se leían con sesión pero no sin ella. Lo corrigió la sesión de facturación con `20270101130000_lectura_columnas_naturaleza` (aplicada): el 1-ene la prueba vuelve a dar OK 11.
  - Producción comprobada: `/api/firmas/mi-cedula` (leer y guardar) y el cron `/api/cron/firmas-p12-sin-modulo` piden sesión o autorización (401); el registro sin celular responde «Escriba su número de celular.» sin crear nada. El `.p12` que Gina ya guardó en Demo no queda por borrar (Demo tiene Firmas). `firmas_electronica.sql` OK 53 con la migración ya aplicada.
  - **Lo que Gina encontró probando Demo (31-dic, noche), corregido y subido** (condomanager `857d389`):
    - «de esta pantalla no podía pasar, me toca estar eliminando los datos de navegación»: la pantalla «pendiente de aprobación» cerraba solo la sesión de CondoManager y la entrada común volvía a entrar a la misma cuenta. Ahora sale por la salida común del ecosistema (cierra las dos). Lo mismo en «Reactivar mi cuenta → No, salir» y en «Eliminar mi cuenta» (ahí, además, la siguiente persona en esa computadora podía entrar a la cuenta eliminada sin contraseña y reactivarla).
    - «el celular no está como obligatorio y debería estarlo»: obligatorio en el registro de residentes y en el de un comité nuevo, con una sola regla en formulario y servidor. En el registro de un comité, el celular se pedía y se descartaba sin guardarlo: ahora queda como teléfono de contacto del comité.
    - «hay dos tipos de pendientes en el dashboard»: la fila de arriba se titula «Recaudación» («Cobros pendientes», «Cobros pagados», «Monto adeudado»); la de abajo son las personas por aprobar.
    - «el para en los documentos es para correo…?»: es el destinatario impreso; no envía nada. El campo ahora lo explica (`condomanager/docs/gestion-documental.md`).
    - Caja chica, que preguntó, no cambia: su cuenta de propietaria es de la directiva de Demo, y la directiva vigente la ve (`condomanager/docs/caja_chica.md` §5).
  - **La sesión de facturación subió lo suyo el 31-dic a las 22:38** (condomanager `95c7acb`, que junta `main` con `modulo-facturacion`), con sus migraciones `20270101100000` y `20270101110000` ya en la base.
  - **Lo prueba Gina en Demo:** el paso 3 (presentar y registrar lo recibido), la firma electrónica con su `.p12` real y el PDF en FirmaEC, y Caja Chica. Después de la subida: como administración, registrar la cédula en «Mi firma electrónica», guardar el `.p12` y pedir una firma electrónica; registrarse otra vez para ver que el celular es obligatorio y que «Volver al inicio de sesión» deja entrar con otra cuenta.
- **Eliminar mi cuenta, en corto:** Mi perfil → «Eliminar mi cuenta». La cuenta se desactiva en el acto: no entra, no cuenta como usuario activado, su lote no genera alícuotas si nadie más del lote tiene cuenta, no le llegan recordatorios de mora y su aviso en EcoInmobiliaria se baja. Le llega un correo con 15 días para reactivarla. La administración y el superadministrador reciben el aviso. A los 15 días un cron borra lo personal y conserva nombre, cédula o RUC, lote, pagos y comprobantes. El acceso de SORSABSA no se borra: cada producto borra lo suyo (Gina, 31-dic).
- **Gina prueba eliminar mi cuenta** en Condominio Demo, y **la reactiva al terminar**: si no, a los 15 días se borra de verdad.
  - **No con la cuenta de probadora de Sector 46:** el aviso, con campana y correo, le llega a la administración de Sector 46, que no es cuenta de Gina (comprobado el 31-dic). En Condominio Demo la administración es de Gina.
  - Registrarse en `/register/residente?condominio=condominio-demo` con un correo suyo que todavía no tenga cuenta. Desde el 31-dic Demo tiene 10 lotes de prueba, así que el registro pide lote: elegir cualquiera. Aprobarla desde la administración de Demo.
  - Mi perfil → «Eliminar mi cuenta» → confirmar: sale de la sesión y ve «Su cuenta fue eliminada» con la fecha.
  - Le llega el correo de confirmación, y a la administración de Demo, el aviso con campana y correo.
  - Como administrador: el panel avisa «1 persona pidió eliminar su cuenta», y en Residentes aparece «Por eliminar»; la ficha dice la fecha de borrado.
  - Entra de nuevo con esa cuenta: va a «Su cuenta está por eliminarse» → «Reactivar mi cuenta» → vuelve a su panel. El administrador recibe «reactivó su cuenta».
- **Aprobado por Gina el 31-dic** («si»): el correo a la persona, los avisos a la administración y al superadministrador (`condomanager/lib/cuenta/eliminacion.ts` y la migración `20261231130000`) y la página pública `/eliminar-datos`.
- **Por decidir, Gina (eliminar mi cuenta):**
  - El interés de mora de las deudas que ya tenía sigue corriendo durante los 15 días y después, según la política del comité, porque es deuda del lote. ¿Se congela desde el día del pedido? Recomendación: no; si se congela, pedir eliminar la cuenta y reactivarla serviría para frenar el interés.
  - Si se reactiva a mitad de mes, ese mes se cobra completo, como a cualquier propietario activo: el cobro diario se lo genera al día siguiente de reactivar (comprobado en la base el 31-dic). ¿Se descuentan los días que estuvo desactivada? Recomendación: no; esos días el lote siguió recibiendo los servicios del comité, y descontar permitiría pedir eliminar justo antes del cobro para pagar menos.
- **Pendiente de enero (ecosistema):** que auth-sorsabsa registre en qué productos tiene cuenta cada persona. Con eso, cada producto le diría en cuáles más está, y el acceso común se borraría cuando no quede ninguno. Hoy el correo le dice a todos que el acceso sigue y que se den de baja en cada servicio.
- **Gina mira en producción:**
  - `/privacidad`: la fecha es 31 de diciembre de 2026, §2 nombra la fecha de nacimiento, el hogar y la discapacidad, y ya no dice «No tratamos datos de salud».
  - `/register`: al final aparece «Datos opcionales del hogar». Los campos de género y discapacidad aparecen solo al marcar la casilla aparte.
  - Residentes, en una ficha: la sección «Hogar» dice que la persona no autorizó sus datos sensibles. Editar tiene el panel «Datos sensibles». Nuevo ya no pide género ni discapacidad.
  - Mis Pagos, si el comité tiene la tarifa por discapacidad: la solicitud pide la casilla de autorización.
  - Directiva, como propietaria: se ven el nombre y el cargo; el correo o el celular, solo si el miembro eligió mostrarlos.
- **Por decidir, Gina:**
  - La política dice que los datos sensibles se borran «al terminar la relación con el condominio». Hoy se borran solos solo al borrar la ficha o al descartar un registro de la bandeja. ¿Qué cuenta como terminar la relación: la ficha en «Inactivo», o que se le quite el lote al venderlo? Hasta que decida, se borran a pedido.
  - Retirar la autorización: la política dice «escribiendo al correo de contacto». Ese correo es `soporte@`, que le llega a SORSABSA, y hoy el borrado lo hace SORSABSA en la base: no hay botón. ¿Hace falta un botón para el administrador del comité?

**✅ Cada quien ve lo suyo** (resuelto y subido el 31-dic: condomanager `dacc61b` y la migración `20261231140000`). Gina: «es absurdo que yo estoy registrada, soy propietaria, sea inquilina vea fichas de otro inquilino ... ¿por qué debería ver de otro?».
- **Antes:** las reglas de `residentes`, `unidades`, `deudas`, `mensajes`, `notificaciones` (que además se podían modificar y borrar), `pago_detalle` y `medios_pago` dejaban a cualquier cuenta del comité leer todo el comité, por la API y con su propia sesión. Venían de la estructura inicial (16 a 18-jun-2026). La vista `v_deudas_pendientes` se saltaba las reglas, para cualquier comité. Había 2 cuentas de propietario en todo el sistema.
- **Ahora:**
  - la administración ve su comité, y el propietario o inquilino solo lo suyo;
  - en Directiva se ven el nombre y el cargo, y el contacto solo si el miembro lo publicó;
  - Reservas ya estaba bien: el propietario lee solo sus reservas y ve «Ocupado» en los horarios tomados.
- La clave de PayPhone nunca estuvo en `medios_pago`: vive en la bóveda central.
- La prueba `cada_quien_ve_lo_suyo.sql` falla si otra tabla vuelve a dejar leer todo el comité o si una vista se salta las reglas. Detalle en `condomanager/docs/QUIEN-VE-QUE.md`.
- **✅ Los datos del representante legal** (resuelto y subido el 31-dic: condomanager `649ccaa` y las migraciones `20261231150000` y `20261231160000`). La fila del comité la leen todos sus miembros, y con ella iban la cédula y el correo del representante legal. Ninguna pantalla del propietario los mostraba, pero se podían leer desde la base con la propia sesión. En Sector 46 la cédula estaba cargada.
  - Ahora las sesiones leen la fila del comité sin esas dos columnas. La administración de ese comité y el superadministrador las leen con `representante_del_comite()`. Datos legales las sigue mostrando y guardando igual.
  - Pruebas: `representante_solo_administracion.sql` (OK 11; sin el arreglo, falla) y `tests/representante-solo-administracion.test.ts` (falla si una consulta con sesión pide la fila entera del comité o esas dos columnas).
  - Una columna nueva en `condominios` necesita su permiso de lectura en la misma migración (detalle en `condomanager/docs/QUIEN-VE-QUE.md`).
- **Gina mira en producción, como administradora de Demo:** en el menú, Identidad → Legales. La pantalla «Datos Legales» muestra y guarda la «Identificación del Representante».
- **Pendiente de enero:** `modulos_activacion.sql` tiene que crear su propio propietario inventado.

**✅ `contactenos@condomanager.vip` recibe:** su regla se creó el 31-dic en Cloudflare → Email Routing (lo confirmó Gina el 1-ene-2027: «ya habiamos creado ese correo por routeo y aplicamos la regla»). Esta hoja seguía diciendo que no existía porque no se actualizó después de crear la regla.
- Es la dirección del formulario de la portada (opción «Ventas»), de la portada y de Configuración → Suscripción («Consulta de plan» y pedir un módulo). Detalle en `CORREO-DE-CADA-CONDOMINIO.md` §2.

**🔴 La portada de condomanager.vip promete lo que el sistema no hace** (visto el 31-dic, al comprobar la subida). El lanzamiento es el 1-ene, y con esa portada se capacita a los vendedores.
- **La facturación electrónica.**
  - La portada la anuncia como característica («comprobantes legales autorizados por el SRI»).
  - La pregunta frecuente «¿La facturación electrónica es válida ante el SRI?» responde «Sí».
  - Figura en los planes Profesional y Premium.
  - Dentro del sistema, el Plan Profesional se describe como «Usuarios activos ilimitados + Facturación SRI» (`condomanager/lib/suscripcion/planes.ts`). Eso es lo que lee el comité al pagar en Suscripción.
  - Hoy CondoManager emite solo recibos internos: el módulo Facturación no existe (`condomanager/docs/CONTABILIDAD-Y-TRIBUTACION.md` §1).
- **Premium** promete también «Control de caja y conciliación rápida», que no existe. (1-ene: la caja chica ya existe; la conciliación sigue pendiente, en «Lo que los planes prometen en la web y falta construir».)
- **Las cifras y los testimonios.**
  - La banda dice «+100 condominios activos», «12k+ unidades gestionadas», «99.9% disponibilidad» y «<24h tiempo de respuesta».
  - Hay tres testimonios con nombre, cargo y conjunto.
  - Entraron el 25-jun-2026 como texto de relleno de un rediseño (condomanager `af57a99`). Hoy ningún comité paga: el 45 y el 46 están en prueba.
- **La ley.** La Ley Orgánica de Defensa del Consumidor:
  - define la publicidad engañosa como la comunicación comercial cuyo contenido sea «total o parcialmente contrario a las condiciones reales» del servicio (art. 2);
  - la prohíbe (art. 6);
  - cuenta como infracción inducir a error sobre los beneficios del servicio (art. 7, num. 2) y sobre sus características (num. 3).
  
  Texto leído en la versión consolidada al 16-ene-2015 ([WIPO Lex](https://www.wipo.int/wipolex/edocs/lexdocs/laws/es/ec/ec128es.pdf)). La multa del art. 72 no se leyó en el texto.
- **Decisión de Gina (31-dic): «no, por ahora no».** No entra en la subida del 1-ene. La portada y el texto del Plan Profesional en Suscripción quedan como están hasta que ella lo pida. La propuesta que no se aprobó era:
  - quitar la banda de cifras y los testimonios hasta tener datos y clientes reales;
  - decir «en construcción» en la facturación electrónica y en el control de caja: en la portada, en la pregunta frecuente, en los planes y en Suscripción;
  - responder la pregunta frecuente con lo que hay hoy: recibo interno para alícuotas y cuotas, que no llevan IVA.
- **Sin decidir todavía:** si el Plan Profesional se vende a $79 mientras no exista su facturación.

**🔴 Incidente resuelto el 30-dic: la bóveda de PayPhone no podía guardar y aceptaba una clave pública.**
- **Síntoma:** al guardar el PayPhone del comité 46 en Medios de pago salía «Error al guardar credenciales de PayPhone». Las credenciales de Gina estaban bien: Token para el RUC + StoreId del listado de tiendas.
- **Causa:** al levantar los servicios el 25-dic quedó la máscara `[SENSITIVE]` como valor en `COMERCIOS_MASTER_KEY` y `PAGOS_API_KEY_DOMUSCRM` (pagos) y en `NOTIFICACIONES_API_KEY` (notificaciones). La bóveda no podía cifrar, y esa máscara entraba como clave válida a los dos servicios.
- **Arreglo, aprobado por Gina:** llave nueva de 32 bytes, se borraron las dos claves con máscara y se hizo `railway redeploy` de los dos servicios. Verificado: la máscara da 401 y CondoManager sigue entrando. Detalle en ARQUITECTURA-ECOSISTEMA.md («Railway: las variables selladas»).
- **Lo hace Gina:** volver a guardar el PayPhone del comité e invitar un probador en PayPhone Developer, porque en modo prueba solo pagan los probadores.
- **Pendiente:** clave nueva de DomusCRM para pagos, que `auth.js` ignore la máscara y que `salud-pasarela` revise la bóveda.

**Subida del 30-dic: hecha.** condomanager `f61ace0`: páginas `/privacidad` y `/eliminar-datos` con SORSABSA como responsable y CondoManager como marca, y la casilla de consentimiento en el registro. La migración `20261227160000_consentimiento_datos` ya estaba aplicada; `asociacion_bandeja.sql` OK (22).

**Segunda subida del 30-dic: hecha (estaba prevista para el 31-dic).** Gina preguntó si no se subía por el plan de Vercel. No: el plan gratuito sirve mientras el 46 esté en prueba y no se cobre de verdad (ARQUITECTURA §2-bis); lo que frenaba era la regla de una subida al día. Gina dijo «de acuerdo, sube».
- **Base de datos.** Antes de empezar había 0 solicitudes de tarifa reducida guardadas. Se aplicaron seis migraciones, en este orden y cada una en su propia transacción:
  1. `20261230130000_politicas_cobro_mensual`;
  2. `20261230140000_catalogo_de_intereses`;
  3. `20261230150000_numero_comprobante_atomico`;
  4. `20261230160000_estado_cuenta_por_lote`;
  5. `20261230170000_recaudado_con_interes`;
  6. `20261230180000_situacion_unidades_residentes`.
- **Cómo se aplicaron.** Archivo por archivo con `supabase db query --linked -f`, **no** con `db push`. El historial remoto no está al día: tiene 113 migraciones registradas, hasta `20261225222523`, y 72 archivos sin registro, varios ya aplicados (ARQUITECTURA §4-bis, «Desfase conocido»).
- **Pruebas, después de aplicar: las 18 de `supabase/pruebas` dieron OK en la base real.**
  - Las del cobro: politicas_cobro 14, alicuota_proporcional 15, cobro_vigente 12.
  - Las del recibo y la recaudación: numero_comprobante 5, estado_cuenta_por_lote 5, recaudado_con_interes 4.
  - situacion_unidades_residentes 6.
  - Reservas, módulos, expediente, bandeja de la asociación y pago con tarjeta.
  - `reservas_en_la_base` dio 23 en vez de 24: una comprobación se salta de noche, cuando dos horas más tarde ya es otro día.
- **Comprobado contra la API:** reconoce `activa` y `situacion` como columnas calculadas. Al público le niega el permiso, como debe ser; una columna inventada da otro error.
- **condomanager:** `a8ef3ee`…`f96fca4` (23 commits). En Vercel quedó READY a las 10:06 p. m. y condomanager.vip responde. Lo último del 30-dic:
  - **Unidades y Residentes abren en los activos** (`f96fca4`, Gina: «el administrador trabaja con los activos»):
    - un selector a la vista cambia a los demás o a todos;
    - la base filtra y cuenta, y siguen llegando 20 filas por página;
    - «activo» quedó en un solo lugar, `situacion(residentes)`, que también usa el cobro: lo que el administrador ve activo es lo que se cobra;
    - si la lista no carga, la pantalla lo dice en vez de mostrarse vacía.
  - **Los cuadros del panel del administrador salían mal** (`f96fca4`): traían filas para contarlas y la API corta en 1.000. El sector 46 tiene 2.027 personas.
    - Ahora los cuenta la base: Activos, Pasivos, Invitados y Pendientes, y Pendientes, Pagados y Monto Adeudado.
    - Cada cuadro de personas abre la lista ya filtrada.
    - Una persona rechazada ya no cuenta como «pasiva sin invitar».
  - **El botón de invitación masiva** ya no promete «Invitar a los N»: solo reciben el correo los pasivos con correo registrado. La confirmación es en línea, no un cartel del navegador.
- **condomanager, del 30-dic en la noche:**
  - **el recibo de pago en palabras de condominio** (`2a0697a`, `e960bd1`). Dice quién pagó y a quién, y por cada valor el rubro con su código del catálogo, el concepto, el lote y el mes. El interés por mora va en su línea, con «3.4 Intereses». Los dos recibos de prueba del 46 ya se rehicieron en la base, con respaldo. Detalle en condomanager `docs/CONTABILIDAD-Y-TRIBUTACION.md` §7.1;
  - **las políticas de cobro de cada comité** (`7c90c38`, `d68ae52`, `e854cba`, `7116fcf`, `aa9ba3e`):
    - varios lotes (por lote, o una vez y para quién), copropiedad y primer mes;
    - se configuran en Parametrización, que las explica en «Así cobra tu comité»; el propietario las lee en Mis pagos;
    - la tarifa reducida es de la persona: la edad sale de la ficha verificada con la cédula (casilla en la ficha y lista en Tarifas reducidas), y la discapacidad se pide;
    - «Generar deuda» ya no cobra el rubro mensual a todos los lotes;
    - la prueba encontró un cobro doble al pagar por adelantado con «una vez», y quedó arreglado;
    - detalle en condomanager `docs/GENERACION-DEUDAS.txt` §12-ter;
  - **el número del recibo** (`16cec04`): lo reserva la base, de a uno. Antes, dos pagos a la vez podían chocar, y el servidor reescribía la configuración entera del comité;
  - **el estado de cuenta encuentra a la persona por su lote** (`19a8ef9`): código predial completo o abreviado, casa o manzana y lote. Sirve también en «Registrar un pago»;
  - **«Total recaudado» cuenta el interés por mora** (`bbf7a99`): suma los pagos aprobados y dice cuánto fue interés. Al 30-dic marcaba $11,00 cuando habían entrado $11,07.
- **Después de subir:** cargar las políticas del comité 46 (una vez, para todos, tarifa completa desde 3 dueños). Las carga Gina en Parametrización, o yo con su sí.
- **condomanager, lo anterior** (`a8ef3ee`…`5fe0210`):
  - Medios de pago, PayPhone (`5fe0210`): qué es cada dato y qué dominios autorizar en la app de PayPhone;
  - el módulo Expediente del lote (`20261230100000_modulo_expediente`, prueba OK 10);
  - el almacenamiento como condición de venta (`20261230110000_almacenamiento_modulos`, OK 7): Expediente $50 al mes con 20 GB, $0,50 por usuario con 200 MB y $1 por GB adicional; gratis en Punta Blanca;
  - Medios de pago ya no dice «Entorno: producción» (`9f9ef73`): CondoManager no sabe en qué modo está la app de PayPhone;
  - **contribución o alícuota, y cobro solo con el comité vigente** (`3ba1b20`, migración `20261230120000_contribucion_cobro_vigente`, prueba OK 12; `alicuota_proporcional` OK 15). Regla de Gina: mientras el comité está en prueba no se cobra a nadie; desde el día en que su suscripción queda pagada se genera, con el primer mes proporcional. Detalle en condomanager `docs/GENERACION-DEUDAS.txt` §12-bis;
  - Rubros y Cobros vuelve a funcionar: no se podía crear un rubro propio, cargar del catálogo ni guardar (faltaba la columna `en_presupuesto`);
  - al volver de PayPhone sin datos, la pantalla dice «El pago no se completó en PayPhone» en vez de «Parámetros de confirmación incompletos»;
  - los documentos de estados de la persona y de gestión documental.
- **Comité 46, ya cargado en la base (aprobado por Gina):** rubro «Contribución» de $5, tercera edad $3, vence el día 5 de cada mes y generación automática encendida. Está en demo, así que no se cobra nada: verificado en producción, la generación responde «período de prueba» y crea 0 deudas.
- **Expediente del lote.** El módulo estaba activado en la base del 46 desde el 30-dic, pero su pantalla no estaba publicada. Por eso la propietaria no lo veía en su menú y el Marketplace del administrador lo mostraba activo. Con esta subida aparece.
- ✅ **Ya se pueden subir documentos al expediente:** el cubo privado `condomanager-expedientes` en R2 y la variable `S3_BUCKET_EXPEDIENTES` en Vercel están desde el 31-dic (noche).
- **diseno-sorsabsa:** `625f6b7`, `b8089dc`, `82cb43a`, `22ca3f2`, `df0fc3c` y estos documentos.
- **pagos-sorsabsa:** `daed8ed`, que solo cambia el README (el comercio autoriza en PayPhone el dominio del producto que cobra). Va con `git push`; no hace falta `railway up` porque no cambia el código.

**✅ Primer cobro con PayPhone de un comité: 30-dic-2026, 19:35.** Lote 046-114-014, $1,00, transacción 95382017.
- **La causa era el dominio, no ser probadora.** La app «PUNTA BLANCA» en PayPhone solo autorizaba `puntablancaecuador.com`. Gina agregó `https://www.condomanager.vip/` y `https://condomanager.vip/` en *Dominio web*, y el cobro pasó al primer intento. Los dos intentos anteriores (18:39 y 19:18, este ya como probadora) no crearon transacción. Fue el mismo bloqueo que paró el proyecto en agosto, tras unos 15 días sin resolverlo. Está documentado en ARQUITECTURA-ECOSISTEMA.md §4-ter, hecho 5, con la tabla de lo que pide la consola de PayPhone, campo por campo.
- **Verificado de punta a punta:**
  - PayPhone dice *Approved* y el motor, `APROBADO`.
  - En CondoManager el pago quedó `APROBADO` y la deuda, `PAGADO`. Se emitió el recibo 001-001-000000002.
  - El correo «Tu pago de $1.00 fue confirmado» se entregó a las 19:35:38.
  - La campana avisó al propietario y al administrador (este no recibe correo de pagos: la regla lo tiene apagado por defecto).
  - El administrador ve el pago en Reportes → Historial de pagos, con «Ver» y «Descargar», y suma en «Total recaudado» (con el interés desde la segunda subida del 30-dic: `bbf7a99`).
- **Nada de esto dependía de código sin subir.** La segunda subida del 30-dic solo cambió el mensaje del regreso de PayPhone *sin datos* (`3ba1b20`); el camino del pago aprobado quedó igual.
- **Pendiente:** el motor no le pregunta a PayPhone por la referencia, así que un pago que PayPhone cobre sin volver con datos no se concilia solo.

**Subida del 31-dic: hecha** (Gina: «si sube»), de madrugada.
- **Base de datos.** Dos migraciones, cada una en su transacción y con `supabase db query --linked -f`. Antes se ensayaron juntas en una transacción que se deshizo.
  1. `20261231090000_expediente_un_solo_activo`: `expediente_habilitado` usa la misma regla de «activo» que la lista y el cobro.
  2. `20261231100000_cobro_de_servicios_requiere_facturacion`: sin el módulo Facturación, la base no acepta precio en un área ni en un adicional, ni el cobro de una reserva.
  - Pruebas en la base real después de aplicar, todas OK: expediente_un_solo_activo 2, expediente 10, situacion_unidades_residentes 6, cobro_de_servicios_requiere_facturacion 7, reservas_con_cobro 35, politicas_de_reserva 26, reservas_en_la_base 24.
- **notificaciones-sorsabsa** `438bf74`: subido a Railway (despliegue SUCCESS) y a GitHub. Comprobado desde dentro del servicio: `listar` responde `notificaciones`, `noLeidas` y `siguiente`.
- **condomanager** `6c443fe`…`e42b7b2` (10 commits): READY en Vercel.
  - Responden condomanager.vip, `/privacidad`, `/eliminar-datos`, `/login` y `/register`.
  - Antes de subir: `tsc` limpio y las pruebas de código en verde (situacion 4, datos-sri 5, planes 3, comprobante 12, politicas 10, importacion 11).
  - Al ensayar, las tres pruebas de reservas dijeron «FALLA: faltan cuentas». Tomaban el administrador con el `user_id` más bajo del sistema, que desde el 31-dic es el del Condominio Demo, sin residentes. Desde `e42b7b2` eligen administrador y residente del mismo comité, con las mismas comprobaciones.
- **No entró lo de privacidad** (datos sensibles opcionales, con su casilla aparte): va en la subida del 1-ene.
- **diseno-sorsabsa:** `98b4d18`…`c547f86` y esta hoja.
- **Gina mira en producción:**
  - Residentes: la columna «Estado» dice lo mismo que el filtro (Activo, Pendiente de aprobación, Invitado, Pasivo, Rechazado o Inactivo);
  - el panel en computadora y en celular;
  - la campana con el número de no leídas, y en Notificaciones el botón «Traer notificaciones anteriores»;
  - el expediente del administrador: abre en la lista de lotes con expediente, una fila corta por tipo;
  - Configuración → Facturación: ya no está el menú «Este condominio emite»;
  - Reservas, en el formulario de un área: sin el módulo Facturación, el precio avisa que hace falta ese módulo y queda sin costo.

**Encontrado en la revisión del cobro (30-dic), por hacer:**
- ✅ **Los intentos con tarjeta que nadie termina quedan «No completado»** (condomanager `51fd88b`, subido el 1-ene-2027). Antes quedaban «PENDIENTE» para siempre en el historial del administrador; los dos del 30-dic, del Sector 46, se cerraron el 1-ene. PayPhone vence el enlace a los 10 minutos y anula lo que no se confirma en 5.
  - Es un estado propio en la base (migración `20270101210000`, aplicada el 1-ene antes de subir). Una tarea diaria (`/api/cron/pagos-no-completados`) cierra los intentos de más de 60 minutos; el plazo vive en la base y no baja de 20. Un pago manual en verificación no se toca.
  - Si PayPhone confirma tarde un intento ya cerrado, el pago se aplica una sola vez. Un rechazo tardío queda «Rechazado» con su motivo.
  - El historial del administrador lo muestra como «No completado». Detalle: `condomanager/docs/PAGOS.md`.
  - Pruebas: `confirmar_pago_tarjeta.sql` OK 36 en la base real con rollback (falla sin la migración y con la función anterior); `test:recibo-y-tarjeta` 3/3.
- ✅ Subió el 30-dic (`19a8ef9`): el estado de cuenta del administrador buscaba por nombre, correo, cédula o RUC, pero no por código predial («046-114-014» no encontraba el lote).
- **La política de privacidad dice «No tratamos datos de salud, biométricos ni otros datos sensibles», y no es así.** La ficha del residente tiene «discapacidad» y su porcentaje, y la tarifa por discapacidad se aprueba viendo el carné: es un dato de salud. Tampoco nombra la fecha de nacimiento, que el registro pide y que da la tarifa por edad. Al 30-dic no hay ningún dato de discapacidad guardado ni un comité con esa tarifa activa. Antes de que un comité la active, con el sí de Gina: corregir el texto de `/privacidad` y pedir el consentimiento expreso al solicitar la tarifa. **Gina aprobó el texto el 30-dic** («texto de privacidad aprobado»). Se construye para la subida del 31-dic: el texto, y los datos sensibles opcionales con una casilla de consentimiento aparte; sin esa casilla, la base no los guarda. **Construido el 31-dic** (condomanager `dd8a5d2`). Sube el 1-ene: ver «Subida del 1-ene: privacidad».
- Medios de pago: la etiqueta decía «Store ID / Identificador», que invita al error del hecho 1. Desde la segunda subida del 30-dic (`5fe0210`), la pantalla dice qué es cada dato y qué dominios autorizar.
- El registro del propietario no pregunta cómo se identifica (él o ella). El dato ya existe (`residentes.genero`) y las fichas del administrador ya lo tienen; falta en el registro y en la bandeja de la asociación (`registros_asociacion` no tiene la columna). **Antes de agregarlo, decide Gina:** la LOPDP pone la identidad de género entre los datos sensibles (art. 4). La propuesta es que sea opcional, diga para qué se pide y figure en la política de privacidad. **Entra con el texto de privacidad aprobado el 30-dic:** opcional y con el consentimiento aparte. **Construido el 31-dic** (`dd8a5d2`), también en la bandeja (`registros_asociacion.numero_menores`, y los datos sensibles esperan en su tabla hasta derivar).
- El tablero del administrador muestra cuatro cifras (deudas, pendiente y vencido, pagadas, recaudado) y el reporte de morosos. Faltan los cuadros que pide Gina: cuánto se emitió y cuánto se cobró cada mes, porcentaje de morosidad y antigüedad de la deuda.
- ✅ Subió el 30-dic (`7c90c38`, `d68ae52`, `7116fcf`): las políticas de cobro como configuración de cada comité. Las del 46, dichas por Gina (30-dic): un lote con varios dueños paga la tarifa completa, y quien tiene varios lotes en el mismo comité paga una sola vez. Otro comité, como el 42, puede cobrar por lote. **Cargadas en el 46 el 30-dic**, después de la subida y con el sí de Gina («tu carga»): `varios_lotes` = `UNA_VEZ`, `varios_lotes_aplica_a` = `TODOS` (personas y empresas), `copropiedad_completa_desde` = 3; `politica_cobro()` del 46 lo devuelve. Esas tres claves no existían en `configuracion.alicuota`: para deshacer, se quitan.
- **Notificaciones: se guardaban para siempre y cada consulta las traía todas** (revisado el 30-dic, a pedido de Gina).
  - Viven en el servicio común `notificaciones-sorsabsa`, no en CondoManager, y no se borran solas: su README lo tiene como pendiente.
  - No hay consultas cada cierto tiempo. Se pide la lista al entrar al panel, una vez para la campana y otra para la página o el cuadro del inicio: son dos pedidos iguales.
  - Al marcarlas leídas en la página, la campana sigue mostrando el número viejo hasta recargar.
  - **✅ Aprobado por Gina el 30-dic («notificaciones aprobado») y construido; sube el 31-dic:**
    - el servicio entrega las últimas 20 y el número de no leídas, con «ver anteriores» (notificaciones-sorsabsa `438bf74`; `pruebas/listar.sql` dice «FALLA» si se quita el desempate por `id`);
    - CondoManager pide una sola vez y la campana, la página y el cuadro comparten ese pedido (condomanager `504a086`);
    - de paso: cada pantalla del panel se dibujaba dos veces (una para computadora, otra para celular) y hacía dos veces todas sus consultas; ahora una;
    - con un índice, la consulta cuesta lo mismo con 10 que con 10.000 guardadas.
  - **Orden de la subida:** primero `railway up --service notificaciones-sorsabsa --detach` (desde `c:\notificaciones-sorsabsa`) y comprobar que `listar` devuelve `noLeidas`; después CondoManager. Al revés, la campana responde 503 hasta que suba el servicio.
  - **Borrar las viejas es aparte:** sería borrar datos y lo decide Gina. Recomendación: no borrar por ahora. Gina (30-dic): «las notificaciones no deberían borrarse». El botón del superadmin que borra avisos queda con Auditoría (C, última prioridad).
- **Pantallas que todavía traen todos los lotes al navegador:** «Generar deuda» y «Cargo individual» piden los 4.351 lotes para elegir. Conviene un buscador que pida a la base solo lo que se escribe. Morosos y Rubros por unidad son reportes: se piden solo al abrirlos.
- Varias pantallas guardan reescribiendo la configuración entera del comité: Facturación, Parametrización, Legales y otras. Si dos personas guardan a la vez, una pisa a la otra. Falta que la base guarde solo la parte que cambia, como ya hace el número del recibo.
- ✅ **El recibo se espera antes de responder** (condomanager `51fd88b`, subido el 1-ene-2027). Antes `generarComprobante` corría sin `await`, y en Vercel el trabajo que sigue después de responder puede cortarse; ningún otro camino vuelve a generar el recibo. Los tres caminos que aprueban un pago (pago manual registrado, pago manual verificado y PayPhone) esperan el aviso, y el aviso espera el recibo. `test:recibo-y-tarjeta` falla si vuelve una llamada a `generarComprobante` sin `await`.
- ✅ **El comprobante sale de lo que se cobra, no de un menú** (visto el 30-dic, al revisar los comprobantes). Gina (30-dic): «de acuerdo al SRI un condominio no emite facturas por las alícuotas o por las contribuciones […] y no graba IVA, pero sí emite factura por servicios». Construido, sube el 31-dic (condomanager `7c362c0` y `d13d261`).
  - Configuración → Facturación tenía un menú «Este condominio emite: Recibos / Facturas / Notas de venta». Con «Facturas» se armaba un documento titulado FACTURA con una clave de acceso de relleno: una función a medio hacer, nunca enviada al SRI ni usada. Los 2 comprobantes que existen son recibos.
  - El primer arreglo (`8ae39c7`) hacía que «Facturas» emitiera recibo. Gina lo señaló como ilógico, y lo era. Después, `7c362c0` estrechó la regla a «servicios a terceros», y `d13d261` volvió a la regla de Gina tal cual.
  - Ahora no hay menú. Alícuotas, cuotas, contribuciones y mora llevan recibo, sin IVA. La factura electrónica, para los servicios, es un trabajo aparte (`CONTABILIDAD-Y-TRIBUTACION.md` §1).
  - ✅ **Resuelto con la ley el 31-dic, sube el 31-dic** (condomanager `5670106`, migración `20261231100000`). La reserva de un área común es un servicio: no es una cuota de mantenimiento (LRTI art. 54, num. 7), y el IVA solo va en factura (art. 64). Gina (31-dic): «caso contrario el sistema emite básicamente solo comprobantes internos». Sin el módulo Facturación, la base no deja ponerle precio a un área ni a un adicional, ni crear el cobro de una reserva (`puede_cobrar_servicios`). Prueba: «FALLA» sin la migración y «OK: 7» con ella; las tres de reservas siguen en OK.
- ✅ **La mora según el Decreto Ejecutivo 462: construida y subida el 31-dic** (condomanager `30e1788` y `380e722`, desplegado READY; migración aplicada en la base real con respaldo previo de la configuración de morosidad; 26 de 27 pruebas de la base OK, `modulos_activacion` falla como antes; migración `supabase/migrations/20261231190000_mora_decreto_462.sql`). Se leyó el decreto firmado (RO 4.º Supl. 339, 3-ago-2026), art. 19.1: mora desde el día siguiente al vencimiento, con la tasa activa del Banco Central, por mes o fracción de mes. Ahora: sin días de gracia; la tasa sale de la tabla de tasas del Banco Central (las 12 de 2026 cargadas, con su página); el comité solo decide si cobra interés. El servidor carga la tasa de cada mes solo (`/api/cron/tasa-bce`, diario) y el superadministrador la ve y corrige en **Tasa del Banco Central**. El 46 pierde su 0,1 % diario y sus 3 días de gracia. Pruebas: `supabase/pruebas/mora_decreto_462.sql` (10, falla sin la migración) y `tests/mora-decreto-462.test.ts` (5). Falta del decreto, para propiedad horizontal: el orden de los pagos parciales (art. 19.6) y las restricciones con aviso previo (arts. 19.2 a 19.4). Detalle: condomanager `docs/CONTABILIDAD-Y-TRIBUTACION.md` §2.
- **Pagos parciales en propiedad horizontal:** el decreto fija el orden (cobranza, intereses, extraordinarias, fondo de reserva, ordinarias más antiguas). En CondoManager el propietario elige qué paga. Antes del primer condominio en propiedad horizontal.
- **Rubros de servicio:** un rubro que sea un servicio (por ejemplo, alquiler de parqueadero) hoy se cobra con recibo. Va con el módulo Facturación.
- **La suscripción lleva factura de SORSABSA.** El plan se cobra con 15 % de IVA, y el sistema no emite esa factura. Hasta que exista Facturación, se emite por fuera. El primer emisor que necesita Facturación es SORSABSA. Desde el 1-ene-2027 sus datos y su firma los guarda el motor: Superadmin → Configuración los manda allá, y CondoManager guarda solo su RUC.
- **El cobro de la suscripción no se ha probado** (Gina, 31-dic). Es el cobro de SORSABSA a cada comité, la «capa 1».
  - Las claves de PayPhone de SORSABSA son variables de `pagos-sorsabsa` en Railway (`PAYPHONE_TOKEN`, `PAYPHONE_STORE_ID`), en modo prueba. No están en el superadmin.
  - Recomendación: que sigan ahí, porque `pagos-sorsabsa` es el único que habla con PayPhone. En el superadmin, solo el estado: conectado, prueba o producción, sin las claves.
  - **No se puede probar con el 45 ni con el 46:** al quedar pagada la suscripción empiezan los cobros a los propietarios, que son reales (128 y 73 con correo). Hace falta un comité de prueba, con su cuenta de administrador creada por Gina.
  - ✅ **Dominio autorizado (Gina, 31-dic).** La app «Sorsabsa» de PayPhone Developer es la cuenta propia de SORSABSA, la de la capa 1. Ahora autoriza `https://condomanager.vip/` y `https://www.condomanager.vip/`, además de `sorsabsa.com` y `convertidor.sorsabsa.com`. Es el arreglo del hecho 5 (`ARQUITECTURA-ECOSISTEMA.md`), hecho antes de la primera prueba y no después de un cobro caído.
    - La *Url de respuesta* de esa app es la de la tienda de WordPress en `sorsabsa.com`: no se toca. El motor manda la suya en cada cobro, y cambiarla rompería la tienda.
    - La *Plataforma* «Python» no importa: la app «PUNTA BLANCA» dice WordPress y cobró.
    - Las variables de Railway no cambian si el token es de esta app. Lo más probable es que sí: la misma app autoriza `convertidor.sorsabsa.com`, que cobra por el mismo motor. Lo confirma el primer cobro de prueba.
  - ✅ **Listo para probar (31-dic).**
    - Gina creó el comité de prueba «Condominio Demo» desde el registro público, con la cuenta de SORSABSA. Gina: «este va a servir para capacitar a los vendedores».
    - Gina es probadora en la app «Sorsabsa». En Prueba solo pagan los probadores, y no se mueve dinero.
    - La prueba de 15 días está en pagos-sorsabsa: plan `trial` hasta el 15-ene-2027.
    - Llegaron los dos correos del alta: la confirmación de la cuenta y el aviso «Nuevo condominio registrado» al superadmin.
  - **Siguiente:** Gina paga un plan en Configuración → Suscripción del demo. Se comprueba en pagos-sorsabsa el pago `APROBADO` y que la suscripción se extiende. El demo no tiene residentes (sus 10 lotes de prueba, del 31-dic, no tienen propietario), así que pagado no genera cobros a nadie.
  - **Por hacer, para capacitar:** cargar en el demo lotes y propietarios inventados, sin correo, para que nada se envíe. Se carga por la importación del producto, la misma que usa un comité. Desde el 31-dic ya hay 10 lotes de prueba (mz 1, lotes 2 a 11): la importación no debe repetirlos.
  - Antes del primer cobro real: PayPhone en producción y Vercel en Pro.
- ✅ **Residentes: con el filtro «Activos (con cuenta)» la columna «Estado» decía «Aprobado»** (Gina, 31-dic, con captura: «no era en vez de aprobados activos?»). El 30-dic (`f96fca4`) el filtro pasó a la situación calculada en la base, pero la columna siguió mostrando la aprobación del padrón. «Aprobado» no dice si la persona tiene cuenta: un propietario cargado del listado está aprobado y no la activó. Ahora la columna dice lo mismo que el filtro: Activo, Pendiente de aprobación, Invitado, Pasivo, Rechazado o Inactivo. Sube el 31-dic (condomanager `bf956f1`). La prueba `test:situacion` falla si la columna vuelve a la aprobación.
- ✅ **El expediente del administrador abría vacío y era larguísimo** (Gina, 30-dic, con captura: «por qué no puedo ver el expediente siendo que soy un administrador?», «es un formulario super largo»). Construido, sube el 31-dic (condomanager `d4fabee`): abre en la lista de los lotes con expediente (2 en el 46), cada tipo de documento es una fila corta con su «Subir», «Retirar» pide confirmación, y sin el cubo de R2 la pantalla avisa que la subida no está habilitada. La migración `20261231090000_expediente_un_solo_activo` hace que `expediente_habilitado` use la misma regla de «activo» que la lista y el cobro; su prueba dice «FALLA» sin ella y «OK: 2» con ella.

**Por decidir con Gina (sin apuro):**
- La morosidad del comité 46 (3 días de gracia y 0,1 % diario, que es 36,5 % al año) ya estaba cargada y no tiene registro de quién la puso. Revisar la tasa con un contador y agregar auditoría a esa pantalla.
- En propiedad horizontal la alícuota va por el coeficiente de cada unidad. `unidades.coeficiente` existe y no se usa; hoy el cobro es una tarifa fija por lote, que es lo que corresponde a un comité.
- El comité 45 sigue con el nombre «Alícuota»: si sus estatutos dicen contribución, se cambia en Parametrización.
- El panel del superadmin muestra una demo vencida en su gracia como «Pago vencido».
- «Cargos varios» no tiene entrada del catálogo y el recibo lo muestra sin código. Propuesta: «3 Ingresos Extraordinarios».
- Si los cargos a mano, como una cuota extraordinaria, también siguen «varios lotes, una vez». Hoy van por lote.
- Si «cobrar solo a lotes con propietario activo» debe ser una política del comité. Hoy es regla del sistema.
- La ficha guarda «discapacidad» y su porcentaje, pero la tarifa por discapacidad sale de la solicitud aprobada con el carné. Son dos datos de lo mismo: decidir si la aprobación marca la ficha.

**Segunda subida del 26-dic (B20): hecha.** Se aplicó la migración `20261226260000_politicas_de_reserva` y las seis pruebas dijeron «OK» en la base real. condomanager subió hasta `3968b7f` y diseno-sorsabsa a v0.1.70; los dos despliegues quedaron READY. El cron `/api/cron/vencer-reservas` ya está en `vercel.json`.

**🔴 Incidente resuelto el 27-dic: la campana y los correos de aviso estaban caídos.**
- **Síntoma:** José y Grace se registraron el 27-dic y quedaron PENDIENTES, sin aviso a la administración. El servicio de notificaciones respondía 404.
- **Causa:** `c:\pagos-sorsabsa` estaba enlazado en Railway al servicio `notificaciones-sorsabsa`. Cada `railway up` de pagos (25-dic 09:45, 26-dic 07:41 y 26-dic 13:31) reemplazó el servicio de notificaciones por el código de pagos, y el servicio de pagos real se quedó en la versión del 25-dic 00:04, sin B9 ni el IVA.
- **Arreglo (27-dic 11:43):**
  - cada código se volvió a desplegar en su servicio, y los dos responden con su nombre;
  - las carpetas se enlazaron a su servicio;
  - desde ahora la subida se hace siempre con `--service <nombre>`;
  - se reenviaron los avisos de los dos registros.

**Subida del 27-dic (registro sin código predial → asociación): hecha.** condomanager `6c77699` en Vercel quedó READY; diseno v0.1.76. Producción comprobada: Punta Blanca ofrece las tres respuestas y 046-114-014 se encuentra. La cuenta de la asociación (puntablanca.ecuador@hotmail.com) se creó en identity sin contraseña y le llegó el correo para elegirla, comprobado en Thunderbird.
- **Decisión de Gina** (condomanager `docs/FLUJO-PUNTA-BLANCA.txt` §3-bis): en la web de una asociación, el registro pregunta si la persona tiene su código predial. Con código, pasa al comité dueño del lote. Si no sabe su código, o si no escrituró (promesa de compraventa, una opción que enciende cada asociación), va a la bandeja de la asociación. La asociación la orienta por correo y solo asigna el código; el comité aprueba. Los condominios sin asociación no cambian.
- **Migraciones aplicadas:**
  - `20261227100000_asociacion_bandeja_sin_codigo`;
  - `20261227110000_asociacion_lista_promesa`;
  - `asociacion_bandeja.sql` OK (16).
- **Datos de Punta Blanca** (solo en la base): el correo `puntablanca.ecuador@hotmail.com`, el texto de orientación con los contactos del vendedor y la opción de promesa encendida.
- **🔴 Seguridad, arreglado y aplicado:** `20261227120000_perfiles_sin_autoedicion`. Hasta hoy, cualquier usuario podía cambiar su propio rol, por ejemplo a superadmin. La prueba falla antes del arreglo y da OK después. Hay un solo superadmin, así que nadie lo aprovechó.
- **Commits en condomanager:** `db02ca2` y `b8deb5e`.
- **Después de subir:**
  - Gina elige la contraseña de la asociación con el enlace de ese correo;
  - decidir qué pasa con José y Grace, que siguen PENDIENTES en el Sector 46.
- **Queda abierto:** la limpieza de cuentas no confirmadas todavía no toca los registros de la bandeja.

**Sexta subida del 26-dic (planes, IVA y facturación de CondoManager): hecha.**
- **Planes medidos en usuarios activos:** en la portada y en Suscripción se cambió «unidades» por «usuarios activos».
- **El plan se cobra con 15 % de IVA:** Inicial $33,35, Profesional $90,85 y Premium $171,35. Los planes y la tarifa viven en `lib/suscripcion/planes.ts`; `test:planes` OK (3).
- **pagos-sorsabsa `a39ed54`** (Railway SUCCESS y git): el IVA se envía desglosado a PayPhone. `npm test` OK (8).
- **condomanager hasta `e962d3d`.**
- **Decisiones de Gina** (en condomanager `docs/modulos.md` §15):
  - CondoManager le factura al comité por los usuarios activados y por los módulos contratados.
  - Se cobra solo por PayPhone.
  - Por ahora el emisor es Gina, como persona natural y con su RUC.
  - Solo cuentan los activados de la base.
  - Módulo futuro: campañas de activación.
- **Lo hace Gina:** cargar los datos del emisor en Superadmin → Configuración → Facturación. Hoy está vacío.
- **Falta construir (B17):** contar los usuarios activos y emitir la factura de CondoManager al comité.

**Quinta subida del 26-dic (comprobante y contabilidad): hecha.** condomanager `0d7a444` (el recibo lee régimen y «obligado a llevar contabilidad» de Legales; sin RUC ni dirección de relleno; «Unidad» separada de «Dirección»; forma de pago real con código SRI; «SUBTOTAL NO OBJETO DE IVA»; `npm run test:datos-sri` 5/5), `f40f432` (docs/CONTABILIDAD-Y-TRIBUTACION.md) y `eb761ac` (el rubro de las reservas queda enlazado a «3.8 Reserva Áreas Comunales» del catálogo; mapa contable en §8). Migración `20261226290000_rubro_reservas_en_catalogo` aplicada; `rubro_reservas_en_catalogo` OK (4), `reservas_con_cobro` OK (34), `politicas_de_reserva` OK (26), `reservas_en_la_base` OK (24). El recibo de prueba 001-001-000000001 se actualizó con los datos de Legales (respaldo previo).

**Cuarta subida del 26-dic (condiciones de venta, B17): hecha.** Se aplicó la migración `20261226280000_condiciones_de_venta` y las siete pruebas dieron «OK» en la base real: `condiciones_de_venta` (17), `modulos_activacion` (30), `politicas_de_reserva` (26), `reservas_con_cobro` (34), `reservas_en_la_base` (24), `confirmar_pago_tarjeta` (22) y `alicuota_proporcional` (15). Subió condomanager `c9a60fd`. **Lo hace Gina:** en el Marketplace, en Reservas, marcar «gratis» y «por usuario» si corresponde y volver a escribir el mínimo por usuario ($0,30). El formulario viejo solo guardó «por módulo $100».

**Tercera subida del 26-dic: hecha.** «Activar por Condominio» tenía como único control un interruptor sin texto que no se veía, y Gina no encontraba cómo activar Reservas. Ahora hay botones «Activar Reservas en este comité» y «Desactivar Reservas», y un campo de precio acordado por comité que fija solo el superadmin (vacío = precio del catálogo). El costo de cada área común lo sigue poniendo el administrador del comité. Migración `20261226270000_precio_acordado` aplicada; `precio_acordado.sql` OK (5) y `modulos_activacion.sql` OK (30). condomanager `b16b574`, `dbd401c`.

**Subida del 26-dic: hecha** (Vercel volvió a aceptar despliegues). Se aplicaron las ocho migraciones del 25-dic y las cinco pruebas dijeron «OK». condomanager subió hasta `71e48f4`, pagos-sorsabsa `05edb11` (Railway y git) y diseno-sorsabsa v0.1.69. Los despliegues de condomanager, domuscrm y showcase quedaron READY.

- **crm_inmobiliario**: `ac9cca9` (red de alianzas), `fd35ce1` (compartir con foto), `9f75a74` y `32aba8c` (documentos de Meta), `f175757` (publicar en Facebook e Instagram; su migración `20261225160000_social_display_name` **ya aplicada**, columna nueva y vacía), `50eddb9` (política de privacidad y página para eliminar datos; su migración `20261225170000_social_token_al_desconectar` **ya aplicada**) `380894c` y `339444d` (documentos de Meta). Después de subir: comprobar que `https://www.domuscrm.app/privacidad` y `/eliminar-datos` abren (sin www redirige ahí; en Meta va la dirección con www). Con ellos entra también `229393c` (panel y favicon): se subió, pero no se desplegó porque el 25-dic se llegó al tope de Vercel. Domus en producción sigue en `9dbaa6a`, comprobado el 25-dic.
- **pagos-sorsabsa**: `05edb11` (B9). Va a Railway, no a Vercel: en `c:\pagos-sorsabsa`, primero `npm test` (debe decir 5 de 5; si falla algo, no se sube), después `railway up --service pagos-sorsabsa` y `git push`. No necesita migración.
- **diseno-sorsabsa**: estos documentos, con `npm version patch` y `git push --follow-tags`.

### A · Lo decide o lo hace Gina (no se puede programar)

1. **Datos del emisor del comprobante.** ✅ RUC, razón social y dirección del comité ya están en Legales (verificado en la base el 26-dic). Falta: en Legales, elegir **RIMPE Emprendedor o Negocio Popular** (hoy dice solo «RIMPE»), y que un contador confirme el régimen correcto, el IVA de cada cobro y el tope del interés por mora (condomanager `docs/CONTABILIDAD-Y-TRIBUTACION.md`, todo marcado ⚠️). El recibo de prueba 001-001-000000001 se emitió antes y conserva los datos de relleno.
2. **Cuenta bancaria del comité** en Configuración → Medios de pago. Sin ella, el propietario no sabe a dónde transferir.
3. **Cobro con tarjeta real**: PayPhone en producción y Vercel de vuelta a **Pro** (Hobby no admite uso comercial, §2-bis). Si no, se lanza **solo con pagos manuales**. Ambas cosas cuestan dinero: decide Gina. Lo que había que corregir antes (B8, B9 y B11) ya está; entra con la subida del día.
4. **Cuándo invitar a los propietarios.** Hay 71 con correo real; el cron envía 20 invitaciones por día (Hobby). Decidir la fecha de arranque.
5. **Hotmail y Outlook**: marcar «No es correo no deseado» y agregar no-reply@auth.sorsabsa.com a los remitentes seguros. Conviene decírselo también a los propietarios en la invitación.
6. **Clave propia de CondoManager para notificaciones.** La vieja tiene solo 11 caracteres.
   - Hecho el 25-dic: la clave nueva (43 caracteres) está en Railway como `NOTIFICACIONES_API_KEY_CONDOMANAGER` (notificaciones-sorsabsa `38411de`). Comprobado: la nueva y la vieja responden 200.
   - Hecho el 25-dic: `NOTIFICACIONES_API_KEY` de Vercel (Production) cambiada a la clave nueva con la CLI de Vercel (ya instalada y con sesión de Gina; Vercel no deja leer el valor, solo confirma «Updated»), producción redesplegada y archivo del Escritorio borrado. La CLI pide aprobación humana para **borrar** variables; para cambiar el valor usar `vercel env update <NOMBRE> -e production`.
   - Hecho el 25-dic: la campana de CondoManager lee el servicio con la clave nueva en producción (Gina vio el aviso de prueba, ver B14).
   - Falta: quitar la clave vieja de Railway. Según la revisión de DomusCRM (abajo), solo la usa JustiRed, que está archivado. Es configuración de Railway: necesita el sí de Gina.
   - Hecho el 25-dic (DomusCRM): **la campana de DomusCRM nunca llamaba al servicio** — los registros de Vercel decían `NOTIFICACIONES_API_URL/KEY no configuradas` en cada carga. Ahora tiene clave propia: `NOTIFICACIONES_API_KEY_DOMUSCRM` (64 caracteres) en Railway (notificaciones-sorsabsa `be24718`, desplegado), y `NOTIFICACIONES_API_URL` + `NOTIFICACIONES_API_KEY` cargadas con la CLI en Vercel (Production y Preview), producción redesplegada. Comprobado con la cuenta de EcoInmobiliaria: `/api/notifications` → 200. **La clave vieja (corta) ya solo la usa JustiRed**, que está archivado.
7. Si se borran los pagos de prueba y sus comprobantes para que la numeración empiece en 1. Hoy existe el n.º 1, y la prueba B6 hará el n.º 2. Antes de borrar se listan y se confirman.
8. **Encender la foto del comprobante (B5).** Son 4 pasos en Cloudflare y Vercel, detallados en `condomanager/docs/PAGOS.md` → «Foto del comprobante»:
   - crear el cubo privado `condomanager-comprobantes`;
   - ampliar el token `condomanager-vercel` a ese cubo;
   - configurar CORS para `https://www.condomanager.vip`;
   - cargar la variable `S3_BUCKET_COMPROBANTES` en Vercel (Production).

   Los hace Gina, o Claude si Gina abre la sesión de Cloudflare con `wrangler login` y da el visto bueno a cada paso: el token y la variable son configuración de seguridad.
9. **Reservas de áreas con costo: cómo se pagan** (visto el 25-dic). Hoy una reserva de un área con costo queda «pago pendiente» para siempre: no hay cómo pagarla, y aprobarla no la marca pagada. Opciones:
   - (a) que la reserva genere una deuda en Recaudación por el monto del área, y se pague por los canales de siempre;
   - (b) cobro con tarjeta al reservar (depende de A3);
   - (c) por ahora, no crear áreas con costo.

   Detalle: `condomanager/docs/reservas.md` §7. **Decidido por Gina el 25-dic:** se cobra dentro de CondoManager, sin arreglos a mano. ✅ Construido en B16 (condomanager `71e48f4`, opción a). Hasta que B16 suba, no crear áreas con costo.
10. **Firmas** (Gina lo preguntó el 25-dic). **No existe un módulo de firmas.** Lo que hay:
    - la firma electrónica `.p12` en Configuración → Facturación, pensada para los comprobantes electrónicos del SRI (el 30-dic se vio que no firma nada: la factura electrónica no existe todavía; ver «Encontrado en la revisión del cobro»);
    - en la ficha de cada residente, un campo «Firma electrónica» que guarda la imagen de su firma. Nada la usa todavía: ningún documento sale firmado con ella.

    Si se quiere firmar actas u otros documentos dentro de CondoManager, es un módulo nuevo: hay que decidir qué se firma, quién firma y con qué (por ejemplo, FirmaEC).

    **Decidido por Gina el 25-dic: Firmas entra el 1-ene** (B18). **Corregido por Gina el 30-dic: pasa a enero, primera prioridad, con la gestión documental de la administración** («esto es para la demanda; en prioridades en enero lo pondría primero»). Es una plataforma de firmas, como un FirmaEC del barrio. La definición quedó en `condomanager/docs/firmas.md`:
    - cada persona guarda su firma una vez y la estampa cada vez que firma; quien no tiene firma electrónica sube la imagen de la suya;
    - se redacta una carta ahí mismo y se firma, y muchas personas firman un mismo documento;
    - no es solo para la directiva: en un barrio importan la recolección de firmas para pedir obras y servicios, y las asambleas de socios;
    - sin el módulo, el sistema pregunta si tienen firma electrónica, para que el comité vea si le conviene comprarlo;
    - el comité lo activa solo para la directiva o para toda la comunidad;
    - la directiva es propietaria (la base ya lo exige) y un propietario no siempre es residente.

    **Gina dijo sí a las dos fases el 25-dic** («algo es algo»; `firmas.md` §3): fase 1 (en enero desde el 30-dic) con la imagen de la firma guardada, cartas y firma en comunión; fase 2 después, con la firma electrónica `.p12` (el archivo guardado en privado, la clave nunca). Riesgo: una entidad pública puede rechazar un pedido firmado solo con imágenes.

    **Todo dentro de CondoManager**, con el flujo de Gina: escribo mi carta en el sistema, la firmo y la envío a todos o a los que elija; cada uno la abre, hace clic donde va su firma y se estampa. **Trazabilidad y archivo** (Gina: «le quitas un peso de encima a quien tiene que archivar»): cada documento guarda una historia que nadie cambia ni borra; el texto queda congelado al enviarlo; el PDF lleva una hoja de trazabilidad; el módulo es el archivo, con búsqueda. **Solo la directiva crea y envía cartas** (Gina, 25-dic: «solo directiva»): los miembros vigentes de la directiva, con su cuenta, y las cuentas de administrador del comité. Los demás propietarios solo firman lo que les envían.

    Hallazgo del 25-dic: el componente que ya sube la imagen de la firma la guarda en un cubo **público** de Supabase (`condomanager-firmas`). Está vacío, no se expuso ninguna firma. La sesión de Firmas la pasa a privado.

    **La firma se guarda solo con el módulo activo** (Gina, 30-dic): «la firma se guarda en el perfil del cliente siempre que se active el modulo de firmas, esto con el objetivo de guardar archivos p12 solo cuando compren el modulo». Para qué es (Gina, 30-dic): las firmas comunales, como la recolección de firmas para pedir servicios básicos, y las convocatorias a asamblea que firma la directiva. Qué va en Firmas, en la gestión documental, en el expediente y en una futura Asamblea, y qué se usa de la conversación de Gina con otra IA: `condomanager/docs/firmas.md` §6.
11. **Qué módulos se publican en el marketplace.** Hoy el comité ve solo **Reservas**. Contabilidad, Caja chica, RRHH y Visitantes (Control Acceso) están en borrador: no tienen pantallas listas. **Decidido el 25-dic:** siguen inactivos hasta que se construyan. La prueba dura **30 días**, que es lo que dice el catálogo y lo que ya usaba el código; los documentos decían 15 y se corrigieron. Se cambia en Superadmin → Módulos.
12. **Marca de agua en las fotos de Domus** (Gina, 25-dic: «toda inmobiliaria lo hace»).
    - No existe. Estaba en el plan original («galería de fotos con orden y marca de agua», `domuscrm/fase1_arquitectura_bd.md`) y nunca se construyó. Hoy la ficha pública además enlaza la foto original.
    - Plan propuesto el 25-dic: en Perfil, el administrador elige sin marca, logotipo o ícono (favicon), la posición, el tamaño y la transparencia, con vista previa. La marca se pone al mostrar la foto; el original no se toca. Sale en la web, la red de alianzas, el feed de portales, Facebook e Instagram, compartir con foto y el PDF. Probado con la foto, el logo y el favicon reales de Eco, sin servidor.
    - **Falta el «sí» de Gina**, y que diga si también hace falta poder quitarla en un inmueble puntual.

### B · Desarrollo, en orden

1. ✅ **Revertir un pago manual aprobado** (`360e379`): Reportes → Historial de Pagos → «Revertir». Las deudas vuelven a pendiente, el comprobante queda ANULADO y se avisa al propietario. Los pagos con tarjeta se devuelven en PayPhone.
2. ✅ **Alícuota automática y tarifas reducidas** (`d01fa12`, `2a2636a`). Falta que el comité la configure: crear el rubro «Alícuota» ($5), activar la tercera edad ($3), «Pago por adelantado» hasta diciembre de 2027, poner el día de vencimiento y encender la generación automática.
3. ✅ **Pagar meses por adelantado** (condomanager `6fe45ca`, 25-dic): Mis Pagos → «Pagar meses por adelantado», de 1 a 12 meses, cada uno a su tarifa; el cron no los duplica. Solo hasta diciembre del año que el comité habilita en Parametrización → Alícuota (`2a9a4de`): Sector 46 = 2027, no 2028. Probado con rollback en el lote 046-114-014. El **descuento anual NO se construyó**: Sector 46 no lo tiene y, si un comité lo pide, hay que atarlo a pagar los 12 meses juntos (GENERACION-DEUDAS §12).
4. ✅ **Aviso de deuda «por vencer»** (condomanager `391ae82`, 25-dic; en local, sube con su migración `20261226180000`). En Parametrización → Morosidad → «Antes del vencimiento», el comité elige si avisa y con cuántos días de anticipación (de 0 a 30). El aviso sale una vez por deuda, a las 8:00, agrupado por persona. Ni este aviso ni el recordatorio de mora le cobran al propietario lo que ya reportó y está en verificación. Probado con rollback: la ventana de días, que salga una sola vez y que no avise lo que está en verificación. El monto se escribe igual que en Mis Pagos («$1.00», `39643b7`).
5. ✅ **Foto del comprobante** en los pagos manuales (condomanager `6b05f49`, 25-dic; en local, sube con su migración `20261226190000`). El propietario puede adjuntarla al reportar (JPG, PNG, WEBP o PDF, hasta 10 MB). El comité la abre desde «Pagos por verificar». Se guarda en un cubo **privado** de R2 y se abre con enlaces de 5 minutos. **Se enciende con el punto A8**; mientras tanto la pantalla no muestra el campo y lo demás funciona igual.
6. ⏳ **Recorrido completo del propietario, lo prueba Gina después de la subida.** La comprobación previa de un minuto ya está hecha: la campana del superadmin muestra el aviso de prueba de B14 (25-dic, 19:19). La lista paso a paso, con qué tocar y qué debe aparecer, está en `condomanager/docs/PRUEBA-RECORRIDO-PROPIETARIO.md`: lote 046-114-014, con sus dos cuentas (administradora y propietaria). Recorre entrar → ver deuda → reportar pago → aprobación → comprobante → correo y campana. La parte opcional del rechazo termina anulando esa deuda de prueba (pasos 10 y 11).
7. ✅ **Anular una deuda generada por error** (condomanager `eb6dbf7`, 25-dic; Gina dijo sí; en local, sube con su migración `20261226200000`).
   - Dónde: Gestión de Recaudación → «Anular», en cada deuda con algo pendiente. Se anula a un lote o a todos los que la deben, con motivo; el propietario con cuenta recibe el aviso.
   - Qué queda: la deuda no se borra; queda «anulada», con quién, cuándo y por qué.
   - Qué no se anula: lo pagado (para eso está «Revertir») ni lo que está en «Pagos por verificar».
   - No vuelve sola: ni la alícuota automática, ni el pago por adelantado, ni la masiva «para todas» se la vuelven a crear. Para cobrarla otra vez se usa Deuda Individual, que lo advierte antes.
   - Dos fallas corregidas de paso:
     - regenerar una deuda ya no reemplaza lo que el propietario reportó y está en verificación (antes, al aprobar ese pago, el dinero no se aplicaba a ninguna deuda);
     - si un pago con tarjeta incluía una deuda ya anulada, el administrador recibe un aviso (antes solo quedaba en el registro del servidor).
   - Probado con rollback en el lote 046-114-014, y la pantalla con datos simulados.
8. ✅ **El pago con tarjeta se aplicaba dos veces** (condomanager `f6b9c71`, 25-dic; Gina dijo sí; en local, sube con su migración `20261226210000`).
   - Era: la confirmación llega por tres caminos: el regreso del navegador, el aviso directo de PayPhone y el de pagos-sorsabsa, que llega dentro del primero porque pagos-sorsabsa avisa antes de responder. El del navegador volvía a aplicar un pago ya aprobado: dos avisos «pago aprobado» y dos comprobantes. Recargar un rechazo repetía el aviso.
   - Ahora: la base cambia el estado una sola vez, con el pago bloqueado, como en los pagos manuales, y solo esa llamada manda el comprobante y los avisos. Un pago aprobado nunca vuelve a rechazado.
   - De paso: el aviso de pagos-sorsabsa ya no puede aprobar un pago manual que el comité no verificó.
   - Probado con rollback en el lote 046-114-014. La prueba quedó guardada (`condomanager/supabase/pruebas/confirmar_pago_tarjeta.sql`, 22 comprobaciones): dice «OK» con la corrección y «FALLA» con una versión que repite el defecto.
   - Nunca pasó en producción: el único pago es en efectivo, con un comprobante. La regla quedó en ARQUITECTURA-ECOSISTEMA §4-ter, «El aviso de "pago aprobado" llega DENTRO de la confirmación».
9. ✅ **pagos-sorsabsa: el mismo defecto de su lado, con las suscripciones** (pagos-sorsabsa `05edb11`, 25-dic; Gina dijo sí; sube con `railway up`, sin migración).
   - Era: su confirmación miraba el estado y después actuaba. Si dos confirmaciones del mismo pago llegaban a la vez (el regreso del navegador y el aviso directo de PayPhone), las dos lo daban por nuevo: la suscripción se extendía dos veces (dos meses por uno) y el producto recibía dos avisos.
   - Ahora: el pago pasa a aprobado solo si no lo estaba, y en la misma transacción se extiende la suscripción. Solo esa llamada avisa al producto. Un pago aprobado no vuelve a rechazado. Si extender la suscripción falla, el pago queda pendiente y se puede reintentar.
   - Probado: `npm test` en pagos-sorsabsa, 5 pruebas; con el código anterior fallan 4. Y las mismas consultas en una base Postgres real, con rollback: un mes extendido por un pago, no dos.
10. ✅ **Buscador de lotes con los textos del administrador** (condomanager `410b261`, 25-dic; Gina dijo sí). En Anular, Deuda Individual y Nuevo residente, cuando no encontraba el lote le decía al administrador «Revisa el código en tu escritura o en el pago del predio». Ahora dice «Ningún lote del comité coincide con…». El del propietario no cambia.
11. ✅ **Un error de pagos-sorsabsa se tomaba como rechazo** (condomanager `0e8ae6e`, 25-dic; visto al corregir B9).
   - Era: cuando pagos-sorsabsa fallaba, contestaba con un error (para que PayPhone no reintente). CondoManager lo leía como rechazo: marcaba el pago «rechazado» y al propietario le llegaba «pago rechazado», aunque PayPhone lo hubiera aprobado.
   - Ahora: el pago queda como estaba y la página dice «Todavía no pudimos confirmar tu pago»: vuelve a cargarla en unos minutos y, antes de pagar otra vez, revisa «Mis Pagos». Si pagos-sorsabsa lo aprueba después, su aviso lo aplica.
   - La regla quedó en ARQUITECTURA-ECOSISTEMA §4-ter, «Un error no es un rechazo».
12. ✅ **Módulos: una sola regla, y solo la base los activa** (condomanager `cb680d1`, 25-dic; Gina pidió revisar la activación, la desactivación y el marketplace; sube con su migración `20261226220000`).
    - Era: la regla «¿el comité tiene este módulo?» estaba copiada en cinco lugares que no coincidían. El marketplace del comité mostraba una prueba vencida como activa, y el Centro de Reportes dejaba entrar con la prueba vencida. El marketplace del superadministrador fallaba siempre: escribía dos columnas que no existen. Y el administrador podía darse cualquier módulo gratis y para siempre escribiendo su fila desde el navegador, o reiniciar la prueba con «Desactivar» + «Activar».
    - Ahora: una sola regla en la base (`situacion_modulo`) para el menú, los dos marketplaces, los reportes y el servidor.
      - El comité activa la prueba una sola vez, y pausar no detiene el reloj.
      - Cuando la prueba termina, el comité lo pide y CondoManager lo asigna como contratado desde su marketplace.
      - CondoManager también puede retirarlo, y el comité no lo reactiva solo.
    - De paso:
      - los reportes de Caja chica, Reservas y Accesos (todavía no existen) dicen «Próximamente» en vez de abrir una página que no existe;
      - el ingreso estimado del superadministrador cuenta solo módulos contratados, no pruebas.
    - Probado con rollback: `condomanager/supabase/pruebas/modulos_activacion.sql`, 26 comprobaciones. Dice «OK» con la corrección, y «FALLA» con una versión que reinicia la prueba y con la base de hoy.
    - Nunca pasó en producción: ningún comité tiene módulos activados.
13. ✅ **Reservas: la reserva la crea y la cancela la base** (condomanager `c7ccdb8`, 25-dic; sube con su migración `20261226230000`, después de la de módulos).
    - Era:
      - desde el navegador, un residente podía crear su reserva ya aprobada y gratis en un área con costo, fuera de horario, encima de otra o en mantenimiento, y después cambiarle la fecha, el monto o el estado;
      - dos pedidos del mismo horario a la vez quedaban los dos;
      - cancelar daba la reserva por pasada cinco horas antes de que terminara (usaba la hora del servidor, no la de Ecuador);
      - un doble clic en Aprobar o Rechazar mandaba dos avisos.
    - Ahora: la base valida todo y crea la reserva con el área bloqueada. Cancela con la hora de Ecuador. Aprobar o rechazar dos veces responde «La reserva ya fue procesada.».
    - Probado con rollback: `condomanager/supabase/pruebas/reservas_en_la_base.sql`, 24 comprobaciones. Dice «OK» con la corrección y «FALLA» con la base de hoy.
    - Nunca pasó en producción: no hay áreas comunes ni reservas.
    - El cobro de las áreas con costo va en B16.
14. ✅ **Avisos de principio a fin** (condomanager `a240490`, 25-dic; Gina: «las notificaciones no estaba emitiendo y nunca pudo»).
    - Por qué no llegaban:
      - de fines de junio a fines de julio, `NOTIFICACIONES_API_URL` no existía en Vercel (se creó alrededor del 29-jul). Sin ella, CondoManager descarta el aviso en silencio. Las reglas de reservas son del 27-jun;
      - después, desde el archivo hasta el 25-dic, el servicio estuvo apagado por falta de pago.
    - Comprobado el 25-dic: con la clave de CondoManager, el servicio crea y devuelve un aviso. Hay uno de prueba en la cuenta de superadmin de Gina: «Prueba de avisos (25-dic): si ves esto en la campana, los avisos de CondoManager llegan.».
    - **Gina lo vio en la campana de condomanager.vip el 25-dic a las 19:19** (captura): el servicio y la campana funcionan en producción. Lo que esto no prueba: que una acción hecha en CondoManager (aprobar un pago, una reserva) genere su aviso. Eso se ve en el recorrido B6, después de la subida.
    - Los avisos quedaron en un solo lugar, el servicio:
      - aprobar o rechazar un residente escribía en la tabla `notificaciones` de la base una fila sin destinatario, que nadie veía. Se quitó; el residente sigue recibiendo el correo;
      - la portada del residente contaba los avisos sin leer en esa tabla, y siempre daba 0. Ahora cuenta lo mismo que la campana.
    - Las 18 reglas de aviso siguen igual (7 de reservas). Los avisos de reservas se prueban en vivo con B16.
15. ✅ **Mantenimiento de un módulo** (condomanager `1538029`, 25-dic; visto con Gina; va dentro de la migración `20261226220000`, que todavía no se aplicó).
    - Era: el botón «Desactivar» de Superadmin → Módulos marcaba el módulo inactivo en el catálogo, pero la regla que decide quién entra (`is_modulo_activo`) no lo miraba. Los comités que ya lo tenían seguían entrando. Pasaba en producción y en `cb680d1`.
    - Ahora: un módulo desactivado en el catálogo queda «En mantenimiento» para los comités que lo tienen, incluidos los módulos de la base. No sale en el menú ni se puede usar, y sus datos quedan guardados. Al reactivarlo vuelve como estaba. Si estaba en prueba, la prueba sigue corriendo durante el mantenimiento.
    - Probado con rollback: `modulos_activacion.sql` dice «OK» con 30 comprobaciones, y «FALLA: en mantenimiento, el comité sigue entrando al módulo» con el defecto puesto a propósito. Reservas sigue en «OK» (24 comprobaciones).
    - El **modo mantenimiento global** (Superadmin → Mantenimiento) es otra cosa: guarda el interruptor, pero todavía no lo aplica.
16. ✅ **Reservas con cobro** (A9; condomanager `71e48f4`, 25-dic; sube con su migración `20261226250000`, la última).
    - Cada área tiene su precio y sus **adicionales** con precio: las canchas a $0 y «Arbitraje $10» como adicional. El propietario marca los que quiere y ve el total.
    - **Cada reserva con costo es su propio cobro** (Gina, 25-dic: «una persona bien puede pedir reservar 2 o mas veces en el mes si esta dispuesto a pagar»). Aparece en Mis Pagos con el detalle («Reserva de Cancha de fútbol, 9 de enero de 2027, de 10:00 a 12:00, con Arbitraje»), vence el día de la reserva y se paga por los canales de siempre. Si tiene varios lotes, elige a cuál se carga.
    - Al reservar le llega el aviso a la campana con el monto. Pagada, la reserva se confirma sola (si el área no pide aprobación) y el comprobante queda con los demás.
    - Cancelar o rechazar anula el cobro que no se pagó, con el motivo. Lo pagado se devuelve con B20 (abajo), no revirtiendo el pago.
    - La administración aprueba y rechaza con funciones de la base (un doble clic ya no manda dos avisos) y puede cancelar desde su lista.
    - Probado con rollback: `condomanager/supabase/pruebas/reservas_con_cobro.sql`, 33 comprobaciones. Dice «OK», y «FALLA» con cada defecto puesto a propósito (el segundo cobro del mes no se crea; pagada, la reserva no se confirma). Las otras cuatro pruebas siguen en «OK». Manuales al día.
    - **Lo prepara el administrador después de subir:** activar el módulo Reservas, crear las tres canchas a $0 y agregarle a cada una el adicional «Arbitraje» de $10.
    - **Decidido por Gina (25-dic):** «si se devuelve el dinero siempre que sea por falla de la administración, pero si el propietario cancela depende de la aprobación de la administración la devolución». Las políticas las documenta cada administración («cuantos dias para cancelar, cuantos dias para reservar, se reserva con el pago»). «las reservas pueden estar bajo la aprobacion del adminsitrador nada mas cuando no hay pagos». Y «cada condominio es un mundo». Se construye en B20.
    - ✅ **B20, políticas de reserva y devoluciones** (condomanager `39d436a`…`209fd5d`, 26-dic; **subido el 26-dic** con su migración `20261226260000`):
      - Cada área tiene sus políticas, que pone la administración:
        - días de anticipación para reservar;
        - hasta cuántos días antes puede el propietario cancelar una reserva pagada;
        - horas para pagar;
        - un texto que el propietario acepta para reservar.
      - Sin configurar, el área funciona como antes. La reserva guarda las políticas que se aceptaron, y un cambio posterior no la afecta.
      - Con costo, la reserva se confirma al pagarse, sin aprobación. La que no se paga a tiempo se cancela sola y el horario queda libre: hay un cron diario y también se libera al pedir ese horario. La aprobación queda para las reservas gratis, por ejemplo para no aceptar a quien reservó y no fue.
      - Cancelar una reserva pagada:
        - Si la cancela la administración, elige la causa. «Por la administración» devuelve todo. «A pedido del propietario» la deja para decidir.
        - El propietario la cancela dentro de su plazo, y la devolución la decide la administración.
      - Devoluciones: en el filtro «Devoluciones» la administración anota lo devuelto (todo o una parte) o lo niega con motivo. El propietario recibe el aviso en la campana.
      - El pago no se toca. Revertir un pago con una devolución abierta o hecha queda bloqueado.
      - Probado con rollback: `politicas_de_reserva.sql` tiene 26 comprobaciones; las otras cinco pruebas se ajustaron a las reglas nuevas. tsc y eslint sin errores. Manuales al día.
      - **Gina lo prueba en vivo** después de subir, en el recorrido de Reservas.
      - Idea que Gina no pidió (no se construyó): marcar «no se usó» y llevar el historial por propietario, para que la administración vea quién reservó y no fue antes de aprobar.
17. ⏳ **Cobro de módulos.** La regla la dio Gina el 25-dic y quedó escrita en `condomanager/docs/modulos.md` §15 (`993598e`):
    - se cobra **por usuario activado, nunca por lote**: no todos los dueños activan su cuenta. A $0,30 por cada uno de los 4.351 lotes de Sector 46 serían $1.305 al mes, con una cuota de $5;
    - cada módulo tiene un valor por usuario y uno por módulo. Si el cobro por usuario no le conviene al comité, el vendedor negocia un valor fijo por el módulo. Por ahora lo registra el superadmin en «Activar por Condominio» (Gina, 25-dic; `condominio_modulos.precio_acordado`, que ya existe y nada usa). Los roles de ventas vendrán después: ya estaban contemplados (`modulos.md` §1 y el CRM de ventas de PENDIENTES-ECOSISTEMA);
    - **usuario activado es el que paga** (Gina, 25-dic): el registro tiene costo desde ese día, prorrateado hasta fin de mes (quien se registra el 20 de enero paga del 20 al 31), y cuenta como activo cuando paga;
    - el alcance limita a quién se cuenta: un módulo activado solo para la directiva cobra solo a la directiva;
    - la prueba no se cobra; después se prorratea por días de uso, se paga con PayPhone y el módulo queda contratado con su fecha de renovación.
    - ✅ **Condiciones de venta** (condomanager `c9a60fd`, 26-dic; subido el 26-dic). Gina: «habrá módulos que no se puedan dar gratis, pero las opciones deben aparecer para que el marketplace pueda establecer sus condiciones mínimas».
      - En el Marketplace, cada módulo muestra siempre las tres formas de venta: gratis (sí o no), por módulo con su mínimo al mes, y por usuario activado con su mínimo al mes.
      - En «Activar por Condominio» el superadmin elige una de las formas permitidas y el valor acordado. La base rechaza una forma no permitida y un valor menor que el mínimo. Lo acordado es lo que se cobra, y un cambio posterior del Marketplace no lo toca.
      - El comité ve su tarifa acordada, no los mínimos.
      - Probado con rollback: `condiciones_de_venta.sql` tiene 17 comprobaciones.
    - Falta en B17: medir los usuarios activados y generar el cobro. El reporte de ingresos de Superadmin → Reportes → Módulos todavía usa el mínimo del catálogo. Detalle en `condomanager/docs/modulos.md` §15.
    - **Quién paga (Gina, 25-dic: opción a):** el propietario le paga al comité la alícuota proporcional del mes en que se registra (B19), y el comité le paga a CondoManager por cada propietario que paga, también prorrateado: «me parece injusto cobrarle a alguien por un servicio que no recibe».
    - **Moroso (Gina, 26-dic):** sigue contando como usuario activado; la administración fija en un campo cuántos meses de mora se toleran antes de que deje de contar (`condomanager/docs/modulos.md` §15).
18. ⏳ **Firmas, fase 1** (A10). **Pasa a enero, primera prioridad** (Gina, 30-dic), con la gestión documental de la administración. La rama `firmas` no tiene trabajo propio (revisado el 30-dic): al empezar, ponerla al día con `main`. Es un módulo nuevo; la definición está en `condomanager/docs/firmas.md` (`81736e4`, `c205734`, `fe125fc`, `54edbf7`, `3188bc6`, `4b270ae`, `6b6f6d5`). Gina dijo sí a las dos fases el 25-dic; solo la directiva crea cartas.
    - Se construye en una sesión aparte, en su propia copia del repositorio: `C:\condomanager-firmas`, rama `firmas`, creada desde `main` en `54edbf7`. Las librerías están enlazadas a las de `C:\condomanager` (no se instaló nada) y la conexión a la base funciona desde ahí.
    - Esa sesión hace commits solo en la rama `firmas`: no sube nada y no la junta con `main`. Antes de cada subida, la sesión principal la junta con `main`, aplica sus migraciones después de las demás y corre su prueba.
    - Al terminar, se borra la copia: `git worktree remove C:\condomanager-firmas`. **Hecho el 31-dic** (abajo).
    - **31-dic: la fase 1 está construida, probada y subida en borrador** (cuarta subida del 31-dic). Se hizo en `C:\condomanager`, en la rama `modulo-firmas`, ya juntada con `main` y borrada: `7eac792` (la base) y `12ffff8` (pantallas, carpeta privada y rutas). La copia `C:\condomanager-firmas` (rama `firmas`) no tenía trabajo propio ni cambios: se borró el 31-dic, con el sí de Gina, junto con la rama `firmas`. Antes se quitó el enlace a las librerías, que quedaron intactas en `C:\condomanager`. Qué hay: `condomanager/docs/firmas.md` §7.
      - La base: migración `20261231180000_modulo_firmas`, **aplicada el 31-dic**. Su prueba, `supabase/pruebas/firmas.sql`, da OK 34 en la base real con rollback, y detecta cuatro defectos puestos a propósito.
      - El código: `tests/firmas-modulo.test.ts` 5/5; tsc y eslint sin errores ni avisos.
      - ✅ **La carpeta privada de documentos en Cloudflare está creada** (31-dic, noche, desde Claude escritorio con el sí de Gina): cubo `condomanager-expedientes` sin acceso público, CORS para www.condomanager.vip y `S3_BUCKET_EXPEDIENTES` en Vercel Production. Detalle en la subida del 31-dic, «Hecho el 31-dic (noche)».
      - **Hecho con el sí de Gina (31-dic):** juntar la rama con `main`, aplicar `20261231180000` antes de subir, subir y correr la prueba en la base real. **Hecho el 31-dic (noche):** Firmas publicado en el catálogo solo a pedido y activado solo para Condominio Demo. Para pedirle la firma a otra persona, Demo necesita un miembro de la directiva que sea propietario con cuenta.
      - **Decide Gina:** el precio y la prueba de 30 días, antes de venderlo.
    - **Fase 2, la firma electrónica con el `.p12`: subida el 31-dic** (condomanager `71c63c9`). Detalle: `condomanager/docs/firmas.md` §8.
19. ✅ **Alícuota proporcional del mes de activación** (condomanager `162afd7`, 25-dic; decisión de Gina; sube con su migración `20261226240000`, después de la de reservas).
    - Era: quien se activaba el 20 de enero pagaba enero completo ($5).
    - Ahora: paga del 20 al 31, contando el día 20: $5 × 12/31 = $1,94. Desde febrero, completo. El día se cuenta en hora de Ecuador.
    - Un solo cálculo en la base para la generación automática y el pago por adelantado. Con copropietarios cuenta el primero que se activó, y la tarifa reducida también va proporcional.
    - De paso: generar un mes pasado ya no le cobra ese mes a un lote que se activó después.
    - El aviso de «Generar el mes actual ahora» dice cuántos lotes van con el mes proporcional. Manuales al día.
    - Probado con rollback: `condomanager/supabase/pruebas/alicuota_proporcional.sql`, 15 comprobaciones. Dice «OK», y «FALLA … es $5.00» con el mes completo de antes.
    - Hoy no cambia nada: el único lote activo de Sector 46 se activó antes de enero.

**Plan hasta el 1-ene:**

- 25 y 26-dic: B14, B15, B19 y la subida con Gina (B19 sube si su prueba dice «OK»).
- ~~27-dic: B16.~~ Hecho el 25-dic (`71e48f4`); subido el 26-dic.
- ~~26-dic: B20.~~ Hecho y subido el 26-dic.
- 28 y 29-dic: B17.
- ~~Firmas (B18) en paralelo, en su sesión.~~ Pasa a enero (Gina, 30-dic).
- 30 y 31-dic: pruebas de Gina en vivo y correcciones.

### C · Después del lanzamiento

- ~~Enero, antes que Firmas: la mora según el Decreto Ejecutivo 462.~~ Construida y subida el 31-dic (condomanager `30e1788`). Queda para enero, antes del primer condominio en propiedad horizontal: el orden de los pagos parciales (art. 19.6) y las restricciones a morosos (arts. 19.2 a 19.4). **Y la opción B (Gina, 31-dic: «si, b»):** el condominio que no es propiedad horizontal y cobra interés escribe su propia tasa y sus días de gracia, sin pasar la tasa máxima del Banco Central; propiedad horizontal sigue con la regla fija del decreto. Detalle: `condomanager/docs/CONTABILIDAD-Y-TRIBUTACION.md` §2.
- **Enero, entre las primeras prioridades: el correo de cada condominio** (Gina, 31-dic: «el correo debe ir con el del condominio, no con el de condomanager […] incluso puedo caer en bloqueo o listas negras»; «la idea es que en los masivos del condominio sea la cuenta del condominio, no sabemos como ellos usen sus cuentas y le friegue a condomanager»).
  - Hoy todo sale por una sola cuenta gratuita de Resend (100 al día), desde `auth.sorsabsa.com`, que cuelga del dominio profesional. Si un comité dispara quejas, el proveedor puede suspender la cuenta entera, y con ella el ingreso a todos los productos.
  - Lo que el comité manda a su gente pasa a salir por la cuenta del comité, conectada por SMTP. Un comité de miles conecta su propia plataforma de envío, con su dominio. Resend queda solo para lo de la plataforma: verificación de cuentas, contraseña y avisos de SORSABSA.
  - **No apagar Resend:** sin él no llegan la verificación de cuentas ni el cambio de contraseña de todo el ecosistema.
  - ~~Hoy no funciona: los avisos al propietario no traen «Responder a».~~ Arreglado y subido el 1-ene (condomanager `193de3c`): los correos del comité responden al correo del comité. Falta que Gina decida a qué dirección responden los de la plataforma.
  - Diseño, fuentes, qué correo es cuál y lo que decide Gina: `CORREO-DE-CADA-CONDOMINIO.md`.
- **Enero, después: el módulo Facturación** (conexión con el SRI). Primero para la factura de SORSABSA por la suscripción, después para los servicios de cada comité. Lo que necesita: `CONTABILIDAD-Y-TRIBUTACION.md` §4.
  - **🔑 Qué es Facturación (Gina, 31-dic-2026). No es de CondoManager: es el motor de facturación electrónica de todo el ecosistema.** Es tres cosas sobre un solo motor:
    1. **Un transversal.** SORSABSA factura las suscripciones de todos sus productos con el mismo sistema: DomusCRM a EcoInmobiliaria, CondoManager al comité. El emisor es siempre SORSABSA (hoy Gina, con su RUC).
    2. **Un módulo de CondoManager.** El comité lo contrata en el Marketplace y factura sus servicios a los propietarios. El motor es el mismo; el emisor es el comité, con su RUC y su firma.
    3. **Un producto que se puede vender solo** (futuro).
    - Gina, 1-ene-2027: «facturacion es como condomanager un producto más pero tiene una particularidad, que también es transversal, es decir se puede vender a cualquiera pero también puede ser contratado como modulo dentro de condomanager».
    - En CondoManager es un módulo del catálogo. Viene en el Profesional y el Premium, como dice condomanager.vip. El Inicial lo compra en el marketplace con las reglas de todos: prueba, se factura desde el pago siguiente, y solo una negociación cambia las condiciones.
    - ✅ **En el catálogo desde el 1-ene** (migración `20270102040000`): incluida en Profesional y Premium; el Inicial la compra aparte a $12 al mes más IVA, por módulo (`20270102050000`).
    - Es el modelo del Convertidor: transversal el motor, vertical la app.
    - Tiene que ser uno solo porque las suscripciones de todos los productos salen del mismo RUC y del mismo punto de emisión: con una facturación por producto, dos podrían emitir el mismo número y el SRI rechaza el segundo.
  - **Dónde vive (Gina, 31-dic: «metelo en pagos-sorsabsa»):** dentro de pagos-sorsabsa, para no sumar un servicio a Railway. Tiene su propio esquema (`facturacion`), su carpeta, sus rutas y su contrato, sin tablas compartidas con Pagos. Así sacarlo a un servicio propio es mover una carpeta, sin mover datos. Las reglas y los pasos para sacarlo: `pagos-sorsabsa/lib/facturacion/README.md` §2.
  - **Estado al 1-ene-2027:** las dos ramas `modulo-facturacion` están juntadas con `main` y en GitHub (comprobado con git el 1-ene). Las copias `C:\pagos-sorsabsa-facturacion` y `C:\condomanager-facturacion` quedaron sin trabajo propio.
    - pagos-sorsabsa, el motor. Paso 1 (`a65f33e`): clave de acceso y XML de la factura. Paso 2 (`01b1eae`, subido el 1-ene): la firma XAdES-BES. Paso 3 (`b748f09`, subido el 1-ene): el envío al SRI y la consulta de la autorización. Paso 4 (`bb419ed`, subido el 1-ene): emisores, firmas y facturas guardados, y seis rutas `api/facturacion-*`. `npm test` 60/60. Los pasos 1 y 2 están en Railway desde el 1-ene, con la actualización de librerías (`f8cf95e`); los pasos 3 y 4, desde la «Segunda subida del 1-ene». El documento que manda: `pagos-sorsabsa/lib/facturacion/README.md`.
    - condomanager: `docs/facturacion.md` (lo que le toca al módulo del comité), las migraciones de la naturaleza jurídica y de la matriz, y la pantalla de Superadmin → Configuración → Facturación. El motor estuvo un rato en esta rama (`cedd9df`) y se pasó a pagos-sorsabsa sin cambiar su lógica.
  - **Orden:** 1) el motor; 2) SORSABSA factura las suscripciones; 3) el módulo del comité; 4) notas de crédito y reportes; 5) el producto propio.
  - ✅ **La firma XAdES-BES** (pagos-sorsabsa `01b1eae`, 1-ene-2027), con `node-forge`, instalada con el sí de Gina el 1-ene. El XML ahora sale en forma canónica, que es sobre lo que el SRI comprueba la firma: con el escapado anterior, un nombre como «O'Brien» habría dado una firma inválida. Pruebas con certificados inventados y un verificador propio: 9/9.
  - ✅ **El envío al SRI y la consulta de la autorización** (pagos-sorsabsa `b748f09`, 1-ene-2027, subido el 1-ene). Se probó con un SRI simulado (14 pruebas) y contra el servicio de pruebas real, con una clave inventada. Quedaron cotejados con la ficha técnica 2.35 (diciembre 2026) la firma, la tarifa del IVA, la leyenda RIMPE y las direcciones de los servicios. De paso, el motor ya no arma una factura a consumidor final de más de USD 50 (§9.10).
  - ✅ **El RUC de SORSABSA ya está habilitado en pruebas.** Lo mostró SRI en Línea el 1-ene-2027, en una consulta hecha desde Claude escritorio: autorizado desde 2021, con el establecimiento 002 abierto. No hace falta la «Solicitud de emisión». La `.p12` ya está cargada (1-ene) y vence el 30-ene-2027.
  - ✅ **El motor guarda sus emisores, sus firmas y sus facturas, y CondoManager se las pide** (1-ene-2027, con el «si» de Gina; **subido el 1-ene**, ver «Segunda subida del 1-ene»).
    - pagos-sorsabsa `bb419ed`:
      - el esquema `facturacion`;
      - la numeración por ambiente, establecimiento y punto, que se puede adelantar pero nunca volver a un número que ya tiene factura;
      - la firma cifrada con su propia llave, revisada antes de guardarla (vigente, 2048 bits, del RUC del emisor);
      - una sola factura por referencia;
      - el ambiente lo dice quien pide, así que el botón de prueba no saca una factura de producción;
      - las seis rutas. Contrato: `pagos-sorsabsa/lib/facturacion/README.md` §6.
    - condomanager `cc6b3a0`: Superadmin → Configuración guarda el emisor y la firma en el motor, y suma la pestaña «Factura de prueba». CondoManager se queda solo con el RUC del emisor. La copia de la firma que guardaba se borra cuando la firma pasa al motor, porque una llave privada no se guarda en dos lugares. Detalle: `condomanager/docs/facturacion.md` §3.
    - Pruebas: pagos-sorsabsa 60/60, con 13 del motor nuevo. El esquema pasó 16 comprobaciones en la base de Railway, dentro de una transacción que se deshizo. CondoManager: `test:emisor-plataforma` 8/8, las otras 21 suites bien y `tsc` sin errores. Cada defecto que las pruebas vigilan se probó metiéndolo a propósito.
  - ✅ **La primera factura autorizada por el SRI, en el ambiente de pruebas** (1-ene-2027, 07:48; la emitió Gina desde Superadmin, con su firma, que vence el 30-ene-2027). Es la 002-101-000000001, por USD 1,15.
    - En el motor quedaron el emisor, la firma activa, la factura AUTORIZADA y las dos respuestas del SRI (recepción y autorización). La numeración de pruebas espera la 2.
    - CondoManager se quedó solo con el RUC del emisor y borró su copia de la firma (0 archivos en el almacenamiento).
  - **Sigue** (Gina, 1-ene: «si», a seguir con el trabajo programado y el PDF):
    - ✅ **el trabajo programado que retoma las facturas que el SRI no terminó** (pagos-sorsabsa `bad31a7`, 1-ene-2027; subido el 1-ene, ver «Tercera subida del 1-ene»). Corre dentro de pagos-sorsabsa cada 2 minutos, porque desde el 1-ene-2026 el SRI ya no da días de gracia para recibir una factura. Pruebas: 65/65, con 5 nuevas; la búsqueda de pendientes se probó contra la base de Railway en una transacción que se deshizo. Detalle: `pagos-sorsabsa/lib/facturacion/README.md` §3, «Reintentos»;
    - ✅ **el PDF de la factura (RIDE)** (pagos-sorsabsa `5fe0f9b` y condomanager `61bc7fe`, 1-ene-2027; subido el 1-ene, ver «Tercera subida del 1-ene»), con la librería `pdf-lib`, que Gina aprobó el 1-ene («si»):
      - El motor lo arma con el XML que autorizó el SRI, como el modelo del Anexo 2 de la ficha técnica 2.35: hoja A4, solo los subtotales que tiene la factura, y el código de barras no va porque es opcional (9.20).
      - En pruebas lleva el aviso «sin validez tributaria».
      - En Superadmin → «Factura de prueba», la factura autorizada trae el botón «Descargar la factura en PDF».
      - Pruebas: pagos-sorsabsa 78/78, con 13 nuevas. Fallan si una etiqueta se monta sobre su valor, si algo se sale de la hoja o si sale el PDF de una factura sin autorizar. CondoManager: `test:emisor-plataforma` 8/8 y `tsc` sin errores. Se miró el PDF convertido en imagen.
      - Detalle: `pagos-sorsabsa/lib/facturacion/README.md` §3, «El PDF (RIDE)»;
    - ✅ **el logo en el PDF, y la factura de prueba como la pidió Gina** (pagos-sorsabsa `57557f7` y condomanager `7ea66ab`, 1-ene-2027; subido el 1-ene, ver «Cuarta subida del 1-ene»). Gina revisó la factura de prueba con el PDF de otra factura suya y pidió: la forma de pago «con utilizacion del sistema financiero porque son pagos por transferencias electrónicas», la descripción «que se trata del consumo de Condomanager» y el logo de SORSABSA.
      - El motor guarda el logo de cada emisor, como la firma, en la tabla nueva `facturacion.logos`, y lo pone arriba a la izquierda del PDF, entero y sin deformarlo. Sin logo sigue el nombre comercial.
      - Se sube en Superadmin → Configuración → Datos y Parámetros → «Logo de la factura». El navegador achica la imagen a un PNG de hasta 600 × 200 píxeles y 64 KB.
      - La factura de prueba sale con la forma de pago 20 (otros con utilización del sistema financiero) y la descripción «Consumo de CondoManager (factura de prueba)».
      - **Hallazgo, ya corregido:** el PDF escribía solo la primera línea de la forma de pago, así que la 20 salía cortada, sin «FINANCIERO». La 01 cabía en una línea. Ahora sale entera; una prueba revisa las 8 formas de pago del SRI.
      - **Un solo punto de emisión, el 002-101, para todos los productos que facturan por el motor** (Gina preguntó si iba uno por producto). Los productos son los de sorsabsa.com/productos: CondoManager, DomusCRM, Agente24Siete y JustiRed. El SRI no registra ni revisa el punto de emisión: la 002-101-000000001 salió autorizada sin registrarlo. Cada factura guarda de qué producto es, y el reporte por producto sale de ahí. El otro sistema de Gina sigue con el 002-100. Detalle: `pagos-sorsabsa/lib/facturacion/README.md` §4.
      - Qué forma de pago lleva cada suscripción según cómo se pagó (Fase 2): `pagos-sorsabsa/lib/facturacion/README.md` §5, «La factura de cada suscripción».
      - **«Punto del facturador del SRI» no es solo informativo** (Gina preguntó el 1-ene). Es el punto que el emisor usa en otro sistema, y el motor no deja que este sistema lo use: la base lo frena (`emisores_punto_propio`) y el motor lo explica al guardar. Con el mismo punto, los dos sistemas repetirían números, y el SRI rechaza el segundo con el error 45, «Secuencial registrado» (ficha técnica 2.35). Claude propuso llamarlo «Punto de su otro sistema de facturación»; Gina dijo que no (1-ene): el nombre se queda como está.
      - Pruebas: pagos-sorsabsa 82/82, con 4 nuevas; la tabla de logos pasó 7 comprobaciones en la base de Railway, en una transacción que se deshizo. CondoManager: `test:emisor-plataforma` 10/10 y `tsc` sin errores. Las 14 mutaciones probadas fallaron. Se miró el PDF convertido en imagen;
    - ✅ **anular una factura dentro del plazo** (pedido de Gina, 1-ene; pagos-sorsabsa `50245cc` y condomanager `fe085f9`; subida el 1-ene, ver «Quinta subida del 1-ene»). Gina respondió «si» a construirla, después de preguntar cómo eliminar la factura de prueba. La respuesta a esa pregunta: en pruebas no hace falta ni se puede, porque no tiene validez tributaria y el SRI solo anula en producción; el motor nunca borra una factura.
      - La norma está leída: se anula en SRI en Línea hasta el día 7 del mes siguiente, corrido al lunes si cae sábado o domingo; nunca si es a consumidor final; pasado el plazo, solo con nota de crédito. No hay anulación por servicio web.
      - Cada factura que devuelve el motor dice si hoy se puede anular, hasta cuándo y, si no, por qué. La factura de prueba de Superadmin lo muestra en «¿Se puede anular?».
      - Hecha la anulación en SRI en Línea, se registra en el motor con su fecha y su motivo. El motor revisa que esa fecha caiga en el plazo, la deja ANULADA (ya no sale su PDF) y devuelve el texto del aviso al comprador.
      - ⏳ **El botón para registrarla y el envío del aviso van en la Fase 2**, en la lista de facturas de las suscripciones: hoy no hay ninguna factura que se pueda anular, porque las de prueba no se anulan. El aviso lo envía CondoManager al correo del comité.
      - Los feriados todavía no están en el cálculo del plazo: con eso el motor queda más estricto que la norma, nunca más permisivo.
      - Pruebas: pagos-sorsabsa 88/88, con 6 nuevas; `tests/sql/facturacion-anulacion.sql` 12/12 en la base de Railway, en una transacción que se deshizo; la migración se corrió dos veces seguidas sin error y las facturas guardadas la cumplen. CondoManager: `test:emisor-plataforma` 11/11 y `tsc` sin errores. Las 18 mutaciones probadas fallaron (15 del motor y 3 de CondoManager). Detalle: `pagos-sorsabsa/lib/facturacion/README.md` §3, «Anulación»;
    - corregir y reenviar una factura devuelta;
    - la nota de crédito;
    - la Fase 2: la factura de cada suscripción pagada.
  - **No se usa un `.env` con los datos del emisor** (lo propuso Claude escritorio el 1-ene). El emisor es un dato del motor, no una variable del servidor: el mismo motor factura para SORSABSA y para cada comité (`pagos-sorsabsa/lib/facturacion/README.md` §3).
  - Hallazgo: el recibo del comité y la factura no pueden compartir el contador de números (`condomanager/docs/facturacion.md` §2).
  - **El tipo de condominio decide el comprobante de la cuota** (Gina, 31-dic: «debe estar parametrizado en base a qué es el condominio»). Se leyó la LRTI (`condomanager/docs/CONTABILIDAD-Y-TRIBUTACION.md` §1.1, rama `modulo-facturacion`, `c5025de`):
    - en propiedad horizontal y en una urbanización, la cuota no es objeto de IVA y lleva recibo (art. 54, num. 7);
    - ⚠️ un comité u organización de miembros podría estar en el art. 56, num. 23 («clubes sociales, gremios… y similares»): cuota con tarifa 0 % hasta USD 1.500 al año, y la tarifa 0 % también lleva factura (art. 64).
  - **El Sector 46 es organización social y sigue con recibo** (Gina, 31-dic). Su estatuto (25-feb-2022, arts. 14 a, 25 i y 41 a) define la cuota como aporte de los socios a su patrimonio, no como pago de un servicio: no es objeto de IVA. Pasaría a factura con tarifa 0 % solo si la cuota pagara servicios a los socios. **Interés por mora:** no está aprobado en el estatuto (Gina, 31-dic); se apagó en la base. Fuera de propiedad horizontal, el sistema cobra interés solo si el comité escribe dónde está aprobado (migración `20270101120000`, aplicada; pantalla Parametrización → Morosidad, publicada). **Rige el estatuto del 25-feb-2022, domicilio en Quito** (Gina, 31-dic); el .docx de 2020 del Drive de puntablanca es la versión constitutiva. Análisis: `condomanager/docs/CONTABILIDAD-Y-TRIBUTACION.md` §1.3.
  - **Parametrización tributaria (análisis del 31-dic, para revisión de un contador):** perfil del emisor × concepto de lo que se cobra → regla (comprobante, tarifa, base legal). Una regla sin confirmar no deja cobrar ese rubro. Modelo y Capa 1: `pagos-sorsabsa/lib/facturacion/PARAMETRIZACION-TRIBUTARIA.md` (`ff944f3`, `eca4cd6`).
  - 🔴 **Hoy SORSABSA cobra el 15 % de IVA por PayPhone sin emitir la factura** (LRTI art. 64). Mientras el motor no exista, la emite Gina por el facturador del SRI. DomusCRM no tiene IVA en ningún lado: antes del primer cobro a EcoInmobiliaria (su prueba vence el 25-mar-2027), su plan sale por el motor.
  - **«El condominio parametriza»** (Gina, 31-dic). **Aplicado en la base el 31-dic** con el «sí» de Gina, después de un ensayo deshecho que pasó las 12 comprobaciones (condomanager, rama `modulo-facturacion`, ya juntada con `main` y subida):
    - migración `20270101100000_naturaleza_juridica_del_comite.sql` (va después de Caja Chica; el número anterior chocaba con `firmas_electronica`) y su prueba `supabase/pruebas/naturaleza_juridica.sql`, de 12 comprobaciones;
    - el comité llena en Legales su naturaleza jurídica y su personería (entidad, acuerdo, fecha). El superadministrador la verifica en la ficha del comité; si el comité la cambia, se pierde la verificación. Las reglas de facturación solo la usan verificada;
    - `tipo_condominio` sale de la naturaleza y el comité ya no puede cambiarlo;
    - `condominios_write` (FOR ALL) se parte: el administrador solo edita su comité; crear y borrar quedan para el superadministrador y el servidor. Lo señaló la sesión de la subida del 31-dic: la regla dejaba al administrador borrar la fila de su comité;
    - revisado, y no son huecos: `suscripcion_activa` y `demo_expira` ya no deciden el acceso (`condomanager/docs/PAGOS.md`), y `asociacion_id` no abre el registro de la asociación.
  - **La biblioteca de JustiRed no sirve todavía para tributación:** sus 99 documentos son ediciones del Registro Oficial de abril a septiembre de 2026, sin la LRTI, su reglamento, el de comprobantes de venta ni las resoluciones del RIMPE. Se investigó afuera y se citó.
  - **Emisor SORSABSA según su RUC** (consulta al SRI, 31-dic, con autorización de Gina): persona natural, régimen general, no obligada a llevar contabilidad, y el único establecimiento abierto es el **002**. Cargado en la base; la pantalla de Superadmin → Configuración → Facturación ya tiene régimen y contabilidad (condomanager, rama `modulo-facturacion`, ya subida). El facturador del SRI usa el punto **100** (Gina, 31-dic); el del sistema es el **101** (Gina, 1-ene-2027), cargado en la base con el secuencial en 1 y en ambiente de pruebas. La pantalla ya no pone 001 por defecto y no deja repetir el 100. Detalle: `pagos-sorsabsa/lib/facturacion/PARAMETRIZACION-TRIBUTARIA.md` §2.
  - 🔴 **La firma electrónica de SORSABSA vence el 30-ene-2027** (subida por Gina el 1-ene desde Superadmin → Configuración → Firma). Hay que renovarla con la entidad certificadora antes de emitir en producción y volver a subirla. Al subirla se vio que el lector de facturación escribía mal el nombre, no decía qué entidad la emitió y no comprobaba de quién era; corregido para usar el lector de Firmas (condomanager `1778f6a`, publicado el 1-ene a las 00:52). Gina volvió a cargar la misma firma el 1-ene a la 01:14 y quedó comprobada en la base: nombre con Ñ, entidad emisora UANATACA CA2 2016 y certificado del RUC del emisor.
  - **Para el contador, en orden:** el consumo repercutido (agua, luz, gas); agregar al RUC de SORSABSA la actividad de venta de suscripciones de software (hoy solo tiene «servicios profesionales»).
  - **Sector 46 comparado con el catastro del SRI (31-dic, con autorización de Gina):** todo coincide salvo dos cosas, ya corregidas en la base. No es contribuyente especial: la base decía sí. La matriz del RUC está en otra ciudad, y la factura la lleva como consta en el RUC: se agregó «dirección de la matriz» en Legales (migración `20270101110000`, aplicada) y se cargó la del RUC.
  - ✅ **La rama `modulo-facturacion` de condomanager ya está juntada con `main` y subida** (comprobado con git el 1-ene-2027). Había salido antes de Firmas fase 2 y Caja Chica; sus dos migraciones ya estaban aplicadas.
- ✅ **Firmas fase 2, firmar con el `.p12`** (Gina, 31-dic: «si por favor»): hecha y subida el 31-dic (condomanager `71c63c9`), sin librerías nuevas. Falta comprobar en el servidor la cadena hasta las entidades acreditadas y la revocación (hoy lo hace FirmaEC al abrir el PDF), y que los PDF firmados cuenten para el espacio. Detalle: `condomanager/docs/firmas.md` §8.
- **Enero, primera prioridad: Firmas y la gestión documental de la administración** (Gina, 30-dic: «esto es para la demanda; en prioridades en enero lo pondría primero»). Definición: `condomanager/docs/firmas.md` y `gestion-documental.md` §4. Necesitan Cloudflare R2: las firmas y los documentos se guardan en privado.
- **Asistente con IA dentro de CondoManager** (propuesta de Gina, 25-dic): responde dudas del administrador y del propietario con base en los manuales (`docs/MANUAL-ADMIN.md`, `docs/MANUAL-RESIDENTE.md`). Funciona solo si los manuales se mantienen al día con cada cambio, como se viene haciendo. Tiene costo por uso: decide Gina.
  - **Diseño (Gina, 30-dic: «une lo que corresponde a condominio y lo que corresponde a su personalización»):** un solo asistente con tres fuentes, no una IA por condominio.
    - Cómo se usa CondoManager, igual para todos: los manuales. «No sé cómo pagar» → los pasos, con el enlace a la pantalla.
    - Lo que configuró ese comité, y su asociación: tarifa, políticas de cobro, vencimiento, mora, reglamento. Se lee en el momento de la pregunta; no se entrena nada.
    - Lo de esa persona: sus lotes, su deuda y sus pagos, con los mismos permisos con que ya los ve.
  - Responde solo con esas fuentes y dice de dónde sacó el dato. Si no está, dice que lo define la administración. No inventa, no paga y no da consejo tributario.
  - Decide Gina: qué manda cuando la asociación y el sector dicen cosas distintas, y cómo se cobra el uso. Va después de Firmas.
- Deudas por consumo de agua, luz o gas (GENERACION-DEUDAS §3.2).
- **Caja Chica, paso 1: construida el 31-dic en su rama y subida esa noche** (condomanager `71c63c9`; Gina: «puedes empezar con el módulo caja chica»; «quiero adelantar en esta caja chica sin afectar lo demás»). Rama `caja-chica` de condomanager, en la copia `C:\condomanager-caja`: `c8ea5c0` (la base) y `03ba3a2` (pantalla, menú, prueba y manuales). Funciona sin Contabilidad. Lo decidido por Gina y las reglas: `condomanager/docs/caja_chica.md`.
  - Cómo funciona: la administración designa al responsable (el tesorero u otra cuenta) y el monto mensual; la entrega del mes sale de la billetera o de la cuenta del comité y completa hasta ese monto; lo que sobra pasa al mes siguiente, salvo que se pida devolverlo; el responsable anota cada gasto con su comprobante y rinde; revisa la administración o la directiva, nunca el responsable; arqueo, historia y nada se borra.
  - **Migración `20270101090000_modulo_caja_chica.sql` aplicada en la base real el 31-dic** (Gina: «si»): 6 tablas nuevas y vacías; el módulo sigue en BORRADOR, así que nadie lo ve. Después de aplicarla, `caja_chica.sql` OK 40, con rollback y sin datos de prueba guardados. `test:caja-chica` 4/4, tsc y eslint limpios.
  - **Subió en la subida del día (31-dic):** se aplicaron `20261231220000` y `20261231230000`, la rama `caja-chica` se juntó con `main` y subió en `71c63c9`. Después del READY quedó en el catálogo «solo a pedido», como Firmas (sin prueba, gratis por contrato), y activa **solo en Condominio Demo** con `asignar_modulo`. La copia `C:\condomanager-caja` sigue en su lugar: se quita con `git worktree remove C:\condomanager-caja` cuando esa sesión termine (el paso 2 puede seguir ahí, después de poner la rama al día con `main`).
  - **Decide Gina:** precio y prueba antes de publicarla para todos.
  - Falta: la foto del comprobante (paso 2) y el reporte del mes para la directiva y la asamblea (paso 3).
- Contabilidad y control de acceso (Fase 7 del ROADMAP de CondoManager).
- Volver el cron de activaciones a cada 5 minutos cuando se vuelva a Pro.
- **Avisos masivos en cola** (CondoManager, visto el 25-dic). Los recordatorios de mora, el aviso «por vencer» y el aviso de una deuda anulada «a todos» salen uno por uno, dentro de una llamada que dura como máximo 300 segundos. Alcanza para unos cientos de personas con cuenta. Con miles, en el cron los que no alcanzan salen al día siguiente; al anular «a todos», se quedan sin aviso (la anulación sí se completa). Hoy el Sector 46 tiene una sola cuenta, y las invitaciones salen de a 20 por día. Hacerlo antes de que haya cientos de cuentas. Entra en el correo de cada condominio (`CORREO-DE-CADA-CONDOMINIO.md` §5.9).
- Reputación de correo: DMARC con reportes (`rua`) y luego `p=quarantine`, para lo que manda la plataforma (`CORREO-DE-CADA-CONDOMINIO.md` §5.6).
- **Auditoría — última prioridad** (Gina, 30-dic: «esto sería auditoría, pero por ahora no es mi prioridad»). Gina preguntó si lo sensible es trazable («no pagó y él dice que sí pagó; no me avisaron, pero el sistema dice que sí se le notificó»). Lo que se vio:
  - Pagos: guardan quién los registró, verificó o reversó, cuándo y el motivo, el número de PayPhone y el del recibo. No queda la historia de cambios: `pagos` no tiene triggers, y `auditoria_log` tiene 3 filas (EDITAR_MODULO) que escribe el código cuando puede.
  - Avisos: se guardan para siempre con su fecha, pero no la de lectura (no hay columna para eso), y de los correos no queda constancia propia: solo en Resend, y no se comprobó cuánto tiempo la guarda.
  - El superadmin tiene un botón que borra avisos (`/api/notificaciones/eliminar` → `api/eliminar.js` del servicio): contradice que no se borren.
  - Propuesta: bitácora de pagos que escribe la base (quién, cuándo, de qué estado a cuál, motivo) y que nadie puede cambiar ni borrar; fecha de lectura en `notificaciones-sorsabsa`; quitar el borrado de avisos; constancia de entrega de cada correo con el aviso automático de Resend, que se configura con el sí de Gina. Para una convocatoria a asamblea, esa constancia es la prueba de que llegó.

## Lo que NO entra en esta hoja de ruta

Los demás productos (JustiRed, agente24siete, Convertidor, IoT)
siguen archivados (`CIERRE-ECOSISTEMA.md`). No se retoman sin decisión de Gina.

**JustiRed: se retoma el validador (Gina, 01-ene-2027).** Nada más de JustiRed.
- La biblioteca quedó **cerrada a visitantes sin cuenta** hasta el lanzamiento: la
  política estaba abierta a `anon` y mostraba 19 documentos con el texto roto.
  Migración `legaltech/supabase/migrations/20270101200000_…` aplicada y comprobada.
- Lo que se construye es la **etapa 6** de `legaltech/docs/arquitectura-ingesta.md`.
  Decidido: lo que pasa el validador se publica solo, y el curador ve solo lo
  observado; a los 99 actuales se les aplica. Medido el 01-ene sobre los 99: las
  reglas de rotura observan 19; «artículo > 20.000 caracteres» marcaría 71 sanos
  más, así que va como aviso, no oculta.
- El Convertidor sigue apagado: sin validador ni compuerta, convertir los 5.996
  guardados no tiene cómo llegar al sitio.

**DomusCRM se retomó el 25-dic-2026, con un solo cliente: EcoInmobiliaria**
(`eco.ec@outlook.com`, dueña activa; empresa `35100d3c-…`). Gratis mientras
Vercel siga en Hobby: suscripción de prueba en pagos-sorsabsa hasta el
**25-mar-2027** (extenderla o cobrar antes de esa fecha; cobrar exige volver a
Pro). Ingreso, panel y campana probados en vivo. Pendiente: que Gina cambie la
contraseña temporal; las 2 pruebas rotas de «Opciones de publicación»
(PortalPublish), que coinciden con un desajuste visual en esa sección.
