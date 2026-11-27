Para registrar las nóminas puedes usar las plantillas **Asiento de una nómina** y **Pago nómina**, que agilizan el proceso y mantienen la contabilidad uniforme. La primera registra la nómina y la segunda, su pago.

## ⚙️ Antes de empezar

Las subcuentas que usa la plantilla tienen que existir en el ejercicio de la fecha del asiento, con la terminación que indiques: la 640, la 642, la 4751, la 465 y la 476. Si falta alguna, verás el aviso **Subcuenta ... no encontrada.** y el asiento no se crea.

Si quieres una subcuenta 465 por cada empleado, créalas antes como se explica más abajo, en **Cuentas de empleados**.

## 🧾 Generar el asiento de la nómina

1. Ve al **menú Contabilidad** → **Asientos** y abre la pestaña **Asientos predefinidos**.
2. Haz clic en la plantilla **Asiento de una nómina**.
3. Abre la pestaña **Generar** y completa los datos de la nómina. Ejemplo para una nómina de 2000 € brutos:
   - **Terminación de cuentas empleado (subcuenta 465)** (1): `0`. Es la terminación de la subcuenta 465 del trabajador, la de remuneraciones pendientes de pago. Por ejemplo, `1` usa la 465.1.
   - **Terminación de cuentas común (otras subcuentas)** (2): `0`. Es la terminación del resto de subcuentas: 640, 642, 4751 y 476.
   - **Total devengado (bruto de la nómina)** (3): `2000`.
   - **Líquido a percibir por el trabajador** (4): `1500`. Es lo que realmente cobra el trabajador.
   - **Retención IRPF** (5): `200`.
   - **Seguridad Social a cargo de la empresa** (6): `300`. Es la aportación de la empresa que figura en la nómina.
   - La **Fecha** y, si tienes más de una empresa, la **Empresa**.
4. Pulsa **Generar** (7). El asiento se crea y se guarda directamente, y se abre para que lo revises.

![Pestaña Generar de la plantilla Asiento de una nómina con los datos de una nómina de 2000 euros y el botón Generar marcados](../Assets/como-hacer-un-asiento-de-nomina/01-nomina-generar.png)

El asiento generado tiene estas líneas:

- **640** Sueldos y salarios: debe 2000, el total devengado.
- **642** Seguridad social a cargo de la empresa: debe 300.
- **4751** Hacienda pública, acreedora por retenciones practicadas: haber 200, el IRPF.
- **465** Remuneraciones pendientes de pago: haber 1500, el líquido.
- **476** Organismos de la seguridad social, acreedores: haber 600. No hace falta calcularlo: es lo que falta para cuadrar el asiento, la Seguridad Social de la empresa (300) más la del trabajador (2000 − 200 − 1500 = 300).

Las líneas del sueldo (640) y de la retención (4751) llevan como contrapartida la subcuenta 465 del trabajador. El plugin Modelo111 identifica a cada perceptor por esa contrapartida.

## 👥 Cuentas de empleados (subcuentas 465.x)

Crear una subcuenta 465 por empleado ayuda a que el modelo 111 detecte bien el número de perceptores y lo que corresponde a cada uno.

1. Ve al **menú Contabilidad** → **Cuentas contables**, abre la pestaña **Subcuentas** y pulsa **Nuevo**.
2. En **Subcuenta** (1) escribe, por ejemplo, `465.1`.
3. En **Descripción** (2) pon el nombre del empleado.
4. Elige el **Ejercicio fiscal** (3) y, en **Cuenta** (4), la 465.
5. Pulsa **Guardar**.

![Formulario de una subcuenta nueva con el código 465.1, la descripción, el ejercicio y la cuenta 465 marcados](../Assets/como-hacer-un-asiento-de-nomina/02-subcuenta-empleado.png)

⚠️ Las subcuentas pertenecen a un ejercicio: crea la subcuenta del empleado en cada ejercicio en el que vayas a generar sus nóminas.

Al generar el asiento, escribe `1` en **Terminación de cuentas empleado (subcuenta 465)** para que la plantilla use la subcuenta 465.1.

## 💶 Pagar la nómina

Para registrar el pago usa la plantilla **Pago nómina**. En su pestaña **Generar** indica:

- **Terminación de cuentas empleado (subcuenta 465)**: la misma que usaste en la nómina.
- **Terminación de cuentas banco (subcuenta 572)**: la terminación de la subcuenta del banco desde el que pagas.
- **Importe de la nómina a pagar**: el líquido a percibir.

## ⚠️ Comprobaciones y consejos

- Revisa que existan las subcuentas con la terminación que indiques: 640, 642, 4751, 465 y 476.
- Comprueba que los importes son coherentes: el líquido es el total devengado menos la retención del IRPF y la Seguridad Social del trabajador. Si los datos de la nómina no cuadran, la 476 saldrá con un importe distinto del esperado.
- Si en tu plantilla de nómina las líneas 640 y 4751 no tienen contrapartida, mira la pestaña **Líneas** de la plantilla. Si la plantilla es la incluida en el plugin, pulsa **Restaurar** en la pestaña **Asientos predefinidos** para recibir la actualizada. Las plantillas que tengan otra descripción no se modifican.

## Ver también

- [Cómo usar los asientos predefinidos](como-usar-los-asientos-predefinidos.md)
- [Cómo crear un asiento predefinido](como-crear-un-asiento-predefinido.md)
