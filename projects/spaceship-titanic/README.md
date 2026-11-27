# Spaceship Titanic: clasificación con XGBoost

Proyecto de la competición de Kaggle [Spaceship Titanic](https://www.kaggle.com/competitions/spaceship-titanic). El objetivo es predecir qué pasajeros fueron transportados a otra dimensión (`Transported`) a partir de 14 variables (planeta de origen, cabina, gasto a bordo, criosueño, etc.).

**Notebook en Kaggle:** [PEGA AQUÍ EL ENLACE PÚBLICO]

## Resumen

- **Datos:** 8.000 pasajeros en el conjunto de entrenamiento, con variables numéricas y categóricas y valores nulos en casi todas ellas.
- **Variable objetivo:** binaria y equilibrada (aprox. 50 % / 50 %).
- **Modelo:** `XGBClassifier` con early stopping sobre un conjunto de validación.
- **Resultado:** Accuracy [X] y F1 [X] en validación (baseline: [X] / [X]).

## Enfoque

1. **Análisis exploratorio:** distribución de variables, valores nulos, correlaciones, asimetría del gasto (muchos ceros y valores extremos) y outliers.
2. **Preprocesado:** relleno de categóricas con `"None"`, one-hot encoding con `get_dummies` y imputación por mediana ajustada solo sobre el conjunto de entrenamiento (para evitar fuga de información).
3. **Baseline:** XGBoost con `max_depth=3`.
4. **Mejoras probadas:**
   - Transformación logarítmica del gasto: no cambia las métricas, algo esperable en modelos basados en árboles, que son invariantes a transformaciones monótonas.
   - Ajuste manual de hiperparámetros (`max_depth=4`): mejora ligera de F1 y accuracy.
5. **Interpretación:** importancia de variables y análisis de errores. `CryoSleep` es la variable más influyente, y el modelo falla sobre todo en pasajeros que no estaban en criosueño.

## Qué aprendí

- Por qué la transformación logarítmica no aporta nada a los modelos de árboles.
- Cómo evitar fuga de información en la imputación (ajustar solo con entrenamiento).
- Que el análisis de errores en clasificación es más útil segmentando por variables clave que mirando el error absoluto.

## Próximos pasos

- Feature engineering: separar `Cabin` (cubierta/número/lado), agrupar por `PassengerId`, crear un gasto total.
- Validación cruzada en lugar de un único *split*.
- Explicabilidad con SHAP para analizar el efecto de cada variable en las predicciones.

## Cómo ejecutarlo

```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn
```

Descarga `train.csv` desde la página de la competición y ajusta la ruta en la primera celda del notebook.

## Tecnologías

Python, pandas, NumPy, scikit-learn, XGBoost, matplotlib, seaborn.
