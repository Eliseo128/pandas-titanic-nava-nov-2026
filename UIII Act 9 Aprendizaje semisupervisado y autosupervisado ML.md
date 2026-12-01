# Guía de Práctica: Aprendizaje Semisupervisado — Detección de Fraude Bancario

En esta práctica resolveremos uno de los desafíos más críticos de la industria financiera: **detectar transacciones fraudulentas cuando casi no tenemos ejemplos confirmados**.

En la vida real, revisar manualmente millones de movimientos bancarios es imposible; un banco suele tener apenas un **5% de transacciones auditadas (etiquetadas)** y un **95% sin revisar (sin etiquetar)**. Aquí es donde brilla el **Aprendizaje Semisupervisado**, permitiéndonos aprovechar ambos mundos para entrenar un modelo de alta precisión.

---

## 🎯 Objetivos de Aprendizaje

* Configurar un entorno aislado de trabajo en **Visual Studio Code** para la práctica `u3-p9-ml-img-0777`.
* Comprender cómo el **Aprendizaje Semisupervisado** (*Self-Training*) utiliza pocos datos etiquetados para "auto-etiquetar" grandes volúmenes de datos desconocidos.
* Implementar un detector funcional de fraude financiero desde cero usando `scikit-learn`.

---

## 🛠️ Fase 1: Preparación del Entorno de Trabajo

Abre tu terminal del sistema operativo o la terminal integrada de **VS Code** (`Ctrl + ñ` o `Ctrl + J`) y ejecuta los siguientes pasos en orden.

### 1. Crear la carpeta oficial y abrir VS Code

```bash
mkdir u3-p9-ml-img-0777
cd u3-p9-ml-img-0777
code .

```

> **Explicación:** `mkdir` crea la carpeta específica de esta práctica, `cd` nos posiciona dentro de ella y `code .` abre Visual Studio Code directamente en ese directorio.

### 2. Crear y activar el entorno virtual (`venv`)

**En Windows (PowerShell / CMD):**

```bash
python -m venv venv
.\venv\Scripts\activate

```

**En macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate

```

> **Verificación:** Comprueba que aparezca el prefijo `(venv)` al inicio de tu línea de comandos antes de instalar paquetes.

### 3. Seleccionar el intérprete de Python en VS Code

1. Presiona `Ctrl + Shift + P` (o `Cmd + Shift + P` en Mac).
2. Escribe y selecciona **`Python: Select Interpreter`**.
3. Elige el intérprete local dentro de tu carpeta: **`./venv/Scripts/python.exe`** (o `./venv/bin/python`).

### 4. Instalar librerías y generar `requirements.txt`

Con el entorno `(venv)` activo, instala las herramientas necesarias y congela sus versiones:

```bash
pip install numpy pandas scikit-learn matplotlib seaborn
pip freeze > requirements.txt

```

> **¿Por qué usamos estas librerías?**
> * **`pandas` y `numpy`:** Creación y manipulación de tablas de transacciones y manejo de etiquetas faltantes (`-1`).
> * **`scikit-learn`:** Incluye `SelfTrainingClassifier` (el motor semisupervisado) y `RandomForestClassifier` (el modelo base que aprende los patrones).
> * **`matplotlib` y `seaborn`:** Visualización gráfica de las transacciones normales frente a las fraudulentas descubiertas.
> * **`requirements.txt`:** Documenta las dependencias exactas para reproducir el proyecto en cualquier computadora.
> 
> 

---

## 📁 Fase 2: Estructura de Carpetas y Archivos

Crea los directorios y archivos necesarios hasta lograr la siguiente estructura limpia:

```text
u3-p9-ml-img-0777/
├── venv/                        # Entorno virtual aislado
├── datos/
│   └── transacciones.csv        # Se generará automáticamente al ejecutar el script
├── detector_fraude.py           # Código principal de Aprendizaje Semisupervisado
└── requirements.txt             # Dependencias del proyecto

