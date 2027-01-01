# Ingreso a CondoManager: que entren primero los dueños (1-ene-2027)

## 1. En corto
- **Primero los dueños, sin costo:** el registro abierto es solo para dueños, y la administración ve al aprobar si la cédula coincide con el dueño del lote. El familiar y el inquilino entran **solo invitados por el dueño ya aprobado**, ligados a su lote y sin ser propietarios.
- **El hueco más grave:** con **solo la cédula** de un dueño del listado se toma la ficha de ese dueño. No hace falta saber el lote: basta marcar «Mi lote no aparece». La ficha queda **aprobada sin revisión**, y el dueño real ya no puede registrarse.
- **La cédula y sus datos no prueban propiedad.** La fecha de expedición y el código dactilar prueban, como mucho, que la persona es quien dice ser. La propiedad la prueba el título: escritura, gravamen o carta predial. El código por SMS solo prueba que el celular es de esa persona.
- **webservices.ec no sirve:** su consulta de cédula devuelve solo el nombre y si la persona vive o falleció. No tiene fecha de expedición ni código dactilar. El canal oficial del Registro Civil sí existe: de $0,08 a $0,30 por consulta, con contrato.

## 2. Cómo entra hoy un familiar como dueño (leído en el código)
1. En el formulario, «¿Qué es usted del lote?» viene marcado en **«Propietario»** (`app/register/residente/page.tsx`). Quien no lo cambia queda registrado como dueño.
2. **Cédula del dueño del listado** (`app/api/registro-residente/route.ts`, camino 3, que sigue la regla R5 «autoservicio» de FLUJO-PUNTA-BLANCA.txt):
   - la ficha del dueño sigue APROBADA y pasa al correo de quien se registra;
   - el lote se compara solo si la persona eligió uno;
   - el nombre del listado se reemplaza por el que escribió la persona;
   - si la persona elige «Familiar u otro», el mensaje de error le dice «elija Propietario».
3. **La aprobación se hace sin datos para decidir** (`panel/admin/residentes/pendientes`):
   - la pantalla muestra nombre, correo y lote;
   - no muestra qué dijo ser la persona, ni su cédula, ni si esa cédula coincide con el dueño del lote;
   - el lote que se asigna al aprobar queda siempre como **propietario** (`api/residentes/aprobar`), aunque la persona se haya declarado familiar.
- **Qué ve quien entra como dueño:** la ficha, los lotes, las deudas, los pagos y los comprobantes. Con el módulo Expediente, también la escritura, el gravamen y la copia de la cédula del lote.
- **Una regla de la base no mira el estado:** alguien PENDIENTE o RECHAZADO que ya entró una vez conserva acceso a los datos del lote desde la base (sin revisar a fondo).

## 3. Padrón de Sector 46 (solo conteos)
- 2.027 dueños.
- 2.008 tienen cédula (99 %).
- 73 tienen correo (3,6 %) y 205 tienen celular móvil (10 %).
- Solo 2 tienen fecha de nacimiento.
- 4.101 de los 4.351 lotes tienen dueño, y 156 tienen copropietarios.
- En todo el sistema hay 3 cuentas de residente.
- → El cruce por cédula es posible casi siempre. Mandar un código al correo o al celular del listado solo alcanza a 1 de cada 10 dueños. La fecha de nacimiento no se puede comparar.

## 4. Opciones para la cédula
| Opción | Qué prueba | Costo | Riesgo o requisito |
|---|---|---|---|
| Dígito verificador | Que el número está bien escrito | 0 | Ya está hecho |
| Cruce con el padrón | Que la cédula es la del dueño de ese lote | 0 | No prueba que quien escribe sea esa persona |
| webservices.ec | Nombre, y si la persona vive o falleció | $0,05 | Guarda las consultas. Se contradice sobre quién es: dice ser una S.A. de Guayaquil y también una LLC de fuera del país. **No recomendado** |
| Registro Civil (oficial) | Datos contra la fuente, con huella o sin ella | $0,08 sin huella, $0,30 con huella (sin IVA) | Exige persona jurídica privada con RUC, contrato y políticas de seguridad. No dice si valida el código dactilar (sin revisar) |
| DINARP | — | — | Hoy solo atiende a instituciones públicas |
| Firma electrónica | Identidad fuerte | Al dueño le cuesta $31,05 | Hoy el sistema **no** comprueba la entidad que emitió el certificado ni si fue anulado: uno hecho en casa pasaría |
| Foto del rostro y de la cédula | Que la persona es la de la cédula | Didit $0,33; Veriff $0,80 más $49 al mes | Es un dato biométrico: hay que cambiar /privacidad, que hoy dice «No tratamos datos biométricos» |

