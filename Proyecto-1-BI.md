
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


***El archivo con las predicciones realizadas***

[nuevos datos con label]()

***Video***

[Video]()