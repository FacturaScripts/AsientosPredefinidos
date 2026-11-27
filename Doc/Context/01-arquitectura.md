# Arquitectura

El plugin guarda plantillas de asientos contables (cabecera, líneas y variables) y genera un asiento real a partir de una
plantilla y de los valores que escribe el usuario. Se maneja desde la pestaña «Asientos predefinidos» de `ListAsiento`
(menú contabilidad, asientos). Versión 3.71, `min_version` 2026.5 (`facturascripts.ini`).

## Cómo es hoy

| Pieza | Qué hace |
|---|---|
| `Init.php` | Carga el autoloader de `vendor/` (`symfony/expression-language`) y registra la extensión de `ListAsiento`. `update()` y `uninstall()` están vacíos. |
| `Extension/Controller/ListAsiento.php` | Añade la pestaña de plantillas, el filtro por plantilla en la lista de asientos y la acción `restore-predefined` (botón «restaurar», solo admin). |
| `Extension/Table/asientos.xml` | Añade a `asientos` la columna `idasientopre` (plantilla de origen). Sin clave foránea. |
| `Controller/EditAsientoPredefinido.php` | Ficha de la plantilla con pestañas: Generar, asientos generados, líneas y variables. Contiene la acción `gen-accounting`. |
| `Model/AsientoPredefinido*.php` | Los tres modelos (plantilla, línea, variable) y su validación. |
| `Lib/AsientoPredefinidoGenerator.php` | Calcula importes, resuelve subcuentas y crea el asiento en una transacción. |
| `Lib/AsientoPredefinidoRestorer.php` | Carga o restaura las plantillas de `Data/Codpais/<país>/`. |
| `View/AsientoPredefinidoGenerar.html.twig` | Formulario de la pestaña Generar. |
| `XMLView/` | Vistas de la lista, de la cabecera, de las líneas y de las variables. |
| `Table/` | `asientospre`, `asientospre_lineas`, `asientospre_variables`. |
| `Data/Codpais/ESP/` | 186 plantillas incluidas (CSV de plantillas, líneas y variables). |
| `Test/main/AsientosPredefinidosTest.php` | Tests del generador, los modelos y la restauración. |

Dependencias: ninguna de otros plugins (`facturascripts.ini` no tiene `require`). Usa del core `Asiento`, `Subcuenta`,
`CodePatterns` y la clase `Where`. Las clases propias se importan como `FacturaScripts\Dinamic\...` para que otros
plugins puedan sobrescribirlas (`2dd4a88`).

Hace falta `vendor/`: `Init.php` hace `require_once` de `vendor/autoload.php` y `.gitignore` excluye `vendor/`, así que
el paquete que se publica debe llevarlo (el workflow `.github/workflows/release.yml` crea las releases). `composer.json`
fija `platform.php` en 8.0 y `symfony/expression-language` `^5.3`.

## Por qué

- La ficha del plugin vive dentro de `ListAsiento` y no tiene lista propia: se borró `ListAsientoPredefinido.php`
  porque todo se iba a gestionar desde una pestaña de la extensión de `ListAsiento` (`9b70857`).
- Las fórmulas se evalúan con `ExpressionLanguage` de Symfony; las dependencias se piden por composer y no se sube
  `vendor/` a GitHub (`b476fc6`, `8a2e38d`, `ac21a3d`).

## Al cambiarlo

- Si cambias una clase de `Model/` o `Lib/`, recuerda que el resto del plugin las usa vía `Dinamic`.
- Ejecuta `Test/main/AsientosPredefinidosTest.php`: genera asientos reales contra la base de datos.
