Con el plugin AsientosPredefinidos generas asientos contables a partir de plantillas, en lugar de teclear cada subcuenta e importe. Eliges la plantilla, rellenas unos pocos datos (la fecha y los importes) y el programa crea el asiento completo.

El plugin incluye **más de 180 plantillas** listas para usar: nóminas, cuota de autónomos, facturas de compra y venta con IVA, pagos de impuestos, amortizaciones, préstamos y muchas más.

## ⚙️ Antes de empezar

Las subcuentas que usa la plantilla tienen que existir en el ejercicio de la fecha del asiento. Si falta alguna, verás el aviso **Subcuenta ... no encontrada.** y el asiento no se crea.

## 📋 Ver las plantillas

Abre el **menú Contabilidad** → **Asientos** y entra en la pestaña **Asientos predefinidos** (1). Ahí tienes todas las plantillas, con el buscador para localizar la que necesitas.

![Pestaña Asientos predefinidos del listado de asientos, con la pestaña marcada](../Assets/como-usar-los-asientos-predefinidos/01-lista-asientos-predefinidos.png)

Cada plantilla tiene un **texto de ayuda** que explica cuándo usarla y qué poner en cada campo. Lo ves en el apartado **Ayuda** de su ficha, que se abre al hacer clic en la plantilla.

![Ficha de la plantilla Cuota de autónomo con su texto de ayuda marcado](../Assets/como-usar-los-asientos-predefinidos/02-ficha-con-texto-de-ayuda.png)

## 🧾 Generar un asiento: la cuota de autónomo

1. En la pestaña **Asientos predefinidos**, haz clic en la plantilla **Cuota de autónomo**.
2. Abre la pestaña **Generar** y elige la **Fecha** (1).
3. Escribe en **Importe de la cuota de autónomo** (2) lo que pagas al mes.
4. Pulsa **Generar** (3).

![Pestaña Generar de la plantilla Cuota de autónomo con la fecha, el importe y el botón Generar marcados](../Assets/como-usar-los-asientos-predefinidos/03-cuota-autonomo-generar.png)

El campo **Terminación de cuentas (0 = predeterminada)** sirve para usar subcuentas distintas de la 6420000000 y la 4760000000. Con terminación 7 se usarían la 6420000007 y la 4760000007.

El asiento se crea y se guarda directamente, y se abre para que lo revises. En el concepto, el mes ya está puesto, y el importe aparece en las dos subcuentas.

![Asiento generado con la cuota de autónomo, con el concepto del mes y el importe en el debe y en el haber](../Assets/como-usar-los-asientos-predefinidos/04-asiento-generado.png)

En la pestaña **Generar** también puedes cambiar el **Concepto** del asiento, indicar un **Canal** (un número, opcional) y, si tienes más de una empresa, elegir la **Empresa**.

⚠️ Si el concepto de la plantilla lleva un texto entre llaves que no es uno de los patrones que se explican más abajo, como `{PERIODO}`, el programa lo deja tal cual. Escribe tú el valor en el campo **Concepto** antes de generar.

## ⚙️ Cómo funciona una plantilla

### 📝 Las líneas

En la pestaña **Líneas** ves las líneas que se generarán, con su subcuenta, descripción, importes del debe y del haber, contrapartida y orden.

![Pestaña Líneas de la plantilla Cuota de autónomo, con la subcuenta 642.A y el importe B marcados](../Assets/como-usar-los-asientos-predefinidos/05-lineas.png)

En la subcuenta (1) pone **642.A**. La **A es una variable**: su valor lo escribes en la pestaña **Generar**. El **punto** se sustituye por tantos ceros como hagan falta hasta completar la subcuenta. En el debe (2) pone **B**, otra variable.

En las **subcuentas** puedes usar números, el punto y **una sola variable**, que es una letra de la A a la Y. No puedes poner más de un punto ni usar la variable Z.

Puedes usar estos **patrones** en los conceptos, que se sustituyen al generar el asiento:

- **{FECHA}**: la fecha del asiento.
- **{HORA}**: la hora actual.
- **{FECHAHORA}**: la fecha y la hora.
- **{ANYO}**: el año de la fecha del asiento.
- **{MES}**: el mes, en número.
- **{NOMBREMES}**: el nombre del mes.
- **{DIA}**: el día.

### 🧮 Importes y fórmulas

En el **debe** y el **haber** puedes poner un importe fijo, una variable o una **fórmula** con variables, números y los operadores **+ - * /**. Por ejemplo:

- `B`: el valor de la variable B.
- `B*0.21`: el 21 % de B, por ejemplo el IVA de una base imponible.
- `B+C`: la suma de B y C.
- `B*1.21-R`: B con IVA, menos la retención R.

Los decimales se escriben con punto o con coma (`0.21` o `0,21`), y también sin el cero delante (`.21`). Las variables van siempre separadas por un operador: `2*A`, no `2A`. Si una fórmula no es válida, al guardar la línea verás un aviso con la fórmula que hay que revisar.

### ⚖️ La variable Z: cuadrar el asiento

La **Z** es una variable especial: no hace falta declararla ni rellenarla, porque vale **lo que falta para que el asiento cuadre**. Escribe `Z` sola en el debe o el haber de una línea. En esta plantilla, el alquiler de una oficina con IVA y retención, la línea del acreedor lleva `Z` en el haber (2), y el IVA se calcula con una fórmula (1).

![Líneas de la plantilla Factura alquiler oficina, con la fórmula B*0.21 y la Z marcadas](../Assets/como-usar-los-asientos-predefinidos/06-lineas-formula-z.png)

Si un asiento generado no cuadra, porque la plantilla no usa la Z y los importes no coinciden, se crea igualmente y se muestra un aviso con los totales del debe y el haber.

### 🧩 Las variables

En la pestaña **Variables** (1) están las variables que usa la plantilla, cada una con un mensaje que explica qué hay que escribir. Ese mensaje es el que ves junto a cada campo de la pestaña **Generar**.

![Pestaña Variables de la plantilla Cuota de autónomo con la lista de variables marcada](../Assets/como-usar-los-asientos-predefinidos/07-variables.png)

Los valores de las variables son números. Si una línea usa una letra que no está en esta lista, al generar verás **La variable ... no está registrada.**

### 📖 Los asientos generados

La pestaña **Asientos generados** (1) lista los asientos creados con la plantilla que estás consultando.

![Pestaña Asientos generados de la plantilla, con el asiento de la cuota de autónomo](../Assets/como-usar-los-asientos-predefinidos/08-asientos-generados.png)

## 🔄 Restaurar las plantillas

Si has modificado o borrado alguna de las plantillas incluidas, o quieres recibir las plantillas nuevas de las últimas versiones, los administradores tienen el botón **Restaurar** (1) en la pestaña **Asientos predefinidos**. El programa te pide confirmar.

![Pestaña Asientos predefinidos con el botón Restaurar marcado](../Assets/como-usar-los-asientos-predefinidos/09-boton-restaurar.png)

Al restaurar, cada plantilla incluida se identifica por su **Descripción**: si la has modificado, vuelve a su contenido original, con sus líneas y variables, y si la has borrado, se crea de nuevo. Las plantillas con otra descripción no se tocan, así que las que has creado tú se conservan. Si le cambias la descripción a una plantilla incluida, al restaurar se crea otra vez la original y conservas la tuya.

## Ver también

- [Cómo crear un asiento predefinido](como-crear-un-asiento-predefinido.md)
- [Cómo hacer un asiento de nómina](como-hacer-un-asiento-de-nomina.md)
