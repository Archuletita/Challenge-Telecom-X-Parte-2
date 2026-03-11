# 📊 Telecom X – Predicción de Cancelación de Clientes (Churn)

## 📌 Descripción del Proyecto

Este proyecto forma parte del desafío **Telecom X – Parte 2**, cuyo objetivo principal es desarrollar modelos de **Machine Learning** capaces de **predecir la cancelación de clientes (Churn)**.

La cancelación de clientes representa un problema crítico para las empresas de telecomunicaciones, ya que implica pérdida de ingresos y aumento de costos de adquisición de nuevos clientes.
Por ello, el análisis busca identificar **patrones y variables relevantes** que permitan anticipar qué clientes tienen mayor probabilidad de abandonar el servicio.

El resultado final es un **pipeline de análisis y modelado predictivo** que permite comprender los factores que influyen en el churn y apoyar la toma de decisiones estratégicas para mejorar la **retención de clientes**.

---

# 🎯 Objetivo del Análisis

El objetivo principal del proyecto es:

* Analizar los datos de clientes de Telecom X.
* Identificar variables que influyen en la cancelación del servicio.
* Construir **modelos predictivos de clasificación** capaces de predecir el churn.
* Evaluar el rendimiento de los modelos mediante métricas de Machine Learning.
* Generar **insights estratégicos** que ayuden a la empresa a reducir la pérdida de clientes.

---

# 📁 Estructura del Proyecto

El proyecto se organiza de la siguiente manera:

```
TelecomX-Churn-Prediction/
│
├── TelecomX_churn_proyecto.ipynb
│   Notebook principal con el análisis completo
│
├── telecomx_datos_tratados.csv
│   Dataset limpio generado en la Parte 1 del proyecto
│
├── README.md
│   Documentación del proyecto
│
└── visualizaciones/
    Gráficos generados durante el análisis exploratorio
```

El **notebook principal** contiene:

1. Limpieza y tratamiento de datos (Parte 1)
2. Análisis exploratorio de datos (EDA)
3. Preparación de datos para Machine Learning
4. Entrenamiento de modelos
5. Evaluación y conclusiones

---

# ⚙️ Preparación de los Datos

Para poder aplicar modelos de Machine Learning, los datos pasaron por varias etapas de preparación.

## Clasificación de Variables

Las variables del dataset se clasificaron en:

### Variables Categóricas

Ejemplos:

* Tipo de contrato
* Método de pago
* Servicios adicionales
* Tipo de internet

Estas variables describen características cualitativas del cliente.

### Variables Numéricas

Ejemplos:

* Tenure (tiempo como cliente)
* Cargos mensuales
* Cargos totales

Estas variables representan valores cuantitativos.

---

## Codificación de Variables

Las variables categóricas fueron transformadas mediante **One-Hot Encoding**, lo que permite convertir categorías en variables numéricas compatibles con los algoritmos de Machine Learning.

Este proceso se realizó utilizando:

```python
pd.get_dummies()
```

---

## Normalización de Datos

Para algunos modelos como **Regresión Logística**, fue necesario aplicar normalización utilizando:

```
StandardScaler
```

Esto permite que las variables tengan escalas similares, evitando que aquellas con valores más grandes dominen el modelo.

Los modelos basados en árboles, como **Random Forest**, no requieren normalización.

---

## División de los Datos

Los datos fueron divididos en:

* **80% entrenamiento**
* **20% prueba**

Esto permite evaluar el rendimiento del modelo con datos que **no fueron utilizados durante el entrenamiento**.

Se utilizó la función:

```
train_test_split()
```

---

# 🤖 Modelos Utilizados

Se implementaron dos modelos de clasificación:

## 1️⃣ Regresión Logística

Modelo estadístico ampliamente utilizado para problemas de clasificación binaria.
En este caso, predice la probabilidad de que un cliente cancele el servicio.

Características:

* Sensible a la escala de los datos
* Requiere normalización
* Permite interpretar la influencia de las variables mediante coeficientes

---

## 2️⃣ Random Forest

Random Forest es un modelo basado en múltiples árboles de decisión que mejora la capacidad de generalización.

Ventajas:

* No requiere normalización
* Maneja bien relaciones complejas entre variables
* Permite analizar la **importancia de variables**

---

# 📊 Análisis Exploratorio de Datos (EDA)

Durante el análisis exploratorio se generaron diferentes visualizaciones para comprender mejor el comportamiento de los clientes.

## Distribución de Cancelación

Se analizó la proporción de clientes que cancelaron el servicio frente a los que permanecieron activos.

Este análisis permitió identificar un **desbalance moderado entre las clases**.

---

## Matriz de Correlación

Se utilizó una matriz de correlación para identificar relaciones entre variables numéricas y la variable objetivo (Churn).

Esto permitió detectar qué variables tienen mayor relación con la cancelación del servicio.

---

## Variables Más Influyentes

Utilizando **Random Forest**, se identificaron las variables más importantes para predecir el churn.

Entre las más relevantes se encuentran:

* Tipo de contrato
* Tiempo como cliente
* Cargos mensuales
* Servicios adicionales

---

# 📈 Evaluación de Modelos

Los modelos fueron evaluados utilizando las siguientes métricas:

* Accuracy
* Precision
* Recall
* F1-Score
* Matriz de confusión

Estas métricas permiten medir qué tan bien el modelo identifica correctamente a los clientes que cancelarán el servicio.

---

# 💡 Insights del Análisis

A partir del análisis realizado se identificaron varios factores asociados con una mayor probabilidad de cancelación:

* Clientes con **contratos mensuales** tienden a cancelar más.
* Clientes con **menor tiempo en la empresa** presentan mayor churn.
* Cargos mensuales elevados pueden aumentar la probabilidad de cancelación.

Estos resultados sugieren que Telecom X podría implementar estrategias como:

* Ofrecer **descuentos en contratos de largo plazo**
* Programas de fidelización para clientes nuevos
* Promociones personalizadas para clientes en riesgo

---

# ▶️ Cómo Ejecutar el Proyecto

## 1. Instalar las bibliotecas necesarias

El proyecto utiliza las siguientes bibliotecas de Python:

```
pandas
numpy
matplotlib
seaborn
scikit-learn
```

Pueden instalarse con:

```
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## 2. Abrir el Notebook

Abrir el archivo:

```
TelecomX_churn_proyecto.ipynb
```

En:

* Google Colab
* Jupyter Notebook
* VS Code

---

## 3. Cargar el Dataset Tratado

El notebook utiliza el archivo:

```
telecomx_datos_tratados.csv
```

Este archivo fue generado durante la **Parte 1 del desafío**, luego de limpiar y preparar los datos.

---

## 4. Ejecutar el Notebook

Ejecutar todas las celdas:

```
Runtime → Run All
```

Esto reproducirá:

* El análisis exploratorio
* El entrenamiento de modelos
* La evaluación de resultados

---

# 📌 Conclusión

Este proyecto demuestra cómo aplicar técnicas de **análisis de datos y Machine Learning** para abordar un problema real de negocio: la cancelación de clientes.

Mediante la combinación de **EDA, preparación de datos y modelos predictivos**, es posible identificar clientes con mayor riesgo de churn y apoyar la toma de decisiones estratégicas.

La implementación de estos modelos permite a Telecom X **anticipar la pérdida de clientes y desarrollar estrategias de retención más efectivas**.

---

# 👨‍💻 Autor

Proyecto desarrollado como parte del desafío **Telecom X – Análisis de Churn y Machine Learning**.
