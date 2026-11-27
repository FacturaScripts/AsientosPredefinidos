# 0001. Las líneas guardan códigos de subcuenta, no ids

- Fecha: 2021-08-27
- Commits: `8796e75`
- Estado: vigente

## Contexto

Una plantilla debe servir para cualquier ejercicio, y cada ejercicio tiene sus propias subcuentas (con su propio
`idsubcuenta`).

## Decisión

`asientospre_lineas` guarda `codsubcuenta` y `codcontrapartida` como texto y no tiene `idsubcuenta` ni claves foráneas a
subcuentas (el mensaje del commit dice que se consultó con el responsable del core). Al generar, `subcuentaReplace()`
busca la subcuenta por código en el ejercicio de la fecha.

## Consecuencias

La subcuenta puede llevar variable y punto (ver [04](../04-subcuentas-y-variables.md)). Nada impide guardar una subcuenta
que no exista: el error aparece al generar.
