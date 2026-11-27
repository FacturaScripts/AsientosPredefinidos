# Fórmulas del debe/haber y la variable Z

`debe` y `haber` de una línea son texto: un número, una variable, una fórmula o `Z`.

## Cómo es hoy

**Validación al guardar la línea** (`AsientoPredefinidoLinea::testCantidad()`):
1. Cambia la coma por punto, añade el cero a los decimales sin él (`.21` pasa a `0.21`, con
   `AsientoPredefinidoGenerator::normalizeFormula()`) y pasa a mayúsculas.
2. Solo acepta `A-Z`, `0-9`, `.`, `-`, `+`, `*`, `/` y espacios (`predefined-line-invalid-chars`).
3. Comprueba que la fórmula se puede interpretar tratando cada letra `A-Z` como variable
   (`AsientoPredefinidoGenerator::formulaError()`, usa `ExpressionLanguage::parse`): rechaza `A+`, `1.21.`, `2A`, `AB`
   (`predefined-line-invalid-formula`).

**Cálculo al generar** (`calculateAmounts()` y `cantidadReplace()`):
- Cada variable se sustituye por su valor (sin notación científica, 15 cifras significativas: `formatNumber()`). Si el
  resultado contiene `+ - * /` se evalúa con `ExpressionLanguage`; si no, se convierte a número. Cada importe se redondea
  a los decimales de la configuración (`default`, `decimals`).
- **`Z` sola en el debe o en el haber** es el importe que cuadra el asiento: se calcula al final con el resto de líneas,
  esté donde esté. En el debe vale `haber - debe` y en el haber `debe - haber` (con los acumulados en ese momento).
  Excepción: si una plantilla antigua declara `Z` como variable, se usa el valor del usuario.
- **`Z` dentro de una fórmula** (por ejemplo `Z*0.5`) es el saldo acumulado hasta esa línea (`debe - haber`).
- Los saldos acumulados se redondean en cada paso para que `Z` no arrastre errores de coma flotante.
- Si una fórmula falla al evaluarse, no se crea nada y se avisa con la fórmula y el error (`invalid-formula`).

## Por qué

- Eran números en el debe/haber y de ahí se pasó a fórmulas con variables y operaciones: «ahora ya se pueden combinar
  números y variables en debe y haber» (`ad9e91a`, 2021-11-21), con `ExpressionLanguage` desde `8a2e38d` y `be9e6a2`.
- `Z` nació como el descuadre del asiento (`06be14b`, 2021-09-05). El 2026-11-06 se reescribió: las plantillas con `Z`
  en el debe o puesta la primera generaban asientos descuadrados (`4bd2c7d`).
- Redondeos: `0382107` (2025-04-23) y `9133bb8` (2026-11-06).
- Decimales sin cero (`.21`) y campos vacíos que provocaban `TypeError`: `bcba03e`.

## Al cambiarlo

- 73 de las 484 líneas incluidas tienen `Z` sola en el debe o el haber: cualquier cambio en `calculateAmounts()` las afecta.
- Mantén iguales la validación (`formulaError`) y la evaluación: lo que pase la primera debe poder evaluarse.
