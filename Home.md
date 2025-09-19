# Introducción 
Este dataset surge de un caso de negocio planteado por Geely Auto, una automotriz china que busca entrar al mercado estadounidense. Para entender las dinámicas de precios en EE. UU., contrataron a una firma de consultoría que recopiló un dataset amplio de distintos tipos de autos presentes en el mercado americano mediante encuestas de mercado y recopilación de especificaciones.
El objetivo de negocio es identificar los factores que determinan el precio de un automóvil y construir un modelo de regresión que permita explicar y predecir los precios. Este modelo servirá para apoyar decisiones estratégicas de diseño, manufactura y pricing.

# About Dataset

## Problem Statement
Geely Auto, una compañía automotriz china, aspira a ingresar al mercado de Estados Unidos instalando allí una planta de manufactura y produciendo autos localmente para competir con fabricantes estadounidenses y europeos.  

Para comprender cómo se determinan los precios de los automóviles en el mercado americano, Geely contrató a una firma consultora especializada en automóviles. La consultora recopiló un amplio conjunto de datos sobre distintos tipos de autos presentes en el mercado estadounidense, utilizando **encuestas de mercado y recopilación de especificaciones técnicas**.  

El objetivo central es responder a las siguientes preguntas:  
- ¿Qué variables son significativas para predecir el precio de un automóvil?  
- ¿Qué tan bien esas variables explican la variación en el precio?  

---

## Business Goal
La meta es construir un **modelo de regresión** que relacione el precio de los automóviles con las variables independientes disponibles.  

Este modelo permitirá a la gerencia:  
- Entender cómo varían los precios en función de distintos factores.  
- Ajustar el diseño de los autos y la estrategia de negocio para alcanzar determinados niveles de precio.  
- Comprender las dinámicas de pricing en un mercado nuevo y altamente competitivo.  

En síntesis, el modelo será una herramienta estratégica para guiar la entrada de **Geely Auto** al mercado estadounidense y diseñar una oferta competitiva.

# 1. Entendimiento del dataset

### a) Tipo de problema y variable objetivo
El problema planteado es de **regresión**.  
La razón es que la variable que queremos predecir es el **precio del automóvil (`price`)**, que se expresa en valores **numéricos y continuos** (en dólares).  

En un problema de clasificación el objetivo sería asignar cada observación a una clase o categoría predefinida (por ejemplo, "económico", "medio", "lujo"). Sin embargo, en este caso el precio no está discretizado en clases, sino que toma un rango amplio de valores continuos.  

Por lo tanto:  
- La formulación correcta es un **problema de regresión supervisada**.  
- El **target (variable objetivo)** es **`price`**.  
- Las demás columnas funcionan como **variables predictoras** que alimentarán el modelo de Machine Learning para explicar y predecir el precio.

---

### b) Clasificación de características
El dataset incluye un total de 26 columnas (205 observaciones), con una mezcla de variables numéricas y categóricas.  
A partir de un análisis exploratorio, se pueden clasificar de la siguiente manera:

- **Numéricas (16):**  
  Variables continuas o discretas que representan medidas cuantitativas. Ejemplos: `enginesize`, `horsepower`, `curbweight`, `carwidth`, `carlength`, `wheelbase`, `citympg`, `highwaympg`, `boreratio`, `stroke`, `compressionratio`, `peakrpm`, `carheight`, etc.

- **Categóricas nominales (10):**  
  Representan categorías sin orden inherente. Ejemplos: `CarName`, `fueltype` (gas/diesel), `aspiration` (std/turbo), `carbody` (sedan, hatchback, convertible, etc.), `drivewheel` (fwd, rwd, 4wd), `enginetype`, `enginelocation`, etc.

- **Binarias:**  
  Subconjunto de las categóricas con solo dos niveles: `fueltype` (gas/diesel), `aspiration` (std/turbo), `doornumber` (two/four), `enginelocation` (front/rear).

- **Ordinales:**  
  Variables categóricas que presentan un **orden natural** entre sus categorías:
  - `symboling`: índice de riesgo de -3 a +3, que representa la seguridad relativa de un auto (menor valor = más seguro).  
  - `doornumber`: puede ordenarse como *two < four*.  
  - `cylindernumber`: se puede ordenar por cantidad de cilindros (three < four < five < six < eight < twelve).

