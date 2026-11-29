# 1. make_pipeline vs. Pipeline: ¿cuál es la diferencia?
---

Hacen exactamente lo mismo por dentro (crean un objeto Pipeline secuencial), pero `make_pipeline` es un atajo más rápido y limpio porque genera los nombres de los pasos automáticamente en minúsculas según el nombre de la clase.

- Con `Pipeline` (manual): Tú eliges los nombres de cada paso (ej. 'imputer', 'model'). Es útil cuando tienes pasos repetidos o quieres nombres descriptivos propios.

- Con `make_pipeline` (automático): No escribes tuplas de nombres; solo pasas los objetos separados por comas.

```Python
# Con Pipeline (tú pones los nombres)
pipe_a = Pipeline(steps=[
    ('rf', RandomForestClassifier(n_estimators=100))
])

# Con make_pipeline (Scikit-Learn pone 'randomforestclassifier' automáticamente)
pipe_b = make_pipeline(RandomForestClassifier(n_estimators=100))
```

# 2. ¿Por qué scoring='accuracy' y no un error negativo?
---

Porque este problema es de **CLASIFICACIÓN**, no de **REGRESIÓN**.

- **Regresión** (ej. predecir el precio de una casa en dólares): Predices números continuos. Ahí mides cuánto te equivocaste con métricas de error como MAE, MSE o RMSE (y en cross_val_score usas 'neg_mean_absolute_error' o 'neg_mean_squared_error').

- **Clasificación** (ej. predecir si un cliente comprará o no, o qué categoría es y): Predices etiquetas/clases. Ahí no tiene sentido calcular un "error cuadrático" entre categorías; lo natural es medir qué porcentaje de predicciones acertó el modelo.

El accuracy (exactitud) es simplemente la proporción de aciertos:
$$\text{Accuracy} = \frac{\text{Predicciones correctas}}{\text{Total de predicciones}}$$


# 3. ¿Por qué 98 % resulta sospechoso aquí y 83 % tiene más sentido?
---

- **El 98 % es una señal de alerta**: Como viste en el ejemplo, cuando un modelo salta de golpe a cifras cercanas al 98–100 % en una tarea con señales ruidosas o complejas (como predecir aprobación crediticia con datos de solicitantes), conviene sospechar de data leakage o de que el modelo está aprovechando un atajo que no existirá al predecir casos nuevos.

- **El 83 % es un punto de partida mucho más creíble**: Al quitar las variables sospechosas, el modelo deja de "hacer trampa" con información posterior a la aprobación y refleja mejor cuánto logra separar aprobados vs. no aprobados con los datos legítimos disponibles.


# 4. ¿Cómo saber si un accuracy es "aceptable" o "aspirable"?
---

En vez de perseguir un número mágico fijo, evalúalo contra estas referencias prácticas:

- El baseline trivial (lo mínimo): Si el 80 % de las personas en el dataset no tienen tarjeta aprobada, un modelo tonto que prediga siempre "no aprobada" sacaría 80 % de accuracy sin aprender nada. Tu modelo tiene que superar con claridad ese umbral base.

- Un modelo simple inicial (baseline de ML): Comparar tu `RandomForestClassifier` (83 %) contra algo sencillo como una `LogisticRegression` con las mismas columnas limpias te dice si realmente estás ganando poder predictivo.

- El contexto del negocio / dominio: En aplicaciones médicas, fraude o riesgo financiero, el accuracy por sí solo puede quedarse corto si hay clases desbalanceadas o si un falso positivo cuesta mucho más que un falso negativo (ahí entran métricas como precision, recall, F1 o ROC-AUC).

- El techo práctico del problema: El "máximo aspirable" real viene dado por la calidad y predictibilidad de tus variables (X) y por el ruido inherente del fenómeno. A veces subir de 83 % a 86 % requiere buena ingeniería de características (feature engineering) y ajuste de hiperparámetros, y pasar de ahí puede dar rendimientos decrecientes.


# 5. ¿Cuales son todos los tipos de Data Leakage?
---
El texto menciona: "There are two main types of leakage: target leakage and train-test contamination."
Entonces ¿hay más?


# 6. ¿Que es la ingenieria de caracteristicas?
---