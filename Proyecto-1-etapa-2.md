<html>
<body>
<!--StartFragment--><h1 data-start="121" data-end="145"><strong data-start="123" data-end="145">Proyecto 1 Etapa 2</strong></h1>
<h2 data-start="147" data-end="232"><strong data-start="150" data-end="232">Proceso de automatización del proceso y construcción y persistencia del modelo</strong></h2>
<p data-start="234" data-end="833">En este modelo queremos realizamos un enfoque sofisticado, que combina múltiples técnicas aprendidas a lo largo del semestre, con el objetivo de obtener los mejores resultados posibles.<br data-start="437" data-end="440">
En este modelo realizamos un preprocesamiento con <strong data-start="517" data-end="527">TF-IDF</strong>, en lugar de codificación binaria. Esto porque TF-IDF no captura únicamente la presencia de palabras, sino además pondera su importancia relativa al corpus de datos.<br data-start="693" data-end="696">
Además, realizamos una eliminación de las <em data-start="751" data-end="762">stopwords</em> en los datos, pues no tienen valor a la hora de realizar predicciones.</p>
<p data-start="835" data-end="1271">Posterior a esto, y teniendo en cuenta que el tamaño del espacio de entrada de nuestro modelo es igual al número de palabras diferentes en nuestros datos (eliminando <em data-start="1001" data-end="1012">stopwords</em>), realizamos una reducción de la dimensionalidad con <strong data-start="1066" data-end="1104">Singular Value Decomposition (SVD)</strong>.<br data-start="1105" data-end="1108">
Decidimos reducir la dimensionalidad porque tenemos un espacio de características muy grande y un dataset muy pequeño. Con esto esperaríamos atacar el sobreajuste.</p>
<p data-start="1273" data-end="1490">Usamos una vez más un clasificador <strong data-start="1308" data-end="1332">Gaussian Naive Bayes</strong>, pero en esta ocasión realizamos una búsqueda de los mejores hiperparámetros mediante <strong data-start="1419" data-end="1445">optimización bayesiana</strong>.<br data-start="1446" data-end="1449">
Evaluamos los siguientes hiperparámetros:</p>
<ul data-start="1492" data-end="1612">
<li data-start="1492" data-end="1537">
<p data-start="1494" data-end="1537"><code data-start="1494" data-end="1508">max_features</code>: Número máximo de features</p>
</li>
<li data-start="1538" data-end="1573">
<p data-start="1540" data-end="1573"><code data-start="1540" data-end="1554">n_components</code>: Dimensiones SVD</p>
</li>
<li data-start="1574" data-end="1612">
<p data-start="1576" data-end="1612"><code data-start="1576" data-end="1591">var_smoothing</code>: Suavizado para NB</p>
</li>
</ul>

# Reentrenamiento 

Comenzaremos hablando de los tipos de entrenamiento identificados:

### Reentrenamiento acumulado:
Consiste en volver a entrenar el modelo utilizando tanto los datos antiguos como los nuevos. De esta manera, el modelo conserva la información previa y la combina con la recién incorporada.

- Ventaja: Permite una actualización completa del modelo, integrando todo el conocimiento anterior.

- Desventaja: Puede requerir una alta carga computacional debido al uso simultáneo de grandes volúmenes de datos.

### Reentrenamiento incremental:
En este enfoque, el modelo se ajusta incorporando gradualmente los nuevos datos sin eliminar lo aprendido previamente.

- Ventaja: Consume menos recursos computacionales.

- Desventaja: Existe el riesgo de que el modelo se sesgue si los nuevos datos no son lo suficientemente representativos.

### Reentrenamiento desde cero:
Implica crear un modelo completamente nuevo, entrenándolo desde el principio con datos tanto antiguos como recientes, sin depender del modelo anterior.

- Ventaja: Asegura una actualización total del modelo
- Desventaja: Puede ser un proceso costoso en términos de tiempo y recursos computacionales.

