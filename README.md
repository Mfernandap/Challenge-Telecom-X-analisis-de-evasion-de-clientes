# Challenge-Telecom-X-analisis-de-evasion-de-clientes
# 📊 TelecomX Challenge – Análisis de Evasión de Clientes

Este proyecto corresponde al Challenge de Data Science LATAM, enfocado en el análisis de evasión de clientes (Churn) en la empresa ficticia TelecomX.

El objetivo principal es cargar, explorar y comprender los datos de clientes para identificar variables relevantes que permitan explicar y predecir la evasión.

---

## 🚀 Versión Corta & Visual
## 🎯 Objetivos

📥 Cargar datos desde API (JSON en GitHub).

🐼 Convertir a DataFrame de Pandas.

🔎 Explorar variables y su significado.

📊 Identificar columnas clave para churn.

📈 Realizar visualizaciones exploratorias.

## 📊 Insights iniciales

🔴 Clientes con contrato mensual → mayor tasa de evasión.

💰 Cargos mensuales altos → más probabilidad de churn.

⏳ Más tenure → menor probabilidad de evasión.

## 📂 Dataset

- Fuente: TelecomX_Data.json

- Formato: JSON (convertido a Pandas DataFrame)

- Diccionario de datos: Disponible en el repositorio oficial del challenge.

## Variables principales

- customerID: Identificador único del cliente.

- gender: Género del cliente.

- SeniorCitizen: Adulto mayor (1 = Sí, 0 = No).

- Partner / Dependents: Información demográfica.

- tenure: Meses de permanencia con la compañía.

- Contract: Tipo de contrato (mensual, 1 año, 2 años).

- PaymentMethod: Método de pago.

- MonthlyCharges / TotalCharges: Cargos mensuales y totales.

- Churn: Variable objetivo – si el cliente abandonó la compañía.

## 🛠️ Tecnologías utilizadas

- Python 3

- Google Colab

- Librerías principales:

- pandas → Manipulación de datos.

- requests → Conexión a la API.

- matplotlib y seaborn → Visualización de datos.

## 📈 Análisis Exploratorio (EDA)

Se realizaron los siguientes pasos:

1. Carga de datos desde el repositorio de GitHub.

2. Exploración de columnas y tipos de datos (df.info(), df.describe()).

3. Resumen estructurado con descripción y relevancia de cada variable.

4. Visualizaciones iniciales:

 - Distribución de clientes que se fueron vs. los que se quedaron.

 - Evasión según género.

 - Relación entre tipo de contrato y churn.

 - Relación entre cargos mensuales y churn.

 - Relación entre permanencia (tenure) y churn.

## 📊 Insights iniciales (detalle)

- Los clientes con contrato mensual presentan mayor tasa de evasión.

- Los cargos mensuales más altos están asociados a mayor churn.

- A mayor tenure (permanencia), menor probabilidad de evasión.

- Variables demográficas (género, dependientes) tienen menor influencia en la evasión.

## ✅ Próximos pasos

- Realizar limpieza de datos (valores nulos, transformación de variables categóricas).

- Implementar un modelo de machine learning para predecir churn.

- Evaluar métricas como accuracy, precision, recall y F1-score.

## 📬Contacto
Proyecto desarrollado como parte de un análisis académico.

Autora: **María Fernanda Peña Pabón**
