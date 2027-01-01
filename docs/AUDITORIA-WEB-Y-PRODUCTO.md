# Auditoría: lo que promete condomanager.vip frente al producto (1-ene-2027)

Marcas: ✅ cumple · 🟡 a medias · ❌ no existe. «Código» = lo vi en el código. «Doc» = lo dice un documento. La auditoría se cerró antes de tiempo, a pedido de la sesión principal.

## En corto
**Hoy no se puede vender sin faltar a la verdad.** Cinco cosas lo impiden:
1. La portada promete cosas que no existen, y la decisión del 31-dic fue «por ahora no» se corrige. Son: la factura electrónica del SRI, cifras inventadas (+100 condominios, 12k unidades, 99,9 %) y tres testimonios inventados.
2. Todavía no se puede cobrar de verdad. PayPhone está en modo prueba y Vercel en Hobby, que no admite uso comercial (ARQUITECTURA §2-bis y §2-ter). No consta que el cobro de la suscripción se haya probado.
3. SORSABSA cobraría el 15 % de IVA sin emitir la factura: la Fase 2 está pendiente. Además, su firma `.p12` vence el 30-ene-2027.
4. No hay términos y condiciones ni contrato, en ninguna de las dos webs. En sorsabsa.com, «Términos» y «Privacidad» llevan a «#». El registro del comité no pide aceptar nada.
5. Los planes no cambian nada dentro del producto, y los módulos no se pueden pagar: el cobro de módulos (B17) no está construido.

## 1. Promesas de la web que hoy no se cumplen
| Promesa (archivo) | Estado | Qué hacer | Prioridad |
|---|---|---|---|
| «Facturación Electrónica SRI», la pregunta frecuente «¿Es válida? Sí», y el Plan Profesional (`app/page.tsx:47, 108, 496`; `lib/suscripcion/planes.ts:15`) | ❌ El comité solo emite recibos. El motor solo factura en pruebas, y solo para SORSABSA. | Corregir la web, o terminar las Fases 2 y 3 | Alta |
| Cifras y «Más de 100 condominios confían» (`app/page.tsx:37-42, 663`) | ❌ Hay un comité, y está en prueba | Quitar | Alta |
| Tres testimonios con nombre (`app/page.tsx:77-96`) | ❌ Inventados | Quitar | Alta |
| Premium: control de caja y conciliación, mapeo contable, SRI multi-firma, soporte 24/7 (`app/page.tsx:541-546`) | ❌ Caja Chica solo existe en Demo. Contabilidad está en borrador. | Corregir la web | Alta |
| Inicial: «Hasta 50 usuarios activos» | ❌ El sistema no cuenta los usuarios ni aplica el tope (`docs/modulos.md:531`) | Construir en B17, o quitarlo | Media |
| «Control de acceso» y «coeficientes de participación» (`app/page.tsx:58`) | ❌ Control de acceso está en borrador; el coeficiente se guarda pero no se usa | Corregir la web | Media |
| Comunicados «en tiempo real» y mensajería | 🟡 No hay tiempo real, y un comunicado o un mensaje nuevo no avisa a nadie (código: no hay aviso para ninguno de los dos) | Construir el aviso, o corregir el texto | Media |
| PayPhone, con pago acreditado automáticamente | 🟡 Funciona, pero en prueba. Cada comité necesita su propia cuenta de PayPhone, y la web no lo dice. | Corregir la web | Alta |
| Multas por mora configurables | 🟡 En propiedad horizontal la regla la fija el decreto. La tasa propia para los demás (opción B) no está construida. | Construir, o corregir el texto | Baja |
| «Cifrado AES-256» de la `.p12` | 🟡 Se cifra la contraseña, no el archivo | Corregir el texto | Baja |

**Lo que sí cumple:**
- ✅ El cobro de deudas, masivo e individual, y los pagos manuales.
- ✅ Los reportes, con descarga en CSV en «Rubros por unidad».
- ✅ Cada comité ve solo lo suyo, y cada propietario ve solo lo suyo.
- ✅ El portal del residente.
- ✅ «Conectado a DomusCRM» (sorsabsa.com): el propietario publica su lote en EcoInmobiliaria.

## 2. Marketplace (catálogo leído hoy en la base)
- **Incluidos en la base:** Recaudación, Comunicados, Mensajes y Notificaciones. Mensajes figura como incluido, pero tiene precio de $0,15 por usuario: hay que corregir uno de los dos.
- **Activos:**
  - Reservas: $100 al mes por módulo o $0,15 por usuario, con prueba de 30 días.
  - Expediente: $50 por módulo o $0,50 por usuario, más $1 por GB adicional.
  - Caja Chica: $0,20 por usuario.
  - Gestión documental y Firmas: solo gratis y a pedido.
