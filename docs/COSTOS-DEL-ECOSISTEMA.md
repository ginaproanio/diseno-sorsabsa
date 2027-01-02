# Costos del ecosistema y cómo se arma un precio

**Estado:** 1-ene-2027. Los precios de los proveedores se leyeron hoy en sus páginas oficiales (fuentes al
final). El consumo de CondoManager está estimado: en producción todavía no hay archivos guardados, y los
correos no se anotan por condominio. El detalle de cada módulo de CondoManager está en
`condomanager/docs/precios-y-topes.md`. Los tipos de almacenamiento y la regla de un cubo por producto
están en [`ALMACENAMIENTO-COSTOS.md`](ALMACENAMIENTO-COSTOS.md) y
[`ARQUITECTURA-ECOSISTEMA.md`](ARQUITECTURA-ECOSISTEMA.md).

Gina, 1-ene-2027:

- «por ejemplo notificaciones usa resend, pero esas notificiones deben estar limitadas a condomanager y no
  a cada condominio, pero igual cuanto consume, y no tenemos eso valorado, cuanto nos cuesta cada modulo,
  ese cuanto nos cuesta debe el admin ver, hasta para poderle aprobar al vendedor si acaso pide considerar
  un precio»
- «ahora no hay informacion que ayude a cotizar, estamos poniendo por poner, asi sea que tomemos del
  mercado, no significa que sea lo que tengamos que cobrar porque nuestros servicios de pronto o valen mas
  o valen menos pero sin tener esas cifras como establecer precios»
- «todo el sistema usa vercel, pero cuanto condomanager de todo el ecosistema, esas estadisticas no tenemos
  entonces todo esto va a el crm? en el catálogo de modulos? donde vemos el gasto de consumo del ecosistema
  por producto? entonces asi al aire es para mi muy dificil cotizar, y por eso entro en el nivel de detalle
  que establezca mínimos para que yo pueda hablar con los vendedores y establecer franja minima de cobro o
  en su defecto personalizar los valores para ajustar el presupuesto de cada condominio, ahora yo se que el
  catalogo marca un valor, pero para cada condominio si se permite cambiar los precios para ajustar el
  presupuesto del condominio y darle la oportunidad al vendedor de negociar, entonces analiza esto, estoy
  segura que no se cotiza porque otro cobre un valor y yo tenga que cobrar lo mismo»
- «si tu ves lo que cuesta, significa que si se puede hacer no se si la palabra correcta es un artefacto
  que se conecte a cada servicios resend, cloudflare, etc para saber cuanto esta costando este ecosistema y
  cuanto es por producto del ecosistema, por producto cual es el consumo y este insumo poner a
  disposiciondel superadmin?»
- «"activar por condominio" en este se modifica los precios que no seran menos que el precio base»
- «porque esos precios base son lo que se gasta, mas la utilidad que se debe tener por cada cosa, pero viene
  del artefacto de consumo del ecosistema» y «que todavia no se ha desarrollado»

## 1. La regla de precios (ya decidida) y lo que le suma el costo

**La regla es de Gina, 26-dic-2026** (`condomanager/docs/modulos.md` §15): «en el módulo puse valor para
módulo y para por usuario, estos solo como precio base para los vendedores, pero cuando voy a activar por
condominio yo debo poder modificar esos rubros según escoja: si vendí por módulo, el valor acordado no
puede ser menor a lo establecido como base en el marketplace [...] escoger si le doy gratis, si lo vendo por
módulo o por usuario con el valor negociado, y estos valores son los que mandan para el cobro al
condominio».

Cómo funciona:
- **El catálogo lo fija el superadministrador.** Su valor es el precio base, el mínimo del Marketplace.
- **El vendedor vende con ese precio base y no puede bajarse de él.**
- **El superadministrador fija las condiciones de cada condominio** en Marketplace → Por condominio:
  - gratis, si el módulo lo permite;
  - por módulo o por usuario, con el valor negociado, nunca menor que la base.
  - Ese valor es el que se cobra, y solo una nueva negociación lo cambia.
- **Así funciona hoy la pantalla.** Rechaza un valor menor con el aviso «El valor acordado no puede ser menor
  que el mínimo del Marketplace».

