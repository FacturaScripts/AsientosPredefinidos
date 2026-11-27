# Modelo de datos

Tres tablas encadenadas (plantilla, líneas, variables) y una columna añadida a `asientos`.

## Cómo es hoy

| Tabla / modelo | Campos con significado |
|---|---|
| `asientospre` / `AsientoPredefinido` | `id`, `descripcion` (nombre de la plantilla, hasta 150), `concepto` (concepto por defecto del asiento, hasta 255) y `textoayuda` (texto largo opcional). |
| `asientospre_lineas` / `AsientoPredefinidoLinea` | `idasientopre`, `codsubcuenta`, `codcontrapartida` (opcional), `concepto`, `debe`, `haber` y `orden`. FK a `asientospre` con `ON DELETE CASCADE`. |
| `asientospre_variables` / `AsientoPredefinidoVariable` | `idasientopre`, `codigo` (una letra) y `mensaje` (la pregunta que se muestra al usuario). FK en cascada y único `(idasientopre, codigo)`. |
| `asientos.idasientopre` (extensión) | Plantilla desde la que se generó el asiento; permite filtrar la lista y mostrar la pestaña «Asientos generados». |

Detalles que no se ven a simple vista:

- `debe` y `haber` son **texto** (`character varying(50)`), no números: guardan un número, una variable (`A`-`Y`), la
  letra `Z` o una fórmula. `AsientoPredefinidoLinea::clear()` los inicializa a `'0'`; vacíos en `test()` valen `'0'`.
- Las líneas guardan **códigos** de subcuenta, no `idsubcuenta`: la misma plantilla sirve para cualquier ejercicio
  (`8796e75`). No hay FK por subcuenta.
- `AsientoPredefinido::getLines()` devuelve las líneas por `orden` y `id` ascendentes; `getVariables()` las variables sin
  orden definido.
- Los modelos pasan los textos por `Tools::noHtml()` en `test()`. `AsientoPredefinidoVariable` pasa el código a
  mayúsculas y rechaza la `Z`.
- `AsientoPredefinido::url()` devuelve por defecto `ListAsiento?activetab=List`.
- La pestaña de líneas es editable en línea y ordena por `orden` (paso de 5 en la vista); las plantillas incluidas usan
  0, 5, 10... para poder insertar líneas entre medias.

## Por qué

- La contrapartida se quitó el 2021-09-02 (`5a9680b`, `aca0cd3`) y se volvió a añadir el 2022-07-22 como
  `codcontrapartida` (`da1b125`).
- `debe` y `haber` pasaron de decimal a texto para admitir fórmulas (`9d123c6`, `608133d`).
- Existió un campo `tipo` en la plantilla que se quitó (`8372c4e`).

## Al cambiarlo

- Si amplías `debe`/`haber`, revisa `Table/asientospre_lineas.xml` (límite de 50 caracteres).
- Las plantillas incluidas se identifican por `descripcion` al restaurar: no la renombres sin pensar en el efecto (ver
  [06](06-plantillas-incluidas-y-restaurar.md)).
