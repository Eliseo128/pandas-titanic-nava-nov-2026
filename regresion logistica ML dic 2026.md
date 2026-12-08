# 🚦 Regresión Logística aplicada al Transporte

¡Excelente tema! Vamos a construir un modelo de ML que prediga si un viaje en transporte público **llegará tarde o no**, usando regresión logística. Esto es muy real: empresas de transporte usan esto para alertar a usuarios y optimizar rutas. 🚌

---

## 📋 Diccionario de Datos

| Variable | Tipo | Descripción | Valores |
|---|---|---|---|
| `hora_salida` | int | Hora del día (0-23) | 6 a 22 |
| `dia_semana` | int | Día de la semana | 0=Lun ... 6=Dom |
| `clima` | int | Condición climática | 0=Despejado, 1=Lluvia, 2=Niebla |
| `distancia_km` | float | Distancia del viaje | 1.0 - 40.0 |
| `pasajeros` | int | Pasajeros a bordo | 5 - 80 |
| `trafico` | int | Nivel de tráfico | 0=Bajo, 1=Medio, 2=Alto |
| **`llego_tarde`** | int | **Variable objetivo** | 0=No, 1=Sí |

---

## Paso 1️⃣ — Crear el diccionario de datos

```python
import numpy as np
import pandas as pd

datos = {
    "hora_salida":   [7, 8, 9, 18, 19, 7, 8, 6, 22, 17,
                      8, 9, 18, 7, 19, 6, 8, 17, 18, 22],
    "dia_semana":    [0, 0, 1, 1, 2, 2, 3, 3, 4, 4,
                      5, 5, 6, 0, 1, 2, 3, 4, 5, 6],
    "clima":         [0, 1, 0, 0, 2, 1, 0, 0, 0, 1,
                      0, 2, 1, 0, 0, 1, 0, 0, 1, 0],
    "distancia_km":  [5.0, 12.0, 8.5, 20.0, 25.0, 3.0, 15.0, 4.0, 30.0, 10.0,
                      6.0, 18.0, 22.0, 5.5, 28.0, 3.5, 14.0, 9.0, 19.0, 35.0],
    "pasajeros":     [40, 60, 35, 70, 50, 20, 65, 15, 30, 45,
                      25, 55, 60, 30, 75, 10, 50, 35, 65, 20],
    "trafico":       [1, 2, 1, 2, 2, 1, 2, 0, 0, 1,
                      0, 2, 2, 1, 2, 0, 1, 1, 2, 0],
    "llego_tarde":   [1, 1, 0, 1, 1, 0, 1, 0, 0, 0,
                      0, 1, 1, 0, 1, 0, 0, 0, 1, 0],
}

print(f"Total de registros: {len(datos['hora_salida'])}")
```

> 💡 Tenemos **20 viajes históricos**. En un proyecto real tendrías miles, pero para aprender funciona perfecto.

---

## Paso 2️⃣ — Convertir el diccionario a CSV

```python
df = pd.DataFrame(datos)
df.to_csv("viajes_transporte.csv", index=False)
print("✅ Archivo 'viajes_transporte.csv' creado")
print(df.head())
```

**Salida esperada:**
```
✅ Archivo 'viajes_transporte.csv' creado
   hora_salida  dia_semana  clima  distancia_km  pasajeros  trafico  llego_tarde
0            7           0      0           5.0         40        1            1
1            8           0      1          12.0         60        2            1
2            9           1      0           8.5         35        1            0
...
```

---

## Paso 3️⃣ — Cargar y explorar el CSV

```python
df = pd.read_csv("viajes_transporte.csv")

print("📊 Dimensiones:", df.shape)
print("\n📈 Estadísticas descriptivas:")
print(df.describe())

print("\n⚖️ Distribución de la variable objetivo:")
print(df["llego_tarde"].value_counts())
```

> 🔍 Verifica que no haya valores nulos con `df.isnull().sum()`.

---

## Paso 4️⃣ — Separar variables X (features) e y (objetivo)

```python
from sklearn.model_selection import train_test_split

X = df.drop("llego_tarde", axis=1)   # Todas las columnas menos la objetivo
y = df["llego_tarde"]                # Solo la etiqueta

# Dividir: 70% entrenamiento, 30% prueba
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=42, stratify=y
)

print(f"Entrenamiento: {X_train.shape[0]} viajes")
print(f"Prueba:        {X_test.shape[0]} viajes")
```

---

## Paso 5️⃣ — Escalar los datos (¡paso clave!)

La regresión logística funciona mejor cuando las variables están en la misma escala. `distancia_km` (1-40) y `pasajeros` (5-80) no deben dominar sobre `clima` (0-2).

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)  # Aprende media y desviación
X_test_scaled  = scaler.transform(X_test)       # Aplica la misma escala

print("✅ Datos normalizados")
print(f"Media antes:  {X_train['distancia_km'].mean():.2f}")
print(f"Media después: {X_train_scaled[:, 3].mean():.2f}")  # ≈ 0
```

> ⚠️ **Regla de oro:** `fit_transform` SOLO en train. En test usa `transform` para no "contaminar" el modelo con info de prueba.

---

## Paso 6️⃣ — Entrenar el modelo de Regresión Logística

```python
from sklearn.linear_model import LogisticRegression

modelo = LogisticRegression(max_iter=1000, random_state=42)
modelo.fit(X_train_scaled, y_train)

print("✅ Modelo entrenado")
print(f"Coeficientes (peso de cada variable):")
for nombre, coef in zip(X.columns, modelo.coef_[0]):
    print(f"  {nombre:15s}: {coef:+.3f}")