Lo que le suma el costo a esa regla:

| Cifra | Qué es | Quién la ve |
|---|---|---|
| **Costo** | lo que nos cuesta: su parte de los servicios fijos, su consumo y las horas de la gente | solo el superadministrador |
| **Utilidad** | lo que se debe ganar en cada plan y módulo; la fija Gina | solo el superadministrador |
| **Precio base** | el mínimo del Marketplace: **costo + utilidad** | el superadministrador y los vendedores |

- **El costo lo dará el monitor de costos (punto 4), que todavía no existe.** Mientras tanto, el costo es el
  estimado de este documento, y los precios base de hoy son provisionales.
- **El mercado no fija el precio base.** Dice cuánto paga un cliente por ese valor y sirve para ubicarlo,
  pero la base nunca debe quedar por debajo del costo más la utilidad.
- **El costo se ve junto a la base** en el catálogo y en «Por condominio». Así, al fijar las condiciones de
  un comité, se sabe cuánto deja y cuánto cuesta darle algo gratis.

**Lo que falta de la regla:**
- **El plan no está en «Por condominio»:** su precio está fijo en el código ($29, $79 y $149). Para ajustar
  el presupuesto de un condominio, hoy se mueven solo los módulos.
- **Queda una función vieja en la base (`fijar_precio_acordado`)** que fija el valor acordado sin revisar el
  mínimo. La pantalla ya no la usa y solo la puede llamar el superadministrador, pero hay que quitarla para
  que la regla tenga un solo camino.

## 2. Lo que pagamos al mes (costos fijos)

| Servicio | Para qué | Hoy | Para vender | Por qué cambiar |
|---|---|---|---|---|
| Vercel | las webs y sistemas de todos los productos | $0, plan Hobby | $20, plan Pro (trae $20 de consumo) | cobrar a clientes; ya estaba pendiente |
| Supabase | base de datos y cuentas | $0, plan gratis | $25, plan Pro (trae $10 de servidor: cubre un proyecto; cada proyecto más paga el suyo) | el gratis tiene 500 MB de base (CondoManager usa 74 MB), 1 GB de archivos, y se pausa tras una semana sin uso |
| Resend | los correos de todo el ecosistema | $0, plan gratis: 3.000 al mes y **100 al día para todos** | $20, plan Pro: 50.000 al mes, sin tope diario | un solo comunicado a un comité grande pasa de 100; Resend rechaza el resto del día |
| Railway | cobros, facturación, notificaciones, identidad y los servicios de otros productos | según su factura | Hobby $5 o Pro $20, cada uno con ese monto de consumo incluido | — |
| Cloudflare | archivos (R2), DNS y el correo de facturación | $0: todo dentro de lo gratis | $0 hasta 10 GB; después $0,0185 por GB al mes | — |
| Dominios | condomanager.vip y los demás | su factura anual ÷ 12 | igual | — |
| Firma electrónica de SORSABSA | facturar las suscripciones | unos $1,50 ($17 a $20 al año) | igual | — |

**Para vender hacen falta unos $67 al mes**, más lo que cobre Railway y los dominios.

- Railway cobra por recurso: memoria $10 por GB al mes, procesador $20 por vCPU al mes, disco $0,15 por GB
  al mes y salida $0,05 por GB.
- Correos: los de todos los productos y condominios salen de una sola cuenta de Resend. El tope es de todos,
  no de cada condominio, y por eso hay que saber cuánto gasta cada uno.
- Propuesta: cada plan trae hasta 20 correos por usuario activado al mes. Sobra para el uso normal (unos 6)
  y evita que un comité dispare el gasto de todos.

## 3. Cómo se reparte entre productos

Cada producto tiene sus propios recursos en cada proveedor:
- su proyecto en Vercel;
- sus servicios en Railway;
- su proyecto en Supabase;
- su dominio en Resend;
- su cubo en R2 (regla de un cubo y un token por producto).

Así, el gasto de cada producto sale de su uso real, no de un supuesto:
- **Lo que es de un solo producto se le carga entero.**
- **Lo compartido se reparte según el uso.** Son la identidad, los cobros, las notificaciones y la cuota fija
  de cada plan; se reparten por solicitudes, correos o GB.
