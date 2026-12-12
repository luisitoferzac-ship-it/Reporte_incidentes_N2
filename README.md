# Reporte de Incidentes - Segundo Nivel (N2)

Proyecto en Python desarrollado en Google Colab que automatiza la extracción, limpieza, filtrado y exportación de tickets pendientes para equipos de Segundo Nivel (N2).

## ¿Qué hace este script?
1. **Extracción de datos:** Consume registros desde una API REST (`JSONPlaceholder`) utilizando la librería `requests`.
2. **Normalización y enriquecimiento:** Renombra las columnas al contexto operativo de soporte (`Ticket`, `Ingeniero_N2`, `Falla_reportada`, `Resuelto`) y asigna descripciones reales de fallas técnicas.
3. **Clasificación de estado:** Evalúa cada ticket para etiquetarlo como `Cerrado/Resuelto` o `En Atencion - Segundo Nivel`.
4. **Filtrado y reporte automático:** Filtra únicamente los incidentes activos, despliega una vista previa en pantalla y exporta el listado completo al archivo `reporte_incidentes_N2.csv`.

## Tecnologías utilizadas
* **Python 3**
* **Pandas:** Manipulación, filtrado y exportación de datos a CSV.
* **Requests:** Consumo de APIs y manejo de respuestas HTTP.
* **Google Colab:** Entorno de desarrollo y ejecución.

## Cómo ejecutarlo
1. Abre el archivo `.ipynb`.
2. Ejecuta todas las celdas (`Entorno de ejecución > Ejecutar todas`).
3. Descarga el archivo `reporte_incidentes_N2.csv`.