# Resultados
### Reporte de clasificación en conjunto de Test, modelo reentrenado
```
Reporte de clasificacion (Test):
              precision    recall  f1-score   support

           1       0.87      0.88      0.88       125
           3       0.88      0.92      0.90       186
           4       0.98      0.93      0.95       214

    accuracy                           0.92       525
   macro avg       0.91      0.91      0.91       525
weighted avg       0.92      0.92      0.92       525
```
### Reporte de clasificación en conjunto de Test, primer modelo
```
 Reporte de clasificacion (Test):
              precision    recall  f1-score   support

           1       0.87      0.87      0.87       125
           3       0.89      0.91      0.90       186
           4       0.96      0.93      0.95       214

    accuracy                           0.91       525
   macro avg       0.91      0.91      0.91       525
weighted avg       0.91      0.91      0.91       525
```


Si bien encontramos una mejora en el rendimiento del modelo reentrenado con nuevos datos, notamos que la diferencia no es muy grande. El macro avg de f1-score en test, la métrica que usamos en la primera parte del proyecto para comparar modelos, se mantuvo constante con un valor de 0.91. Notamos que el modelo reentrenado comete un error menos para las clases ODS 1 y 3. 

No es un cambio muy grande, pero esto es esperado. Desde nuestra primera implementación del modelo, en la primera parte del proyecto, eramos consientes del gran desbalance entre clases. Por tal razón en nuestra etapa de preprocesamiento de datos realizamos un oversampling en los datos desbalanceados, y la partición entre train y test se realizó con ayuda de una estratificación en y. Con esto en mente, ya habíamos lidiado de manera exitosa con el desequilibrio entre clases desde la primera entrega del proyecto.