- **Mientras CondoManager sea el único producto que cobra, carga casi todo.**

**Hoy no se puede**, por tres razones:
- Vercel y Resend están en planes gratis: no hay factura que repartir.
- CondoManager no anota los correos por condominio: la tabla de notificaciones no guarda el condominio.
- CondoManager solo cuenta los archivos del Expediente y de Gestión documental.

## 4. El monitor de costos (lo que pide Gina)

Sí se puede. No es un artefacto de Claude, que solo verías tú dentro de Claude: es una parte del sistema,
un **monitor de costos**, para que lo use el superadministrador.

**El nivel de detalle que pide Gina:** «yo quiero saber por ejemplo el ecosistema cuesta $67 al mes, solo
condomanager gastó $16 y solo el sector 46 consumio de los $67 apenas $3, es decir a este nivel de detalle
quiero poder llegar con el costo del ecosistema, eso solo hablando de condomanager, pero aun falta el resto
del ecosistema».

Son cuatro niveles, y cada uno suma exacto al de arriba:

| Nivel | Ejemplo de Gina | De dónde sale |
|---|---|---|
| Ecosistema | $67 al mes | las facturas de los proveedores |
| Producto | CondoManager, $16 | sus recursos propios en cada proveedor, más su parte de lo compartido (identidad, cobros, notificaciones) según su uso |
| Cliente | Sector 46, $3 | lo que consumió (correos, archivos, facturas), más su parte de lo fijo del producto |
| Módulo | el Expediente del Sector 46 | lo que consumió ese módulo |

- **Lo fijo se reparte por usuarios activados**, que es lo que más se parece al uso. Si más adelante cada
  producto anota sus solicitudes por cliente, se reparte por ellas.
- **Lo que nadie usó se ve aparte, como «capacidad sin usar».** Por ejemplo, los $20 de Vercel Pro cuando el
  consumo es de $2. Esa parte la tiene que cubrir la utilidad.
- **El resto del ecosistema va igual.** Cada producto define quién es su cliente (en CondoManager, el
  condominio) y anota su consumo por cliente; el monitor junta todo.

Lo que hace:
- **Se conecta a cada proveedor** y lee el gasto y el uso de cada producto:
  - Cloudflare: los GB y las operaciones de cada cubo;
  - Railway: el uso de cada servicio;
  - Vercel: los cargos de cada proyecto;
  - Supabase: el uso de cada proyecto.
- **Los correos los cuenta el sistema**, no Resend. Cada correo sale anotado con su producto, comité y
  módulo, y de Resend solo se lee el total para cuadrar.
- **Corre una vez al día** y guarda el consumo y el costo por producto y servicio; dentro de cada producto,
  por comité y módulo.

Qué muestra al superadministrador:
- el gasto del ecosistema en el mes;
- el gasto por producto y por servicio;
- en CondoManager, lo que consume cada comité en cada módulo;
- el costo al lado del precio base, en el catálogo y en «Por condominio».

Dónde vive:
- es un servicio chico del ecosistema en Railway, como el de notificaciones;
- su pantalla va en el superadministrador, y en el CRM cuando exista.

Qué necesita de Gina:
- una clave de cada proveedor, la más limitada que ofrezca cada uno (Cloudflare da claves de solo lectura);
- las claves las crea ella, porque son sus cuentas, y se guardan en Railway como las demás, nunca en el
  navegador.

Construirlo lleva de 3 a 5 días, más la medición del punto 7, que hace falta de todos modos.

## 5. Las horas de la gente: la cifra que falta

Los servicios cuestan poco (punto 6). Lo que más pesa es el tiempo:
- el soporte de cada comité al mes;
- la carga inicial, por ejemplo los 4.351 lotes del Sector 46. Se cobra como implementación aparte o se
  reparte en 12 meses;
- la comisión del vendedor;
- el desarrollo de lo que falta.

Ejemplo, con cifras de muestra que no están decididas: si la hora vale $10 y cada comité pide una hora de
soporte al mes, el soporte cuesta $10. Es más que todo lo que ese comité consume en servicios.

## 6. Cuánto cuesta un comité de CondoManager

