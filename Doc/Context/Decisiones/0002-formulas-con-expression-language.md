# 0002. Debe y haber como texto con fórmulas evaluadas por ExpressionLanguage

- Fecha: 2021-09-02 (texto) y 2021-09-06 (fórmulas)
- Commits: `9d123c6`, `608133d`, `8a2e38d`, `ad9e91a`, `eeb9977`
- Estado: vigente

## Contexto

Los importes de un asiento recurrente no son fijos: dependen de datos que el usuario conoce al generarlo.

## Decisión

`debe` y `haber` son cadenas con números, variables, `Z` y operadores `+ - * /`. Se sustituyen las variables y se evalúa
con `symfony/expression-language` (`composer.json`, `b476fc6`). La validación al guardar parsea la fórmula con las letras
`A-Z` como variables (`formulaError()`); en 2026 se añadió el aviso `invalid-formula` cuando falla al generar.

## Consecuencias

Plugin con dependencia de composer y `vendor/` obligatorio. Los importes se redondean a los decimales de la
configuración. Ver [05](../05-formulas-y-z.md).
