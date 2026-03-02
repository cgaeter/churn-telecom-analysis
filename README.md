# 📡 Detección Temprana de Churn en Telecomunicaciones

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.7-orange?logo=scikit-learn)
![Status](https://img.shields.io/badge/Status-Ejercicio%20Académico-yellow)
![Desafío LATAM](https://img.shields.io/badge/Programa-Desafío%20LATAM%20·%20Data%20Science-blueviolet)

> 🎓 **Contexto académico:** Este proyecto corresponde a un ejercicio de clases del programa de **Data Science** en [Desafío LATAM](https://desafiolatam.com/). Los datos son de dominio público y el problema de negocio es simulado con fines pedagógicos. **No representa un caso real de ninguna empresa.**

---

## 📋 Descripción

Análisis de modelos de ensamble aplicados a la **predicción de churn** (abandono de clientes) en una empresa de telecomunicaciones simulada. El objetivo es identificar clientes con alta probabilidad de abandono para facilitar acciones preventivas de retención.

El notebook documenta el **proceso analítico completo**: desde la exploración de datos hasta la interpretación de resultados en términos de negocio.

---

## 🎯 Problema de negocio

| | |
|---|---|
| **¿Qué se predice?** | Si un cliente abandonará el servicio (`Churn = 1`) |
| **¿Por qué importa?** | Retener un cliente cuesta ~5x menos que adquirir uno nuevo |
| **Dataset** | 3.333 clientes · 10 variables · ~14% churn |
| **Tipo de problema** | Clasificación binaria supervisada |

---

## 🔬 Proceso analítico

```
1. EDA  →  2. Preprocesamiento  →  3. Modelado  →  4. Optimización  →  5. Acción
```

| Etapa | Técnicas utilizadas |
|-------|---------------------|
| **EDA** | Distribuciones, boxplots por clase, tasas de churn por segmento, heatmap de correlaciones |
| **Balanceo** | SMOTE (*Synthetic Minority Over-sampling Technique*) |
| **Modelo base** | Árbol de Decisión + GridSearchCV (cv=5) |
| **Ensamble 1** | Bagging Heterogéneo (LR + DT + SVM·rbf + SVM·sigmoid, T=200) |
| **Ensamble 2** | Random Forest + GridSearchCV + estimación OOB |
| **Resultado** | Top 15 clientes con mayor propensión al churn |

---

## 📊 Resultados principales

| Modelo | Accuracy | F1-score | AUC |
|--------|----------|----------|-----|
| Árbol de Decisión | 0.916 | 0.671 | ~0.85 |
| Árbol + SMOTE | 0.867 | 0.604 | — |
| Bagging Heterogéneo (T=200) | 0.774 | 0.474 | — |
| Random Forest Inicial (n=45) | 0.882 | 0.629 | — |
| **Random Forest Optimizado** | **0.882** | **0.633** | **~0.93** |

**Variables más importantes:** `MonthlyCharge` · `DayMins` · `CustServCalls` · `ContractRenewal`

---

## 🛠️ Stack tecnológico

| Herramienta | Uso |
|-------------|-----|
| `pandas` | Manipulación y análisis de datos |
| `numpy` | Operaciones numéricas |
| `matplotlib` + `seaborn` | Visualización estática |
| `scikit-learn` | Modelos, GridSearch, métricas |
| `imbalanced-learn` | SMOTE para balanceo de clases |
| `util_bagging.py` | Utilidad de bagging heterogéneo (provista por el curso) |

---

## 🚀 Cómo ejecutar este proyecto

### 1. Clonar el repositorio
```bash
git clone https://github.com/TU_USUARIO/churn-telecom-analysis.git
cd churn-telecom-analysis
```

### 2. Instalar dependencias
```bash
pip install -r requirements.txt
```

### 3. Abrir el notebook
```bash
jupyter notebook Deteccion_Churn_Telecom_Portfolio.ipynb
```
O abrirlo directamente en **VS Code** con la extensión Jupyter.

---

## 📁 Estructura del repositorio

```
churn-telecom-analysis/
├── Deteccion_Churn_Telecom_Portfolio.ipynb  ← Notebook principal (portfolio)
├── Desafio_Modelos_Ensamble_CGR.ipynb       ← Notebook original del desafío
├── telecom_churn.csv                         ← Dataset (fuente pública)
├── util_bagging.py                           ← Módulo de bagging heterogéneo
├── requirements.txt                          ← Dependencias del proyecto
└── README.md                                 ← Este archivo
```

---

## 👤 Autor

**Cristian G.R.**  
Estudiante · Programa Data Science · Desafío LATAM  
[LinkedIn](#) · [GitHub](#)

---

## 📄 Licencia

Este proyecto fue desarrollado con fines educativos. El dataset es de dominio público.
Los resultados son ilustrativos y no representan asesoría de negocio real.