<hr data-start="1614" data-end="1617">
<h2 data-start="1619" data-end="1649"><strong data-start="1622" data-end="1649">Acceso por medio de API</strong></h2>
<p data-start="1651" data-end="1732">Una <strong data-start="1655" data-end="1667">API REST</strong> con <strong data-start="1672" data-end="1681">Flask</strong>, en la que se realizaron los siguientes endpoints:</p>
<h3 data-start="1734" data-end="1775"><strong data-start="1738" data-end="1775">Endpoint de predicción <code data-start="1763" data-end="1773">/predict</code></strong></h3>
<p data-start="1776" data-end="1915">Recibe una o más instancias con las características requeridas.<br data-start="1839" data-end="1842">
Devuelve una lista con las predicciones y sus respectivas probabilidades.</p>
<h3 data-start="1917" data-end="1963"><strong data-start="1921" data-end="1963">Endpoint de reentrenamiento <code data-start="1951" data-end="1961">/retrain</code></strong></h3>
<p data-start="1964" data-end="2275">Recibe un conjunto de datos con las características de texto y <em data-start="2027" data-end="2034">label</em> (etiqueta). Este debe ser un documento tipo <strong data-start="2079" data-end="2087">JSON</strong>.<br data-start="2088" data-end="2091">
Reentrena el modelo y actualiza el archivo binario de persistencia.<br data-start="2158" data-end="2161">
Devuelve métricas para evaluar el desempeño del modelo ya reentrenado (<strong data-start="2232" data-end="2273">Accuracy, Precision, Recall, F1-score</strong>).</p>
<p data-start="2277" data-end="2471">Se realizó el <strong data-start="2291" data-end="2322">reentrenamiento incremental</strong> para garantizar la mejor adaptabilidad del modelo a los nuevos datos, utilizando el modelo ya entrenado para evitar sesgos con la nueva información.</p>
<hr data-start="2473" data-end="2476">
<h2 data-start="2478" data-end="2528"><strong data-start="2481" data-end="2528">Desarrollo de la aplicación y justificación</strong></h2>
<p data-start="2530" data-end="2871">Esta aplicación web sirve como una <strong data-start="2565" data-end="2584">interfaz visual</strong> para interactuar con una API de clasificación de textos basada en aprendizaje automático.<br data-start="2674" data-end="2677">
Desde el navegador, permite escribir uno o varios textos y enviarlos al modelo para obtener sus predicciones, mostrando en pantalla las categorías o etiquetas que el sistema asigna a cada texto.</p>
<p data-start="2873" data-end="3238">Además, la app permite <strong data-start="2896" data-end="2945">verificar el estado del modelo en tiempo real</strong> y realizar <strong data-start="2957" data-end="2991">reentrenamientos incrementales</strong>, es decir, actualizar el modelo con nuevos datos directamente desde la web.<br data-start="3067" data-end="3070">
De esta forma, facilita el monitoreo, la prueba y la mejora continua del sistema sin necesidad de usar herramientas externas como Postman o ejecutar código manualmente.</p>
<hr data-start="3240" data-end="3243">
<h3 data-start="3245" data-end="3281"><strong data-start="3249" data-end="3281">Descripción de los endpoints</strong></h3>
<h4 data-start="3283" data-end="3302"><strong data-start="3288" data-end="3302"><code data-start="3290" data-end="3300">/predict</code></strong></h4>
<p data-start="3303" data-end="3701">Permite realizar predicciones automáticas a partir de textos nuevos.<br data-start="3371" data-end="3374">
Recibe como entrada uno o varios textos en formato JSON, los procesa con el modelo de clasificación previamente entrenado y devuelve las etiquetas o categorías asignadas a cada texto.<br data-start="3557" data-end="3560">
Es el principal punto de acceso para usar el modelo y probar su capacidad de clasificación en tiempo real directamente desde la interfaz web.</p>
<h4 data-start="3703" data-end="3722"><strong data-start="3708" data-end="3722"><code data-start="3710" data-end="3720">/retrain</code></strong></h4>
<p data-start="3723" data-end="4152">Se utiliza para actualizar o mejorar el modelo existente mediante <strong data-start="3789" data-end="3820">reentrenamiento incremental</strong>.<br data-start="3821" data-end="3824">
Toma como entrada nuevos ejemplos de texto con sus respectivas etiquetas, los combina con los datos históricos guardados, realiza un nuevo entrenamiento, evalúa el desempeño del modelo con métricas como precisión y F1-score, guarda la versión actualizada y la carga automáticamente para su uso inmediato en futuras predicciones.</p>
<hr data-start="4154" data-end="4157">
<h2 data-start="4159" data-end="4197"><strong data-start="4162" data-end="4197">Funcionamiento de la aplicación</strong></h2>
<p data-start="4199" data-end="4274">Para desplegar la API se ejecuta el archivo <code data-start="4243" data-end="4251">API.py</code> y se abre <code data-start="4262" data-end="4273">localhost</code>.</p>
<hr data-start="4276" data-end="4279">
<h2 data-start="4281" data-end="4320"><strong data-start="4284" data-end="4320">Recursos informáticos requeridos</strong></h2>
<p data-start="4322" data-end="4487">Si se quiere correr localmente, se necesita un dispositivo que tenga instalado <strong data-start="4401" data-end="4410">Flask</strong>, para de este modo poder ejecutar correctamente la aplicación sin problemas.</p>
<hr data-start="4489" data-end="4492">
<h2 data-start="4494" data-end="4508"><strong data-start="4497" data-end="4508">Riesgos</strong></h2>
<p data-start="4510" data-end="4756">Uno de los riesgos identificados es que el usuario final no sepa qué realizar con la información recibida.<br data-start="4616" data-end="4619">
Por ejemplo, un usuario que predice si una noticia es falsa podría no saber cómo interpretar el resultado una vez obtiene la información.</p>
<hr data-start="4758" data-end="4761">
<h2 data-start="4763" data-end="4787"><strong data-start="4766" data-end="4787">Trabajo en equipo</strong></h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">


| Rol | Nombre | Responsabilidades | Porcentaje de contribución |
| -- | -- | -- | -- |
| Líder de proyecto | David Almanza | Gestión del proceso del proyecto. | 25% |
| Ingeniero de datos | David Almanza | Velar por la calidad del proceso de automatización del modelo, desarrollo backend (API). Reentrenamiento del modelo de la etapa 1. | 25% |
| Ingeniera de software (diseño de la aplicación y resultados) | María Alejandra Londoño | Liderar el diseño de la aplicación y el video. | 25% |
| Ingeniera de software (desarrollo de la aplicación final) | María Alejandra Londoño | Gestionar la construcción de la aplicación, frontend. | 25% |


