# AsientosPredefinidos: contexto del equipo

Esta carpeta guarda **por qué el código es como es**: las decisiones que no se ven leyendo una sola clase, para que
todo el equipo y los agentes trabajen con el mismo contexto. Lee este índice y abre solo el tema o la decisión que
necesites.

Se puede dividir en tantos archivos y subcarpetas como haga falta; este índice dice qué hay en cada uno y se actualiza
en el mismo trabajo que cambia el código.

## Temas

- [`01-arquitectura.md`](01-arquitectura.md): piezas del plugin, dependencias y qué extiende del core.
- [`02-modelo-de-datos.md`](02-modelo-de-datos.md): plantilla, líneas y variables, y la columna añadida a `asientos`.
- [`03-generacion-de-asientos.md`](03-generacion-de-asientos.md): del formulario al asiento, transacción y patrones de concepto.
- [`04-subcuentas-y-variables.md`](04-subcuentas-y-variables.md): reglas de la subcuenta (punto, variables A-Y) y comprobación de variables.
- [`05-formulas-y-z.md`](05-formulas-y-z.md): fórmulas del debe y haber y la variable Z que cuadra el asiento.
- [`06-plantillas-incluidas-y-restaurar.md`](06-plantillas-incluidas-y-restaurar.md): datos de `Data/` y botón restaurar.
- [`07-puntos-delicados.md`](07-puntos-delicados.md): fragilidades y fallos conocidos.
- [`08-evolucion.md`](08-evolucion.md): etapas del plugin según el historial.

## Decisiones

- [`0001-subcuentas-por-codigo.md`](Decisiones/0001-subcuentas-por-codigo.md): las líneas guardan códigos de subcuenta, no ids.
- [`0002-formulas-con-expression-language.md`](Decisiones/0002-formulas-con-expression-language.md): debe y haber como fórmulas de texto.
- [`0003-z-cuadra-el-asiento.md`](Decisiones/0003-z-cuadra-el-asiento.md): Z reservada para el importe que cuadra.
- [`0004-restaurar-por-descripcion.md`](Decisiones/0004-restaurar-por-descripcion.md): botón restaurar en lugar de importar al actualizar.
- [`0005-subcuenta-con-punto-y-una-variable.md`](Decisiones/0005-subcuenta-con-punto-y-una-variable.md): punto y una sola variable por subcuenta.
