# Plantillas incluidas y botón restaurar

El plugin trae 186 plantillas para España en `Data/Codpais/ESP/` (484 líneas y 489 variables) y las puede volver a cargar.

## Cómo es hoy

**Primera instalación.** Al crear las tablas, el core carga el CSV con el mismo nombre que la tabla
(`CSVImport::importTableSQL()`, que usa `install()` del modelo) desde `Dinamic/Data/Codpais/<codpais>/`. Solo ocurre al
crear la tabla. `Init::update()` está vacío: **actualizar el plugin no añade las plantillas nuevas**.

**Botón «restaurar»** (`Extension/Controller/ListAsiento.php`):
- Aparece solo para administradores en la pestaña de plantillas, con confirmación.
- La acción `restore-predefined` exige admin, permiso de modificar y token; toma `codpais` de los ajustes
  (por defecto `ESP`) y llama a `AsientoPredefinidoRestorer::restore()`.

**`AsientoPredefinidoRestorer::restore($codpais)`**:
1. Lee los tres CSV de `Data/Codpais/<codpais>/`; si ese país no tiene carpeta usa `ESP`.
2. Todo en una transacción. Por cada plantilla del CSV la busca por **descripción**; si existe la actualiza (concepto y
   texto de ayuda) y si no la crea con el id de la secuencia de la tabla (no el del CSV).
3. Borra las líneas y variables de esa plantilla y las vuelve a crear desde el CSV. Un debe o haber vacío pasa a `'0'`.
4. Si algo falla, rollback y `record-save-error`. Si va bien, `record-updated-correctly`.
5. Las plantillas que no están en el CSV (las del usuario) no se tocan.

Los CSV de líneas y variables enlazan con la plantilla por la columna `idasientopre` = `id` del CSV de plantillas; solo
sirve para agrupar, el id real lo da la base de datos.

## Por qué

- El 2026-03-27 se añadió importar los CSV en `update()` (`137c917`, `5a66cca`); el 2026-04-22 se quitó por problemático
  (`7ca2255`) y el 2026-04-23 se creó el botón (`7141e50`).
- La primera versión del botón escribía con el id del CSV: sobrescribía plantillas que el usuario hubiera creado con esos
  ids y dejaba desfasadas las secuencias de PostgreSQL. El 2026-11-06 se cambió a identificar por descripción y guardar con
  los modelos (`4bd2c7d`). Ver [0004](Decisiones/0004-restaurar-por-descripcion.md).
- El 2026-08-19 se incorporaron 172 plantillas del repositorio comunitario `jjae6/AsientosPredefinidos`, respetando las 14
  originales y con ids propios (`2cb5d88`).

## Al cambiarlo

- Restaurar **pierde las ediciones del usuario** en las plantillas incluidas (líneas y variables se reemplazan). Si el
  usuario renombró la descripción de una plantilla incluida, restaurar crea otra.
- Si añades una plantilla a los CSV, usa una descripción única (hoy hay 186 distintas) y que `idasientopre` de líneas y
  variables coincida con su `id`.
- Los CSV tienen campos multilínea (el texto de ayuda): léelos con un parser CSV, no por líneas.