```

---

## 🧠 Fase 3: Concepto Clave — ¿Cómo funciona aquí el Aprendizaje Semisupervisado?

En `scikit-learn`, los datos **sin etiqueta** se marcan con el valor **`-1`**. Nuestro algoritmo utilizará la técnica de **Auto-entrenamiento (*Self-Training*)** en 3 ciclos:

1. **Entrenamiento inicial:** El modelo aprende únicamente con las pocas transacciones que sí tienen etiqueta (`0 = Legítima`, `1 = Fraude`).
2. **Pseudo-etiquetado:** El modelo analiza las transacciones marcadas como `-1` (desconocidas). Si está muy seguro de una predicción (por ejemplo, **confianza mayor al 85%**), le asigna esa etiqueta automáticamente.
3. **Re-entrenamiento:** Incorpora esos nuevos datos auto-etiquetados como si fueran reales y vuelve a entrenarse para volverse mucho más robusto.

---

## 💻 Fase 4: Desarrollo del Código Paso a Paso

Abre el archivo `detector_fraude.py` en VS Code y escribe cada bloque siguiendo su explicación.

### Paso 1: Importación de librerías

```python
import os
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.ensemble import RandomForestClassifier
from sklearn.semi_supervised import SelfTrainingClassifier
from sklearn.preprocessing import StandardScaler

```

* **Explicación:** Importamos `RandomForestClassifier` como nuestro clasificador base y lo envolvemos dentro de `SelfTrainingClassifier`, que es el encargado de gestionar el aprendizaje semisupervisado.

### Paso 2: Simulación del Dataset Bancario (Etiquetado vs. No Etiquetado)

```python
os.makedirs("datos", exist_ok=True)
np.random.seed(42)

# Generamos 100 transacciones: 80 normales y 20 fraudulentas (ocultas para el modelo)
monto_normal = np.random.normal(loc=150, scale=60, size=80).clip(10, 400)
hora_normal = np.random.normal(loc=14, scale=3, size=80).clip(8, 21)

monto_fraude = np.random.normal(loc=1800, scale=400, size=20).clip(900, 3000)
hora_fraude = np.random.normal(loc=3, scale=1.5, size=20).clip(0, 6)

# Unimos todos los datos
montos = np.concatenate([monto_normal, monto_fraude])
horas = np.concatenate([hora_normal, hora_fraude])
etiquetas_reales = np.array([0]*80 + [1]*20)  # 0 = Normal, 1 = Fraude

# Simulamos la realidad: ocultamos el 90% de las etiquetas asignándoles -1
etiquetas_semisupervisadas = np.full(100, -1)
indices_conocidos = [0, 1, 2, 3, 4, 80, 81, 82, 83, 84]  # Solo 5 normales y 5 fraudes auditados
etiquetas_semisupervisadas[indices_conocidos] = etiquetas_reales[indices_conocidos]

df = pd.DataFrame({
    "Transaccion_ID": [f"TX-{i:03d}" for i in range(1, 101)],
    "Monto_USD": np.round(montos, 2),
    "Hora_Dia": np.round(horas, 1),
    "Etiqueta_Conocida": etiquetas_semisupervisadas
})

df.to_csv("datos/transacciones.csv", index=False)
print("--- RESUMEN DE ETIQUETAS INICIALES ---")
print(df["Etiqueta_Conocida"].value_counts().rename({-1: "Sin Etiquetar (-1)", 0: "Normal (0)", 1: "Fraude (1)"}))

```

* **Explicación:** Creamos 100 movimientos bancarios donde el fraude ocurre típicamente de madrugada (00:00 a 06:00 hrs) y por montos altos. De los 100 registros, **90 quedan marcados como `-1**` (sin revisar) y solo **10** sirven como punto de partida.

### Paso 3: Escalado de Características

```python
X = df[["Monto_USD", "Hora_Dia"]]
y_semi = df["Etiqueta_Conocida"]

scaler = StandardScaler()
X_escalado = scaler.fit_transform(X)

```

* **Explicación:** Estandarizamos `Monto_USD` y `Hora_Dia` para que ambas variables tengan el mismo peso matemático durante el aprendizaje.

### Paso 4: Configuración y Entrenamiento Semisupervisado

```python
# 1. Definimos el algoritmo base
modelo_base = RandomForestClassifier(n_estimators=100, random_state=42)

