# Correo de cada condominio

> **Estado (31-dic-2026):** diseño para enero, entre las primeras prioridades
> (Gina, 31-dic). Lo marcado **Decide Gina** es política o precio; lo demás son
> hechos con fuente o decisiones técnicas.
>
> Aplica a todo el ecosistema. La salida de correo es transversal, como los
> pagos: CondoManager (cada comité) y DomusCRM (cada empresa) la usan igual.

## 1. Lo que pidió Gina (31-dic), tal cual

- «el correo debe ir con el del condominio, no con el de condomanager, porque
  voy a matar el servicio de correo, incluso puedo caer en bloqueo o listas
  negras, entonces, los correos de cada condominio deben salir por cada
  condominio con su correo configurado para esto debería haber los parametros
  para el envio de correos como imap o smtp?»
- «pero el mundo es de mas de 4000, y si tengo en otra base los correos
  entonces quiero entender cual es la solucion ideal para esto, ya que el
  cliente debe poder enviar sus correos o yo brindarle el servicio sea como
  modulo»
- «se le pide una cuenta de gmail al administrador del condominio? se usa la
  que tienen? se hace un modulo? se consume una plataforma? construimos la
  plataforma?, como no caer en spam?, como no ser bloqueados en listas negras»
- **La regla:** «la idea es que en los masivos del condominio sea la cuenta del
  condominio, no sabemos como ellos usen sus cuentas y le friegue a
  condomanager»
- Las funciones: avisos de cobro, recibos, recordatorios y comunicados
  administrativos, y WhatsApp: «esto tambien falta en comunicaciones tanto
  correo como whatsapp».

## 2. Cómo sale hoy (revisado el 31-dic)

- **Proveedor: Resend, plan gratuito.**
  - Permite 100 correos al día y 3.000 al mes; en diciembre salieron 82 (al
    31-dic), contando todo lo de la tabla de abajo.
  - Tiene verificados solo `sorsabsa.com` y `auth.sorsabsa.com` (captura de
    Gina, 31-dic). `condomanager.vip` no está registrado: nada puede salir
    como «@condomanager.vip» hasta agregarlo en Resend y poner sus registros
    DNS en Cloudflare, donde está la zona del dominio.
- **Quién manda y con qué dirección.** Comprobado el 31-dic en el registro de
  Resend, abriendo un correo de cada tipo. El nombre cambia; la dirección es
  siempre de sorsabsa:

  | Correo | Nombre que se ve | Dirección | Fuente |
  | --- | --- | --- | --- |
  | Avisos del comité al propietario (p. ej. «Tu pago fue confirmado»), confirmación del registro, invitación, aprobación o rechazo del residente | «Comité X - vía CondoManager» | `no-reply@auth.sorsabsa.com`, con «Responder a» al correo del comité (desde el 1-ene-2027, por subir) | `condomanager/lib/email/remitente.ts` y `service.ts` |
  | Orientación de la asociación al registrado sin código | «Asociación - vía CondoManager» | `no-reply@auth.sorsabsa.com`, con «Responder a» al correo de la asociación | ídem |
  | Bienvenida del administrador, avisos de la suscripción, avisos internos | «CondoManager» | `no-reply@auth.sorsabsa.com` | ídem |
  | Verificación de la cuenta y cambio de contraseña de **todos los productos** (CondoManager, DomusCRM) | el nombre del producto | `no-reply@auth.sorsabsa.com` | `auth-sorsabsa/src/app/api/auth-hook/send-email/route.ts` |
  | Aula Virtual (Moodle) | «… (vía SORSABSA Aula Virtual)» | `aula@sorsabsa.com` | configuración de Moodle |
  | Una herramienta interna de avisos | su nombre | `alertas@auth.sorsabsa.com` | fuera de estos repos |

  Antes este documento decía «Ningún código manda desde `sorsabsa.com`»: era
  falso, el Aula Virtual manda desde ahí.
- **El riesgo que vio Gina es real, y tiene dos caras:**
  - `auth.sorsabsa.com` cuelga de `sorsabsa.com`, el dominio profesional; su
    correo está en Hostinger. Si los envíos de CondoManager ponen el
    subdominio en una lista negra, el bloqueo puede arrastrar al dominio.
  - La cuenta de Resend es una sola, y por ella sale todo lo de la tabla. Si
    un comité dispara rebotes o quejas, el proveedor puede suspenderla entera:
    se caen los correos de todos los comités, el ingreso a todos los productos,
    el Aula Virtual y la herramienta interna.
