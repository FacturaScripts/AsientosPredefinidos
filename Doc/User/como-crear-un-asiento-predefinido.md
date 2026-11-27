El plugin incluye más de 180 plantillas, pero puede que no encajen con tus operaciones. Si necesitas registrar algo específico o agilizar una tarea repetitiva, crea tus propias plantillas: les pones las cuentas, los importes que cambian en cada operación y, al usarlas, solo rellenas esos importes.

## ✏️ Crear la plantilla

1. Abre el **menú Contabilidad** → **Asientos** y entra en la pestaña **Asientos predefinidos** (1).
2. Pulsa **Nuevo** (2).

![Pestaña Asientos predefinidos con la pestaña y el botón Nuevo marcados](../Assets/como-crear-un-asiento-predefinido/01-nuevo.png)

3. **Descripción** (3): el nombre de la plantilla, por ejemplo «Factura alquiler oficina».
4. **Concepto** (4): el concepto que tendrá el asiento generado. Puedes usar patrones como **{NOMBREMES}** o **{ANYO}**, que se sustituyen por el mes o el año de la fecha del asiento.
5. **Ayuda** (5): opcional. Explica cuándo usar la plantilla y cómo rellenar sus campos; te servirá a ti y al resto de usuarios.
6. Pulsa **Guardar**.

![Formulario de una plantilla nueva con la descripción, el concepto y la ayuda marcados](../Assets/como-crear-un-asiento-predefinido/02-datos-asiento-predefinido.png)

## 📝 Definir las líneas

Después de guardar, se abre la ficha de la plantilla. Si más adelante quieres volver a ella, búscala en el listado y haz clic en su descripción.

![Listado de plantillas filtrado por la descripción, con la plantilla marcada](../Assets/como-crear-un-asiento-predefinido/03-seleccionar-asiento.png)

Abre la pestaña **Líneas** (1) y pulsa **Añadir** (2): aparece un formulario para la línea nueva, encima de las que ya hay. Rellénalo y pulsa **Guardar**.

![Pestaña Líneas de una plantilla con el formulario de la línea nueva, y la pestaña y el botón Añadir marcados](../Assets/como-crear-un-asiento-predefinido/04-lineas.png)

- **Subcuenta**: la subcuenta de la línea, por ejemplo `621` para arrendamientos. El punto se rellena con los ceros necesarios: `621.1` es la 6210000001. También puedes usar **una variable**, para elegir la terminación al generar el asiento: con `621.A`, si A vale 3, se usa la 6210000003.
- **Descripción**: el texto que aparecerá en la línea del asiento. Admite los mismos patrones que el concepto.
- **Debe** y **Haber**: el importe de la línea. Puede ser un número fijo, una **variable** (una letra, por ejemplo `B`) cuyo valor se pide al generar el asiento, o una **fórmula** con variables, números y los operadores + - * / (por ejemplo `B*0.21`). Si lo dejas en blanco, el importe es 0.
- **Contrapartida**: opcional. Es la subcuenta de contrapartida de la línea, y admite el punto y una variable igual que la subcuenta.
- **Orden**: el orden en que aparecen las líneas en el asiento generado, de menor a mayor.

Crea todas las líneas que necesites. Si una subcuenta o una fórmula no es válida, al guardar la línea verás un aviso que indica qué hay que corregir.

### ⚖️ La variable Z

Para no calcular el importe que cuadra el asiento, escribe `Z` sola en el debe o el haber de esa línea: vale lo que falta para que cuadre. Por ejemplo, para la factura del alquiler de la oficina con IVA y retención:

- **621.A** (arrendamientos): debe `B`.
- **472.A** (IVA soportado): debe `B*0.21`.
- **4751.A** (retenciones): haber `B*0.19`.
- **410.A** (acreedor): haber `Z`, que será la base más el IVA menos la retención.

## 🧩 Definir las variables

En la pestaña **Variables** añade cada letra que uses en las líneas, excepto la Z, con un mensaje que explique qué hay que escribir. Ese mensaje es el que verás al generar el asiento. En el ejemplo anterior declararías la **A**, la terminación de las subcuentas, y la **B** (1), la base imponible.

![Pestaña Variables de la plantilla Factura alquiler oficina, con el mensaje de la base imponible marcado](../Assets/como-crear-un-asiento-predefinido/05-variables.png)

Si una línea usa una letra que no has declarado, al generar el asiento verás **La variable ... no está registrada.** Y si intentas declarar la Z, verás que no hace falta: es el saldo pendiente del asiento.

## 💡 Usar la plantilla

Cuando necesites ese asiento:

1. Ve a **Contabilidad** → **Asientos** y entra en la pestaña **Asientos predefinidos**.
2. Haz clic en la plantilla.
3. Abre la pestaña **Generar** y rellena los datos:
   - **Empresa**, si tienes más de una.
   - **Fecha** (1), que por defecto es la de hoy.
   - **Concepto**, que viene con el de la plantilla y puedes cambiar solo para este asiento.
   - **Canal**, un número opcional para agrupar asientos.
   - Un campo por cada variable, con su mensaje: aquí la terminación (2) y la base imponible (3).
4. Pulsa **Generar** (4). El asiento se crea y se guarda directamente, y se abre para que lo revises.

![Pestaña Generar de la plantilla Factura alquiler oficina, con la fecha, las dos variables y el botón Generar marcados](../Assets/como-crear-un-asiento-predefinido/06-generar.png)

## 🛠️ Consejos

- **Importes que cambian**: si el importe es distinto en cada operación, como una factura de servicios mensual, usa una variable en el debe o el haber en lugar de un número fijo.
- **Asientos que no cuadran**: si el asiento generado no cuadra, se crea igualmente y se muestra un aviso con los totales del debe y el haber. Usar la Z en la línea que cierra el asiento lo evita.
- **Mantenimiento**: si cambian las cuentas o el concepto, edita la plantilla cuando quieras desde la pestaña **Asientos predefinidos**.

## Ver también

- [Cómo usar los asientos predefinidos](como-usar-los-asientos-predefinidos.md)
- [Cómo hacer un asiento de nómina](como-hacer-un-asiento-de-nomina.md)
