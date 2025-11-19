# 📘 Reporte de Análisis — Clasificación de Especies de Hojas

## 1. Introducción
El objetivo de este análisis es clasificar 99 especies de hojas utilizando 192 características geométricas y de textura. Se emplean técnicas de análisis exploratorio, reducción de dimensionalidad y modelos supervisados, evaluando además la calibración y la robustez frente a ruido.

El dataset contiene:
- **1584 muestras**
- **99 especies**
- **192 características numéricas**
- **Secciones: margin, shape, texture**

---

## 2. Análisis Exploratorio del Dataset (EDA)

### 2.1 Información general
El dataset presenta:

- 1584 muestras
- 195 columnas totales  
- 192 características numéricas  
- 1 columna objetivo (`species`)
- 594 valores faltantes en `species` (corresponden al conjunto de test del Kaggle dataset)

### 2.2 Distribución de especies
Las 99 especies están perfectamente balanceadas en el split de entrenamiento (10 muestras cada una).

### 2.3 Análisis de correlación
Se hallaron **445 pares altamente correlacionados** |r| > 0.9, especialmente dentro del grupo `shape`.

Ejemplos:
- shape1 ↔ shape2 (0.988)
- shape1 ↔ shape64 (0.989)
- shape2 ↔ shape3 (0.989)

Esto confirma redundancia significativa y justifica PCA o selección de características.

### 2.4 Análisis de varianza
La mayoría de características tienen varianza extremadamente baja.

- **Varianza media:** 0.000438  
- **171 características** presentan varianza < 0.001  

Esto sugiere:
- Alta redundancia.
- Variables que aportan poca información individual.
- PCA será beneficioso.

---

## 3. Reducción de Dimensionalidad con PCA

### 3.1 Curva de codo
El gráfico muestra que la varianza explicada se estabiliza después de ~60 componentes.

### 3.2 PCA al 95% de varianza
Al aplicar PCA para retener el 95% de la varianza:

- Componentes seleccionados: **68**
- Tamaño final:
  - Train PCA: (792, 68)
  - Test PCA: (198, 68)

El PCA reduce dimensionalidad en un **65%**, manteniendo la información relevante.

---

## 4. Modelado y Evaluación

Se entrenaron cuatro modelos:

1. Logistic Regression  
2. Random Forest  
3. XGBoost  
4. SVM (kernel RBF)

### 4.1 Métricas principales

| Modelo | Accuracy | Balanced Acc | F1 Macro |
|--------|-----------|-----------------|---------------|
| Logistic Regression | **0.9949** | **0.9949** | **0.9946** |
| Random Forest | 0.9747 | 0.9747 | 0.9730 |
| XGBoost | 0.9393 | 0.9393 | 0.9340 |
| SVM | 0.9798 | 0.9798 | 0.9784 |

### 4.2 Interpretación

- **Logistic Regression es el mejor modelo**:  
  - Interpretable  
  - Lineal  
  - Se beneficia enormemente del PCA
- Random Forest y XGBoost pierden rendimiento tras PCA porque la proyección lineal reduce separabilidad no lineal.
- SVM funciona muy bien pero no supera al modelo lineal.

---

## 5. Calibración de modelos

Se evaluaron dos métricas:

- **Brier Score (macro)**
- **ECE (Expected Calibration Error)**

### Resultados:

| Modelo | Brier | ECE |
|--------|---------|--------|
| Logistic Regression | **0.00028** | **0.00166** |
| Random Forest | 0.00412 | 0.0120 |
| XGBoost | 0.00244 | 0.00676 |
| SVM | 0.00208 | 0.00710 |

### Conclusiones de calibración
- **Logistic Regression es el modelo mejor calibrado por un amplio margen.**
- Los modelos en ensamble tienden a estar subcalibrados sin isotonic/Platt scaling.

---

## 6. Análisis de Robustez al Ruido

Se añadió ruido gaussiano N(0, σ²) con:

σ = 0.01, 0.05, 0.1, 0.2

### Resultados:

Todos los niveles de ruido produjeron:

accuracy = 0.9949

### Interpretación:
- El modelo es **extremadamente robusto** al ruido.
- Esto es esperable porque:
  - PCA elimina dimensiones ruidosas.
  - Logistic Regression “promedia” linealmente, reduciendo sensibilidad al ruido.
- El dataset tras PCA es muy separable linealmente → difícil degradar rendimiento.

---

## 7. Conclusiones Finales

- PCA reduce dimensionalidad de 192 → 68 componentes, eliminando ruido y redundancia.
- Logistic Regression obtiene el mejor rendimiento general:
  - Mayor accuracy y F1
  - Mejor calibración  
  - Máxima robustez al ruido  
- Random Forest y XGBoost pierden información por la proyección lineal del PCA.
- SVM es bueno pero no óptimo.

**Modelo recomendado: Logistic Regression + PCA (95%).**

