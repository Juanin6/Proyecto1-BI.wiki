# Video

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

# Trabajo en equipo

**Juan Nicolas Suarez (Líder de proyecto y Líder de datos):** Fue el responsable de la gestión general del proyecto, encargado de establecer fechas para las reuniones y verificar que las tareas asignadas se cumplan. Se encargo del entendimiento, limpieza y análisis de los datos, también como de la implementación del modelo de regresión logística.

**David Santiago Carrillo (Líder de Analítica):** Se ocupó de garantizar la calidad de las tareas relacionadas con la construcción de modelos, verificando métricas y comparando resultados. Fue responsable de implementar el modelo LinearSVC. Además, supervisó que la selección final del modelo cumpliera con los objetivos y requisitos del negocio.

**Mauricio Martínez (Líder de negocio):** Tuvo la responsabilidad de alinear la solución analítica con la problemática planteada, asegurando que los resultados fueran comprensibles y útiles para la organización. Implementó el modelo KNN. Además, analizó cómo los resultados podían apoyar la toma de decisiones estratégicas.

## Distribución de tiempo y puntos

**Juan Nicolas Suarez:** 9 horas invertidas en el proyecto. 40% del trabajo. 40 puntos. Limpieza y entendimiento de los datos, modelo de Regresión Logística, coordinación general y gestión del repositorio.

**David Santiago Carrillo:** 7 horas invertidas en el proyecto. 30% del trabajo. 30 puntos. Modelo LinearSVC, validación cruzada, análisis comparativo de métricas.

**Mauricio Martínez Urbaneja** 7 horas invertidas en el proyecto. 30% del trabajo. 30 puntos. Modelo KNN, interpretación de resultados desde la perspectiva de negocio, redacción de aportes estratégicos.

## Retos enfrentados

**1. Desbalance de clases:** Uno de los retos fue la distribución desigual de las opiniones en las ODS, esto ya que ocasionaba que en algunos modelos se favoreciera a la clase mayoritaria. Se utilizó SMOTE para equilibrar las clases, y mejorar las métricas de F1-macro.

**2. Selección de modelos y comparación:** La implementación de los distintos algoritmos (Regresión Logística, LinearSVC y KNN), implicó retos en definición de hiperparámetros y la interpretación de los resultados. Por ejemplo, en el KNN había sensibilidad a los parametros utilizados, por lo que se utilizó GridSearchCV, para encontrar la mejor configuración del algoritmo.

**3. Preparación y limpieza de los datos:** El preprocesamiento de los textos también representó un reto, especialmente en el manejo de stopwords. Se realizaron pruebas con diferentes técnicas como TF-IDF, y se evidenció un mejor desempeño en los modelos lineales.

**4. Interpretación de resultados para el negocio:** Otro desafío fue traducir los resultados técnicos en información comprensible y útil para el negocio. El equipo debió identificar qué palabras eran más representativas para asociar las opiniones con cada ODS, para generar recomendaciones alineadas con los objetivos del proyecto.

## Uso de ChatGPT

ChatGPT, se utilizó para la explicación de algunos conceptos técnicos como los de SMOTE, y generación de códigos como referencia para ayudar a la aplicación y optimización del modelos utilizados en el proyecto. Sin embargo, los líderes de cada área se encargaron de interpretar dichos datos y que pudieran ser manejados en el proyecto.