# 2. Lo convertimos en semisupervisado (threshold=0.85 exige 85% de seguridad para auto-etiquetar)
modelo_semisupervisado = SelfTrainingClassifier(
    estimator=modelo_base,
    threshold=0.85,
    verbose=True
)

# 3. Entrenamos combinando los 10 datos etiquetados y los 90 sin etiquetar
modelo_semisupervisado.fit(X_escalado, y_semi)

# Obtenemos las etiquetas finales aprendidas para toda la tabla
df["Prediccion_Final"] = modelo_semisupervisado.predict(X_escalado)
df["Estado_Final"] = df["Prediccion_Final"].map({0: "Legítima", 1: "FRAUDE DETECTADO"})

print("\n--- RESULTADOS TRAS EL AUTO-ENTRENAMIENTO ---")
print(df["Estado_Final"].value_counts())
print("\nEjemplos de fraudes descubiertos automáticamente:")
print(df[df["Etiqueta_Conocida"] == -1][df["Prediccion_Final"] == 1].head(5))

```

* **Explicación:** Al ejecutar `.fit(X_escalado, y_semi)`, verás en consola cómo el modelo realiza iteraciones, descubriendo poco a poco las transacciones sospechosas entre los 90 registros que no tenían etiqueta.

### Paso 5: Visualización de Resultados (Antes vs. Después)

```python
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

# Gráfica 1: Lo que sabía el banco al principio
sns.scatterplot(
    data=df, x="Hora_Dia", y="Monto_USD",
    hue="Etiqueta_Conocida", palette={-1: "lightgray", 0: "dodgerblue", 1: "crimson"},
    s=90, ax=axes[0]
)
axes[0].set_title("1. Datos Iniciales (90% Sin Etiquetar en Gris)")
axes[0].set_xlabel("Hora del Día (0 - 24 hrs)")
axes[0].set_ylabel("Monto de Transacción ($ USD)")

# Gráfica 2: Lo que descubrió el modelo semisupervisado
sns.scatterplot(
    data=df, x="Hora_Dia", y="Monto_USD",
    hue="Estado_Final", palette={"Legítima": "dodgerblue", "FRAUDE DETECTADO": "crimson"},
    s=90, ax=axes[1]
)
axes[1].set_title("2. Resultado Semisupervisado (Etiquetas Propagadas)")
axes[1].set_xlabel("Hora del Día (0 - 24 hrs)")
axes[1].set_ylabel("Monto de Transacción ($ USD)")

plt.tight_layout()
plt.show()

```

* **Explicación:** Generamos dos gráficas lado a lado: a la izquierda se observa la escasez de etiquetas iniciales (casi todo en gris) y a la derecha cómo la inteligencia artificial propagó correctamente las etiquetas hacia los dos grupos.

---

## ▶️ Fase 5: Ejecución y Verificación

Guarda tu archivo (`Ctrl + S`) y ejecútalo en la terminal de VS Code:

```bash
python detector_fraude.py

```

### ¿Qué observarás al ejecutarlo?

1. **En consola:** Aparecerán los mensajes `End of iteration 1...` indicando cuántos registros sin etiqueta logró clasificar con más del 85% de confianza en cada ronda.
2. **En pantalla:** Se abrirá la comparativa visual mostrando cómo los puntos grises desaparecen y quedan clasificados en **Legítima** (azul) y **FRAUDE DETECTADO** (rojo).
3. **En tu carpeta:** Se creará el archivo `datos/transacciones.csv`.

---

## 📝 Actividad de Evaluación (Reto para el Alumno)

1. **Evalúa la precisión real:** Compara `df["Prediccion_Final"]` contra el arreglo `etiquetas_reales` usando `from sklearn.metrics import accuracy_score` e imprime el porcentaje de acierto alcanzado usando solo el 10% de etiquetas.
2. **Prueba de umbral:** Cambia `threshold=0.85` a `threshold=0.99` y luego a `threshold=0.60`. Explica en un comentario dentro de tu código qué ocurre con la cantidad de iteraciones y la seguridad del modelo.
3. **Evaluador en tiempo real:** Agrega una sección al final donde el usuario ingrese por teclado un `monto` y una `hora` (ej. `$2,100` a las `2.5` hrs) y el modelo imprima si aprueba o bloquea la tarjeta.
