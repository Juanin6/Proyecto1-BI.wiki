# Canvas

[CanvasML v1.2.1.pdf](https://github.com/user-attachments/files/22316675/CanvasML.v1.2.1.pdf)

# Video

 [link al video](https://youtu.be/NXvqHypy8hg)

# Resultados

## Descripción de los Resultados Obtenidos

El modelo desarrollado, basado en Regresión Logística con balanceo de clases mediante SMOTE, ha demostrado un desempeño sólido y consistente, alcanzando un **96.5%** de exactitud en prueba y métricas de precisión, recall y f1-score equilibradas entre los ODS 1, 3 y 4. Estos resultados confirman que la solución es capaz de clasificar de manera confiable opiniones ciudadanas vinculadas con los Objetivos de Desarrollo Sostenible, garantizando representatividad en todas las categorías y evitando sesgos hacia las más frecuentes. La cercanía entre el rendimiento en entrenamiento y prueba evidencia que el modelo generaliza correctamente a nuevos datos, lo cual lo convierte en una herramienta robusta para escenarios reales. 

En términos estratégicos, este desempeño permite automatizar el análisis de grandes volúmenes de información textual, reduciendo la dependencia de expertos en clasificación manual, y facilitando la integración de la voz ciudadana en los procesos de formulación y seguimiento de políticas públicas. Con ello, la organización avanza hacia un uso más eficiente de los recursos y una mayor alineación de sus acciones con los compromisos de la Agenda 2030, fortaleciendo su capacidad para impulsar políticas basadas en evidencia y orientadas a resultados.

## Palabras identificadas para relacionar ODS


| **ODS** | **Palabras clave identificadas** | **Implicaciones / Estrategias sugeridas** |
|---------|----------------------------------|-------------------------------------------|
| **ODS 1 – Fin de la pobreza** | ingreso, protección, social, hogar, pobreza | Enfocar políticas en **programas de apoyo económico y protección social**, subsidios y generación de ingresos para hogares vulnerables. |
| **ODS 3 – Salud y bienestar** | paciente, sanitario, médico, hospital, enfermedad, salud | Reforzar la **infraestructura hospitalaria**, ampliar cobertura de atención médica y fortalecer campañas de **prevención en salud pública**. |
| **ODS 4 – Educación de calidad** | docente, estudiante, profesor, escuela, educación | Priorizar inversión en **formación docente**, infraestructura escolar y programas que mejoren el acceso y la calidad educativa. |

## Distribución equilibrada de preocupaciones ciudadanas
<img width="563" height="454" alt="image" src="https://github.com/user-attachments/assets/07b4c8b5-1d8a-48d4-9433-a37e85771738" />

La gráfica evidencia que las opiniones analizadas se distribuyen de manera muy similar entre los ODS 1 (Fin de la pobreza), 3 (Salud y bienestar) y 4 (Educación de calidad). Esto indica que la ciudadanía percibe estos tres ámbitos como problemáticas igualmente relevantes. Para la organización, este hallazgo sugiere la necesidad de diseñar estrategias equilibradas que atiendan de forma paralela la reducción de la pobreza, el fortalecimiento del sistema de salud y la mejora en la calidad educativa, asegurando así una respuesta integral a las demandas sociales más recurrentes.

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
