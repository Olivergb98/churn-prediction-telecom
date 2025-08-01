# Proyecto Final — Predicción de Cancelación de Clientes en una Empresa de Telecomunicaciones

Este proyecto, realizado como parte final del bootcamp de ciencia de datos, tiene como objetivo identificar clientes con alta probabilidad de cancelar el servicio, permitiendo a la empresa implementar estrategias de retención antes de que ocurra la pérdida.

## 🧠 Objetivo

Desarrollar un modelo de machine learning capaz de predecir la cancelación de clientes (churn) a partir de datos históricos de comportamiento y servicio, con el fin de apoyar decisiones comerciales proactivas.

---

## 📁 Estructura del Proyecto

- **`Proyecto_final.ipynb`**: notebook principal con análisis exploratorio, limpieza, ingeniería de características, entrenamiento de modelos, evaluación y conclusiones.
- **`dataset/`**: carpeta que contiene los archivos CSV originales provistos para el análisis.

---

## 🤖 Modelado y Evaluación

Se compararon distintos algoritmos de clasificación:

- Regresión Logística
- K-Nearest Neighbors
- Árbol de Decisión
- Random Forest
- XGBoost
- LightGBM

### 🔍 Métricas de Evaluación

Dado que el objetivo es **identificar correctamente a los clientes que sí se darán de baja**, se priorizaron las siguientes métricas:

- **Recall Score**: para minimizar los falsos negativos (clientes que sí se van y no fueron detectados).
- **F1 Score**: como métrica balanceada entre precisión y recall.
- **ROC AUC Score**: como métrica general del poder predictivo del modelo.

---

## 🏆 Mejor Modelo

El modelo con mejor desempeño fue la **Regresión Logística**, destacando por su simplicidad y alto recall.  
Métricas obtenidas:

- **Recall**: 0.7833  
- **F1 Score**: 0.6068  
- **ROC AUC**: 0.8284

---

## 🎯 Aplicación del Modelo

Se creó una columna adicional llamada `churn_proba`, que indica la probabilidad estimada de que cada cliente cancele el servicio.  
A partir de ella, se identificaron los clientes activos con `churn_proba > 0.5`, los cuales pueden ser **priorizados para campañas de retención**.

El umbral es ajustable, lo que permite a la empresa modificar el nivel de riesgo aceptable según sus recursos o estrategias.

---

## ✅ Conclusiones

- La solución desarrollada permite a la empresa anticipar bajas de clientes y actuar con antelación.
- El modelo es fácilmente interpretable y adaptable.
- Puede integrarse en un sistema productivo para alimentar campañas automáticas de contacto personalizado.