- **`condomanager.vip` recibe en dos direcciones:** `soporte@`, que
  Cloudflare reenvía al correo de Gina, y `contactenos@`, con su regla creada
  el 31-dic en Cloudflare → Email Routing (lo confirmó Gina el 1-ene-2027).
  Todo lo demás se descarta (regla «Catch-all → Drop»; captura de Gina,
  31-dic). Cloudflare solo recibe: no envía.
- **`contactenos@condomanager.vip` es el correo de ventas.** Se usa en tres
  lugares:
  - el formulario de la portada, cuando eligen «Ventas»
    (`sendContactEmail` en `condomanager/lib/email/service.ts`): Resend lo
    entrega y Cloudflare lo reenvía;
  - la portada, que la muestra como correo de contacto (`condomanager/app/page.tsx`);
  - Configuración → Suscripción, en «Consulta de plan» y en el enlace para
    pedir un módulo (`CORREO_VENTAS`).

  En la captura del 31-dic todavía no tenía regla y sus correos se descartaban.
  Una dirección nueva que el sistema muestre necesita su propia regla en
  Cloudflare antes de publicarla.
- **Qué manda correo:**
  - Reglas con correo encendido por defecto (`evento_reglas`):
    - al propietario: deuda por vencer, recordatorio de mora, pago aprobado,
      pago rechazado, pago reversado, deuda anulada, tarifa revisada, reserva
      rechazada y área en mantenimiento;
    - al administrador: residente registrado, pago con deuda anulada y reserva
      solicitada;
    - a SORSABSA: comité creado.
  - Fuera de esas reglas:
    - invitación a activar la cuenta;
    - aprobación o rechazo del residente;
    - bienvenida del administrador;
    - restablecer la contraseña;
    - aviso de vencimiento de la suscripción;
    - avisos internos y formulario de contacto.
- **Los correos del comité llevan «Responder a» a su correo** (condomanager
  `193de3c`, 1-ene-2027, por subir). Antes no lo llevaban: si un propietario
  contestaba un aviso de cobro, la respuesta iba a `no-reply@` y se perdía.
  - Cubre la confirmación del registro, la invitación a activar la cuenta, la
    aprobación y el rechazo del residente, y los avisos del bus de eventos
    (pago confirmado, mora, reservas…).
  - El «Responder a» es el correo del comité: el «Email» de Configuración →
    Perfil del condominio → Contacto. La pantalla lo explica debajo del campo.
  - Con correo, el pie dice «Si respondes este correo, tu respuesta le llega a
    <comité>». Sin correo no hay «Responder a», y el pie dice «Este correo no
    recibe respuestas»: no se desvía a otra dirección, porque SORSABSA no
    contesta por el comité.
  - El aviso de cuenta eliminada responde a `soporte@condomanager.vip`, la
    dirección que el mismo correo indica (la del responsable de los datos).
  - Se decide en un solo lugar, `condomanager/lib/email/remitente.ts`. La
    prueba `npm run test:correo-del-comite` falla si un envío del comité sale
    sin su «Responder a» o deja de pedirle a la base el correo del comité.
- **La bienvenida del administrador tampoco, y pide que le respondan.** Dice
  «Si tienes alguna duda, responde a este correo» y sale sin «Responder a»
  (`sendWelcomeAdmin` en `condomanager/lib/email/service.ts`). Lo mismo los
  avisos de la suscripción por vencer y en gracia (`sendSuscripcionPorVencer`,
  `sendSuscripcionEnGracia`), que dicen «respóndenos este correo». La respuesta de
  un comité que se acaba de registrar se pierde. Visto el 31-dic, en el alta
  del Condominio Demo. Propuesta: que los correos de la plataforma respondan a
  `soporte@condomanager.vip`, que ya reenvía Cloudflare. **Decide Gina** la
  dirección.
- **Las invitaciones salen de a 20 por día.** Hay una sola corrida diaria,
  porque Vercel Hobby no permite más. Hasta hoy hay 2 invitados: no hubo
  envíos masivos a propietarios reales.
