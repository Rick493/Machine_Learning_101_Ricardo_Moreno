# Machine_Learning_101_Ricardo_Moreno

Objetivo: predecir el precio de alojamientos de Airbnb mediante modelos de regresión.

Pasos realizados:
1. Carga y limpieza inicial.
2. División train/test.
3. Análisis exploratorio.
4. Generación de variables.
5. Preprocesamiento con pipelines.
6. Comparación de modelos con validación cruzada.
7. Evaluación final en test.

Tecnologías:
- Python
- pandas
- matplotlib
- scikit-learn
- JupyterLab

En esta práctica se ha construido un modelo de regresión para predecir el precio de alojamientos de Airbnb.  
> El modelo que mejor resultado ha obtenido en validación cruzada ha sido Random Forest con:
>
> <img width="516" height="139" alt="imagen" src="https://github.com/user-attachments/assets/d014aa7d-18a1-41a1-91cb-a15898398ad9" />

> 
> Las variables más relevantes están relacionadas principalmente con la localización, la capacidad del alojamiento, el tipo de habitación y algunas características del anfitrion y los reviews.  
>
> El modelo que ofrece mejores resultados para predecir el precio de los alojamientos de Airbnb es Random Forest, ya que obtiene el menor error y el mayor R² tanto en validación cruzada como en test. Aunque el modelo no explica toda la variabilidad del precio, consigue un rendimiento razonable para un problema real con datos heterogéneos, valores atípicos y factores difíciles de medir.
