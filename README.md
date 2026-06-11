# Smart Grid Stability — Proyecto Final de Machine Learning

**Maestría en Ciencias Computacionales · Facultad de Informática Mazatlán · Universidad Autónoma de Sinaloa**

| | |
|---|---|
| **Estudiante** | Eloisa González Luna |
| **Docente** | Dra. Alma Yadira Quiñonez Carrillo |
| **Dataset** | [Electrical Grid Stability Simulated Data — UCI](https://archive.ics.uci.edu/ml/datasets/Electrical+Grid+Stability+Simulated+Data+) |
| **Lenguaje** | Python 3.10+ |

---

## Descripción

Este proyecto aplica técnicas de **aprendizaje automático supervisado** para clasificar la estabilidad de una red eléctrica inteligente (smart grid). Se comparan seis algoritmos de clasificación con optimización de hiperparámetros, validación cruzada estratificada, análisis Monte Carlo, prueba de Wilcoxon, análisis de sensibilidad de variables y valores SHAP para interpretabilidad del modelo final.

---

## Contenido del repositorio

```
smart-grid-ml/
├── GonzalezLuna_Eloisa_ProyectoFinal_ML.ipynb   # Notebook principal
├── requirements.txt                               # Dependencias pinneadas
├── DATASHEET.md                                   # Ficha técnica del dataset
├── README.md
└── results/
    ├── data/          # Dataset procesado (se genera al ejecutar)
    ├── figures/       # Gráficas exportadas
    ├── tables/        # Tablas CSV y JSON de resultados
    └── models/        # Modelos serializados
```

---

## Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/<tu-usuario>/smart-grid-ml.git
cd smart-grid-ml
```

### 2. Crear entorno virtual e instalar dependencias

```bash
python -m venv venv
source venv/bin/activate        # Linux / macOS
# venv\Scripts\activate         # Windows

pip install -r requirements.txt
```

### 3. Ejecutar el notebook

```bash
jupyter notebook GonzalezLuna_Eloisa_ProyectoFinal_ML.ipynb
```

> **Nota:** El dataset se descarga automáticamente desde UCI en la primera celda. Se requiere conexión a internet.

### Ejecución alternativa (sin interfaz)

```bash
jupyter nbconvert --to notebook --execute GonzalezLuna_Eloisa_ProyectoFinal_ML.ipynb \
        --output GonzalezLuna_Eloisa_ProyectoFinal_ML_ejecutado.ipynb
```

---

## Modelos evaluados

| Modelo | Búsqueda de hiperparámetros |
|---|---|
| Regresión Logística | Grid Search |
| K-Nearest Neighbors | Randomized Search |
| Árbol de Decisión | Grid Search |
| Random Forest | Randomized Search |
| Naive Bayes (Gaussian) | Grid Search |
| SVM | Grid Search (CV=3) |

---

## Análisis incluidos

- Diagnóstico exploratorio (valores faltantes, duplicados, distribuciones)
- Preprocesamiento: codificación, escalado, división 80/20 estratificada
- Optimización de hiperparámetros con validación cruzada estratificada (k=5)
- Comparación de métricas: Accuracy, Precisión, Recall, F1-Score, AUC-ROC, Log-Loss
- Simulación Monte Carlo (estabilidad del modelo seleccionado)
- Intervalos de confianza al 95%
- Prueba de Wilcoxon (significancia estadística)
- Análisis de sensibilidad de variables (permutation importance)
- Curvas de aprendizaje
- Valores SHAP (interpretabilidad)
- Análisis de errores (falsos positivos / falsos negativos)

---

## Resultados exportados

Al finalizar la ejecución del notebook se generan automáticamente en `results/`:

| Archivo | Descripción |
|---|---|
| `data/dataset_procesado.csv` | Dataset limpio y codificado |
| `tables/montecarlo_results.csv` | Métricas por iteración Monte Carlo |
| `tables/sensitivity_results.csv` | Importancia de variables |
| `tables/shap_importance.csv` | Valores SHAP por variable |
| `tables/final_metrics.json` | Métricas del modelo final |
| `tables/confidence_intervals.json` | Intervalos de confianza |
| `tables/wilcoxon_results.json` | Estadístico y p-valor Wilcoxon |
| `tables/experiment_info.json` | Metadatos del experimento |
| `project_summary.txt` | Resumen general del proyecto |

---

## Licencia

Uso académico. Dataset bajo licencia UCI Machine Learning Repository.