- **Comunicados no manda correo**, solo avisa en la campana.
- **WhatsApp** existe solo como enlace (`wa.me`), en tres lugares: la
  directiva, Mis unidades y el agente inmobiliario.

## 3. Hechos que deciden el diseño

| Hecho | Fuente |
| --- | --- |
| Un buzón de Google Workspace manda hasta 2.000 correos al día. Google suspende las cuentas que se pasan del límite o mandan spam | [Google](https://knowledge.workspace.google.com/admin/gmail/gmail-sending-limits-in-google-workspace) |
| Un Gmail personal manda unos 500 al día (cifra aproximada) | [guía de terceros](https://cli.nylas.com/guides/gmail-smtp-settings) |
| Hostinger Business: 1.000 al día (Starter) o 3.000 (Premium), por buzón | [Hostinger](https://www.hostinger.com/support/4625828-parameters-and-limits-of-hostinger-email/) |
| Desde otra plataforma no se puede mandar «como» una dirección de Gmail o de Yahoo. Con dominio propio sí se puede: el dueño lo verifica con registros DNS | [Propertybase](https://help.propertybase.com/hc/en-us/articles/205642587-How-to-Authenticate-your-Email-Domain), [RMS](https://support.rmscloud.com/hc/en-gb/articles/10927259520527), [OwnerRez](https://www.ownerrez.com/support/articles/email-from-reply-to-verified-sender) |
| Microsoft retira la contraseña básica para mandar por SMTP. Según su aviso del 27-ene-2026, queda apagada por defecto desde fines de 2026 y se elimina en la segunda mitad de 2027 | [Microsoft](https://techcommunity.microsoft.com/blog/Exchange/updated-exchange-online-smtp-auth-basic-authentication-deprecation-timeline/4489835) |
| Google pide una contraseña de aplicación (con la verificación en dos pasos) o una conexión OAuth. El permiso de solo enviar (`gmail.send`) es «sensible»: Google revisa la aplicación, sin auditoría pagada. Leer el buzón es «restringido» y exige una auditoría de seguridad pagada | [Google](https://developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification), [guía de terceros](https://cli.nylas.com/guides/gmail-smtp-settings) |
| Quien manda más de 5.000 correos al día a Gmail necesita tres cosas: SPF, DKIM y DMARC; baja con un clic en los comunicados (no en los avisos de cobro ni en los recibos); y quejas por debajo de 0,3 % (lo ideal es 0,1 %) | [Google](https://support.google.com/mail/answer/14229414?hl=en) |
| Las plataformas de envío cobran por número de correos, no por MB, y todas dan SMTP. Resend: gratis hasta 100 al día y 3.000 al mes; Pro desde $20 al mes por 50.000. Amazon SES: $0,10 por 1.000, más $0,12 por GB de adjuntos | [Resend](https://resend.com/docs/knowledge-base/what-is-resend-pricing), [AWS](https://aws.amazon.com/ses/pricing/) |
| WhatsApp, por la API de Meta, cobra por mensaje según el tipo y el país; Ecuador está en «resto de Latinoamérica». Las cifras de terceros no coinciden: un aviso cuesta entre $0,011 y $0,013; una promoción, entre $0,074 y $0,085. Confirmar en la tarifa oficial | [Meta](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing), [ManyChat](https://help.manychat.com/hc/en-us/articles/14281380243740), [SleekFlow](https://sleekflow.io/blog/whatsapp-business-price) |

Un aviso a los 4.351 lotes del 46 tarda unos 9 días con un Gmail personal y 3
con Google Workspace.

## 4. Cómo lo resuelven otros

Hay dos modelos.

- **La plataforma manda por su cuenta.** Lo hacen OwnerRez, RMS y
  Propertybase, y es el modelo del texto que citó Gina («infraestructura de
  correo incluida […] sin que tengas que configurar un servidor SMTP externo»).
  - El correo sale desde la dirección de la plataforma, con el nombre del
    cliente, y las respuestas van al correo del cliente.
  - El riesgo de todos los clientes queda en la cuenta de la plataforma.
    **Es lo que Gina no quiere.**
- **El cliente conecta su propia salida.** Lo hace
  [Freshdesk](https://support.freshdesk.com/en/support/solutions/articles/195170):
  cada empresa configura un servidor «solo de salida», que puede ser Gmail,
  Microsoft 365 o un servidor propio por SMTP.
  - El correo sale desde la cuenta del cliente.
  - El volumen y la reputación son del cliente.
- **Los CRM mezclan los dos**
  ([Pipedrive](https://support.pipedrive.com/en/article/campaigns-add-on-tiers)):
  el buzón propio se conecta para los correos uno a uno, y los envíos masivos
  son un complemento pagado, por número de contactos.

## 5. La solución

### 5.1 La regla (Gina, 31-dic)

**Todo lo que el comité manda a su gente sale por la cuenta del comité.** La
plataforma manda solo lo de la cuenta de cada persona y lo de SORSABSA.

| Sale por la cuenta del comité | Sale por la plataforma (Resend) |
| --- | --- |
| Avisos de cobro, recibos, recordatorios y mora | Verificación de la cuenta y restablecer la contraseña |
| Comunicados e invitaciones a activar la cuenta | Bienvenida del administrador y avisos de la suscripción |
| Aprobación o rechazo del residente, reservas, anulaciones, tarifa | Avisos del sistema al administrador y a SORSABSA, y el formulario de contacto |

- **Sin cuenta configurada, no sale correo del comité.**
  - La campana sigue funcionando.
  - El administrador ve en pantalla que falta configurar el correo.
  - Nunca se manda «de respaldo» por la plataforma: eso es justo el riesgo que
    la regla evita (`ESTANDAR-DESARROLLO.md`: «no configurado» no se vuelve
    «válido»).
- **Lo de la plataforma son pocos correos y los pide la persona**, así que casi
  no rebotan ni generan quejas. El plan gratuito de Resend alcanza por ahora.
  Puede quedarse en `auth.sorsabsa.com`; **decide Gina** si también deja
  `sorsabsa.com`.

### 5.2 Qué correo es cuál

Gina (31-dic): «el correo registrado en facturacion del condominio difiere del
correo con el que el administrador del condominio ingresa, es el que se usaria
para los mailings? o es en donde recibe las notificaciones de condomanager?»

Ninguno de los dos. Cada correo tiene un solo papel:

| Correo | Dónde se escribe | Para qué sirve |
| --- | --- | --- |
| **De ingreso del administrador** | su cuenta | Es de la persona. Recibe los avisos del sistema al administrador: residente registrado, reserva solicitada, pago con deuda anulada. Cambia cuando cambia la directiva, por eso nunca firma los masivos |
| **Cuenta de envío** (nueva) | Configuración → Correo de envío | La cuenta conectada por SMTP. Firma todo lo que el comité manda a su gente, masivo o uno a uno. Es la que se puede cambiar: si la bloquean o cae en una lista negra, el comité conecta otra |
| **Del comité** («contacto@») | Configuración → Perfil | El correo institucional. Recibe las respuestas de los propietarios («Responder a») y lo que SORSABSA le manda al comité: hoy, el aviso de vencimiento de la suscripción |
| **De facturación** | Configuración → Facturación | El oficial. Va impreso en el comprobante, como contacto del emisor; si está vacío, se imprime el del comité (`lib/facturacion/service.ts`). No firma correos |
| **Del representante legal** | Configuración → Perfil | Dato del representante. Hoy recibe el aviso de vencimiento solo si el comité no tiene correo |

- **La cuenta de envío es distinta del correo de facturación** (Gina, 31-dic:
  «yo creo que si deben tener 2 correos porque el que esta en facturacion si
  les bloquean o estan en listas negras pueden cambiar»).
  - El de facturación es el oficial: va en los comprobantes y, con el módulo
    Facturación, en la factura. No debe quemarse con los envíos masivos.
  - Si la cuenta de envío cae en una lista negra, el comité conecta otra, y
    nada de lo oficial cambia.
  - Configuración → Correo de envío no acepta el correo de facturación ni el
    del comité, que son los oficiales, y dice por qué.
  - Las respuestas van al correo del comité, así que llegan al mismo lugar
    aunque se cambie la cuenta de envío.
- El correo institucional sigue al comité, no a la persona: cuando cambia la
  directiva, el comité conserva su correo, sus respuestas y su historial.
- **Decide Gina:** a qué correo del comité llega la factura de SORSABSA por la
  suscripción, cuando exista. Se recomienda el de facturación.

### 5.3 Las preguntas de Gina, una por una

- **¿Construimos la plataforma, un servidor de correo propio?** No.
  - Un servidor nuevo no tiene reputación y tarda meses en ganarla. Mientras
    tanto, Gmail y Outlook desconfían de él y mandan sus correos a spam.
  - Cuidar esa reputación es el trabajo de tiempo completo de los proveedores.
  - Además, el VPS pelado está descartado en `ARQUITECTURA-ECOSISTEMA.md`.
- **¿IMAP o SMTP?** SMTP, como dijo Gina desde el primer mensaje. Sirve para
  mandar; IMAP es para leer el buzón y no hace falta, porque las respuestas
  llegan al buzón del comité.
- **¿Un cliente de correo dentro de CondoManager?** No: sería otro producto.
  Leer un Gmail exige permisos «restringidos», con auditoría de seguridad
  pagada.
- **¿Se le pide una cuenta de Gmail nueva al administrador?** No. Se usa la
  cuenta que el comité ya tiene. Una cuenta nueva tendría el mismo tope y
  menos confianza de Google.
- **¿Y si el comité tiene miles de propietarios?** Su buzón no alcanza. Necesita
  su propia cuenta en una plataforma de envío, con su dominio, conectada por el
  mismo SMTP (5.4).
- **¿Se consume una plataforma?** Sí, pero la del comité y a su nombre, cuando
  es grande. CondoManager usa Resend solo para lo de la plataforma.
- **¿Se hace un módulo? ¿Hay un mínimo? ¿Se vende por MB?**
  - Que el correo salga por la cuenta del comité no le cuesta nada a SORSABSA,
    así que puede ir en la base.
  - Lo que sí tiene costo puede ser módulo o servicio (**decide Gina**):
    - WhatsApp por la API oficial, con paquetes de mensajes;
    - la configuración del correo del comité hecha por SORSABSA (dominio,
      plataforma de envío y registros DNS). La cuenta queda a nombre del
      comité.
  - No hay mínimo. Las plataformas cobran por número de correos, nunca por MB;
    los MB solo cuentan en los adjuntos.

### 5.4 Qué cuenta necesita cada comité

| Tamaño | Cuenta | Tope diario |
| --- | --- | --- |
| Hasta unos cientos de propietarios | Su buzón: Gmail, Google Workspace, Hostinger u otro | entre 500 y 3.000, según el buzón |
| Miles (el 46 tiene 4.351 lotes; el 45, 7.114 unidades) | Su cuenta en una plataforma de envío (Resend, Amazon SES u otra que dé SMTP), con su dominio | el de su plan |

- **El sistema reparte cada envío según el tope del buzón.** Antes de mandar, le
  dice al administrador cuánto tarda; por ejemplo, «este aviso llega a todos en
  3 días». Los avisos de cobro se programan con esa anticipación.
- **Hoy el 45 y el 46 caben en un buzón**, porque los correos van solo a quien
  activó su cuenta, y hoy son 2. La plataforma de envío hace falta cuando haya
  cientos de cuentas activas.

### 5.5 Cómo se conecta: Configuración → Correo de envío

- **SMTP**, con servidor, puerto, usuario, contraseña, remitente (nombre y
  correo) y tope diario.
  - Sirve para Gmail (con contraseña de aplicación), Hostinger, Zoho y las
    plataformas de envío.
  - Botón «Probar»: manda un correo de prueba al administrador antes de
    guardar.
- **Microsoft (Outlook, 365):** conexión OAuth, porque la contraseña básica se
  retira.
- **Google:** primero la contraseña de aplicación por SMTP. «Conectar con
  Google» (OAuth, solo envío) viene después, cuando Google apruebe la
  aplicación.
- **Las claves van cifradas** en la bóveda de `notificaciones-sorsabsa`, como
  las de PayPhone en `pagos.comercios`. CondoManager nunca las guarda.

### 5.6 Cómo no caer en spam ni en listas negras

**Lo de la plataforma** (`auth.sorsabsa.com`):

- SPF, DKIM y DMARC en el dominio. DMARC empieza en `p=none`, con reportes, y
  pasa a `p=quarantine` (estaba en la hoja de ruta como pendiente).
- Solo correos que pide la persona: no hay masivos en ese dominio.

**Lo del comité.** La cuenta es suya, pero CondoManager la cuida:

1. **Nunca pasa el tope** del buzón. Reparte el envío en días.
2. **Listas limpias.** Lo que más hace bloquear son los rebotes y las
   «trampas»: direcciones viejas o abandonadas que las listas negras usan para
   atrapar a quien manda a bases sin depurar.
   - Un correo que rebota no se vuelve a usar: va a la lista de supresión del
     comité.
   - Quien marca «spam» no vuelve a recibir comunicados.
   - Los avisos de cobro y los comunicados van solo a quien confirmó su correo,
     al activar su cuenta.
3. **Baja con un clic en los comunicados**, como exige Gmail. Los avisos de
   cobro y los recibos no la llevan.
4. **Contenido claro.** Al pie, el nombre del comité y su dirección. Cada
   correo con versión en texto (ya la tienen), sin acortadores de enlaces ni
   adjuntos pesados.
5. **Un comité con dominio propio** recibe la guía de sus registros SPF, DKIM y
   DMARC.
6. **El administrador ve sus rebotes** y la cola de cada envío.

### 5.7 Correos que vienen de otra base

- Se cargan, pero no reciben un envío masivo de entrada.
  1. Primero va la invitación, de a poco.
  2. Los que rebotan se marcan y no se vuelven a usar.
  3. Los avisos de cobro llegan cuando la persona confirmó su correo.
- Así se evitan las trampas: una base de otro origen puede tener direcciones
  viejas, y la cuenta perjudicada sería la del comité.
- Revisar que la política de privacidad nombre este uso del correo (LOPDP).

### 5.8 WhatsApp

- **Ya, sin costo:** un botón «Enviar por WhatsApp» en el cobro y en los
  comunicados.
  - Abre el WhatsApp del administrador con el texto escrito.
  - Se manda uno por uno, desde su teléfono.
- **Automático:** solo con la API oficial de Meta. Pide un número propio por
  comité, la verificación del negocio y plantillas aprobadas, y cobra cada
  mensaje. Va como módulo, con paquetes.
- **Nunca** robots sobre WhatsApp Web: van contra las condiciones de WhatsApp,
  que bloquea el número.

### 5.9 Cómo se construye: una sola pieza

- **La salida de correo vive en `notificaciones-sorsabsa`**, como los pagos
  viven en `pagos-sorsabsa`.
  - CondoManager y DomusCRM le piden los envíos.
  - El servicio elige la cuenta: la del comité o la de la plataforma, según la
    tabla de 5.1.
  - Reemplaza el envío directo de CondoManager (`lib/email/service.ts`).
- **Una cola**, con el estado de cada correo (en cola, aceptado, rebotado) y el
  tope diario de cada cuenta. Cubre el pendiente «Avisos masivos en cola» de
  la hoja de ruta.
- **La constancia es más débil por SMTP.** Prueba que el servidor del comité
  aceptó el correo, no que llegó. Para una convocatoria a asamblea, la
  constancia de lectura queda en la campana (fecha de lectura, propuesta en
  Auditoría).

## 6. Transición

- **No apagar Resend.** Sin él no llegan la verificación de cuentas ni el cambio
  de contraseña de todo el ecosistema. Con esta regla solo le queda lo de la
  plataforma.
- **Paso 1:** la salida por SMTP en `notificaciones-sorsabsa`: bóveda, cola con
  tope, «Probar» y lista de supresión. CondoManager le pide sus envíos.
- **Paso 2:** el 45 y el 46 configuran su correo de envío. Hasta entonces, sus
  correos siguen como hoy; con 2 cuentas activas e invitaciones de a 20 por
  día, el volumen es mínimo.
- **Paso 3:** la conexión OAuth de Microsoft y de Google.
- **Paso 4:** WhatsApp, el botón primero y la API como módulo.
- **Mientras tanto, ningún envío masivo.**

## 7. Decide Gina

- Si WhatsApp por la API y la configuración del correo hecha por SORSABSA se
  ofrecen, y cómo se cobran.
- A qué correo del comité llega la factura de SORSABSA (5.2).
- Si los correos de la cuenta (verificación y contraseña) también dejan
  `sorsabsa.com`.