**Qué dice la ley:**
- LOPDP art. 4: los datos biométricos incluyen «imágenes faciales o datos dactiloscópicos», y son datos sensibles.
- LOPDP art. 26: los datos sensibles piden consentimiento explícito. El art. 8 pide un consentimiento libre, específico, informado e inequívoco.
- El código dactilar sale de las huellas: pedirlo con una casilla aparte y **no guardarlo**.
- LOSNRDP art. 6: los datos personales son confidenciales y solo accede a ellos quien esté legitimado según la LOPDP.

## 5. Celular
- El código del celular va en el portero (auth-sorsabsa). Supabase tiene para el SMS un enlace igual al de correo que ya funciona.
- **Precios del SMS:**
  - Twilio a Ecuador: $0,339 por mensaje, y Verify suma $0,05;
  - Didit: $0,02 más el cargo del operador;
  - SMS.to: 0,023 (sin fecha);
  - proveedores locales: sin revisar.
- **WhatsApp** cuesta cerca de $0,0113 por código (fuente secundaria), pero exige una cuenta propia de WhatsApp Business, y **todas las de SORSABSA están bloqueadas por Meta**.
- **Sin costo:** la persona escribe por WhatsApp a la administración con el código que ve en pantalla. Es manual.

## 6. Fases
- **Fase 1 ($0, cambios en el código):**
  - el registro abierto queda solo para dueños, y «¿Qué es usted del lote?» sin opción marcada;
  - el familiar y el inquilino entran por invitación del dueño aprobado;
  - Pendientes muestra qué dijo ser la persona y si su cédula coincide con el dueño del lote;
  - no se reemplaza el nombre del listado;
  - el lote asignado al aprobar respeta lo que la persona declaró;
  - la base exige APROBADO;
  - el Expediente se abre solo después de un documento verificado (ya propuesto en gestion-documental.md §5);
  - cada cambio lleva su prueba negativa;
  - la activación por cédula pasa por Pendientes **si Gina cambia R5**.
- **Fase 2 (celular):** si se registran los 2.027 dueños, cuesta unos $47 una sola vez con un proveedor de $0,023, o unos $790 con Twilio Verify. Con 100 registros al mes, de $2 a $39 mensuales.
- **Fase 3 (solo casos dudosos, como otra cédula o herederos):** foto del rostro y de la cédula ($0,33) o Registro Civil ($0,30). Con 50 casos al mes, unos $15 a $17 mensuales.

## 7. Decide Gina
- Si sigue el «autoservicio» de R5 o la activación por cédula pasa por Pendientes.
- Si un familiar ve la deuda del lote, paga y reserva. El Expediente lo ve solo el dueño (ESTADOS-PERSONA.md).
- Qué documentos pide el comité a herederos y apoderados.
- Quién paga los SMS y las verificaciones.
- Si se contrata el servicio del Registro Civil: exige una sociedad con RUC.
- Si se acepta la foto del rostro.

## 8. Fuentes (leídas el 1-ene-2027)
- webservices.ec: /documentacion, /precios, /proteccion (13-dic-2026) y /terminos (14-dic-2026).
- gob.ec/dgrcic/tramites/verificacion-mediante-consulta-datos-web-service-demografico-demografico-mas-biometrico (31-dic-2025).
- gob.ec/dinarp/tramites/aprobacion-acceso-visualizacion-informacion-registros-publicos-traves-interoperabilidad (1-ene-2026).
- gob.ec/dgrcic/tramites/adquisicion-certificado-firma-electronica-archivo (14-ene-2025).
- derechoecuador.com/?p=51398 (22-sep-2026).
- vistazo.com, nota sobre el código dactilar (29-jul-2026).
- didit.me/pricing (1-nov-2026) y didit.me/es/solutions/countries/ecuador (23-dic-2026).
- veriff.com/pricing (sin fecha).
- twilio.com/en-us/sms/pricing/ec (nov-2026) y twilio.com/en-us/verify/pricing (dic-2026).
- useinvent.com/whatsapp-pricing/ecuador (1-ene-2027).
- supabase.com/docs/guides/auth/phone-login y supabase.com/docs/guides/auth/auth-hooks/send-sms-hook (sin fecha).
- appfolio.com/help/owner (sin fecha), solutions.smartwebs.com (8-oct-2026) y la ayuda de Vivook en intercom.help (22-oct-2026).
- La LOPDP solo está en PDF: no leída completa.

**Sin revisar:**
- los proveedores locales de SMS;
- qué campos exactos valida el servicio del Registro Civil;
- si el módulo Expediente está activo en Sector 46;
- cómo se confirma el celular en una cuenta que ya existe.
