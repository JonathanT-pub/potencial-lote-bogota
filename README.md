# Potencial de desarrollo por lote · Bogotá

[![Potencial de desarrollo por lote · Bogotá: título de la herramienta y mapa de las UPL coloreadas por lotes por hectárea](vista-previa.png)](https://jonathant-pub.github.io/potencial-lote-bogota/)

Herramienta web que estima el potencial de vivienda de cada lote catastral de Bogotá según el Plan de Ordenamiento Territorial (Decreto 555 de 2021). La consulta se puede hacer para una UPL completa o para un área dibujada de hasta unos 60.000 lotes, que puede abarcar varias UPL.

**Abrir la herramienta:** [https://jonathant-pub.github.io/potencial-lote-bogota/](https://jonathant-pub.github.io/potencial-lote-bogota/)

## Cómo funciona

La página usa la información que publican en sus servicios geográficos la Secretaría Distrital de Planeación, la Unidad Administrativa Especial de Catastro Distrital, el Departamento Administrativo de la Defensoría del Espacio Público, la Secretaría Distrital de Ambiente, el Instituto Distrital de Gestión de Riesgos y Cambio Climático (IDIGER) y la Secretaría Distrital del Hábitat. Con esa información aplica las reglas de edificabilidad del tratamiento urbanístico de cada lote y calcula un número aproximado de unidades de vivienda. La parte del lote que cae en suelo de protección, sea de la estructura ecológica principal (rondas, cuerpos de agua, áreas protegidas) o por riesgo no mitigable, se descuenta del área útil porque no se puede urbanizar; las áreas con condición de riesgo solo se advierten, porque exigen estudios detallados antes de licenciar pero no impiden construir.

La información de Catastro, la norma de la SDP, el inventario del DADEP y el suelo de protección de la SDA y el IDIGER se descargan de sus servicios públicos de forma periódica y se guardan en este repositorio, ya medidos lote por lote (archivos `datos-UPLxx.bin`, uno por UPL, y el índice `datos-indice.json`). Así el análisis tarda segundos y el área dibujada puede llegar a unos 60.000 lotes. La vivienda en venta de la Secretaría del Hábitat se sigue consultando en vivo, porque cambia cada mes. La fecha de los datos aparece en la página y en el informe.

Todo el cálculo ocurre en el navegador de quien la usa. La página no tiene servidor propio y no guarda ni envía información a terceros; los supuestos que cada usuario ajusta y los proyectos que carga para contrastar quedan solo en su navegador.

## Alcance

Es un ejercicio académico. Los resultados son una aproximación y pueden desviarse de la realidad por la fecha de actualización de los datos públicos, por normas específicas que no están en los servicios consultados o por la interpretación de la norma que hace la herramienta. No reemplaza el estudio normativo de un lote, la consulta ante la curaduría urbana ni la licencia de construcción. Quien la use debe contrastar los resultados con proyectos reales antes de tomar decisiones.

## Fuentes de datos

- Secretaría Distrital de Planeación: norma urbana del POT (Decreto 555 de 2021) y unidades de planeamiento local.
- Catastro Distrital: lotes, construcciones, manzanas y mapa de referencia.
- Departamento Administrativo de la Defensoría del Espacio Público (DADEP): inventario de predios de uso público y fiscales del Distrito, para descartar los lotes que en realidad son espacio público.
- Secretaría Distrital de Ambiente (SDA): estructura ecológica principal y determinantes ambientales (sistema hídrico, áreas protegidas, páramos, reserva Thomas van der Hammen, ronda del río Bogotá). Si su servidor no responde, el sistema hídrico se toma del IDIGER.
- Instituto Distrital de Gestión de Riesgos y Cambio Climático (IDIGER): suelo de protección por riesgo, áreas de resiliencia climática y áreas con condición de riesgo por movimientos en masa, avenidas torrenciales e inundación. Si su servidor no responde, se usan las mismas capas del POT que publica la SDP, y el suelo de protección por riesgo se toma de las áreas de resiliencia climática de la SDA, que según el artículo 32 del Decreto 555 de 2021 son las mismas áreas. Las áreas con condición de riesgo solo generan una advertencia, así que si ninguna de las dos entidades las publica en el momento de preparar los datos, las cifras no cambian.
- Secretaría Distrital del Hábitat: proyectos de vivienda nueva con oferta disponible (Galería Inmobiliaria).

## Autor

**Jonathan Tagua**  
Ingeniero Catastral y Geodesta (UDFJC) · Magíster en Planeación Urbana y Regional (PUJ)

© 2026 Jonathan Tagua. Todos los derechos reservados. No se autoriza copiar, modificar ni redistribuir la herramienta o su código sin permiso del autor.
