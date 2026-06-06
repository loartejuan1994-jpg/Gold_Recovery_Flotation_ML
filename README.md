# 🏅 GoldYield Intelligence
### Predicción de Recuperación de Oro en Procesos de Flotación y Purificación

![Python](https://img.shields.io/badge/Python-3.9+-blue?logo=python)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange?logo=scikit-learn)
![Status](https://img.shields.io/badge/Status-Completado-green)
![sMAPE](https://img.shields.io/badge/sMAPE%20Total-9.12%25-brightgreen)

---

## 📋 Descripción

Modelo de Machine Learning que predice la cantidad de oro recuperado en **dos etapas críticas** del proceso metalúrgico de una planta minera:

- **`rougher.output.recovery`** → Recuperación en la etapa de flotación
- **`final.output.recovery`** → Recuperación en la etapa final de purificación

El modelo permite a la empresa anticipar el rendimiento del proceso, optimizar el uso de reactivos y reducir costos operativos antes de que finalice el ciclo productivo.

---

## 🎯 Objetivos

- Construir un pipeline ML completo end-to-end para predicción de recuperación de oro
- Evaluar múltiples modelos usando validación cruzada con métrica sMAPE ponderada
- Identificar las variables más relevantes del proceso metalúrgico
- Reducir el error de predicción mediante ajuste de hiperparámetros

---

## 📊 Resultados

| Métrica | Valor |
|---------|-------|
| **Mejor Modelo** | Random Forest (`min_samples_leaf=2`) |
| **sMAPE Rougher (test)** | 4.74% |
| **sMAPE Final (test)** | 10.58% |
| **sMAPE Total (test)** | **9.12%** |
| **sMAPE Total (CV)** | 6.27% |
| **Mejora vs Baseline** | -4.46 puntos vs DummyRegressor |

---

## 🗂️ Estructura del Proyecto

```
GoldYield-Intelligence/
│
├── Gold_Recovery_Flotation_ML.ipynb   ← Notebook principal
├── README.md                          ← Este archivo
│
├── datasets/
│   ├── gold_recovery_train.csv        ← Dataset entrenamiento (con targets)
│   ├── gold_recovery_test.csv         ← Dataset prueba (sin targets)
│   └── gold_recovery_full.csv         ← Dataset fuente completo
```

---

## 🔄 Pipeline del Proyecto

```
1. PREPARACIÓN DE DATOS
   ├── Carga de 3 datasets (train / test / full)
   ├── Verificación del cálculo de recuperación (EAM = 0.000000) ✅
   ├── Identificación de 34 columnas ausentes en test
   ├── Imputación de nulos con mediana (36,587 nulos en full)
   └── Eliminación de 2,051 anomalías usando full como referencia

2. ANÁLISIS EXPLORATORIO (EDA)
   ├── Concentración de Au, Ag, Pb por etapa de purificación
   ├── Distribución de tamaño de partículas: Train vs Test
   └── Detección de anomalías en concentraciones totales

3. CONSTRUCCIÓN DEL MODELO
   ├── Definición de sMAPE y sMAPE ponderado (25% rougher + 75% final)
   ├── Selección de 52 features compartidas entre train y test
   ├── Comparación de 5 modelos con KFold (5 folds)
   ├── Búsqueda de hiperparámetros con RandomizedSearchCV (descartada)
   ├── Análisis de Feature Importances
   ├── Evaluación final en test
   └── Reducción de overfitting con min_samples_leaf=2
```

---

## 🏆 Comparación de Modelos

| Modelo | sMAPE Rougher | sMAPE Final | sMAPE Total |
|--------|---------------|-------------|-------------|
| **Random Forest** 🥇 | 3.0351 | 7.3489 | **6.2705** |
| Gradient Boosting | 4.1023 | 8.6064 | 7.4804 |
| Decision Tree | 4.2529 | 10.2292 | 8.7351 |
| Linear Regression | 5.1878 | 10.1317 | 8.8957 |
| Dummy (Baseline) | 7.1161 | 11.9340 | 10.7295 |

---

## 🔍 Features más Importantes

### Target: final.output.recovery (peso 75%)
| Ranking | Feature | Importancia |
|---------|---------|-------------|
| 1° | primary_cleaner.input.sulfate | 11.9% |
| 2° | rougher.input.feed_ag | 11.2% |
| 3° | rougher.input.feed_au | 8.9% |

### Target: rougher.output.recovery (peso 25%)
| Ranking | Feature | Importancia |
|---------|---------|-------------|
| 1° | secondary_cleaner.state.floatbank4_b_air | 15.5% |
| 2° | primary_cleaner.input.sulfate | 10.3% |
| 3° | rougher.state.floatbank10_d_air | 7.0% |

---

## 📈 Métrica de Evaluación

$$sMAPE = \frac{1}{N} \sum_{i=1}^{N} \frac{|y_i - \hat{y}_i|}{(|y_i| + |\hat{y}_i|) / 2} \times 100\%$$

$$sMAPE_{final} = 25\% \times sMAPE(rougher) + 75\% \times sMAPE(final)$$

La etapa final tiene **3 veces más peso** que rougher porque determina directamente el valor económico de la producción.

---

## 🛠️ Tecnologías

| Librería | Uso |
|----------|-----|
| `pandas` | Manipulación de datos |
| `numpy` | Cálculos numéricos |
| `scikit-learn` | Modelos ML y validación |
| `matplotlib` | Visualizaciones |
| `seaborn` | Gráficas estadísticas |

---

## ▶️ Cómo Ejecutar

```bash
# 1. Clonar el repositorio
git clone https://github.com/tu-usuario/GoldYield-Intelligence.git
cd GoldYield-Intelligence

# 2. Instalar dependencias
pip install pandas numpy scikit-learn matplotlib seaborn jupyter

# 3. Ejecutar el notebook
jupyter notebook Gold_Recovery_Flotation_ML.ipynb
```

> **Nota:** Los datasets deben estar en `/datasets/` o ajustar las rutas en la celda de carga de datos.

---

## 💡 Conclusiones Clave

- **Random Forest** superó al baseline en **4.46 puntos de sMAPE**
- La **composición del feed** (Au, Ag, sulfato) es el factor más determinante para la recuperación final
- El **control del flujo de aire** en las celdas de flotación es crítico para la etapa rougher
- Se identificó overfitting moderado (+2.89 CV vs test), reducido a +2.85 con `min_samples_leaf=2`
- `RandomizedSearchCV` empeoró el modelo (11.55 vs 6.27) — los parámetros por defecto fueron óptimos

---

## 📁 Dataset

Los datos provienen de una planta de procesamiento de minerales y están disponibles en:
- [gold_recovery_train.csv](https://practicum-content.s3.us-west-1.amazonaws.com/datasets/gold_recovery_train.csv)
- [gold_recovery_test.csv](https://practicum-content.s3.us-west-1.amazonaws.com/datasets/gold_recovery_test.csv)
- [gold_recovery_full.csv](https://practicum-content.s3.us-west-1.amazonaws.com/datasets/gold_recovery_full.csv)

---

## 👤 Autor

**Juan Carlos Buri** — Junior Data Scientist | Geology & Mining Engineer

Proyecto desarrollado como parte del programa **Data Scientist — TripleTen Bootcamp 2026**

