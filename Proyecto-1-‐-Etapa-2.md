# Video

https://drive.google.com/drive/folders/1Iev10eOoIqKWP84UluxwxNvjtUuM-_Kd?usp=sharing

# Resultados

## Descripción de los Resultados Obtenidos
              precision    recall  f1-score   support

           1       0.97      0.95      0.96       105
           3       0.96      0.97      0.97       179
           4       0.99      0.99      0.99       205

    accuracy                           0.97       489
   macro avg       0.97      0.97      0.97       489
weighted avg       0.97      0.97      0.97       489
<img width="547" height="469" alt="image" src="https://github.com/user-attachments/assets/eab910c2-c61e-418d-be3f-abaf0d5e5791" />

El modelo nuevo, al incluir nuevos prompt generados por la IA, se arroja la siguiente comparativa. La precisión de la clase 1 pasa de 96 a 97% y mantiene el recall en un 95%, lo cual indica una menor cantidad de falsos positivos en dicha clase. La precisión de la clase 3 se mantiene en 96% y recall disminuye de 98% a 97%, generando un leve aumento de falsos negativos en 3. Y por último la clase 4, 

Los resultados obtenidos confirman la solidez y consistencia del modelo, ya que el reporte de clasificación se mantuvo estable incluso tras incorporar nuevos datos al conjunto de entrenamiento.

## Muestra de la aplicación



# Trabajo en equipo

**Juan Nicolas Suarez (Líder de proyecto e ingeniero de datos):** Implementación de la API con FastAPI, configuración del reentrenamiento batch full retraining, dockerización del proyecto

**David Santiago Carrillo (Ingeniero de software responsable de desarrollar la aplicación final):** Desarrollo de la aplicación web, conexión con los endpoints y pruebas de usabilidad.

**Mauricio Martínez (Ingeniero de software responsable del diseño de la aplicación y resultados):** Diseño de la aplicación, elección del modelo de reentrenamiento a utilizar y generación de resultados.

## Distribución de tiempo y puntos

**Juan Nicolas Suarez:** 7 horas invertidas en el proyecto. 36% del trabajo. 36 puntos. 

**David Santiago Carrillo:** 6 horas invertidas en el proyecto. 32% del trabajo. 32 puntos. 

**Mauricio Martínez Urbaneja** 6 horas invertidas en el proyecto. 32% del trabajo. 32 puntos. 

## Impacto social

El desarrollo de esta herramienta tiene un impacto social significativo, ya que permite automatizar el análisis de textos relacionados con los Objetivos de Desarrollo Sostenible. Al clasificar de forma rápida y precisa opiniones, comentarios o noticias sobre pobreza, salud y educación, la aplicación facilita la identificación de problemáticas prioritarias en las comunidades colombianas.

Su uso potencial por entidades como el DNP, el UNFPA o alcaldías locales permitiría monitorear en tiempo real las percepciones ciudadanas y el progreso de los ODS, mejorando la toma de decisiones basada en evidencia. En el contexto colombiano, esta herramienta puede contribuir a reducir la brecha de información entre las regiones, promoviendo una gestión pública más ágil y sensible a las necesidades sociales.
