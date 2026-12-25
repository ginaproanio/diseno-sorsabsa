# Hoja de ruta del ecosistema — lanzamiento 1-ene-2027

> **Documento vivo.** Se actualiza en cada sesión de trabajo: lo hecho pasa a
> «Hecho» con su commit; lo nuevo que aparece entra en «Pendiente».
> El ecosistema se archivó el 29-sep-2026 (`CIERRE-ECOSISTEMA.md`) y se retomó
> el 24/25-dic-2026 **solo para CondoManager** (Comité Pro Mejoras de Punta
> Blanca Sector 46). Infraestructura vigente: `ARQUITECTURA-ECOSISTEMA.md`
> §2-bis y §2-ter. Detalle por fases del producto: `condomanager/docs/ROADMAP.md`.

Última actualización: 26-dic-2026.

## Meta

**1-ene-2027:** el comité opera CondoManager con sus propietarios: entran,
ven su deuda, pagan (manual o con tarjeta) y reciben comprobante y avisos.

## Qué está en línea hoy

| Pieza | Dónde | Estado |
|---|---|---|
| CondoManager | Vercel (equipo en **Hobby**, §2-bis) — condomanager.vip | ✅ en línea |
| Portero / SSO | Vercel — auth.sorsabsa.com | ✅ en línea |
| pagos-sorsabsa | Railway (`SORSABSA-DATA`) | ✅ en línea — PayPhone **en modo prueba** |
| notificaciones-sorsabsa (campana) | Railway (`SORSABSA-DATA`) | ✅ en línea desde el 25-dic (base por red interna) |
| Correo | Resend, dominio auth.sorsabsa.com (SPF, DKIM y DMARC configurados) | ✅ entrega; Hotmail lo manda a «no deseado» (reputación) |
| Base | Supabase `twkuidnjwhopbjnrhnxp` | ✅ |

## Hecho desde la retoma (24 al 26-dic-2026)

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
- **Vercel sin despliegues duplicados**: el robot del grafo (graphify) quedó apagado en los 9 repos, solo a mano. Su commit hacía que Vercel volviera a publicar el sitio en cada cambio (PENDIENTES-ECOSISTEMA §30).
- **Domus**: quitado el comodín `*.domuscrm.app` de Vercel. Avisaba «mal configurado» porque el DNS está en Cloudflare. ecoinmobiliaria.domuscrm.app sigue registrada aparte y en línea. **⚠️ Domus se ofrece al público y su portada promete «tu web con subdominio propio se genera sola»: hoy una agencia nueva da error 525 hasta registrar su subdominio en Vercel** (probablemente ya pasaba con el comodín, que nunca tuvo certificado). Procedimiento y opciones en `domuscrm/webs/docs/DOMINIOS-Y-CERTIFICADOS.md`; pendiente en `PENDIENTE-NEGOCIO.md` §0. Resolver antes de vender a otra agencia.
- Herramientas de comandos con sesión de Gina en esta computadora: **Vercel** (26-dic, permite cambiar claves y ajustes) y **gh** de GitHub (inicio de sesión abierto el 26-dic; falta que Gina lo autorice con el código).

## Pendiente para el 1-ene

### A · Lo decide o lo hace Gina (no se puede programar)

1. **Datos del emisor del comprobante.** Hoy el RUC es `9999999999001` y la ciudad «Quito»: son de relleno. Hace falta el RUC real del comité, su razón social y su dirección.
2. **Cuenta bancaria del comité** en Configuración → Medios de pago. Sin ella, el propietario no sabe a dónde transferir.
3. **Cobro con tarjeta real**: PayPhone en producción y Vercel de vuelta a **Pro** (Hobby no admite uso comercial, §2-bis). Si no, se lanza **solo con pagos manuales**. Ambas cosas cuestan dinero: decide Gina.
4. **Cuándo invitar a los propietarios.** Hay 71 con correo real; el cron envía 20 invitaciones por día (Hobby). Decidir la fecha de arranque.
5. **Hotmail y Outlook**: marcar «No es correo no deseado» y agregar no-reply@auth.sorsabsa.com a los remitentes seguros. Conviene decírselo también a los propietarios en la invitación.
6. **Clave propia de CondoManager para notificaciones.** La vieja tiene solo 11 caracteres.
   - Hecho el 26-dic: la clave nueva (43 caracteres) está en Railway como `NOTIFICACIONES_API_KEY_CONDOMANAGER` (notificaciones-sorsabsa `38411de`). Comprobado: la nueva y la vieja responden 200.
   - Hecho el 26-dic: `NOTIFICACIONES_API_KEY` de Vercel (Production) cambiada a la clave nueva con la CLI de Vercel (ya instalada y con sesión de Gina; Vercel no deja leer el valor, solo confirma «Updated»), producción redesplegada y archivo del Escritorio borrado. La CLI pide aprobación humana para **borrar** variables; para cambiar el valor usar `vercel env update <NOMBRE> -e production`.
   - Falta: comprobar la campana con un aviso real en la sesión de prueba de Gina; luego revisar qué otros productos usan la clave vieja antes de quitarla de Railway.
   - Hecho el 25-dic (DomusCRM): **la campana de DomusCRM nunca llamaba al servicio** — los registros de Vercel decían `NOTIFICACIONES_API_URL/KEY no configuradas` en cada carga. Ahora tiene clave propia: `NOTIFICACIONES_API_KEY_DOMUSCRM` (64 caracteres) en Railway (notificaciones-sorsabsa `be24718`, desplegado), y `NOTIFICACIONES_API_URL` + `NOTIFICACIONES_API_KEY` cargadas con la CLI en Vercel (Production y Preview), producción redesplegada. Comprobado con la cuenta de EcoInmobiliaria: `/api/notifications` → 200. **La clave vieja (corta) ya solo la usa JustiRed**, que está archivado.
