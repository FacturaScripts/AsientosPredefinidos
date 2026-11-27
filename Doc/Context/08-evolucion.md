# Evolución

Etapas según los 212 commits del historial, de 2021 a 2026.

| Etapa | Qué pasó |
|---|---|
| 2021-08-27 | Creación (v1.0): extensión de `ListAsiento`, tablas `asientospre` y `asientospre_lineas` con `id` estándar, sin `idsubcuenta` ni contrapartida (`0d85b9f`, `8796e75`, `edf80d1`). |
| 2021-09 (v1.5, v2) | Variables (`asientospre_variables`), pestaña Generar, validaciones de subcuenta, `Z` como descuadre, punto en la subcuenta, fórmulas con `ExpressionLanguage`, `idasientopre` en `asientos`. Se quitó `tipo` (`ebf42d2`, `c565614`, `06be14b`, `c0b23c3`, `3d02845`, `af20f5e`). |
| 2021-10 (v2.5) | Primeras plantillas CSV: cuota de autónomo, pago de cuota, nómina y pago de nómina (`2875c0e`, `b38eaa8`). |
| 2021-11 | Revisión profunda: se crea `Lib/AsientoPredefinidoGenerator.php` y se pueden combinar números y variables (`ad9e91a`). |
| 2022-2023 | Compatibilidad con FacturaScripts 2022.1; patrones de código en conceptos y contrapartida en líneas (`34a7a70`, `da1b125`); tests (`dd5d38d`); nóminas corregidas y pestaña Generar a segunda posición para que no se modifiquen líneas por error (`bdaae06`); canal (`f925986`). |
| 2024-2025 | Cambio a `Tools` (`29e922e`), redondeos (`0382107`), core 2025 (`57b2b8e`), pestaña de asientos generados y nómina para el modelo 111 (`dd141fc`, `29b4aa6`). |
| 2026-03 (v3.4) | `Where` en lugar de `DataBaseWhere`; plantillas de modelos 303, 111, 115 y 130; concepto personalizado (`26a7d1e`, `4c054a9`, `d5b981e`, `f0c352e`). |
| 2026-04 | Importar plantillas en `update()` y retirarlo; botón restaurar; más plantillas (SS, regularización de IVA, alquiler con retención) (`7ca2255`, `7141e50`, `ef3f8ad`, `f07fbf0`). |
| 2026-08 (v3.6) | 172 plantillas más desde el repositorio comunitario (`2cb5d88`); release en GitHub (`286e696`). |
| 2026-11 (v3.7, 3.71) | Revisión del generador: errores de fórmula, redondeos, `Z` que cuadra, restaurar por descripción, contrapartida 465 en nóminas para el modelo 111 (`eeb9977`, `9133bb8`, `4bd2c7d`, `80c1e0c`); tests que no dejan datos (`5239e76`); sustitución de métodos deprecados y mínimo 2026.5 (`e71b90d`). |

Partes abandonadas: la pestaña HTML de información/ayuda (hoy la ayuda es el campo `textoayuda` de la plantilla), el
modal de generar (`953c2ec`) y la importación en `update()`.