Esta clasificación es fundamental para el modelado, ya que determina el tipo de preprocesamiento que debe aplicarse (escalado para numéricas, codificación para categóricas, ordinal encoding para variables con jerarquía, etc.).

---

### c) Protocolo de adquisición de los datos
El dataset no proviene de sensores ni de experimentos controlados, sino de una **recopilación secundaria de información** realizada por una consultora contratada por la empresa automotriz **Geely Auto**.  

Según la descripción oficial:  
- Geely Auto buscaba ingresar al mercado estadounidense y necesitaba comprender los **factores que determinan el precio de los automóviles** en dicho mercado.  
- Para ello, se recolectaron datos de **diferentes tipos de autos vendidos en EE. UU.**, a través de **encuestas de mercado y recopilación de especificaciones técnicas** disponibles públicamente.  
- La base de datos está inspirada y adaptada de la versión clásica del *Automobile Dataset* del **UCI Machine Learning Repository**, el cual originalmente se construyó a partir del *Ward’s Automotive Yearbook (1985)* y fuentes de aseguradoras.

En resumen, el **protocolo de adquisición** consistió en un **levantamiento de datos de mercado** que combina información técnica de vehículos con encuestas de precios y segmentación. Esto hace que el dataset sea representativo del mercado estadounidense y adecuado para analizar las dinámicas de pricing que interesan a Geely Auto.


# PUNTO 6
## K-Fold Cross-Validation
K-fold cross-validation is a widely used technique in machine learning to evaluate the performance of a model on unseen data. It involves splitting the dataset into k equally sized folds or subsets. The model is trained on k-1 folds and tested on the remaining fold. This process is repeated k times, with each fold serving as the test set once. The results from each iteration are averaged to provide a robust estimate of the model's performance.

## Leave-One-Out Cross-Validation (LOOCV)
Leave-One-Out Cross-Validation (LOOCV) is a specific type of cross-validation used to evaluate the performance of a machine learning model. It is particularly useful when you have a small dataset or when an accurate estimate of model performance is more important than the computational cost.

# ¿Son aplicables estas estrategias al dataset elegido?

R=/ Ambas metodologías (K-Fold y LOOCV) son totalmente aplicables al dataset elegido. La elección depende de las ventajas y desventajas de cada una.

Dado que el dataset tiene solo 206 filas, el esquema tradicional train/val/test, aunque posible, no es el más adecuado porque al dividir los datos se reduce demasiado el conjunto de entrenamiento y la estimación del rendimiento puede no ser representativa.

En cambio, K-Fold Cross-Validation permite aprovechar mucho mejor los 206 registros, ya que cada muestra participa en entrenamiento y validación en diferentes rondas, ofreciendo una estimación más estable del rendimiento.

Por otro lado, LOOCV lleva esta idea al extremo: entrena con 205 filas y valida con 1, repitiendo 206 veces. De esta manera se maximiza el uso de los datos para entrenar y se obtiene una estimación muy precisa del desempeño promedio, aunque con mayor costo computacional.



# ¿Qué beneficios tendrían frente al esquema de validación tradicional (train/val/test)?

Train/Val/Test: consiste en dividir los datos en tres subconjuntos fijos: entrenamiento, validación y prueba. Su ventaja principal es que es un método simple y rápido de aplicar. Sin embargo, tiene como desventaja que se utilizan menos datos para entrenar y existe el riesgo de que la partición elegida no sea representativa del conjunto total.

K-Fold Cross-Validation: en este esquema, el dataset se divide en k subconjuntos de tamaño similar. El modelo se entrena k veces, cada vez con k-1 subconjuntos y validando en el restante. Sus beneficios son que se aprovechan más datos para entrenar, se reduce el sesgo causado por una división poco representativa y se obtiene una estimación más estable del rendimiento. La principal desventaja es el mayor costo computacional, ya que hay que entrenar el modelo k veces.

Leave-One-Out Cross-Validation (LOOCV): en esta técnica, cada muestra se utiliza como conjunto de validación una sola vez, entrenando con todas las demás. Su principal beneficio es que aprovecha el máximo posible de datos para entrenar, es especialmente útil con datasets pequeños y proporciona una estimación muy precisa del rendimiento promedio. Como desventaja, es computacionalmente costoso (en tu caso, habría que entrenar 206 veces) y puede presentar alta varianza, porque cada validación se hace con un único ejemplo.
