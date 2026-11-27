# Subcuentas y variables

Reglas de lo que se puede escribir en `codsubcuenta` / `codcontrapartida` y de las variables.

## Cómo es hoy

- Una subcuenta de plantilla admite números `0-9`, letras mayúsculas `A-Z` y el punto
  (`AsientoPredefinidoLinea::testSubcuenta()`).
- **Una sola variable por subcuenta** y **un solo punto**.
- **La `Z` no se admite en la subcuenta** (solo en el debe/haber).
- El **punto** equivale a «ceros hasta completar la longitud de la subcuenta del ejercicio» (por ejemplo `640.B`): lo
  resuelve `Subcuenta::transformCodsubcuenta()` del core, que `subcuentaReplace()` llama tras sustituir la variable.
- Una **variable** se declara en la pestaña Variables (código de una letra y mensaje). `AsientoPredefinidoVariable::test()`
  la pasa a mayúsculas y rechaza la `Z`: esa letra está reservada (ver [05](05-formulas-y-z.md)).
- En la generación, el valor de la variable se pone **tal como se escribió** en la subcuenta (para conservar ceros a la
  izquierda), en una sola pasada con `strtr`, así que el valor de una variable nunca se vuelve a sustituir.
- Las plantillas incluidas usan la variable de subcuenta para las terminaciones (por ejemplo `640.B`, `465.A`). La
  contrapartida pasa por las mismas reglas que la subcuenta.
- Si la subcuenta o la contrapartida no existen en el ejercicio del asiento, la generación se cancela con el aviso
  `subaccount-not-found`.

## `checkVariables()`

Antes de calcular, comprueba que (1) cada variable declarada tiene un valor numérico en el formulario y (2) cada letra
que aparezca en `codsubcuenta`, `debe` o `haber` de alguna línea (salvo `Z`) tiene un valor numérico; si no, avisa con
`predefined-variable-not-registered`.

## Por qué

- Una sola variable y sin `Z` desde el principio (`c565614`, 2021-09-03); el punto se añadió el 2021-09-07 (`c0b23c3`,
  `624ae86`, `77eb75c`). La comprobación de `Z` sigue también en el generador por si se quitara del modelo (`0cb23b1`).
- Las líneas guardan códigos y no ids de subcuenta para no tener una subcuenta por ejercicio (`8796e75`).

## Al cambiarlo

- Una variable declarada que no se usa en ninguna línea sigue pidiéndose y debe tener valor.
- La longitud del código de variable es 1 en la vista (`maxlength="1"`); el modelo no comprueba que sea una letra (ver
  [07](07-puntos-delicados.md)).
