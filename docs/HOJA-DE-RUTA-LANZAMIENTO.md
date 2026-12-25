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
- **Correos con un solo diseño**, asunto propio por aviso y remitente con el nombre del comité (`496bd75`).

## Pendiente para el 1-ene

### A · Lo decide o lo hace Gina (no se puede programar)

1. **Datos del emisor del comprobante.** Hoy el RUC es `9999999999001` y la ciudad «Quito»: son de relleno. Hace falta el RUC real del comité, su razón social y su dirección.
2. **Cuenta bancaria del comité** en Configuración → Medios de pago. Sin ella, el propietario no sabe a dónde transferir.
3. **Cobro con tarjeta real**: PayPhone en producción y Vercel de vuelta a **Pro** (Hobby no admite uso comercial, §2-bis). Si no, se lanza **solo con pagos manuales**. Ambas cosas cuestan dinero: decide Gina.
4. **Cuándo invitar a los propietarios.** Hay 71 con correo real; el cron envía 20 invitaciones por día (Hobby). Decidir la fecha de arranque.
5. **Hotmail y Outlook**: marcar «No es correo no deseado» y agregar no-reply@auth.sorsabsa.com a los remitentes seguros. Conviene decírselo también a los propietarios en la invitación.
6. **Rotar la clave del servicio de notificaciones** (`NOTIFICACIONES_API_KEY`): tiene solo 11 caracteres. Hay que cambiarla a la vez en Railway (notificaciones-sorsabsa) y en Vercel (CondoManager); Vercel no se puede tocar desde una sesión (403), así que la cambia Gina o se hace juntas.
7. Si se borra el pago de prueba y el comprobante n.º 1 para reiniciar la numeración (listar y confirmar antes de borrar).

### B · Desarrollo, en orden

1. ✅ **Revertir un pago manual aprobado** (`360e379`): Reportes → Historial de Pagos → «Revertir». Las deudas vuelven a pendiente, el comprobante queda ANULADO y se avisa al propietario. Los pagos con tarjeta se devuelven en PayPhone.
2. ⏳ **Aviso de deuda «por vencer»**, antes del vencimiento.
3. ⏳ **Deudas recurrentes**: la alícuota mensual sin generarla a mano cada mes.
4. ⏳ **Foto del comprobante** en los pagos manuales. Necesita un cubo **privado** en R2 y sus variables en Vercel.
5. ⏳ Recorrido completo del propietario en el navegador, con el lote de prueba de Gina (046-114-014): entrar → ver deuda → reportar pago → aprobación → comprobante → correo y campana.

### C · Después del lanzamiento

- Deudas por consumo de agua, luz o gas (GENERACION-DEUDAS §3.2).
- Contabilidad, caja chica, control de acceso (Fase 7 del ROADMAP de CondoManager).
- Volver el cron de activaciones a cada 5 minutos cuando se vuelva a Pro.
- Reputación de correo: DMARC con reportes (`rua`) y luego `p=quarantine`.

## Lo que NO entra en esta hoja de ruta

Los demás productos (JustiRed, agente24siete, Convertidor, DomusCRM, IoT)
siguen archivados (`CIERRE-ECOSISTEMA.md`). No se retoman sin decisión de Gina.
