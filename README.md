# Deteccion De Fraudes En Transacciones

## 📌 Descripción
Proyecto de Data Science enfocado en la detección de fraude en transacciones con tarjetas, utilizando técnicas de análisis de datos y machine learning para identificar patrones de riesgo.


## 🎯 Objetivo
Desarrollar un modelo capaz de predecir si una transacción es fraudulenta, apoyando la toma de decisiones y reducción de pérdidas.

## 📊 Dataset
- Fuente: Kaggle (Credit Card Fraud Dataset)
- Contiene información de transacciones, incluyendo:
  - monto (`amt`)
  - categoría (`category`)
  - ubicación
  - fecha y hora
  - variable objetivo (`is_fraud`)

## 🔧 Procesamiento de datos
- Conversión de variables de fecha
- Creación de nuevas variables:
  - `age` (edad del cliente)
  - `hour` (hora de la transacción)
- Limpieza de datos y preparación para modelado

## 📈 Análisis exploratorio (EDA)

Se identificaron patrones relevantes:

- Mayor fraude en horarios nocturnos (22–23 hrs)
- Mayor incidencia en usuarios de mayor edad
- Categorías con mayor proporción de fraude:
  - compras online
  - supermercados

## 🤖 Modelo de Machine Learning

Modelo utilizado:
- Random Forest Classifier

Variables utilizadas:
- monto
- edad
- hora
- coordenadas geográficas


## 📊 Resultados

| Métrica | Valor |
|--------|------|
| Accuracy | 97% |
| Precision (fraude) | 92% |
| Recall (fraude) | 84% |
| F1-score | 88% |

---

## 🧠 Conclusiones

El modelo logra detectar la mayoría de los fraudes con alta precisión, identificando patrones clave en el comportamiento de las transacciones.

Estos resultados permiten:
- mejorar la detección temprana de fraude
- reducir pérdidas económicas
- apoyar sistemas de monitoreo automatizado

---

## 🚀 Tecnologías utilizadas

- Python
- Pandas
- Scikit-learn
- Matplotlib

---

## 📌 Autor
Carlos Medina