**Consumo de servicios al mes (estimado).**

| Usuarios | Correos (6 por usuario) | Comprobantes de pago (al año) | Expediente lleno (200 MB por usuario) | Total |
|---|---|---|---|---|
| 2 | $0,005 | $0,001 | $0,01 | $0,02 |
| 50 | $0,12 | $0,02 | $0,19 | $0,33 |
| 500 | $1,20 | $0,17 | $1,85 | $3,22 |
| 2.027 | $4,86 | $0,68 | $7,50 | $13,04 |
| 4.000 | $9,60 | $1,33 | $14,80 | $25,73 |

Cómo se calculó:
- Correos a $0,0004 cada uno, con Resend Pro.
- Comprobantes: una foto de 1,5 MB por usuario al mes; lo guardado se paga a $0,0185 por GB.
- Subir y ver archivos cuesta centavos: 40.000 subidas son $0,18.

**Costo fijo por comité.** Son $72 al mes de servicios fijos: los $67 de arriba y los $5 de Railway.

| Comités que pagan | Fijo por comité |
|---|---|
| 3 | $24,00 |
| 10 | $7,20 |
| 30 | $2,40 |
| 100 | $0,72 |

**Ejemplo: ¿cubre el Inicial su costo?** (cifras de muestra). Un comité de 50 usuarios, con una hora de
soporte a $10 y una utilidad de 30 % sobre el costo:
- **Con 10 comités pagando**, el costo es $7,20 + $0,33 + $10 = $17,53. La base debería ser de al menos
  $22,79, y el Inicial se vende a $29: lo cubre.
- **Con solo 3 comités**, el costo sube a $34,33 y el Inicial pierde plata. Hacen falta más comités o menos
  horas de soporte.

## 7. Qué falta construir

1. **Medir.**
   - Anotar cada correo con su producto, comité y módulo.
   - Que todos los archivos cuenten.
   - Poner tope de tamaño a las fotos de unidades. Detalle en `condomanager/docs/precios-y-topes.md`.
2. **El monitor de costos** (punto 4).
3. **El costo al lado del precio base**, en el catálogo y en «Por condominio».
4. **El plan en «Por condominio»**, con la misma regla de los módulos: un valor negociado nunca menor que la
   base.
5. **Quitar la función vieja `fijar_precio_acordado`**, para que la regla del mínimo tenga un solo camino.

## 8. Decide Gina

1. Cuánto vale la hora de la gente, cuántas horas de soporte lleva un comité y la comisión del vendedor.
2. La utilidad de cada plan y módulo, que sumada al costo da su precio base.
3. Cuándo pasar a los planes pagos:
   - Resend Pro, antes de que un comité grande mande comunicados.
   - Vercel Pro y Supabase Pro, antes de cobrar al primer comité.
4. El tope de correos por usuario de cada plan.
5. Si se construye el monitor de costos, y crear sus claves.

## Fuentes (leídas el 1-ene-2027)

- [Cloudflare R2: precios](https://developers.cloudflare.com/r2/pricing/): $0,0185 por GB al mes desde el 1-ene-2027 para cuentas nuevas; las anteriores siguen a $0,015 hasta el 15-mar-2027. Subir cuesta $4,50 y ver $0,36 por millón, y la salida es gratis. Gratis al mes: 10 GB, 1 millón de subidas y 10 millones de lecturas.
- [Resend: precios](https://resend.com/pricing): gratis 3.000 al mes y 100 al día; Pro $20 por 50.000 sin tope diario; excedente $0,90 por cada 1.000.
- [Vercel: precios](https://vercel.com/pricing): Pro $20 al mes por miembro, con $20 de consumo.
- [Supabase: precios](https://supabase.com/pricing): gratis 500 MB de base, 1 GB de archivos y 50.000 usuarios al mes, con pausa tras una semana sin uso; Pro $25 con 8 GB de base, 100 GB de archivos y $10 de servidor.
- [Railway: precios](https://railway.com/pricing): Hobby $5 y Pro $20, cada uno con ese consumo incluido.
- [Precio de la firma electrónica 2026 (EasyKey)](https://easykeyec.com/blog/precio-de-la-firma-electronica-2026/).
