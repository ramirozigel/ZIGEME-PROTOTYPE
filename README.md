# ZIGEME · prototipo

Prototipo navegable de una app de fidelización para marcas que venden en Tienda Nube y Shopify (mercado inicial: Argentina).
Es un único `index.html` sin servidor ni dependencias: abrilo en el navegador. Se ve como app de celular (en la compu, dentro de un teléfono; en el celular, a pantalla completa). Estilo visual: "billetera soleada" (amarillo, azul marino y coral, tipografía Rubik). Los datos son simulados y se guardan en el navegador (localStorage). "Supuestos → Reiniciar demo" vuelve a los datos de ejemplo.

## Cuentas demo
- Empresa: `admin@lupegroup.com.ar`, con el código que aparece en pantalla (administra TIFOX y Elite Sport)
- Cliente: DNI `30123456` / `demo1234`
- Administrador: `admin@zigeme.com.ar` / `zigeme-admin-26` (después pide el código que aparece en pantalla)
- Para probar el registro con puntos pendientes: registrate con el email `mgomez@hotmail.com`.

## Marcas de ejemplo
TIFOX, Elite Sport, Morph, TiendaVGO, Bensimon y Playmobil aparecen solo como ejemplo (con la leyenda "Marcas de ejemplo"). No están adheridas a ZIGEME y los datos son inventados. Logos de TIFOX y Morph provistos por Ramiro; el resto usa la inicial.

## Qué incluye
- **Cuenta de empresa** (entra con un código de un solo uso por email, o desde Tienda Nube) que administra varias tiendas. Alta de tienda con vinculación simulada (pantalla de autorización tipo OAuth).
- **Panel por tienda**: resumen (incluye todas las tiendas de la empresa), reglas de puntos, catálogo de canjes (cupón, envío gratis, producto), niveles con multiplicador, sorteos con mínimo de puntos, clientes y estado de vinculación. Simulación de compras.
- **Cuenta de persona**: DNI y fecha de nacimiento obligatorios (DNI de 7 u 8 números y único; mayores de 18), email, clave, consentimiento Ley 25.326 y verificación de email por código (simulado). Puntos por marca, canjes con código de cupón, sorteos, movimientos y la sección **Tiendas adheridas** (directorio de marcas con búsqueda y filtro por rubro).
- **Próximo premio**: en la página de cada marca, en Tus marcas (inicio) y en la tarjeta, una barra muestra cuánto falta para el próximo canje ("Te faltan 250 pts para $ 10.000 off"). Si ya alcanza uno, aparece "¡Ya podés canjear!" con el botón.
- **Tarjetas de descuento**: tarjeta de socio ZIGEME y una tarjeta por comercio, con saldo, nivel, descuento disponible y código QR, y botones para agregarlas a Apple Wallet o Google Wallet (simulado).
- **Origen de las compras**: las ventas online entran por la integración con Tienda Nube o Shopify ("Últimas ventas" en el panel) y suman puntos de la tienda y puntos ZIGEME (1 cada $ 1.000). Las compras cargadas a mano por el comercio suman solo puntos de la tienda.
- **Logo y color de la marca**: cada comercio sube o cambia su logo y elige el color de su tarjeta (en Tu tienda). Se ve en la tarjeta de descuento, en el inicio del cliente y en Tiendas adheridas.
- **Tiendas adheridas**: cada tienda muestra el botón para ir a su sitio y, para quien todavía no le compró, un cupón de bienvenida copiable. El comercio configura el cupón (% y código) en Puntos.
- **Apariencia**: modo automático, claro u oscuro (en Cuenta para el cliente y en Tu tienda para el comercio).
- **Cumpleaños y segmentación**: cada tienda configura puntos de regalo por cumpleaños; el panel muestra los cumpleaños del mes y segmenta clientes por edad.
- **Tarjeta de sellos**: el comercio la activa en Puntos y elige compra mínima, cantidad de sellos (2 a 20), premio y vencimiento del cupón. Cada compra que supera el mínimo (sin contar el envío) da un sello, también las cargadas a mano. Con la tarjeta llena el cliente toca "Canjear tarjeta" y se crea un cupón de uso único. La tarjeta usa el color de la marca y cada sello lleva su logo (o su inicial si todavía no subió uno). Demo: la tarjeta de Morph de Sofía está completa y la de TIFOX está 5/6.
- **Resumen del comercio**: "Tus clientes vuelven a comprar cada X" (promedio de días entre compras, en palabras), clientes más fieles y sellos entregados. En Clientes, columna "Compra" con la frecuencia de cada uno.
- **Compras de clientes con cuenta** (Resumen del comercio): del 100% de las compras, qué porcentaje es de personas con cuenta ZIGEME, este mes o desde el inicio, separando quien ya tenía cuenta de quien la creó después de comprar.
- **¿Olvidaste tu clave?** para clientes: muestra el email con el link (simulado), y al elegir la clave nueva entra directo. No revela si el dato está registrado.
- **Entrar con mi Tienda Nube** (comercio): pantalla de Tienda Nube simulada. Si la tienda ya tiene ZIGEME entra a su panel (probá `tifox.com.ar`); si no, la instala.
- **Email de verificación con la marca ZIGEME** (código en caja amarilla) y botón "Mandar otro código".
- **Panel de administrador de ZIGEME** ("Ver como administrador" o "Soy administrador de ZIGEME", con clave + código por email): Tiendas (estado de pago, suspender y reactivar, entrar como la tienda en solo lectura), Socios (Corregir datos con motivo, Mandar link para cambiar la clave), Canjes (buscar y Anular devolviendo los puntos), Arrepentimientos (Aprobar o Rechazar) y Registro de todo lo que hace el administrador. Demo: `admin@zigeme.com.ar` / `zigeme-admin-26`.
- **Producto de regalo**: en Canjes el comercio busca en su catálogo (simulado), elige un producto y define los puntos (sugerido: precio ÷ 100). El cliente lo ve con su valor; sin stock no se canjea.
- **Notificaciones al celular** (simuladas): el comercio prende, apaga y cambia el texto de cada aviso en Puntos (puntos, premio, sello, cupón por vencer, promoción nueva). El cliente las activa en el inicio o en Mi cuenta y elige qué recibe y de qué marcas; las promociones se aceptan aparte.
- **Ayuda / Soporte** (soporte@zigeme.com.ar) y **Botón de arrepentimiento**: visibles en la entrada, en Cuenta y en Tu tienda. El pedido da un código ARR de seguimiento; desde Mis cupones está "Me arrepentí" con el cupón ya cargado.

