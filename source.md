# Precios de supermercados y ferias en Chile, noviembre 2026: 20 comparaciones

**Chile supermarket and street-market food price comparisons, November 2026: 20 studies**

Autor: Benjamin SV (Bacán), ORCID 0009-0007-9544-6628 · Licencia: CC BY 4.0 · Versión 1.0.0 · DOI: 10.5281/zenodo.24519460
Sitio y método completo de cada estudio: https://bacan.lol/blog

## Qué es

Tablas resumen de 20 estudios de precios de alimentos y productos de hogar en Chile, hechos por [Bacán](https://bacan.lol) entre el 16 y el 21 de noviembre de 2026. Comparan las tiendas online de cuatro cadenas de supermercados (Jumbo, Santa Isabel, Unimarc y Tottus) y, en dos estudios, los precios de ferias libres y supermercados que publica ODEPA.

Preguntas que responden: qué cadena es más barata para la canasta básica, cuánto se ahorra con la marca propia, si el envase grande sale más barato, cuánto cuesta cada taza de café o cada lavado de ropa, si la comida sin sellos «ALTO EN» es más cara, y en qué región de Chile la feria es más barata, entre otras.

## Por qué existe

No encontramos un conjunto abierto que compare precios entre cadenas chilenas con productos idénticos (mismo código de barras) ni que cruce precios de supermercado con la Ley de Etiquetado. Este conjunto publica los resultados agregados para que periodistas, investigadores y estudiantes los puedan citar y reutilizar.

## Archivos

| Archivo | Contenido |
|---|---|
| `studies.csv` | Un registro por estudio: título, fecha de publicación, fecha de captura, fuente, muestra, número de tablas y URL del método |
| `data/<estudio>__t<n>.csv` | Cada tabla publicada en el estudio, una por archivo (39 tablas) |
| `all_tables_long.csv` | Las 39 tablas en formato largo, una celda por fila, para cargarlas juntas |
| `CHANGELOG.md` | Historial de versiones |

### Columnas de `studies.csv`

| Columna | Descripción |
|---|---|
| study_slug | Identificador del estudio (igual a la URL del blog) |
| title | Título del estudio |
| published | Fecha de publicación (AAAA-MM-DD) |
| last_checked | Última fecha de captura o revisión de precios usada en el estudio |
| source_name | Fuente de los precios |
| sample | Tamaño de la muestra según el estudio |
| n_tables | Tablas publicadas en este conjunto (el estudio de proteína muestra sus resultados en texto, sin tabla) |
| source_url | Página con el método completo |

### Columnas de `all_tables_long.csv`

| Columna | Descripción |
|---|---|
| study_slug | Estudio |
| table_file | Archivo de la tabla en `data/` |
| row_id | Número de fila dentro de la tabla |
| row_label | Primera columna de la fila (producto, cadena, región, etc.) |
| column | Encabezado de la columna |
| value | Valor de la celda |
| source_name, source_url, last_checked | Igual que en `studies.csv` |

### Tablas en `data/`

Cada tabla conserva los encabezados originales en español y agrega cuatro columnas: `source_name`, `source_url`, `last_checked` y `notes`.

- Montos en pesos chilenos (CLP), precio final al consumidor. Los montos simples se convirtieron a número (`$10.576` → `10576`).
- Porcentajes simples convertidos a número con punto decimal (`-5,1%` → `-5.1`).
- Las celdas que combinan varios datos («$10.576 contra $9.633 (+10%)», «Jumbo $8.490; Unimarc $8.090») se dejaron como texto, tal como se publicaron.
- «base» en la tabla de cadenas se reemplazó por 0 (Jumbo es la referencia).

## Método (resumen)

- **Supermercados:** precios de las tiendas online de Jumbo, Santa Isabel, Unimarc y Tottus, sin elegir dirección ni sucursal, registrados por el catálogo de Bacán entre el 16 y el 21 de noviembre de 2026. Precio para cualquier cliente: sin precios con tarjeta, membresías, precios de socio ni ofertas del tipo «lleva 2». Se excluyen productos agotados y publicaciones sin página.
- **Productos idénticos:** mismo código de barras (EAN) entre cadenas.
- **Canasta básica:** cantidades mensuales por persona de la Canasta Básica de Alimentos del Ministerio de Desarrollo Social y Familia (informe de abril de 2026).
- **Ferias:** Precios al Consumidor de ODEPA (archivo «Detalle de Precios Consumidor año 2026», licencia CC BY), promedios por sector agregados por región por Bacán.
- **Sellos «ALTO EN»:** calculados con la tabla nutricional de cada producto y los límites del artículo 120 bis del Reglamento Sanitario de los Alimentos; coincidieron con los sellos mostrados por la tienda en el 99,2% de 6.466 productos verificables.

Cada estudio tiene su método detallado, exclusiones y supuestos en su `source_url`.

## Limitaciones

- Son fotos de pocos días; los precios cambian seguido, sobre todo por ofertas.
- Precios online sin dirección: pueden diferir del precio en tienda o en otra comuna.
- Se compara precio, no calidad, sabor ni valor nutricional.
- Este conjunto publica tablas agregadas, no los precios por producto del catálogo.
- Lider no está incluido en las comparaciones entre cadenas.

## Datos personales

No contiene datos de personas. Todos los valores son precios públicos agregados.

## Fuentes de terceros

- ODEPA, Precios al Consumidor 2026, CC BY: https://www.odepa.gob.cl
- Ministerio de Desarrollo Social y Familia, Canasta Básica de Alimentos (abril 2026)
- Ministerio de Salud, Reglamento Sanitario de los Alimentos, art. 120 bis
- TheMealDB (recetas del estudio de comida hecha en casa)

## Actualización

Se planea una actualización mensual con nuevas capturas de precios. Ver `CHANGELOG.md`.

## Cómo citar

SV, Benjamin (2026). *Precios de supermercados y ferias en Chile, noviembre 2026: 20 comparaciones* (v1.0.0) [Conjunto de datos]. Zenodo. https://doi.org/10.5281/zenodo.24519460

Método de cada estudio: https://bacan.lol/blog

## Licencia

Creative Commons Atribución 4.0 Internacional (CC BY 4.0). Puedes copiar, adaptar y redistribuir estos datos, también con fines comerciales, citando la fuente.