7. Si se borra el pago de prueba y el comprobante n.º 1 para reiniciar la numeración (listar y confirmar antes de borrar).

### B · Desarrollo, en orden

1. ✅ **Revertir un pago manual aprobado** (`360e379`): Reportes → Historial de Pagos → «Revertir». Las deudas vuelven a pendiente, el comprobante queda ANULADO y se avisa al propietario. Los pagos con tarjeta se devuelven en PayPhone.
2. ✅ **Alícuota automática y tarifas reducidas** (`d01fa12`, `2a2636a`). Falta que el comité la configure: crear el rubro «Alícuota» ($5), activar la tercera edad ($3), «Pago por adelantado» hasta diciembre de 2027, poner el día de vencimiento y encender la generación automática.
3. ✅ **Pagar meses por adelantado** (condomanager `6fe45ca`, 26-dic): Mis Pagos → «Pagar meses por adelantado», de 1 a 12 meses, cada uno a su tarifa; el cron no los duplica. Solo hasta diciembre del año que el comité habilita en Parametrización → Alícuota (`2a9a4de`): Sector 46 = 2027, no 2028. Probado con rollback en el lote 046-114-014. El **descuento anual NO se construyó**: Sector 46 no lo tiene y, si un comité lo pide, hay que atarlo a pagar los 12 meses juntos (GENERACION-DEUDAS §12).
4. ⏳ **Aviso de deuda «por vencer»**, antes del vencimiento.
5. ⏳ **Foto del comprobante** en los pagos manuales. Necesita un cubo **privado** en R2 y sus variables en Vercel.
6. ⏳ Recorrido completo del propietario en el navegador, con el lote de prueba de Gina (046-114-014): entrar → ver deuda → reportar pago → aprobación → comprobante → correo y campana.

### C · Después del lanzamiento

- **Asistente con IA dentro de CondoManager** (propuesta de Gina, 26-dic): responde dudas del administrador y del propietario con base en los manuales (`docs/MANUAL-ADMIN.md`, `docs/MANUAL-RESIDENTE.md`). Funciona solo si los manuales se mantienen al día con cada cambio, como se viene haciendo. Tiene costo por uso: decide Gina.
- Deudas por consumo de agua, luz o gas (GENERACION-DEUDAS §3.2).
- Contabilidad, caja chica, control de acceso (Fase 7 del ROADMAP de CondoManager).
- Volver el cron de activaciones a cada 5 minutos cuando se vuelva a Pro.
- Reputación de correo: DMARC con reportes (`rua`) y luego `p=quarantine`.

## Lo que NO entra en esta hoja de ruta

Los demás productos (JustiRed, agente24siete, Convertidor, IoT)
siguen archivados (`CIERRE-ECOSISTEMA.md`). No se retoman sin decisión de Gina.

**DomusCRM se retomó el 25-dic-2026, con un solo cliente: EcoInmobiliaria**
(`eco.ec@outlook.com`, dueña activa; empresa `35100d3c-…`). Gratis mientras
Vercel siga en Hobby: suscripción de prueba en pagos-sorsabsa hasta el
**25-mar-2027** (extenderla o cobrar antes de esa fecha; cobrar exige volver a
Pro). Ingreso, panel y campana probados en vivo. Pendiente: que Gina cambie la
contraseña temporal; las 2 pruebas rotas de «Opciones de publicación»
(PortalPublish), que coinciden con un desajuste visual en esa sección.
