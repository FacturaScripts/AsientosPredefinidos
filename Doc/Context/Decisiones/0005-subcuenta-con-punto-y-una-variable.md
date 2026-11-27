# 0005. Subcuenta con punto y como mucho una variable

- Fecha: 2021-09-03 (reglas) y 2021-09-07 (punto)
- Commits: `c565614`, `c0b23c3`, `624ae86`, `77eb75c`
- Estado: vigente

## Contexto

Las subcuentas varían entre empresas, pero suelen compartir el principio (por ejemplo `640`) y cambiar el final.

## Decisión

La subcuenta de una línea admite `0-9`, una única variable y un único punto, que se rellena con ceros hasta la longitud
de la subcuenta del ejercicio. La validación está en `AsientoPredefinidoLinea::testSubcuenta()`.

## Consecuencias

No se puede construir una subcuenta con dos variables; hay que usar el punto para los ceros intermedios. Ver
[04](../04-subcuentas-y-variables.md).