- **En borrador:** Contabilidad, RRHH y Control de acceso.
- ❌ **Ningún módulo se puede pagar.** Cuando termina la prueba, la única opción es «Pedirlo» por correo.
- ❌ **Reservas no puede cobrar un área con costo:** la base exige un módulo Facturación que no está en el catálogo.

## 3. El recorrido de venta, paso a paso
1. **Conoce el producto en la web:** 🟡 la web tiene las promesas falsas de arriba, y el manual no está publicado en ningún lado.
2. **Se registra:** ✅ con 15 días de prueba. Dos fallas (código):
   - no se aceptan términos ni la política de privacidad;
   - pide la fecha de nacimiento y la descarta sin guardarla (`app/register/page.tsx:182`, `app/api/registro-admin/route.ts:19`).
3. **Configura su comité:** ✅.
4. **Paga la suscripción:** 🟡 está construido pero no probado, y PayPhone está en modo prueba.
5. **Recibe la factura:** ❌ no sale ninguna factura. Aun así, la pantalla dice «Facturación mensual activa».
6. **Avisos, días de gracia y corte:** ✅ Hay avisos a 7, 3 y 1 días y 7 días de gracia; según los documentos se probó en agosto, no desde que se retomó el proyecto. ⚠️ El corte solo ocurre al iniciar sesión: quien ya tiene la sesión abierta sigue entrando (código: `middleware.ts` no revisa la suscripción).
7. **Renueva:** 🟡 paga a mano cada mes; no hay cobro automático.
8. **Pide soporte:** 🟡 solo por correo, y no hay un enlace de ayuda dentro del panel.
9. **Da de baja su cuenta:** ❌ el comité no puede darse de baja ni llevarse sus datos.

**Lo que necesita un vendedor:**
- La demo existe, pero no tiene propietarios de prueba y su prueba vence el 15-ene-2027.
- El manual no está a su alcance.
- Los precios son confusos: la web vende tres planes y el sistema cobra por usuario activado más módulos.
- No hay contrato.

## 4. Privacidad y términos frente a lo real
- **Quién es el responsable:** ✅ SORSABSA, con el correo de soporte. Falla: ningún comité firma el acuerdo de encargo con SORSABSA.
- **Cuánto tiempo se guardan los datos:** 🟡 el texto es general y no hay regla para un comité que deja de pagar (`docs/modulos.md` §16).
- **Cómo se elimina una cuenta:** ✅ la de una persona, con 15 días para arrepentirse. ❌ La de un comité no se puede eliminar.
- **Qué se comparte y con quién:** ✅ la política nombra a los proveedores, y la lista coincide con la arquitectura.
- **Dónde se guardan los datos:** 🟡 la política no dice en qué países.
- 🔴 **La firma `.p12` del comité (código):**
  - se guarda, con su contraseña cifrada, para una facturación que no existe (`app/api/configuracion/firma/route.ts:60-105`);
  - el nombre y la cédula del titular quedan en un campo que cualquier cuenta del comité puede leer;
  - la pantalla dice «Conectado SRI», y no hay ninguna conexión con el SRI (`configuracion/facturacion/page.tsx:497`).
  - No revisé si algún comité ya la subió.
- **Sin revisar:** los artículos de la LOPDP. Los PDF públicos de la ley no se dejaron leer.

## 5. Validaciones que faltan e incoherencias
- Registro del comité y del propietario (`registro-admin/route.ts:88`, `registro-residente/route.ts:483`): un error de la base llega en inglés a la persona. Además, la comparación con «already registered» quizá no detecte un correo repetido; hay que confirmarlo con una prueba. Si no lo detecta, las invitaciones masivas se saltarían a quien ya tiene cuenta (`procesar-activaciones-masivas/route.ts:71`).
- 21 rutas del servidor devuelven el error crudo de la base.
- Textos en inglés: «Contratado (Add-on)», «Email» y «Login:».
- El mapa del sitio (`app/sitemap.ts`) arma los enlaces de agentes con una ruta que no existe y no incluye `/register`.
- Referidos: la pantalla invita a recomendar, pero el premio nunca se acredita solo.
- sorsabsa.com/productos ofrece Agente24Siete y JustiRed, que están archivados.

## 6. Decide Gina
- Si corrige ahora la portada y la pantalla de Suscripción, o construye primero lo que prometen.
- Cuándo pasar PayPhone a producción y Vercel a Pro, antes del primer cobro real. Los dos cuestan dinero.
- El texto de los términos y del acuerdo de encargo, y la casilla para aceptarlos en el registro del comité.
- Si se quedan los tres planes, o se vende por usuario activado más módulos.
- Si se borran las firmas `.p12` de los comités hasta que exista su facturación.
- Extender la prueba del Condominio Demo, que vence el 15-ene.
- Qué productos muestra sorsabsa.com.

**Sin revisar:** cambio de plan y prorrateo, ingreso y reactivación, correo de bienvenida y manuales.