```

**Interpretación de coeficientes:**
- **Positivo** ➡️ aumenta la probabilidad de llegar tarde
- **Negativo** ➡️ disminuye la probabilidad

Ejemplo típico: `trafico` tendrá coeficiente **positivo grande** (más tráfico = más retrasos) y `dia_semana` (fin de semana) **negativo**.

---

## Paso 7️⃣ — Evaluar el modelo

```python
from sklearn.metrics import accuracy_score, classification_report, confusion_matrix

y_pred = modelo.predict(X_test_scaled)

print(f"🎯 Precisión (accuracy): {accuracy_score(y_test, y_pred):.2%}\n")
print("📋 Reporte de clasificación:")
print(classification_report(y_test, y_pred, target_names=["A tiempo", "Tarde"]))
print("🧮 Matriz de confusión:")
print(confusion_matrix(y_test, y_pred))
```

> 💡 Con solo 20 datos la precisión puede variar. En producción con miles de viajes, un modelo así alcanza 80-90%.

---

## Paso 8️⃣ — Graficar los resultados 📊

### Gráfica 1: Matriz de confusión + Importancia de variables

```python
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.metrics import confusion_matrix

fig, axes = plt.subplots(1, 2, figsize=(14, 5))

# --- Matriz de confusión ---
cm = confusion_matrix(y_test, y_pred)
sns.heatmap(cm, annot=True, fmt="d", cmap="Blues",
            xticklabels=["A tiempo", "Tarde"],
            yticklabels=["A tiempo", "Tarde"], ax=axes[0])
axes[0].set_title("Matriz de Confusión")
axes[0].set_xlabel("Predicción")
axes[0].set_ylabel("Real")

# --- Importancia de variables ---
importancias = np.abs(modelo.coef_[0])
colores = ["green" if c > 0 else "red" for c in modelo.coef_[0]]
axes[1].barh(X.columns, modelo.coef_[0], color=colores)
axes[1].set_title("Peso de cada variable en el modelo")
axes[1].set_xlabel("Coeficiente (verde = aumenta retrasos)")
axes[1].axvline(0, color="black", linewidth=0.8)

plt.tight_layout()
plt.savefig("resultados_transporte.png", dpi=100)
plt.show()
```

### Gráfica 2: Probabilidad de llegar tarde según el tráfico

```python
# Generamos escenarios variando SOLO el tráfico y fijando lo demás
trafico_vals = [0, 1, 2]
etiquetas = ["Bajo", "Medio", "Alto"]

escenarios = []
for t in trafico_vals:
    fila = X_train.mean().copy()  # Viaje "promedio"
    fila["trafico"] = t
    escenarios.append(fila)

escenarios_scaled = scaler.transform(pd.DataFrame(escenarios))
probs = modelo.predict_proba(escenarios_scaled)[:, 1]

plt.figure(figsize=(7, 4))
plt.bar(etiquetas, probs, color=["#2ecc71", "#f39c12", "#e74c3c"])
plt.ylabel("Probabilidad de llegar tarde")
plt.title("🚦 Impacto del tráfico en los retrasos")
for i, p in enumerate(probs):
    plt.text(i, p + 0.02, f"{p:.0%}", ha="center", fontweight="bold")
plt.ylim(0, 1.1)
plt.grid(axis="y", alpha=0.3)
plt.tight_layout()
plt.show()
```

Verás algo como: **Bajo ≈ 10%** → **Medio ≈ 40%** → **Alto ≈ 75%**. ¡Interpretable y útil! 🚦

---

## Paso 9️⃣ — Uso práctico: predecir un viaje nuevo

```python
# Escenario: lunes 8 AM, llueve, 25 km, 70 pasajeros, tráfico alto
viaje_nuevo = pd.DataFrame([{
    "hora_salida": 8, "dia_semana": 0, "clima": 1,
    "distancia_km": 25.0, "pasajeros": 70, "trafico": 2
}])

viaje_scaled = scaler.transform(viaje_nuevo)
prob = modelo.predict_proba(viaje_scaled)[0][1]
pred = modelo.predict(viaje_scaled)[0]

print(f"🚌 Probabilidad de retraso: {prob:.1%}")
print(f"🔮 Predicción: {'LLEGARÁ TARDE ⚠️' if pred == 1 else 'A tiempo ✅'}")
```

---

## 📌 Resumen del flujo completo

```
Diccionario → CSV → DataFrame → X/y → train/test split
       → Escalado → Entrenamiento → Evaluación → Gráficas → Predicción
```

| Paso | Librería clave | Para qué |
|---|---|---|
| 1-3 | `pandas` | Guardar/cargar datos |
| 4 | `sklearn.model_selection` | Dividir train/test |
| 5 | `sklearn.preprocessing` | Escalar variables |
| 6 | `sklearn.linear_model` | Modelo logístico |
| 7 | `sklearn.metrics` | Evaluar precisión |
| 8 | `matplotlib`, `seaborn` | Visualizar resultados |

---

## 🎯 Reto para tus alumnos

1. Agrega una nueva variable: `es_hora_pico` (1 si hora ∈ {7,8,9,17,18,19}, 0 si no).
2. Reentrena el modelo. ¿Mejora la precisión?
3. Genera 3 viajes hipotéticos y compara probabilidades.

---

## ⚠️ Nota pedagógica

Con solo 20 registros el modelo es **demostrativo**. Para un proyecto real:
- Genera datos sintéticos con `np.random` (miles de filas)
- O usa datasets públicos de transporte (ej. NYC Taxi, GTFS)
- Considera validación cruzada (`cross_val_score`)

¿Quieres que te arme también la versión con **datos sintéticos masivos** para que el modelo tenga precisión realista? 🚀
