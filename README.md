# 🌧️ Predicción de Lluvia con Machine Learning

Proyecto de ciencia de datos que predice la probabilidad de lluvia utilizando datos meteorológicos históricos y técnicas avanzadas de machine learning.

## 📋 Descripción del Proyecto

Este proyecto implementa un sistema completo de predicción de lluvia **al día siguiente** mediante el análisis de variables meteorológicas como temperatura, humedad, presión, velocidad del viento y otras características climáticas. El modelo utiliza datos históricos de 1997 en adelante para entrenar clasificadores de machine learning capaces de predecir si lloverá o no el día posterior.

## 🎯 Objetivo

Desarrollar un modelo predictivo robusto que permita anticipar eventos de lluvia con alta precisión, facilitando la toma de decisiones en sectores como agricultura, logística y planificación urbana.

## 📊 Dataset

El dataset (`lluvia.csv`) contiene **6,814 registros** de observaciones meteorológicas diarias con las siguientes características:

### Variables Meteorológicas
- **Temperatura**: máxima, media y mínima (°C)
- **Punto de rocío**: máximo, medio y mínimo (°C)
- **Humedad**: máxima, media y mínima (%)
- **Presión atmosférica**: máxima, media y mínima (hPa)
- **Visibilidad**: máxima, media y mínima (km)
- **Viento**: velocidad máxima, media y ráfaga máxima (km/h)
- **Dirección del viento**: categórica (N, S, E, W, NE, NW, SE, SW)
- **Precipitación**: milímetros
- **Nubosidad**: índice de cobertura de nubes

### Indicadores Binarios
- `ind_lluvia`: indicador de lluvia
- `ind_nieve`: indicador de nieve
- `ind_truenos`: indicador de truenos
- `ind_niebla`: indicador de niebla
- `ind_granizo`: indicador de granizo

## 🔧 Tecnologías Utilizadas

### Librerías de Python
```python
# Análisis de datos
- pandas
- numpy

# Visualización
- matplotlib
- seaborn

# Machine Learning
- scikit-learn
- XGBoost
- CatBoost

# Utilidades
- pickle (persistencia de modelos)
```

## 🚀 Pipeline del Proyecto

### 1️⃣ Carga y Exploración de Datos
- Lectura del dataset CSV
- Análisis exploratorio inicial
- Identificación de tipos de datos y estructura

### 2️⃣ Análisis Exploratorio (EDA)
- Estadísticas descriptivas
- Visualización de distribuciones
- Análisis de valores nulos
- Detección de outliers
- Matrices de correlación

### 3️⃣ Preprocesamiento de Datos
- **Tratamiento de valores nulos**:
  - Imputación por moda según grupos correlacionados
  - Forward fill para casos residuales
- **Eliminación de columnas**:
  - Variables con alta correlación (> 0.8)
  - Variables con baja varianza (< 0.01)

### 4️⃣ Ingeniería de Features
- **Extracción temporal**: mes y día desde la fecha
- **Codificación cíclica**: transformación sin/cos para capturar ciclicidad temporal
- **One-Hot Encoding**: variables categóricas (dirección del viento)
- **Selección de features**: basada en correlación con target

### 5️⃣ Preparación para Modelado
- División train/test
- Balanceo de clases
- Estandarización con `StandardScaler`

### 6️⃣ Entrenamiento de Modelos
Comparación de múltiples algoritmos:
- Perceptron
- SGDClassifier
- Gradient Boosting Classifier
- XGBoost
- **CatBoost** ⭐ (modelo seleccionado)
- Logistic Regression

### 7️⃣ Evaluación del Modelo
Métricas utilizadas:
- **AUC-ROC**: métrica principal
- Accuracy
- Precision/Recall
- Curva ROC

### 8️⃣ Persistencia del Modelo
- Guardado del modelo entrenado con `pickle`
- Preparado para deployment

## 📈 Resultados

El modelo **CatBoost** fue seleccionado como el mejor clasificador, logrando:

- ✅ Alta capacidad de generalización
- ✅ Balance óptimo entre precisión y recall
- ✅ AUC superior en conjunto de test
- ✅ Manejo robusto de datos desbalanceados

## 🗂️ Estructura del Proyecto

```
Lluvia/
│
├── lluvia.csv                    # Dataset con datos meteorológicos
├── predecir lluvia.ipynb         # Notebook principal con todo el análisis
└── README.md                     # Este archivo
```

## 💻 Instalación y Uso

### Requisitos Previos
```bash
Python 3.8+
```

### Instalación de Dependencias
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost catboost
```

### Ejecución del Proyecto
1. Clona este repositorio
2. Abre el notebook `predecir lluvia.ipynb` en Jupyter Lab/Notebook o VS Code
3. Ejecuta las celdas secuencialmente

## 📝 Flujo de Trabajo en el Notebook

El notebook está estructurado en secciones claras:

1. **Configuración Inicial**: importación de librerías
2. **Carga de Datos**: lectura del CSV
3. **Análisis Exploratorio**: visualizaciones y estadísticas
4. **Limpieza de Datos**: tratamiento de nulos y outliers
5. **Ingeniería de Features**: creación de nuevas variables
6. **Selección de Features**: eliminación de multicolinealidad
7. **Preparación de Datos**: escalado y división
8. **Modelado**: entrenamiento y comparación
9. **Evaluación**: métricas y visualizaciones
10. **Guardado del Modelo**: persistencia para producción

## 🎓 Aprendizajes Clave

- ✨ Manejo avanzado de valores nulos con imputación por grupos
- ✨ Técnicas de codificación cíclica para variables temporales
- ✨ Eliminación sistemática de multicolinealidad
- ✨ Comparación exhaustiva de múltiples algoritmos
- ✨ Uso de métricas apropiadas para problemas desbalanceados


## 🙏 Agradecimientos

Proyecto desarrollado en el marco del Master in Data Science & AI impartido por Nuclio Digital School, aplicando metodologías avanzadas de ciencia de datos y aprendizaje automático.

---

⭐ Si este proyecto te resulta útil, ¡no olvides darle una estrella!
