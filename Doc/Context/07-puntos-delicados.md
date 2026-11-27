# Puntos delicados

Comprobados en el código de la versión 3.71.

- **Actualizar no sincroniza plantillas.** `Init::update()` está vacío; las plantillas nuevas de una versión solo llegan
  con el botón restaurar (que además sustituye líneas y variables de las incluidas). Se probó importar en `update()` y se
  retiró (`137c917`, `7ca2255`).
- **Restaurar identifica por descripción.** Cambiar el nombre de una plantilla incluida hace que se duplique al restaurar.
- **Z es una letra reservada.** Ni subcuenta ni variable pueden usarla (`Model/AsientoPredefinidoLinea.php`
  `testSubcuenta()`, `Model/AsientoPredefinidoVariable.php` `test()`).
- **Asientos descuadrados permitidos.** El generador solo avisa y guarda (`Lib/AsientoPredefinidoGenerator.php`, aviso
  `predefined-unbalanced-entry`).
- **Variable declarada pero sin uso.** Se pide igual y debe tener valor.
- **Transacción en el generador.** Si falla el guardado de una línea se borra el asiento y se hace rollback; `generate()`
  devuelve entonces un `Asiento` no guardado y el controlador lo detecta con `exists()`.
- **Tests con base de datos real.** `Test/main/AsientosPredefinidosTest.php` instala el plan contable y crea y borra
  asientos y plantillas; revisa su preparación antes de ejecutarlo en una instancia con datos (el 2026-11-06 se ajustó
  para no dejar datos, `5239e76`).
- **Requiere `vendor/`.** Sin `vendor/autoload.php`, `Init.php` falla al cargar.
- **Patrones sin resolver.** Las plantillas incluidas usan marcas como `{PERIODO}` o `{CLIENTE}` que el core no sustituye
  (ver [03](03-generacion-de-asientos.md)).

## Fallos y deudas encontrados

- `Model/AsientoPredefinidoVariable.php` (`test()`, línea 64): no comprueba que `codigo` sea una letra `A-Y`; se acepta un
  dígito o un símbolo, y la sustitución y `checkVariables()` solo contemplan letras.
- `Controller/EditAsientoPredefinido.php` (líneas 33 y 141): `$variablesPredefinidas` solo se rellena cuando carga la
  pestaña de variables, de la que depende la pestaña Generar (arreglado una vez en `a18e6e7`); además la propiedad no
  tiene docblock.
- `Controller/EditAsientoPredefinido.php` (línea 117): comentario con errata («siento»); tras un fallo del generador se
  muestra un segundo aviso genérico `record-save-error` (línea 124) además del específico.
- `Extension/Table/asientos.xml`: `asientos.idasientopre` no tiene clave foránea, así que borrar una plantilla deja el id
  en los asientos ya generados.
- `Lib/AsientoPredefinidoGenerator.php` (líneas 246 y 387): se lee `$form['var_X']` sin comprobar que exista; depende de que
  `checkVariables()` haya pasado antes.
- `Translation/es_ES.json` no define `restore`, `generated-accounting-entries` ni `file-not-found`: están en el core
  (comprobado en `Core/Translation/es_ES.json`), así que funcionan, pero el plugin depende de ellas.
- `composer.json` fija `platform.php` en 8.0 y `symfony/expression-language ^5.3`, mientras los workflows prueban hasta
  PHP 8.5 (`c6fa53c`); no consta si ^5.3 es compatible con 8.5.
- `Extension/Controller/ListAsiento.php`: sin docblock de clase ni de métodos (sí lo tienen modelos y `Lib/`).
