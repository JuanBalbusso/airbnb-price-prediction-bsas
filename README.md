# 🏠 Airbnb Buenos Aires — Price Prediction

[🇬🇧 English](#english-version) · [🇦🇷 Español](#versión-en-español)

---

## English Version

> End-to-end Data Science project: EDA, Machine Learning & Neural Networks to predict optimal nightly rental prices in Buenos Aires.

**Digital House · Data Science Certification** | 2026
*In partnership with Mercado Libre & Globant*

---

### 📌 Problem Statement

Setting the right price on Airbnb is hard: price too high and guests go elsewhere, too low and you leave money on the table. This project builds a **regression model that predicts the optimal nightly price** based on a listing's physical characteristics, location, and availability data.

**Target variable:** `price_capped` — nightly price in USD, capped at P99 to remove extreme outliers.

---

### 📊 Dataset

| Detail | Value |
|---|---|
| Source | Inside Airbnb — Buenos Aires |
| Total listings | **23,729** |
| Original features | **65** |
| Target | `price_capped` (USD/night) |

---

### 🔄 Project Pipeline

```
Raw Data → EDA & Cleaning → Feature Engineering → ML Models + Clustering → Neural Networks → Results
```

### Etapa 1 — EDA & Data Cleaning (`01_airbnb_eda_y_limpieza.ipynb`)
- Distribution analysis: heavily right-skewed prices (outliers > $1,000/night)
- **Strategy:** IQR + P99 capping to control variance without losing valid luxury listings
- Removed variables with >40% missing values
- Enriched dataset with calendar availability data
- Correlation matrix across numeric variables

### Etapa 2 — Feature Engineering & ML Models (`02_Modelado_ML.ipynb`)
- `ColumnTransformer` pipeline: `SimpleImputer` + `StandardScaler` (numeric) / `OneHotEncoder` (categorical)
- Train/Test split: 80/20, `random_state=42`
- Cross-validation: 5-fold on training set
- **3 models evaluated:** Ridge Regression, Random Forest, Gradient Boosting

**Results:**

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Ridge Regression | 32.91 | 44.18 | 0.2862 |
| Random Forest | 21.73 | 35.45 | 0.5416 |
| **GBR (GridSearchCV)** ⭐ | **20.81** | **33.40** | **0.6759** |

**KMeans Clustering (k=3):** Market segmentation into 3 segments:
- 🟢 **Economic** — Studios in peripheral zones. ~$40/night.
- 🔵 **Standard** — Apartments in Palermo, San Telmo, Belgrano. ~$90/night.
- 🔴 **Premium** — Houses & PHs in tourist zones. ~$200+/night.

### Etapa 3 — Neural Networks (`03_Red_Neuronal.ipynb`)
3 MLP architectures built with **TensorFlow/Keras**, all using the same preprocessing pipeline for fair comparison:

| Architecture | R² | MAE | Notes |
|---|---|---|---|
| Baseline MLP | 0.5791 | 22.85 | Dense 128 → 64. Fast convergence. |
| **Regularized MLP** ⭐ | **0.6179** | **21.58** | Dropout + BatchNorm. Best generalization. |
| Optimized MLP | 0.5620 | 23.54 | L2 regularization. Over-constrained. |

---

### 🔍 Key Finding — Data Leakage Detected

During feature importance analysis, `avg_calendar_price` dominated with **68.7% importance** — but this variable is *derived from the price itself*, making it unavailable at prediction time for a new listing.

**Top legitimate features:** `accommodates` (8.0%), `bedrooms` (5.0%), `bathrooms` (3.5%), `neighbourhood` (3.0%)

> Identifying this leakage proactively demonstrates critical model interpretation skills — a real-world scenario where a model may appear to perform well but fails in production.

---

### 🏆 Final Results

| Model | R² | Winner? |
|---|---|---|
| GBR (GridSearchCV) | **0.6759** | ✅ Best overall |
| MLP Regularized | 0.6179 | ✅ Best Neural Network |
| Random Forest | 0.5416 | — |
| Ridge Regression | 0.2862 | — |

**Conclusion:** GBR with GridSearchCV wins by capturing complex non-linear relationships. The Regularized MLP gets very close (R²=0.6179), validating that neural networks are competitive on tabular data when properly regularized.

---

### 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3 |
| Data manipulation | pandas, numpy |
| Visualization | matplotlib, seaborn |
| Machine Learning | scikit-learn (Ridge, RandomForest, GBR, KMeans, GridSearchCV) |
| Deep Learning | TensorFlow / Keras |
| Preprocessing | ColumnTransformer, StandardScaler, OneHotEncoder, SimpleImputer |
| Environment | Jupyter Notebook |

---

### 📁 Repository Structure

```
airbnb-price-prediction-bsas/
│
├── notebooks/
│   ├── 01_airbnb_eda_y_limpieza.ipynb      # EDA, cleaning & outlier treatment
│   ├── 02_Modelado_ML.ipynb                # ML models + KMeans clustering
│   └── 03_Red_Neuronal.ipynb              # Neural network architectures
│
├── data/
│   └── README.md                           # Dataset description & source
│
├── presentation/
│   └── Presentacion_AirBnb.pdf            # Project presentation slides
│
├── docs/
│   └── Documentacion_Desafio_Final.docx   # Full technical documentation
│
├── requirements.txt
└── README.md
```

---

### 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/JuanBalbusso/airbnb-price-prediction-bsas.git
cd airbnb-price-prediction-bsas

# Install dependencies
pip install -r requirements.txt

# Open notebooks in order
jupyter notebook notebooks/01_airbnb_eda_y_limpieza.ipynb
```

> **Note:** Run the notebooks in order (01 → 02 → 03) since each one builds on the cleaned dataset from the previous step.

---

### 📈 Next Steps

- Exclude `avg_calendar_price` and engineer alternative features from location and property characteristics
- Test XGBoost and LightGBM for performance comparison
- Explore embeddings for high-cardinality categorical variables (neighbourhood)
- Deploy the best model as a **REST API with FastAPI**

---

### 👤 Author

**Juan Balbusso**
Data Science & AI Engineer | Córdoba, Argentina
[LinkedIn](https://linkedin.com/in/juanbalbusso) · [GitHub](https://github.com/JuanBalbusso)

*Final project — Digital House Data Science Certification · 2026*
*Powered by data from [Inside Airbnb](http://insideairbnb.com/)*

---
---

## Versión en Español

> Proyecto de Data Science end-to-end: EDA, Machine Learning y Redes Neuronales para predecir el precio óptimo de alquileres temporarios en Buenos Aires.

**Digital House · Certificación en Data Science** | 2026
*En asociación con Mercado Libre & Globant*

---

### 📌 Problema de Negocio

Fijar el precio correcto en Airbnb es difícil: muy alto espanta huéspedes, muy bajo deja dinero sobre la mesa. Este proyecto construye un **modelo de regresión que predice el precio óptimo por noche** a partir de las características físicas del inmueble, la ubicación y los datos de disponibilidad.

**Variable objetivo:** `price_capped` — precio por noche en USD, con capping al P99 para eliminar outliers extremos.

---

### 📊 Dataset

| Detalle | Valor |
|---|---|
| Fuente | Inside Airbnb — Buenos Aires |
| Total de listings | **23.729** |
| Features originales | **65** |
| Variable objetivo | `price_capped` (USD/noche) |

---

### 🔄 Pipeline del Proyecto

```
Datos crudos → EDA & Limpieza → Feature Engineering → Modelos ML + Clustering → Redes Neuronales → Resultados
```

### Etapa 1 — EDA y Limpieza de Datos (`01_airbnb_eda_y_limpieza.ipynb`)
- Análisis de distribución: precios muy sesgados hacia la derecha (outliers > $1.000/noche)
- **Estrategia:** capping IQR + P99 para controlar la varianza sin perder listings de lujo válidos
- Eliminación de variables con >40% de valores nulos
- Enriquecimiento del dataset con datos de disponibilidad del calendario
- Matriz de correlación entre variables numéricas

### Etapa 2 — Feature Engineering y Modelos ML (`02_Modelado_ML.ipynb`)
- Pipeline con `ColumnTransformer`: `SimpleImputer` + `StandardScaler` (numéricas) / `OneHotEncoder` (categóricas)
- Split 80/20, `random_state=42`
- Cross-validation 5-fold sobre el conjunto de entrenamiento
- **3 modelos evaluados:** Ridge Regression, Random Forest, Gradient Boosting

**Resultados:**

| Modelo | MAE | RMSE | R² |
|---|---|---|---|
| Ridge Regression | 32,91 | 44,18 | 0,2862 |
| Random Forest | 21,73 | 35,45 | 0,5416 |
| **GBR (GridSearchCV)** ⭐ | **20,81** | **33,40** | **0,6759** |

**Clustering KMeans (k=3):** Segmentación del mercado en 3 grupos:
- 🟢 **Económico** — Estudios y monoambientes en zonas periféricas. ~$40/noche.
- 🔵 **Estándar** — Departamentos en Palermo, San Telmo, Belgrano. ~$90/noche.
- 🔴 **Premium** — Casas y PHs en zonas turísticas. ~$200+/noche.

### Etapa 3 — Redes Neuronales (`03_Red_Neuronal.ipynb`)
3 arquitecturas MLP con **TensorFlow/Keras**, todas usando el mismo pipeline de preprocesamiento para una comparación justa:

| Arquitectura | R² | MAE | Notas |
|---|---|---|---|
| MLP Baseline | 0,5791 | 22,85 | Dense 128 → 64. Convergencia rápida. |
| **MLP Regularizado** ⭐ | **0,6179** | **21,58** | Dropout + BatchNorm. Mejor generalización. |
| MLP Optimizado | 0,5620 | 23,54 | Regularización L2. Sobre-restringido. |

---

### 🔍 Hallazgo Crítico — Data Leakage Identificado

Durante el análisis de importancia de features, `avg_calendar_price` dominó con **68,7% de importancia** — pero esta variable *está derivada del precio mismo*, por lo que no estaría disponible al predecir el precio de un listing nuevo.

**Top features legítimas:** `accommodates` (8,0%), `bedrooms` (5,0%), `bathrooms` (3,5%), `neighbourhood` (3,0%)

> Identificar este leakage de forma proactiva demuestra capacidad de interpretación crítica del modelo — un escenario real donde un modelo parece funcionar bien pero fallaría en producción.

---

### 🏆 Resultados Finales

| Modelo | R² | ¿Ganador? |
|---|---|---|
| GBR (GridSearchCV) | **0,6759** | ✅ Mejor overall |
| MLP Regularizado | 0,6179 | ✅ Mejor Red Neuronal |
| Random Forest | 0,5416 | — |
| Ridge Regression | 0,2862 | — |

**Conclusión:** El GBR con GridSearchCV gana por su capacidad de capturar relaciones no lineales complejas. El MLP Regularizado se acerca mucho (R²=0,6179), lo que valida que las redes neuronales son competitivas en datos tabulares cuando se regularizan correctamente.

---

### 🛠️ Stack Tecnológico

| Categoría | Herramientas |
|---|---|
| Lenguaje | Python 3 |
| Manipulación de datos | pandas, numpy |
| Visualización | matplotlib, seaborn |
| Machine Learning | scikit-learn (Ridge, RandomForest, GBR, KMeans, GridSearchCV) |
| Deep Learning | TensorFlow / Keras |
| Preprocesamiento | ColumnTransformer, StandardScaler, OneHotEncoder, SimpleImputer |
| Entorno | Jupyter Notebook |

---

### 📁 Estructura del Repositorio

```
airbnb-price-prediction-bsas/
│
├── notebooks/
│   ├── 01_airbnb_eda_y_limpieza.ipynb      # EDA, limpieza y tratamiento de outliers
│   ├── 02_Modelado_ML.ipynb                # Modelos ML + clustering KMeans
│   └── 03_Red_Neuronal.ipynb              # Arquitecturas de redes neuronales
│
├── data/
│   └── README.md                           # Descripción y fuente del dataset
│
├── presentation/
│   └── Presentacion_AirBnb.pdf            # Slides de presentación del proyecto
│
├── docs/
│   └── Documentacion_Desafio_Final.docx   # Documentación técnica completa
│
├── requirements.txt
└── README.md
```

---

### 🚀 Cómo Ejecutar

```bash
# Clonar el repositorio
git clone https://github.com/JuanBalbusso/airbnb-price-prediction-bsas.git
cd airbnb-price-prediction-bsas

# Instalar dependencias
pip install -r requirements.txt

# Abrir los notebooks en orden
jupyter notebook notebooks/01_airbnb_eda_y_limpieza.ipynb
```

> **Nota:** Ejecutar los notebooks en orden (01 → 02 → 03) ya que cada uno depende del dataset limpio generado en el paso anterior.

---

### 📈 Próximos Pasos

- Excluir `avg_calendar_price` y construir features alternativas derivadas de la ubicación y características del inmueble
- Probar XGBoost y LightGBM para comparación de rendimiento
- Explorar embeddings para variables categóricas de alta cardinalidad (neighbourhood)
- Desplegar el mejor modelo como **API REST con FastAPI**

---

### 👤 Autor

**Juan Balbusso**
Data Science & AI Engineer | Córdoba, Argentina
[LinkedIn](https://linkedin.com/in/juanbalbusso) · [GitHub](https://github.com/JuanBalbusso)

*Proyecto final — Certificación en Data Science · Digital House · 2026*
*Datos provistos por [Inside Airbnb](http://insideairbnb.com/)*