## Supuestos
1. Todo es simulado: no hay backend ni integración real.
2. Vinculación: en la versión real, instalación de la app vía OAuth de cada plataforma; el acceso queda asociado a la cuenta de empresa.
3. Compras asociadas a la persona por email o DNI. Sin cuenta, los puntos quedan pendientes y se acreditan al registrarse y verificar el email.
4. Fecha de nacimiento obligatoria y solo mayores de 18 (por los sorteos). La edad sale de la cuenta ZIGEME; clientes sin cuenta quedan sin dato. El regalo de cumpleaños se acredita una vez por año el día del cumple.
5. 1 punto cada $ 1.000 en todas las marcas (tasa única de la red, igual para puntos ZIGEME), bono de bienvenida, niveles por puntos acumulados históricos (no bajan al canjear).
6. Cada canje crea automáticamente un cupón de uso único para ese cliente en Tienda Nube o Shopify (por API). El comercio ve los cupones generados en Canjes.
7. Wallet: en la versión real, Apple Wallet requiere firmar cada tarjeta con una cuenta de desarrollador de Apple y Google usa la API de Google Wallet; el saldo se actualiza a distancia.
8. Sorteos: falta revisión legal en Argentina.
9. Puntos generales de la red: segunda etapa.

## Próximos pasos sugeridos
Backend (cuentas, tiendas, ledger de puntos), registro de la app en Tienda Nube y Shopify, webhooks de órdenes pagadas, creación de cupones por API y widget en la tienda.
