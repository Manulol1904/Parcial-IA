# Clasificación de Especies de Hojas con Machine Learning  
**Proyecto de análisis, reducción de dimensionalidad y modelado supervisado**

## 📌 Descripción del Proyecto
Este proyecto tiene como objetivo desarrollar un pipeline completo de Machine Learning para clasificar hojas en **99 especies diferentes**, utilizando un dataset con **192 características numéricas** relacionadas con el margen, forma y textura de las hojas.

El enfoque se centra en:
- Limpieza y análisis exploratorio del dataset  
- Reducción de dimensionalidad (PCA)  
- Entrenamiento de varios modelos de clasificación  
- Evaluación de probabilidades y calibración  
- Análisis de sensibilidad al ruido  
- Identificación de errores y conclusiones  

---

## 📂 Contenido del Proyecto
El notebook incluye los siguientes módulos principales:

### 1. **Análisis Exploratorio (EDA)**
- Información general del dataset  
- Distribución de especies  
- Estadísticas descriptivas  
- Matrices de correlación  
- Detección de características altamente correlacionadas (|r| > 0.9)  
- Análisis de varianza de cada atributo  
- Correlación de cada feature con la variable objetivo (*species*)

### 2. **Preprocesamiento**
- Escalado con `StandardScaler`  
- Reducción de dimensionalidad con `PCA` (95% varianza explicada)  
- Reducción final: 192 → **68 componentes principales**

### 3. **Entrenamiento de Modelos**
Se entrenaron y compararon los siguientes clasificadores:
- Logistic Regression (multinomial)
- Random Forest
- XGBoost
- Support Vector Machine (SVM)

Se utilizaron métricas:
- Accuracy  
- Balanced Accuracy  
- Macro F1  
- Brier Score  
- Expected Calibration Error (ECE)  
- Validation Cross-Validation (5 folds)

### 4. **Calibración de Probabilidades**
Se aplicó:
- CalibratedClassifierCV con método **sigmoid**
- Curvas de calibración

### 5. **Robustez del Modelo**
Se realizó una **prueba de sensibilidad al ruido** añadiendo ruido gaussiano:
- σ = 0.01, 0.05, 0.1, 0.2  
Resultados: el modelo mantuvo alto rendimiento incluso con ruido moderado.

### 6. **Análisis de Errores**
- Identificación de instancias mal clasificadas  
- Comparación entre predicción y etiqueta real  
- Matriz de confusión visual

### 7. **Conclusiones**
- Logistic Regression fue el mejor modelo  
- PCA mejoró eficiencia sin sacrificar precisión  
- El modelo es robusto al ruido y está bien calibrado  

---

## 🧠 Modelo Final
**Modelo ganador:** Logistic Regression (multinomial)  
- Accuracy: ~0.995  
- F1 Macro: ~0.995  
- Brier Score: 0.00028  
- ECE Macro ≈ 0.0017  
- Robustez al ruido: excelente  

Este modelo fue utilizado para las conclusiones principales.

---

Autor: Manuel Alejandro Lozano Hernández