</div></div>
<p data-start="5448" data-end="5535">En total, el proyecto tomó <strong data-start="5475" data-end="5487">21 horas</strong>, divididas entre las dos integrantes del grupo:</p>
<ul data-start="5537" data-end="5717">
<li data-start="5537" data-end="5584">
<p data-start="5539" data-end="5584">7 horas: funcionamiento correcto del modelo</p>
</li>
<li data-start="5585" data-end="5639">
<p data-start="5587" data-end="5639">7 horas: diseño y conexión del front con el modelo</p>
</li>
<li data-start="5640" data-end="5674">
<p data-start="5642" data-end="5674">3 horas: redacción del informe</p>
</li>
<li data-start="5675" data-end="5717">
<p data-start="5677" data-end="5717">3 horas: grabación y edición del video</p>
</li>
</ul>
<hr data-start="5719" data-end="5722">
<h2 data-start="5724" data-end="5748"><strong data-start="5727" data-end="5748">Retos como equipo</strong></h2>
<ul data-start="5750" data-end="6273">
<li data-start="5750" data-end="5942">
<p data-start="5752" data-end="5942">Desconocimiento del funcionamiento de los frameworks utilizados (por ejemplo, se intentó usar React para el front, pero se terminó utilizando Flask por su facilidad para importar estilos).</p>
</li>
<li data-start="5943" data-end="6095">
<p data-start="5945" data-end="6095">Distribución de tareas: al ser solo dos integrantes, la carga de trabajo fue mayor, por lo que se inició durante la semana de receso para compensar.</p>
</li>
<li data-start="6096" data-end="6273">
<p data-start="6098" data-end="6273">Dificultades con la implementación de la API, lo cual alargó el proceso de automatización del modelo. Se resolvió consultando el Padlet de clase y pidiendo ayuda a compañeros.</p>
</li>
</ul>

<!--EndFragment-->
</body>
</html>

# Identificación del usuario / rol

El **usuario principal** de esta aplicación es un **analista de datos o gestor de proyectos sostenibles** encargado de clasificar iniciativas, reportes o textos según los **Objetivos de Desarrollo Sostenible (ODS)** de la ONU.  
Este rol necesita procesar grandes volúmenes de texto para identificar automáticamente a qué ODS pertenece cada documento, optimizando tiempo y recursos.

---

# Importancia de la aplicación para ese rol

La aplicación es esencial porque **automatiza la clasificación de textos** según los ODS, una tarea que antes requería interpretación humana.  
Con la API, el analista puede:

- Enviar textos al endpoint `POST /predict` y obtener las etiquetas ODS de manera inmediata.  
- Reentrenar el modelo con nuevos datos mediante `POST /retrain`, adaptando el sistema a cambios en el tipo de información procesada.

Esto **acelera la toma de decisiones** y **mantiene actualizado el modelo** de clasificación sin depender de procesos manuales o externos.

---

# Conexión con el proceso de negocio

La aplicación se integra dentro del proceso de **gestión y evaluación de proyectos sostenibles**.  
Su función es **automatizar el análisis semántico de textos** para asignar prioridades, medir impacto y generar reportes vinculados a los ODS.  

Por ejemplo, una organización que evalúa programas sociales puede usar la API para **detectar automáticamente proyectos asociados al ODS 4 (Educación de calidad)** o **ODS 7 (Energía asequible y no contaminante)**.

---

# Utilidad

La aplicación permite **clasificar textos de manera automática y precisa**, aportando:

- Reducción significativa en el tiempo de análisis documental.  
- Mayor coherencia en la clasificación de los ODS.  
- Escalabilidad para procesar miles de textos.  
- Integración sencilla con otros sistemas gracias a su arquitectura **Flask + REST API**.

---

# Riesgos

- Errores de clasificación si el modelo se entrena con datos poco representativos o desactualizados.  
- Falla en el modelo cargado (`modelo is None`) que impediría procesar predicciones.  
- Falta de seguridad si los endpoints no cuentan con autenticación o control de acceso.  
- Sobrecarga del sistema durante reentrenamientos extensivos sin control de recursos.  

---

# Beneficios

- **Eficiencia:** procesamiento rápido y automatizado de textos.  
- **Escalabilidad:** capaz de manejar grandes volúmenes de datos.  
- **Aprendizaje continuo:** posibilidad de reentrenar el modelo con nuevos datos (`/retrain`).  
- **Integrabilidad:** conexión directa con dashboards o sistemas de monitoreo de impacto social.  
- **Trazabilidad:** métricas de rendimiento (precisión, recall, f1-score) que permiten auditar el desempeño del modelo.  
