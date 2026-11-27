# Generación de asientos

Cómo se pasa de una plantilla y un formulario a un asiento guardado.

## Cómo es hoy

1. La pestaña Generar (`View/AsientoPredefinidoGenerar.html.twig`) pide empresa (oculta si solo hay una; la
   predeterminada viene seleccionada), fecha (hoy por defecto), concepto (precargado con el de la plantilla), canal
   (opcional) y un campo numérico `var_X` por cada variable de la plantilla.
2. `EditAsientoPredefinido::generateAccountingAction()` (acción `gen-accounting`) exige permiso de modificar, token de
   formulario válido, empresa y fecha. Llama a `AsientoPredefinido::generate($form)`.
3. `AsientoPredefinidoGenerator::generate()`:
   - Avisa y devuelve un asiento vacío si la plantilla no tiene líneas (`predefined-without-lines`) o si falta algún valor
     de variable (`checkVariables()`).
   - Calcula todos los importes **antes de crear nada** (`calculateAmounts()`); si una fórmula falla, avisa
     (`invalid-formula`) y sale.
   - Abre una transacción, guarda el `Asiento` con `idasientopre`, empresa, fecha, canal y concepto, y crea cada partida.
   - Por cada línea resuelve la subcuenta (y la contrapartida si hay) en el ejercicio de la fecha. Si no existe, borra el
     asiento, deshace la transacción y devuelve el asiento sin guardar (`subaccount-not-found`).
   - Al final avisa si el asiento no cuadra (`predefined-unbalanced-entry`) pero **lo guarda igual**, con `importe` igual
     al total del debe. Hace commit.
4. El controlador comprueba `$asiento->exists()`: si existe, muestra el aviso y redirige a la ficha del asiento un
   segundo después; si no, `record-save-error`.

El `orden` de cada partida es `número de líneas - índice`, porque `Partida::getLines()` las devuelve en orden
descendente: así el asiento final conserva el orden visual de la plantilla.

## Patrones de concepto

El concepto del asiento y el de cada línea pasan por `CodePatterns::trans()` del core, usando el asiento como modelo
(`34a7a70`, 2022-07-22). El core resuelve `{FECHA}`, `{HORA}`, `{FECHAHORA}`, `{ANYO}`, `{ANYO2}`, `{DIA}`, `{EJE}`,
`{EJE2}`, `{MES}`, `{NUM}`, `{SERIE}`, `{0NUM}`, `{0SERIE}` y `{NOMBREMES}` (`Core/Lib/CodePatterns.php`). Las plantillas
incluidas usan sobre todo `{PERIODO}` y `{NOMBREMES}`; hay otros (`{PERIODO}`, `{CLIENTE}`, `{PROVEEDOR}`...) que el
core no resuelve y que, por cómo sustituye (`strtr`), quedan tal cual en el concepto: sirven de pista para que el
usuario los complete al editar el concepto en el formulario (deducción, el historial no lo dice). El patrón del mes se
añadió a las plantillas que lo necesitaban en `134bb1e`.

## Por qué

- Concepto propio por generación: la plantilla tiene `descripcion` (qué es) y `concepto` (el que lleva el asiento)
  (`32d05c1`); desde la tarea 2981 el formulario permite cambiarlo en cada generación (`d5b981e`).
- Canal: tarea 2725 (`f925986`), campo opcional del asiento.
- Transacción y salida sin crear asientos vacíos: `4bd2c7d` y `9133bb8`.
- Asiento descuadrado permitido con aviso: algunas plantillas se completan a mano después de generarlas (comentario del
  código).

## Al cambiarlo

- Los avisos son claves de traducción; las del plugin están en `Translation/es_ES.json`.
- No muevas el cálculo de importes después de crear el asiento: está antes para no dejar asientos a medias.
