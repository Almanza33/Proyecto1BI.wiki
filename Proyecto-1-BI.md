
# Proyecto Uno

## Parte 1

### Canvas

Descargar el documento **Canvas** aquí:  
[Canvas](https://github.com/user-attachments/files/22307443/CanvasML.docx)


### Trabajo en equipo


| **Rol**                 | **Nombre**                | **Responsabilidades**                                        | **Algoritmo trabajado**           | **Porcentaje de contribución** |
|-------------------------|--------------------------|--------------------------------------------------------------|-----------------------------------|-------------------------------|
| **Líder de proyecto**   | David Almanza | Gestión del proyecto.                                        | Modelo de Generación de vectores Binario          | 50%                         |
| **Líder de datos**      |  Maria Alejandra Londoño           | Gestión de datos y asignación de tareas sobre datos. Presentadora de resultados a nivel corporativo.        | Modelo Random Forest                    | 50%                         |
| **Líder de analítica**  | David Almanza         | Gestión de tareas de analítica del grupo.                   | Modelo Tf-IDF          | -                       |

## Razón de los modelos:

### 1. Modelo de Vectores Binarios
Decidimos comenzar con en modelo demasiado simple. Realizaremos un modelo de Bolsa de Palabras con codificación de vectores binaria. El valor de cada columna es cada palabra en nuestro diccionario. Nuestras filas son cada uno de los textos. De esta manera, un campo $c_{i,j} = 1$, donde $i$ es la columna $i$ y j es la fila $j$, si el texto $i$ contiene la palabra $j$.

Asímismo, para minimizar aún más la complejidad del modelo, no eliminaremos de él las STOPWORDS mencionadas anteriormente. Esto como ejercicio pedagógico, pues queremos posteriormente lograr el mejor modelo a nuestro alcance. Este modelo simple nos servirá entonces para medir la mejora que se puede llegar a lograr al usar diferentes técnicas de ML.

### 2. Modelo Tf-IDF + SVD + BayesSearch + Gaussian Naive Bayes + Eliminación StopWords
En este modelo, queremos realizar un enfoque más sofisticado que en el anterior. Aplicaremos múltiples técnicas aprendidas a lo largo del semestre, con el objetivo de evaluar una mejora en los resultados. A diferencia del modelo anterior, en este realizamos un preprocesamiento con TF-IDF, en lugar de codificación binaria. Esto porque TF-IDF no captura únicamente la presencia de palabras, sino además pondera su importancia relativa al corpus de datos. Además, en este caso realizamos una eliminación de las STOPWORDS en el los datos, pues no tienen valor a la hora de realizar predicciones.

Posterior a esto, y teniendo en cuenta que el tamaño del espacio de entrada de nuestro modelo es igual al número de palabras diferentes en nuestros datos (Eliminando STOPWORDS), realizamos una reducción de la dimensionalidad con Singular Value Decomposition. Decidimos reducir la dimensionalidad porque tenemos un espacio de características muy grande y un dataset muy pequeño. Con esto esperaríamos atacar sobreajuste.

Usamos una vez más un clasificador Gaussian Naive Bayes, pero en esta ocasión realizamos una búsqueda de los mejores hiperparámetros mediante optimización Bayesiana. Evaluamos los sigiuentes hiperparámetros:
- max_features: Número máximo de features
- n_components: Dimensiones SVD
- var_smoothing: Suavizado para NB

### 3. Modelo Random Forest

Se eligió el modelo de Random Forest donde una vez vectorizados los textos, entrenamos un Random Forest Classifier, un modelo basado en el ensamble de múltiples árboles de decisión. Este enfoque es especialmente útil porque reduce el riesgo de sobreajuste al combinar la votación de muchos árboles, mejorando la capacidad de generalización. Adicionalmente, abordamos el problema de clases desbalanceadas aplicando Random Oversampling, asegurando que el modelo aprenda de manera equitativa de todas las clases. Finalmente, evaluamos el desempeño tanto en entrenamiento como en prueba mediante métricas como accuracy, reporte de clasificación y matrices de confusión, y complementamos el análisis observando las palabras más importantes según el modelo, lo cual aporta interpretabilidad al resultado.
## Sobre el Proyecto

En total el proyecto tardo unas 20 horas, dividadas entre todos.

Los principales retos que enfrentamos como equipo fueron la gestión de dependencias en Python, en particular los conflictos de versiones entre bibliotecas y la falta de compatibilidad de algunas con Python 3.13, lo que generó varios errores de importación. Otro desafío fue optimizar los parámetros del modelo sin complicar demasiado el proceso, ya que inicialmente intentamos usar librerías como skopt y ydata-profiling que no funcionaban en nuestro entorno. Para resolverlo, instalamos y reemplazamos paquetes problemáticos, corregimos importaciones faltantes (como openpyxl e imbalanced-learn) y reiniciamos el entorno para evitar inconsistencias. En este proceso utilizamos ChatGPT tanto para diagnosticar los errores y recibir alternativas compatibles, como para guiarnos en mejores prácticas de ajuste de modelos y mejorar la redacción del Canvas.

***Puntos a mejorar para la siguiente entrega del proyecto***

| **Aspecto**                 | **Descripción** |
|-----------------------------|----------------|
| **Gestión de dependencias** | Configurar un entorno virtual con Python y bibliotecas compatibles (evitando conflictos como los ocurridos con `skopt` y `ydata-profiling`) para asegurar estabilidad y reproducibilidad. |
| **Optimización del modelo** | Explorar alternativas a `GridSearchCV` como `Optuna` para la búsqueda de hiperparámetros, priorizando parámetros clave y reduciendo tiempos de cómputo. |
| **Resolución de errores**   | Documentar los problemas comunes de instalación (`openpyxl`, `imbalanced-learn`, etc.) y sus soluciones para evitar pérdida de tiempo en la ejecución. |
| **Documentación estructurada** | Mantener registros claros de avances, retos y soluciones aplicadas, incluyendo ejemplos de código y buenas prácticas. |
| **Trabajo en equipo** | Reforzar la comunicación y asignación de responsabilidades para evitar redundancias en la depuración y optimización. |
| **Automatización de pruebas** | Diseñar scripts de verificación que comprueben la instalación de dependencias y la correcta importación de librerías antes de ejecutar el pipeline. |

## Descripción de los resultados obtenidos:

La aplicación de los modelos de clasificación permitió identificar con mayor claridad las palabras más representativas asociadas a cada uno de los Objetivos de Desarrollo Sostenible (ODS). Esto significa que, a partir de las opiniones expresadas por las personas, es posible reconocer qué términos están más vinculados con cada objetivo, lo que aporta valor en la interpretación de tendencias y en la comprensión de las percepciones sociales. Por ejemplo, el modelo mostró que ciertas palabras clave como pobreza, salud, educación, etc tienen un peso mayor en la clasificación, permitiendo diferenciar con precisión los temas relacionados con fin de la pobreza, salud y bienestar y educación de calidad.

En cuanto a desempeño, los modelos presentaron resultados destacados: el Naive Bayes inicial alcanzó un 90% de acierto, el modelo mejorado con TF-IDF y reducción de dimensionalidad logró un 94%, y finalmente el Random Forest obtuvo un 95%. Para la UNFPA, contar con esta herramienta significa disponer de un sistema confiable para analizar grandes volúmenes de opiniones ciudadanas y vincularlas directamente con los ODS. Esto puede ser clave para la toma de decisiones y la evaluación de políticas públicas, al detectar qué objetivos generan mayor preocupación, cómo se expresan las comunidades frente a ellos, y dónde pueden concentrarse esfuerzos para avanzar en la Agenda 2030. Esto abre la puerta a un análisis más cercano de la realidad, donde las voces de las personas se convierten en insumos valiosos para orientar las acciones globales y locales.

Con este enfoque, la UNFPA puede no solo medir la frecuencia de menciones a ciertos ODS, sino también captar matices en las opiniones, lo que facilita priorizar intervenciones. Por ejemplo, si en un país o región las palabras más destacadas se relacionan con educación y empleo, se pueden enfocar recursos y programas hacia estos ámbitos. Asimismo, este tipo de análisis apoya la evaluación de políticas públicas, ya que permite medir el impacto de iniciativas a través de cómo cambia el discurso de las comunidades con el tiempo. En conjunto, el uso de modelos como Naive Bayes y Random Forest se convierte en un aliado para fortalecer la toma de decisiones, asegurar que las estrategias estén alineadas con las necesidades reales de las personas y avanzar de forma más efectiva hacia el cumplimiento de la Agenda 2030.

## Análisis de las palabras identificadas 

El análisis de las palabras más relevantes identificadas por los modelos permite relacionar de manera directa las opiniones de las personas con los Objetivos de Desarrollo Sostenible. Por ejemplo, términos recurrentes como “educación”, “atención”, “salud” o “aprendizaje” marcan con claridad las prioridades y preocupaciones de la ciudadanía en torno a temas sociales, económicos y ambientales. Este hallazgo otorga a la ONU la posibilidad de mapear qué ODS son más mencionados en un contexto determinado y cómo se construye el discurso ciudadano en torno a ellos, facilitando así un monitoreo más cercano de las percepciones sociales.

A partir de estos resultados, la organización puede plantear estrategias concretas como focalizar campañas de sensibilización en ODS con baja presencia en el discurso público, reforzar programas en aquellas áreas donde la población muestra mayor preocupación, o incluso diseñar intervenciones diferenciadas según región o grupo social. La utilidad de esta información radica en que transforma las opiniones de las comunidades en evidencia cuantificable, lo que permite tomar decisiones basadas en datos reales y no únicamente en proyecciones institucionales. De este modo, los modelos analíticos se convierten en un insumo clave para alinear las políticas de la Agenda 2030 con las necesidades expresadas directamente por las personas.



***El archivo con las predicciones realizadas***

[nuevos datos con label]()

***Video***

[Video]()