# 0004. Restaurar plantillas por descripción con el botón, no al actualizar

- Fecha: 2026-04-23 (botón) y 2026-11-06 (por descripción)
- Commits: `137c917`, `7ca2255`, `7141e50`, `4bd2c7d`
- Estado: vigente

## Contexto

Había que poder entregar plantillas nuevas a instalaciones ya creadas, sin pisar las que crea el usuario.

## Decisión

`update()` dejó de importar los CSV y se creó el botón `restore-predefined`, que llama a `AsientoPredefinidoRestorer`:
busca cada plantilla por `descripcion`, la crea o actualiza con los modelos y reemplaza sus líneas y variables.

## Alternativas

Importar los CSV con `CSVImport::importFileSQL` en `Init::update()` (`137c917`, `5a66cca`): se retiró por problemático
(`7ca2255`; el mensaje no detalla el motivo). La primera versión del botón escribía con los ids del CSV y sobrescribía
plantillas del usuario (`4bd2c7d`).

## Consecuencias

El usuario decide cuándo restaurar; restaurar descarta las ediciones de líneas y variables de las plantillas incluidas.
Ver [06](../06-plantillas-incluidas-y-restaurar.md).
