# Guía de Práctica: Aprendizaje No Supervisado — Recomendación de Productos en Comercio Electrónico

En esta práctica resolveremos un problema real de negocio: **agrupar clientes según su comportamiento de compra** (segmentación) para recomendar productos de forma inteligente, sin necesidad de etiquetas previas.

---

## 🎯 Objetivos de Aprendizaje

* Configurar un entorno profesional de desarrollo en Python usando **Visual Studio Code**.
* Comprender cómo funciona el **Aprendizaje No Supervisado** mediante el algoritmo **K-Means** (*Clustering*).
* Implementar un modelo funcional desde cero que segmente clientes y genere recomendaciones automáticas.

---

## 🛠️ Fase 1: Preparación del Entorno de Trabajo

Sigue estos pasos en orden desde la terminal de tu sistema operativo o la terminal integrada de **VS Code** (`Ctrl + ñ` o `Ctrl + J`).

### 1. Crear la carpeta del proyecto y abrirla en VS Code

```bash
mkdir u3-p8-ml-img-0777
cd u3-p8-ml-img-0777
code .

```

> **Explicación:** `mkdir` crea la carpeta oficial de la práctica, `cd` entra en ella y `code .` abre Visual Studio Code directamente en esa ubicación.

### 2. Crear y activar el entorno virtual (`venv`)

Un entorno virtual aísla las librerías de este proyecto para evitar conflictos con otros trabajos de Python.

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

> **Nota:** Sabrás que está activo porque verás `(venv)` al inicio de la línea de comandos.

### 3. Seleccionar el intérprete de Python en VS Code

1. Presiona `Ctrl + Shift + P` (o `Cmd + Shift + P` en Mac) para abrir la Paleta de Comandos.
2. Escribe y selecciona: **`Python: Select Interpreter`**.
3. Elige la opción que apunta a tu carpeta local: **`./venv/Scripts/python.exe`** (o `./venv/bin/python`).

### 4. Instalar librerías y generar `requirements.txt`

Ejecuta el siguiente comando en la terminal con el entorno `(venv)` activo:

```bash
pip install numpy pandas scikit-learn matplotlib seaborn

```

Una vez instaladas, congela las versiones en el archivo estándar de requerimientos:

```bash
pip freeze > requirements.txt

```

> **¿Para qué sirve cada librería?**
> * **`pandas` y `numpy`:** Manipulación de tablas de datos y cálculos numéricos.
> * **`scikit-learn`:** Contiene el algoritmo de Machine Learning (`KMeans`) y herramientas de escalado.
> * **`matplotlib` y `seaborn`:** Generación de gráficas para visualizar los grupos de clientes.
> * **`requirements.txt`:** Permite que cualquier compañero o docente instale exactamente las mismas librerías ejecutando `pip install -r requirements.txt`.
> 
> 

---

## 📁 Fase 2: Estructura de Carpetas y Archivos

Crea los archivos dentro de tu carpeta raíz hasta obtener exactamente esta organización:

```text
u3-p8-ml-img-0777/
├── venv/                  # Entorno virtual (no se sube a GitHub)
├── datos/
│   └── compras_clientes.csv   # (Opcional) Se generará automáticamente por código
├── recomendador.py        # Código principal de Machine Learning
└── requirements.txt       # Lista de dependencias del proyecto

```

---

## 🧠 Fase 3: Concepto Clave — ¿Cómo funciona aquí el Aprendizaje No Supervisado?

A diferencia del aprendizaje supervisado (donde tenemos una columna "respuesta"), aquí solo tenemos datos crudos de comportamiento:

1. **Gasto Mensual ($)**
2. **Frecuencia de Compra (pedidos al mes)**

El algoritmo **K-Means** buscará patrones ocultos y dividirá a los clientes en **Clusters** (grupos similares). Si un cliente cae en el grupo *"Compradores Frecuentes de Tecnología"*, el sistema le recomendará artículos populares dentro de ese mismo grupo.

---

## 💻 Fase 4: Desarrollo del Código Paso a Paso

Abre el archivo `recomendador.py` en VS Code y construye el programa siguiendo cada bloque explicado.

### Paso 1: Importación de librerías

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import KMeans
import os

```

* **Explicación:** Importamos `StandardScaler` para poner todas las variables en la misma escala (evitando que el dinero domine sobre la cantidad de pedidos) y `KMeans` para crear los grupos.

### Paso 2: Creación del Dataset de Comercio Electrónico

```python
# Creamos la carpeta 'datos' si no existe
os.makedirs("datos", exist_ok=True)

# Simulamos datos de 12 clientes de una tienda en línea
datos_ecommerce = {
    "Cliente_ID": [f"C-{i:03d}" for i in range(1, 13)],
    "Gasto_Mensual": [150, 180, 200, 1200, 1350, 1500, 500, 550, 600, 1400, 170, 520],
    "Frecuencia_Pedidos": [1, 2, 1, 12, 14, 15, 5, 6, 5, 13, 2, 6],
    "Categoria_Favorita": [
        "Accesorios", "Hogar", "Accesorios",
        "Laptops", "Smartphones", "Audio Pro",
        "Ropa", "Calzado", "Deportes",
        "Laptops", "Hogar", "Ropa"
    ]
}

