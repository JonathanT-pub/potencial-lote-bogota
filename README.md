# Potencial de desarrollo por lote · Bogotá

[![Potencial de desarrollo por lote · Bogotá: título de la herramienta y mapa de las UPL coloreadas por lotes por hectárea](vista-previa.png)](https://jonathant-pub.github.io/potencial-lote-bogota/)

Herramienta web que estima el potencial de vivienda de cada lote catastral de Bogotá según el Plan de Ordenamiento Territorial (Decreto 555 de 2021). La consulta se puede hacer para una UPL completa o para un área dibujada de hasta unos 60.000 lotes, que puede abarcar varias UPL.

**Abrir la herramienta:** [https://jonathant-pub.github.io/potencial-lote-bogota/](https://jonathant-pub.github.io/potencial-lote-bogota/)

## Cómo funciona

La página usa la información que publican en sus servicios geográficos la Secretaría Distrital de Planeación, la Unidad Administrativa Especial de Catastro Distrital, el Departamento Administrativo de la Defensoría del Espacio Público y la Secretaría Distrital del Hábitat. Con esa información aplica las reglas de edificabilidad del tratamiento urbanístico de cada lote y calcula un número aproximado de unidades de vivienda.

La información de Catastro, la norma de la SDP y el inventario del DADEP se descargan de sus servicios públicos de forma periódica y se guardan en este repositorio, ya medidos lote por lote (archivos `datos-UPLxx.bin`, uno por UPL, y el índice `datos-indice.json`). Así el análisis tarda segundos y el área dibujada puede llegar a unos 60.000 lotes. La vivienda en venta de la Secretaría del Hábitat se sigue consultando en vivo, porque cambia cada mes. La fecha de los datos aparece en la página y en el informe.

Todo el cálculo ocurre en el navegador de quien la usa. La página no tiene servidor propio y no guarda ni envía información a terceros; los supuestos que cada usuario ajusta y los proyectos que carga para contrastar quedan solo en su navegador.

## Alcance

Es un ejercicio académico. Los resultados son una aproximación y pueden desviarse de la realidad por la fecha de actualización de los datos públicos, por normas específicas que no están en los servicios consultados o por la interpretación de la norma que hace la herramienta. No reemplaza el estudio normativo de un lote, la consulta ante la curaduría urbana ni la licencia de construcción. Quien la use debe contrastar los resultados con proyectos reales antes de tomar decisiones.

## Fuentes de datos

- Secretaría Distrital de Planeación: norma urbana del POT (Decreto 555 de 2021) y unidades de planeamiento local.
- Catastro Distrital: lotes, construcciones, manzanas y mapa de referencia.
- Departamento Administrativo de la Defensoría del Espacio Público (DADEP): inventario de predios de uso público y fiscales del Distrito, para descartar los lotes que en realidad son espacio público.
- Secretaría Distrital del Hábitat: proyectos de vivienda nueva con oferta disponible (Galería Inmobiliaria).

## Autor

**Jonathan Tagua**  
Ingeniero Catastral y Geodesta (UDFJC) · Magíster en Planeación Urbana y Regional (PUJ)

© 2026 Jonathan Tagua. Todos los derechos reservados. No se autoriza copiar, modificar ni redistribuir la herramienta o su código sin permiso del autor.
