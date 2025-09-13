
# Proyecto Uno

## Parte 1

### Canvas

Descargar el documento **Canvas** aquí:  
[Canvas](https://github.com/user-attachments/files/22307443/CanvasML.docx)


### Trabajo en equipo


| **Rol**                 | **Nombre**                | **Responsabilidades**                                        | **Algoritmo trabajado**           | **Porcentaje de contribución** |
|-------------------------|--------------------------|--------------------------------------------------------------|-----------------------------------|-------------------------------|
| **Líder de proyecto**   | David Almanza | Gestión del proyecto.                                        | Modelo de Generación de vectores Binario          | 25%                         |
| **Líder de datos**      |  Maria Alejandra Londoño           | Gestión de datos y asignación de tareas sobre datos. Presentadora de resultados a nivel corporativo.        | Modelo Random Forest                    | 50%                         |
| **Líder de analítica**  | David Almanza         | Gestión de tareas de analítica del grupo.                   | Modelo Tf-IDF          | 25%                         |

Razón de los modelos:

1.
2. 
3. Se elegio un Random Forest porque es un modelo robusto y versátil que maneja bien datos complejos como los textos transformados en vectores. Al estar basado en múltiples árboles de decisión, reduce el riesgo de sobreajuste y suele ofrecer un buen equilibrio entre precisión y capacidad de generalización. Además, funciona bien incluso con datos desbalanceados o con ruido, y permite interpretar qué variables, en este caso palabras, son más importantes para la clasificación.

En total el proyecto tardo unas 29 horas, dividadas entre todos.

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