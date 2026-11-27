# 0003. La Z reservada cuadra el asiento

- Fecha: 2021-09-05 (primera versión) y 2026-11-06 (rediseño)
- Commits: `06be14b`, `0cb23c3`, `4bd2c7d`
- Estado: vigente

## Contexto

Muchas plantillas necesitan un importe que sea «lo que falta» (por ejemplo, el total a pagar). Al principio `Z` era el
descuadre de lo ya procesado, así que dependía de la posición de la línea y de si estaba en el debe o el haber.

## Decisión

`Z` queda reservada (no se puede declarar como variable ni usar en subcuentas). Un debe o haber que sea solo `Z` se
calcula al final con las demás líneas, esté donde esté; dentro de una fórmula es el saldo acumulado. Se quitó la variable
`Z` declarada en las plantillas 156, 162, 165 y 176 (`4bd2c7d`).

## Consecuencias

Las plantillas pueden poner la línea con `Z` en cualquier posición. Una plantilla antigua que aún declare `Z` mantiene el
comportamiento de variable del usuario.