df = pd.DataFrame(datos_ecommerce)
df.to_csv("datos/compras_clientes.csv", index=False)
print("--- DATOS ORIGINALES DE CLIENTES ---")
print(df.head(6))

```

* **Explicación:** Generamos un historial de compras realista con distintos perfiles (compradores ocasionales, regulares y VIP) y lo guardamos en formato `.csv`.

### Paso 3: Preprocesamiento y Escalado de Datos

```python
# Seleccionamos solo las variables numéricas para entrenar el modelo
X = df[["Gasto_Mensual", "Frecuencia_Pedidos"]]

# Estandarizamos los datos (Media = 0, Desviación estándar = 1)
scaler = StandardScaler()
X_escalado = scaler.fit_transform(X)

```

* **Explicación:** K-Means calcula distancias geométricas. Si el gasto está en miles (`1500`) y la frecuencia en unidades (`15`), el gasto sesgaría el modelo. `StandardScaler` equilibra ambas variables.

### Paso 4: Entrenamiento del Modelo K-Means

```python
# Definimos 3 grupos (clusters) de clientes
modelo_kmeans = KMeans(n_clusters=3, random_state=42, n_init=10)

# Entrenamos el modelo y asignamos cada cliente a un grupo
df["Segmento"] = modelo_kmeans.fit_predict(X_escalado)

print("\n--- CLIENTES AGRUPADOS POR EL MODELO ---")
print(df[["Cliente_ID", "Gasto_Mensual", "Frecuencia_Pedidos", "Segmento"]])

```

* **Explicación:** `fit_predict()` ejecuta el aprendizaje no supervisado: encuentra los 3 centros ideales y etiqueta automáticamente a cada cliente como grupo `0`, `1` o `2`.

### Paso 5: Motor de Recomendación de Productos

```python
# Diccionario de recomendaciones estratégicas por segmento detectado
catalogo_recomendaciones = {
    0: "Ofertas Flash y Envíos Gratis en Accesorios Económicos",
    1: "Membresía VIP, Preventa de Smartphones y Laptops de Gama Alta",
    2: "Descuentos 2x1 en Moda, Calzado y Artículos Deportivos"
}

# Mapeamos la recomendación según el segmento asignado
df["Producto_Recomendado"] = df["Segmento"].map(catalogo_recomendaciones)

print("\n--- SISTEMA DE RECOMENDACIÓN ACTIVO ---")
for _, fila in df.iterrows():
    print(f"Cliente {fila['Cliente_ID']} (Grupo {fila['Segmento']}) -> Recomendar: {fila['Producto_Recomendado']}")

```

* **Explicación:** Conectamos el resultado matemático del modelo con una regla de negocio: a cada clúster descubierto le corresponde una campaña personalizada.

### Paso 6: Visualización Gráfica de los Clústeres

```python
plt.figure(figsize=(9, 6))
sns.scatterplot(
    data=df,
    x="Frecuencia_Pedidos",
    y="Gasto_Mensual",
    hue="Segmento",
    palette="viridis",
    s=150
)

plt.title("Segmentación de Clientes para Recomendación de Productos", fontsize=14)
plt.xlabel("Frecuencia de Compra (Pedidos al mes)", fontsize=11)
plt.ylabel("Gasto Mensual ($ USD)", fontsize=11)
plt.legend(title="Clúster Asignado")
plt.grid(True, linestyle="--", alpha=0.5)
plt.tight_layout()
plt.show()

```

* **Explicación:** Dibujamos un gráfico de dispersión donde cada color representa un segmento descubierto automáticamente por la IA.

---

## ▶️ Fase 5: Ejecución y Verificación

Con tu archivo `recomendador.py` guardado (`Ctrl + S`), ejecútalo desde la terminal:

```bash
python recomendador.py

```

### Resultados esperados:

1. En la consola verás la tabla de clientes clasificados en los grupos `0`, `1` y `2` junto con su recomendación personalizada.
2. Se abrirá una ventana emergente mostrando visualmente los **3 grupos claramente separados** en el plano cartesiano.
3. Se creará automáticamente el archivo `datos/compras_clientes.csv` dentro de tu proyecto.

---

## 📝 Actividad de Evaluación (Reto para el Alumno)

Para entregar esta práctica, realiza las siguientes modificaciones en tu código:

1. Agrega **6 nuevos clientes** al diccionario `datos_ecommerce` con valores variados.
2. Cambia el parámetro `n_clusters=3` a `n_clusters=4` y actualiza el diccionario `catalogo_recomendaciones` para incluir ese cuarto perfil.
3. Incluye una función que permita ingresar por teclado (`input()`) el **gasto** y la **frecuencia** de un cliente nuevo usando `modelo_kmeans.predict(scaler.transform([[gasto, frecuencia]]))` para mostrar qué producto le recomendaría el sistema en tiempo real.
