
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

En cuanto a desempeño, eesulta interesante el análisis de estos resultados, porque todos los modelos desarrollados muestran resultados bastante similares y buenos. Comenzaremos hablando de los requerimientos de negocio para definir la mejor métrica para evaluar nuestros modelos en esta sección. Como ya sabemos, el objetivo del UNFPA es el de vincular automáticamente las opiniones de la ciudadanía con ODSs. Teniendo esto en cuenta, y suponiendo que todos los ODS son igualmente importantes, a priori no podemos darle mayor importancia a ninguno de los labels/categorías a identificar. En modelos en los que se prioriza la capacidad del modelo de encontrar todos los casos positivos reales, se usa recall. Esto corresponde a detección de fraude, anomalías, etc. Casos en los que un falso negativo es mucho más grave que un falso positivo. Este caso no es exactamente así. Sin embargo, confiar únicamente en la precisión, que mide la fiabilidad de las predicciones positivas de un modelo, podría no ser bueno tampoco.

Teniendo esto en mente, decidimos usar el f1-score. Este es un valor que combina la presición y el recall medianta su media armónica. Asimismo, y teniendo en cuenta que como mencionamos antes, ninguna de las clases es más valiosa que las otras. Promediaremos el f1-score de las tres clases. Esta será la métrica (sobre conjunto test) que usaremos para comparar nuestros modelos. Consideramos que se alinea con los objetivos del stake-holder.

- Comencemos por el modelo de vectores binarios, el cual era, de lejos, el más simple. Con un $\text{f1-score}_{avg} = 0.89$, este modelo nos sorprendió. Definitivamente esperabamos resultados peores. Sobretodo teniendo en cuenta que se muestra muy competente con respecto a los otros modelos.
- El modelo "TF-IDF" (lo llamaremos así aunque el tercero también usa esta técnica) muestra resultados mejores que el anterior. Con un $\text{f1-score}_{avg} = 0.94$, este modelo tiene un desempeño bastante bueno. Era de esperarse, pues aplica múltiples técnicas diferentes de ML para mejorar su rendimiento. Asimismo, aplica un procesado a los datos que no se aplica en los otros modelos: Eliminación de stopWords. Como este es el modelo que tiene el espacio de features más pequeño, podríamos decir que es el que mejor uso de recursos computacionales (memoria) hace.
- Finalmente, el modelo de Random Forest. Este tiene un $\text{f1-score}_{avg} = 0.95$, venciendo el modelo anterior por poco. Sin embargo, con 200 árboles, este es el modelo más complejo de todos.


Habiendo dicho lo anterior, le planteamos el uso de dos diferentes modelos a la UNFPA:
- Si de resultados se trata, les recomendamos el modelo del Random Forest. Este es el modelo que mayor número de predicciones exitosas les traerá.
- Sin embargo, teniendo en cuenta que el anterior es el modelo más complejo, y que los textos son conjuntos de datos grandes y difíciles de tratar en términos de recursos computacionales (al menos bajo el método de BOW usado), por sus enormes espacios de features asociados. Pensamos que el modelo TF-IDF podría ser una buena opción. Elimina la problemática anterior, y sin embargo da resultados casi iguales. Le dejamos la decisión a la organización!

Para concluír, con todo lo anterior, la UNFPA puede no solo medir la frecuencia de menciones a ciertos ODS, sino también captar matices en las opiniones, lo que facilita priorizar intervenciones. Por ejemplo, si en un país o región las palabras más destacadas se relacionan con educación y empleo, se pueden enfocar recursos y programas hacia estos ámbitos. Asimismo, este tipo de análisis apoya la evaluación de políticas públicas, ya que permite medir el impacto de iniciativas a través de cómo cambia el discurso de las comunidades con el tiempo. En conjunto, el uso de modelos como Naive Bayes y Random Forest se convierte en un aliado para fortalecer la toma de decisiones, asegurar que las estrategias estén alineadas con las necesidades reales de las personas y avanzar de forma más efectiva hacia el cumplimiento de la Agenda 2030.

## Análisis de las palabras identificadas 

El análisis de las palabras más relevantes identificadas por los modelos permite relacionar de manera directa las opiniones de las personas con los Objetivos de Desarrollo Sostenible. Por ejemplo, términos recurrentes como “educación”, “atención”, “salud” o “aprendizaje” marcan con claridad las prioridades y preocupaciones de la ciudadanía en torno a temas sociales, económicos y ambientales. Este hallazgo otorga a la UNFPA la posibilidad de mapear qué ODS son más mencionados en un contexto determinado y cómo se construye el discurso ciudadano en torno a ellos, facilitando así un monitoreo más cercano de las percepciones sociales.

A partir de estos resultados, la organización puede plantear estrategias concretas como focalizar campañas de sensibilización en ODS con baja presencia en el discurso público, reforzar programas en aquellas áreas donde la población muestra mayor preocupación, o incluso diseñar intervenciones diferenciadas según región o grupo social. La utilidad de esta información radica en que transforma las opiniones de las comunidades en evidencia cuantificable, lo que permite tomar decisiones basadas en datos reales y no únicamente en proyecciones institucionales. De este modo, los modelos analíticos se convierten en un insumo clave para alinear las políticas de la Agenda 2030 con las necesidades expresadas directamente por las personas.

El análisis de las nubes de palabras mostró una fuerte correspondencia con las palabras más importantes identificadas por los modelos. Esto significa que, además de la clasificación automática de textos, también es posible visualizar de manera clara cuáles son los términos que dominan en las percepciones ciudadanas, lo que refuerza la interpretación y da mayor confianza en los hallazgos. Por ejemplo, en las nubes de palabras destacan con fuerza conceptos como “educación”, “igualdad”, “empleo” o “ambiente”, los mismos que el modelo clasificatorio considera entre los más influyentes para diferenciar entre ODS. Esta coherencia entre lo cualitativo (nube de palabras) y lo cuantitativo (importancia en el modelo) enriquece el análisis y facilita la comunicación de resultados a públicos no técnicos.

Para la UNFPA,  contar con esta doble perspectiva significa poder traducir las opiniones ciudadanas en evidencia visual y analítica que orienta la planificación estratégica. Las nubes de palabras permiten identificar de un vistazo qué temas concentran la atención de las comunidades, mientras que los modelos confirman y validan estadísticamente esa importancia. De este modo, la organización puede priorizar esfuerzos en los ODS más mencionados, diseñar campañas de sensibilización en aquellos con menor visibilidad y ajustar programas de acuerdo con la voz ciudadana.

***El archivo con las predicciones realizadas***

[nuevos datos con label](https://github.com/Almanza33/Proyecto1BI/blob/main/Datos_proyecto_con_predicciones.xlsx)

***Video***

[Video](https://github.com/user-attachments/assets/97d81fdc-4163-42bb-8d96-28de89e38fa0)