Aquí tienes **60 ejercicios prácticos de Aprendizaje No Supervisado (Clustering)** listos para copiar y pegar en Python.

Todos mantienen exactamente la estructura solicitada: **un diccionario con 4 claves** (`ID`, `Variable_Numérica_1`, `Variable_Numérica_2` y `Etiqueta_Descriptiva`) y **12 registros por lista**, diseñados con patrones de agrupación claros (3 grupos de 4 elementos cada uno) para que tus alumnos puedan aplicar **K-Means**, escalar las variables numéricas y descubrir los clústeres de forma visual.

---

## 🛒 1. Comercio Electrónico, Marketing y Ventas (1–10)

```python
# Ejercicio No 1: Segmentación de clientes en tienda en línea
datos_ecommerce = {
    "Cliente_ID": [f"C-{i:03d}" for i in range(1, 13)],
    "Gasto_Mensual": [150, 180, 200, 1200, 1350, 1500, 500, 550, 600, 1400, 170, 520],
    "Frecuencia_Pedidos": [1, 2, 1, 12, 14, 15, 5, 6, 5, 13, 2, 6],
    "Categoria_Favorita": ["Accesorios", "Hogar", "Accesorios", "Laptops", "Smartphones", "Audio Pro", "Ropa", "Calzado", "Deportes", "Laptops", "Hogar", "Ropa"]
}

# Ejercicio No 2: Agrupación de campañas publicitarias en redes sociales
datos_campanas = {
    "Campana_ID": [f"MKT-{i:03d}" for i in range(1, 13)],
    "Presupuesto_USD": [100, 120, 110, 150, 2500, 2800, 2600, 2900, 800, 850, 900, 780],
    "Clics_Obtenidos": [120, 140, 130, 160, 4500, 4900, 4700, 5100, 1100, 1200, 1150, 1050],
    "Red_Social": ["TikTok", "Instagram", "Facebook", "TikTok", "Google Ads", "LinkedIn", "Google Ads", "YouTube", "Instagram", "Facebook", "Instagram", "TikTok"]
}

# Ejercicio No 3: Perfiles de compradores en supermercado
datos_supermercado = {
    "Ticket_ID": [f"T-{i:03d}" for i in range(1, 13)],
    "Total_Compra": [25, 30, 22, 28, 180, 210, 195, 220, 85, 90, 80, 95],
    "Articulos_Carrito": [3, 4, 2, 4, 35, 40, 38, 42, 14, 15, 13, 16],
    "Seccion_Principal": ["Panadería", "Bebidas", "Snacks", "Lácteos", "Despensa", "Carnes", "Despensa", "Frutas", "Limpieza", "Higiene", "Limpieza", "Congelados"]
}

# Ejercicio No 4: Segmentación de vendedores por desempeño
datos_vendedores = {
    "Vendedor_ID": [f"V-{i:03d}" for i in range(1, 13)],
    "Ventas_Mes": [5000, 5500, 4800, 5200, 25000, 28000, 26500, 29000, 14000, 15000, 13500, 14500],
    "Llamadas_Diarias": [10, 12, 9, 11, 45, 50, 48, 52, 25, 28, 24, 26],
    "Zona_Asignada": ["Sur", "Sur", "Oeste", "Sur", "Norte", "Centro", "Norte", "Centro", "Este", "Este", "Oeste", "Este"]
}

# Ejercicio No 5: Comportamiento de abandono de carrito web
datos_carritos = {
    "Sesion_ID": [f"S-{i:03d}" for i in range(1, 13)],
    "Tiempo_Sitio_Min": [1.5, 2.0, 1.2, 1.8, 18.0, 22.0, 20.5, 19.0, 7.5, 8.0, 7.0, 8.5],
    "Paginas_Vistas": [2, 3, 2, 3, 25, 30, 28, 26, 10, 11, 9, 12],
    "Dispositivo": ["Móvil", "Móvil", "Móvil", "Tablet", "Desktop", "Desktop", "Desktop", "Laptop", "Móvil", "Laptop", "Tablet", "Móvil"]
}

# Ejercicio No 6: Clasificación de proveedores logísticos
datos_proveedores = {
    "Proveedor_ID": [f"PR-{i:03d}" for i in range(1, 13)],
    "Dias_Entrega": [1, 2, 1, 2, 12, 15, 14, 13, 5, 6, 5, 7],
    "Costo_Envio": [45, 50, 48, 42, 12, 10, 11, 14, 25, 22, 24, 20],
    "Tipo_Carga": ["Express", "Urgente", "Express", "Aéreo", "Marítimo", "Terrestre", "Marítimo", "Terrestre", "Estándar", "Paquetería", "Estándar", "Paquetería"]
}

# Ejercicio No 7: Segmentación de suscriptores de plataforma SaaS
datos_saas = {
    "Empresa_ID": [f"EMP-{i:03d}" for i in range(1, 13)],
    "Usuarios_Activos": [3, 5, 4, 2, 150, 180, 165, 200, 35, 40, 30, 45],
    "GB_Almacenamiento": [5, 8, 6, 4, 800, 950, 900, 1000, 120, 140, 110, 150],
    "Plan_Actual": ["Básico", "Básico", "Starter", "Básico", "Enterprise", "Enterprise", "Corporate", "Enterprise", "Pro", "Pro", "Business", "Pro"]
}

# Ejercicio No 8: Agrupación de restaurantes por tickets y afluencia
datos_restaurantes = {
    "Local_ID": [f"RES-{i:03d}" for i in range(1, 13)],
    "Ticket_Promedio": [8, 10, 9, 11, 65, 75, 70, 80, 25, 28, 24, 30],
    "Comensales_Dia": [250, 280, 260, 290, 40, 35, 45, 30, 110, 120, 105, 115],
    "Especialidad": ["Comida Rápida", "Tacos", "Cafetería", "Comida Rápida", "Alta Cocina", "Cortes Finos", "Mariscos", "Alta Cocina", "Italiana", "Mexicana", "Sushi", "Italiana"]
}

# Ejercicio No 9: Perfiles de turistas en agencia de viajes
datos_turistas = {
    "Viajero_ID": [f"TR-{i:03d}" for i in range(1, 13)],
    "Dias_Estancia": [2, 3, 2, 3, 14, 15, 16, 12, 6, 7, 6, 8],
    "Gasto_Total_USD": [300, 350, 280, 320, 4200, 4800, 4500, 4000, 1200, 1350, 1150, 1400],
    "Destino_Tipo": ["Escapada", "Ciudad", "Escapada", "Pueblo", "Europa", "Crucero", "Asia", "Europa", "Playa", "Todo Incluido", "Playa", "Montaña"]
}

# Ejercicio No 10: Segmentación de productos en inventario por rotación
datos_inventario = {
    "SKU_ID": [f"SKU-{i:03d}" for i in range(1, 13)],
    "Unidades_Vendidas_Mes": [500, 550, 480, 520, 15, 20, 12, 18, 120, 135, 110, 125],
    "Margen_Ganancia_Pct": [10, 12, 9, 11, 55, 60, 58, 62, 28, 30, 25, 32],
    "Pasillo": ["Abarrotes", "Bebidas", "Lácteos", "Abarrotes", "Electrónica", "Joyería", "Relojes", "Electrónica", "Ferretería", "Jardín", "Hogar", "Ferretería"]
}

```

---

## 👁️ 2. Visión Artificial, Imágenes y Procesamiento Visual (11–20)

```python
# Ejercicio No 11: Agrupación de imágenes según propiedades de color e iluminación
datos_imagenes_luz = {
    "Imagen_ID": [f"IMG-{i:03d}" for i in range(1, 13)],
    "Brillo_Promedio": [35, 40, 30, 42, 210, 225, 218, 230, 125, 135, 120, 140],
    "Contraste_Std": [15, 18, 14, 16, 65, 70, 68, 72, 40, 42, 38, 45],
    "Ambiente": ["Nocturno", "Interior Oscuro", "Nocturno", "Sombra", "Exterior Sol", "Playa", "Nieve", "Exterior Sol", "Nublado", "Oficina", "Atardecer", "Oficina"]
}

# Ejercicio No 12: Segmentación de objetos detectados en cámara de tráfico
datos_trafico_cv = {
    "BBox_ID": [f"OBJ-{i:03d}" for i in range(1, 13)],
    "Ancho_Pixeles": [40, 45, 38, 42, 320, 350, 340, 360, 140, 155, 135, 150],
    "Alto_Pixeles": [110, 120, 105, 115, 210, 230, 220, 240, 110, 125, 105, 120],
    "Clase_Visual": ["Peatón", "Ciclista", "Peatón", "Peatón", "Autobús", "Tráiler", "Camión", "Autobús", "Sedán", "SUV", "Compacto", "Sedán"]
}

# Ejercicio No 13: Clasificación de calidad de capturas de cámara
datos_calidad_foto = {
    "Foto_ID": [f"PIC-{i:03d}" for i in range(1, 13)],
    "Nivel_Ruido_ISO": [100, 125, 100, 160, 3200, 6400, 4000, 5000, 800, 1000, 850, 1200],
    "Nitidez_Laplaciano": [850, 900, 880, 820, 95, 70, 85, 80, 420, 450, 400, 430],
    "Configuracion": ["Estudio", "Día Claro", "Estudio", "Retrato", "Concierto", "Noche", "Astrofoto", "Noche", "Interior", "Deportes", "Evento", "Interior"]
}

# Ejercicio No 14: Agrupación de hojas de plantas por geometría (Visión Agrícola)
datos_hojas = {
    "Muestra_ID": [f"LEAF-{i:03d}" for i in range(1, 13)],
    "Area_Pixeles": [1200, 1350, 1150, 1300, 8500, 9200, 8800, 9500, 4200, 4500, 4000, 4600],
    "Relacion_Aspecto": [1.1, 1.2, 1.0, 1.15, 4.5, 4.8, 4.6, 5.0, 2.3, 2.5, 2.2, 2.4],
    "Especie": ["Trébol", "Menta", "Albahaca", "Trébol", "Maíz", "Caña", "Bambú", "Maíz", "Roble", "Manzano", "Naranjo", "Roble"]
}

# Ejercicio No 15: Segmentación de rostros en videovigilancia por distancia
datos_rostros = {
    "Face_ID": [f"FC-{i:03d}" for i in range(1, 13)],
    "Area_Rostro_Px": [900, 1100, 950, 1050, 25000, 28000, 26500, 30000, 6400, 7200, 6000, 6800],
    "Confianza_Detector": [0.55, 0.58, 0.52, 0.60, 0.98, 0.99, 0.97, 0.99, 0.82, 0.85, 0.80, 0.84],
    "Zona_Camara": ["Fondo", "Entrada Lejos", "Fondo", "Pasillo", "Torniquete", "Cajero", "Puerta", "Torniquete", "Lobby", "Mostrador", "Lobby", "Pasillo Medio"]
}

# Ejercicio No 16: Agrupación de frutas en banda transportadora por color RGB
datos_frutas_cv = {
    "Fruta_ID": [f"FR-{i:03d}" for i in range(1, 13)],
    "Canal_Rojo_Prom": [220, 230, 215, 225, 45, 50, 40, 55, 235, 240, 230, 245],
    "Canal_Verde_Prom": [35, 40, 30, 38, 195, 210, 190, 205, 215, 220, 210, 225],
    "Fruta_Real": ["Manzana Roja", "Fresa", "Tomate", "Manzana Roja", "Limón", "Pera Verde", "Aguacate", "Limón", "Plátano", "Mango", "Piña", "Plátano"]
}

# Ejercicio No 17: Rendimiento de modelos de redes neuronales convolucionales
datos_modelos_cv = {
    "Modelo_ID": [f"CNN-{i:03d}" for i in range(1, 13)],
    "FPS_Inferencia": [120, 135, 115, 130, 12, 15, 10, 14, 48, 52, 45, 50],
    "Parametros_Millones": [3.5, 4.0, 3.2, 3.8, 138.0, 145.0, 130.0, 150.0, 25.0, 28.0, 23.0, 26.0],
    "Arquitectura": ["MobileNet", "YOLOv8n", "ShuffleNet", "MobileNet", "VGG16", "ResNet152", "VGG19", "ResNet152", "ResNet50", "YOLOv8m", "EfficientNet", "ResNet50"]
}

# Ejercicio No 18: Clasificación de documentos escaneados (OCR)
datos_ocr = {
    "Doc_ID": [f"DOC-{i:03d}" for i in range(1, 13)],
    "Densidad_Texto_Pct": [75, 80, 72, 78, 12, 15, 10, 14, 42, 45, 40, 48],
    "Cantidad_Tablas": [0, 0, 1, 0, 0, 0, 0, 0, 4, 5, 3, 4],
    "Tipo_Documento": ["Contrato", "Artículo", "Libro", "Contrato", "Credencial", "Recibo", "Ticket", "Credencial", "Factura", "Estado Cuenta", "Reporte", "Factura"]
}

# Ejercicio No 19: Segmentación de defectos en piezas metálicas por visión
datos_defectos_metal = {
    "Pieza_ID": [f"PZ-{i:03d}" for i in range(1, 13)],
    "Longitud_Grieta_Px": [5, 8, 6, 7, 180, 210, 195, 220, 65, 75, 60, 70],
    "Profundidad_Sombra": [15, 18, 14, 16, 190, 210, 200, 215, 85, 90, 80, 95],
    "Severidad": ["Rayón Leve", "Marca", "Rayón Leve", "Polvo", "Fractura", "Grieta Crítica", "Fractura", "Grieta Crítica", "Abolladura", "Desgaste", "Abolladura", "Desgaste"]
}

# Ejercicio No 20: Agrupación de frames de video por movimiento óptico
datos_video_frames = {
    "Frame_ID": [f"FRM-{i:03d}" for i in range(1, 13)],
    "Flujo_Optico_Prom": [0.2, 0.3, 0.1, 0.25, 18.5, 21.0, 19.8, 22.0, 6.5, 7.2, 6.0, 7.0],
    "Cambio_Histograma": [0.01, 0.02, 0.01, 0.015, 0.75, 0.82, 0.78, 0.85, 0.30, 0.35, 0.28, 0.32],
    "Escena": ["Estática", "Paisaje", "Estática", "Retrato", "Persecución", "Explosión", "Deporte", "Persecución", "Caminata", "Diálogo", "Tráfico", "Caminata"]
}

```

---

## 🏥 3. Salud, Medicina y Deporte (21–30)

```python
# Ejercicio No 21: Segmentación de pacientes según actividad física y ritmo cardíaco
datos_salud_cardio = {
    "Paciente_ID": [f"PAC-{i:03d}" for i in range(1, 13)],
    "Pulso_Reposo": [52, 55, 50, 54, 88, 92, 90, 95, 70, 72, 68, 74],
    "Minutos_Ejercicio_Sem": [420, 450, 400, 480, 15, 20, 10, 25, 150, 160, 140, 170],
    "Perfil_Fisico": ["Atleta", "Maratonista", "Ciclista", "Atleta", "Sedentario", "Riesgo", "Sedentario", "Riesgo", "Activo", "Moderado", "Activo", "Moderado"]
}

# Ejercicio No 22: Agrupación de hábitos de sueño
datos_sueno = {
    "Usuario_ID": [f"USR-{i:03d}" for i in range(1, 13)],
    "Horas_Sueno": [4.5, 5.0, 4.8, 5.2, 8.0, 8.5, 7.8, 8.2, 6.5, 6.8, 6.2, 6.6],
    "Despertares_Noche": [5, 6, 4, 5, 0, 1, 0, 1, 2, 2, 3, 2],
    "Calidad_Descanso": ["Insomnio", "Fatiga", "Insomnio", "Fatiga", "Óptimo", "Reparador", "Óptimo", "Reparador", "Regular", "Aceptable", "Regular", "Aceptable"]
}

# Ejercicio No 23: Perfiles nutricionales de alimentos
datos_alimentos = {
    "Alimento_ID": [f"ALM-{i:03d}" for i in range(1, 13)],
    "Calorias_100g": [45, 52, 38, 60, 540, 580, 520, 600, 210, 230, 195, 240],
    "Grasas_g": [0.5, 0.8, 0.3, 1.0, 35.0, 40.0, 32.0, 42.0, 8.0, 10.0, 7.5, 11.0],
    "Grupo_Alimenticio": ["Frutas", "Verduras", "Frutas", "Vegetales", "Frituras", "Chocolates", "Nueces", "Bollería", "Carnes Magras", "Quesos", "Pollo", "Pescado"]
}

# Ejercicio No 24: Segmentación de corredores por rendimiento
datos_corredores = {
    "Atleta_ID": [f"RUN-{i:03d}" for i in range(1, 13)],
    "Km_Semanales": [85, 95, 80, 90, 10, 12, 8, 15, 40, 45, 38, 42],
    "Ritmo_Min_Km": [3.6, 3.5, 3.8, 3.7, 6.5, 6.8, 7.0, 6.4, 4.8, 4.7, 5.0, 4.9],
    "Categoria": ["Élite", "Fondo", "Élite", "Fondo", "Principiante", "Recreativo", "Principiante", "Recreativo", "Intermedio", "Medio Fondo", "Intermedio", "Medio Fondo"]
}

# Ejercicio No 25: Agrupación de niveles de estrés laboral
datos_estres = {
    "Empleado_ID": [f"EMP-{i:03d}" for i in range(1, 13)],
    "Nivel_Cortisol": [8, 9, 7, 10, 26, 29, 25, 30, 16, 18, 15, 17],
    "Horas_Trabajo_Sem": [38, 40, 36, 40, 62, 68, 60, 65, 48, 50, 46, 49],
    "Estado_Bienestar": ["Equilibrado", "Relajado", "Equilibrado", "Saludable", "Burnout", "Sobrecarga", "Burnout", "Sobrecarga", "Tensión Leve", "Normal", "Tensión Leve", "Normal"]
}

# Ejercicio No 26: Clasificación de futbolistas por estadísticas de partido
datos_futbol = {
    "Jugador_ID": [f"JUG-{i:03d}" for i in range(1, 13)],
    "Goles_Temporada": [22, 25, 20, 24, 1, 2, 0, 1, 8, 10, 7, 9],
    "Entradas_Defensivas": [5, 8, 6, 7, 65, 72, 68, 75, 32, 35, 30, 38],
    "Posicion": ["Delantero", "Extremo", "Delantero", "Goleador", "Defensa Central", "Lateral", "Contención", "Defensa Central", "Mediocampista", "Volante", "Interior", "Mediocampista"]
}

# Ejercicio No 27: Segmentación de pacientes odontológicos
datos_dental = {
    "Paciente_ID": [f"DEN-{i:03d}" for i in range(1, 13)],
    "Visitas_Anuales": [2, 2, 3, 2, 0, 0, 1, 0, 1, 1, 2, 1],
    "Caries_Detectadas": [0, 0, 0, 1, 5, 6, 4, 7, 2, 2, 1, 2],
    "Higiene_Bucal": ["Preventiva", "Excelente", "Preventiva", "Buena", "Crítica", "Urgencia", "Crítica", "Urgencia", "Regular", "Moderada", "Regular", "Moderada"]
}

# Ejercicio No 28: Agrupación de rutinas de gimnasio
datos_gimnasio = {
    "Socio_ID": [f"GYM-{i:03d}" for i in range(1, 13)],
    "Peso_Levantado_Kg": [120, 135, 115, 140, 20, 25, 18, 22, 65, 70, 60, 75],
    "Repeticiones_Serie": [5, 4, 6, 5, 20, 25, 22, 24, 12, 10, 12, 11],
    "Objetivo": ["Fuerza", "Powerlifting", "Fuerza", "Halterofilia", "Resistencia", "Tonificación", "Cardio", "Resistencia", "Hipertrofia", "Volumen", "Hipertrofia", "Estética"]
}

# Ejercicio No 29: Perfiles de hidratación y clima en deportistas
datos_hidratacion = {
    "Atleta_ID": [f"HID-{i:03d}" for i in range(1, 13)],
    "Litros_Agua_Dia": [4.2, 4.5, 4.0, 4.8, 1.2, 1.5, 1.0, 1.4, 2.5, 2.8, 2.4, 2.7],
    "Sudoracion_ml_Hora": [1200, 1350, 1150, 1400, 300, 350, 280, 320, 700, 750, 680, 720],
    "Entrenamiento": ["Intenso Calor", "Triatlón", "Maratón", "Intenso Calor", "Yoga", "Caminata", "Estiramiento", "Yoga", "Gimnasio", "Tenis", "Natación", "Gimnasio"]
}

# Ejercicio No 30: Segmentación de consultas médicas por urgencia
datos_triaje = {
    "Folio_ID": [f"URG-{i:03d}" for i in range(1, 13)],
    "Temperatura_C": [36.6, 36.8, 36.5, 36.7, 39.5, 40.0, 39.2, 39.8, 37.8, 38.0, 37.7, 38.1],
    "Nivel_Dolor_1_10": [2, 1, 2, 3, 9, 10, 8, 9, 5, 6, 5, 6],
    "Prioridad_Triaje": ["Verde", "Consulta General", "Verde", "Leve", "Rojo", "Emergencia", "Rojo", "Emergencia", "Amarillo", "Observación", "Amarillo", "Observación"]
}

```

---

## 💻 4. Tecnología, Ciberseguridad y Redes (31–40)

```python
# Ejercicio No 31: Detección de perfiles de tráfico de red (Ciberseguridad)
datos_trafico_red = {
    "IP_Origen": [f"192.168.1.{i}" for i in range(10, 22)],
    "Paquetes_Por_Seg": [50, 65, 45, 70, 9500, 11000, 10200, 12000, 800, 950, 750, 900],
    "Puertos_Distintos": [2, 3, 2, 4, 150, 200, 180, 220, 12, 15, 10, 14],
    "Comportamiento": ["Navegación Web", "Correo", "Navegación Web", "Ofimática", "Ataque DDoS", "Escaneo Puertos", "Ataque DDoS", "Botnet", "Streaming 4K", "Videollamada", "Descarga", "Streaming 4K"]
}

# Ejercicio No 32: Segmentación de servidores en la nube por carga
datos_servidores = {
    "Server_ID": [f"SRV-{i:03d}" for i in range(1, 13)],
    "Uso_CPU_Pct": [12, 15, 10, 18, 92, 96, 90, 98, 50, 55, 48, 58],
    "Uso_RAM_GB": [4, 6, 4, 8, 60, 64, 58, 62, 24, 28, 22, 30],
    "Rol_Servidor": ["Inactivo", "Backup", "Pruebas", "Inactivo", "Base Datos", "IA Training", "Base Datos", "IA Training", "Web App", "API Rest", "Microservicio", "Web App"]
}

# Ejercicio No 33: Agrupación de repositorios de software en GitHub
datos_repositorios = {
    "Repo_ID": [f"GIT-{i:03d}" for i in range(1, 13)],
    "Estrellas": [5, 12, 8, 15, 15000, 22000, 18000, 25000, 450, 600, 400, 550],
    "Contribuidores": [1, 2, 1, 2, 350, 480, 400, 520, 18, 22, 15, 20],
    "Tipo_Proyecto": ["Tarea Escolar", "Script Personal", "Demo", "Tarea Escolar", "Framework Popular", "Librería Core", "OS Kernel", "Framework Popular", "Plugin", "Herramienta CLI", "Tema UI", "Plugin"]
}

# Ejercicio No 34: Clasificación de consultas SQL por rendimiento
datos_sql = {
    "Query_ID": [f"QRY-{i:03d}" for i in range(1, 13)],
    "Tiempo_Ejecucion_ms": [2, 4, 3, 5, 4500, 5200, 4800, 6000, 350, 420, 310, 400],
    "Filas_Escaneadas": [10, 25, 15, 30, 5000000, 6500000, 5800000, 7000000, 15000, 18000, 12000, 16000],
    "Optimizacion": ["Indexada", "Caché", "Indexada", "Clave Primaria", "Full Table Scan", "Sin Índice", "Reporte Pesado", "Full Table Scan", "Join Moderado", "Filtro Fecha", "Join Moderado", "Subconsulta"]
}

# Ejercicio No 35: Segmentación de jugadores en videojuegos online (Gaming)
datos_gamers = {
    "Player_ID": [f"PLR-{i:03d}" for i in range(1, 13)],
    "Horas_Juego_Sem": [2, 3, 2, 4, 45, 50, 48, 55, 15, 18, 14, 16],
    "Compras_Skins_USD": [0, 5, 0, 10, 250, 320, 280, 400, 45, 60, 40, 55],
    "Perfil_Jugador": ["Casual", "Fin de Semana", "Casual", "Novato", "Hardcore", "Competitivo", "Streamer", "Hardcore", "Regular", "Pase Batalla", "Regular", "Clanes"]
}

# Ejercicio No 36: Agrupación de dispositivos IoT en hogar inteligente
datos_iot = {
    "Device_ID": [f"IOT-{i:03d}" for i in range(1, 13)],
    "Consumo_Watts": [2, 3, 1, 4, 1800, 2200, 2000, 2400, 120, 150, 110, 140],
    "Mensajes_MQTT_Hora": [60, 120, 30, 90, 10, 15, 12, 20, 3600, 4000, 3500, 4200],
    "Tipo_Dispositivo": ["Sensor Puerta", "Termómetro", "Foco LED", "Sensor Movimiento", "Aire Acondicionado", "Calentador", "Horno", "Aire Acondicionado", "Cámara IP", "Timbre Video", "Cámara IP", "Monitor Bebé"]
}

# Ejercicio No 37: Perfiles de baterías de smartphones
datos_baterias = {
    "Phone_ID": [f"TEL-{i:03d}" for i in range(1, 13)],
    "Ciclos_Carga": [50, 80, 60, 90, 950, 1100, 1000, 1200, 420, 480, 400, 450],
    "Salud_Bateria_Pct": [99, 98, 99, 97, 72, 68, 70, 65, 86, 85, 88, 84],
    "Estado_Equipo": ["Nuevo", "Reciente", "Nuevo", "Seminuevo", "Requiere Cambio", "Degradado", "Requiere Cambio", "Degradado", "Uso Normal", "2 Años Uso", "Uso Normal", "2 Años Uso"]
}

# Ejercicio No 38: Segmentación de aplicaciones móviles por tamaño y descargas
datos_apps = {
    "App_ID": [f"APP-{i:03d}" for i in range(1, 13)],
    "Tamano_MB": [8, 12, 10, 15, 2500, 3200, 2800, 3500, 120, 150, 110, 140],
    "Descargas_Miles": [50, 80, 60, 70, 50000, 80000, 65000, 90000, 2500, 3200, 2000, 2800],
    "Categoria_App": ["Utilidad", "Calculadora", "Linterna", "Notas", "Juego 3D", "Battle Royale", "Mundo Abierto", "Juego 3D", "Red Social", "Edición Foto", "Música", "Red Social"]
}

# Ejercicio No 39: Agrupación de tickets de soporte técnico (Helpdesk)
datos_soporte = {
    "Ticket_ID": [f"SUP-{i:03d}" for i in range(1, 13)],
    "Minutos_Resolucion": [5, 8, 6, 10, 480, 600, 540, 720, 60, 75, 55, 80],
    "Interacciones_Chat": [2, 3, 2, 3, 25, 30, 28, 35, 8, 10, 7, 9],
    "Nivel_Soporte": ["Nivel 1 - Password", "Nivel 1 - Acceso", "Nivel 1 - Password", "Nivel 1 - Correo", "Nivel 3 - Bug Core", "Nivel 3 - Caída", "Nivel 3 - Servidor", "Nivel 3 - Bug Core", "Nivel 2 - Red", "Nivel 2 - Software", "Nivel 2 - Impresora", "Nivel 2 - Red"]
}

# Ejercicio No 40: Clasificación de correos electrónicos para filtro anti-spam
datos_correos = {
    "Mail_ID": [f"EML-{i:03d}" for i in range(1, 13)],
    "Enlaces_Externos": [0, 1, 0, 1, 18, 22, 20, 25, 4, 5, 3, 6],
    "Palabras_Mayusculas": [1, 2, 0, 2, 45, 55, 50, 60, 8, 10, 7, 9],
    "Clasificacion": ["Trabajo", "Personal", "Equipo", "Trabajo", "Spam / Phishing", "Estafa", "Spam / Phishing", "Publicidad Agresiva", "Newsletter", "Promoción Tienda", "Boletín", "Newsletter"]
}

```

---

## 🎓 5. Educación, Finanzas y Medio Ambiente (41–60)

```python
# Ejercicio No 41: Segmentación de estudiantes universitarios por hábitos de estudio
datos_estudiantes = {
    "Alumno_ID": [f"ALU-{i:03d}" for i in range(1, 13)],
    "Horas_Estudio_Sem": [2, 3, 1, 3, 25, 28, 24, 30, 12, 14, 11, 13],
    "Promedio_Calif": [5.8, 6.2, 5.5, 6.0, 9.6, 9.8, 9.5, 9.9, 8.0, 8.2, 7.8, 8.1],
    "Perfil_Academico": ["Riesgo Reprobación", "Rezago", "Riesgo Reprobación", "Rezago", "Excelencia", "Becario", "Excelencia", "Becario", "Regular", "Cumplido", "Regular", "Cumplido"]
}

# Ejercicio No 42: Agrupación de cursos online (MOOCs)
datos_cursos_online = {
    "Curso_ID": [f"CRS-{i:03d}" for i in range(1, 13)],
    "Duracion_Horas": [2, 3, 2, 4, 60, 75, 65, 80, 15, 18, 14, 20],
    "Tasa_Finalizacion_Pct": [85, 80, 88, 78, 12, 10, 15, 8, 45, 48, 42, 50],
    "Formato": ["Micro-curso", "Taller Rápido", "Micro-curso", "Introducción", "Bootcamp", "Especialización", "Diplomado", "Bootcamp", "Curso Intermedio", "Certificación", "Curso Intermedio", "Práctico"]
}

# Ejercicio No 43: Perfiles de uso de biblioteca universitaria
datos_biblioteca = {
    "Matricula_ID": [f"MAT-{i:03d}" for i in range(1, 13)],
    "Libros_Prestados_Sem": [0, 1, 0, 1, 18, 22, 20, 25, 6, 8, 5, 7],
    "Horas_Sala_Lectura": [1, 2, 1, 2, 45, 50, 48, 55, 15, 18, 14, 16],
    "Carrera": ["Diseño", "Deportes", "Artes", "Diseño", "Medicina", "Derecho", "Investigación", "Medicina", "Ingeniería", "Sistemas", "Economía", "Ingeniería"]
}

# Ejercicio No 44: Segmentación de clientes bancarios para tarjetas de crédito
datos_banco = {
    "Cuenta_ID": [f"BNK-{i:03d}" for i in range(1, 13)],
    "Ingreso_Mensual": [800, 950, 850, 900, 8500, 9500, 9000, 10500, 3200, 3500, 3000, 3800],
    "Score_Crediticio": [520, 550, 510, 540, 810, 840, 825, 850, 690, 710, 680, 720],
    "Tarjeta_Sugerida": ["Garantizada", "Básica", "Garantizada", "Básica", "Black / Infinite", "Platinum", "Black / Infinite", "Platinum", "Oro", "Clásica Plus", "Oro", "Clásica Plus"]
}

# Ejercicio No 45: Agrupación de acciones de bolsa por riesgo y retorno
datos_bolsa = {
    "Ticker_ID": [f"STK-{i:03d}" for i in range(1, 13)],
    "Volatilidad_Pct": [5, 7, 6, 8, 48, 55, 52, 60, 20, 24, 18, 22],
    "Rendimiento_Anual_Pct": [4, 5, 4.5, 5.5, 38, 45, 40, 50, 14, 16, 12, 15],
    "Sector": ["Bonos / Utilities", "Consumo Básico", "Bonos / Utilities", "Salud", "Cripto / Tech", "IA Startups", "Biotecnología", "Cripto / Tech", "Banca", "Industrial", "Automotriz", "Banca"]
}

# Ejercicio No 46: Clasificación de propiedades inmobiliarias
datos_inmuebles = {
    "Propiedad_ID": [f"INM-{i:03d}" for i in range(1, 13)],
    "Metros_Cuadrados": [45, 50, 42, 55, 320, 380, 350, 400, 120, 135, 115, 140],
    "Precio_Miles_USD": [60, 68, 55, 72, 650, 780, 700, 850, 210, 235, 195, 250],
    "Tipo_Vivienda": ["Estudio", "Departamento Chico", "Loft", "Estudio", "Residencia", "Mansión", "Penthouse", "Residencia", "Casa Familiar", "Dúplex", "Casa Familiar", "Adosado"]
}

# Ejercicio No 47: Segmentación de asegurados de automóviles
datos_seguros_auto = {
    "Poliza_ID": [f"POL-{i:03d}" for i in range(1, 13)],
    "Edad_Conductor": [19, 21, 20, 22, 45, 50, 48, 52, 32, 35, 30, 34],
    "Siniestros_3_Anos": [3, 4, 3, 2, 0, 0, 0, 0, 1, 1, 1, 1],
    "Perfil_Riesgo": ["Alto Riesgo", "Juvenil", "Alto Riesgo", "Juvenil", "Conductor Seguro", "Bajo Riesgo", "Conductor Seguro", "Bajo Riesgo", "Estándar", "Moderado", "Estándar", "Moderado"]
}

# Ejercicio No 48: Agrupación de zonas climáticas por temperatura y lluvia
datos_clima = {
    "Ciudad_ID": [f"CTY-{i:03d}" for i in range(1, 13)],
    "Temp_Promedio_C": [34, 36, 33, 35, 28, 30, 27, 29, 8, 10, 6, 9],
    "Lluvia_Anual_mm": [80, 110, 60, 95, 2400, 2800, 2200, 2600, 650, 720, 600, 700],
    "Bioma": ["Desierto", "Árido", "Desierto", "Estepa", "Selva Tropical", "Monzón", "Selva Tropical", "Bosque Húmedo", "Tundra / Frío", "Alpino", "Nórdico", "Tundra / Frío"]
}

# Ejercicio No 49: Monitoreo de calidad del aire en estaciones urbanas
datos_aire = {
    "Estacion_ID": [f"AIR-{i:03d}" for i in range(1, 13)],
    "Particulas_PM25": [10, 12, 9, 14, 145, 165, 150, 180, 48, 55, 45, 52],
    "Nivel_CO2_ppm": [390, 405, 385, 410, 950, 1100, 980, 1150, 560, 600, 540, 580],
    "Zona_Urbana": ["Parque Natural", "Bosque", "Reserva", "Parque Natural", "Zona Industrial", "Fundidora", "Corredor Pesado", "Zona Industrial", "Centro Urbano", "Avenida Principal", "Comercial", "Centro Urbano"]
}

# Ejercicio No 50: Segmentación de consumo eléctrico residencial
datos_electricidad = {
    "Medidor_ID": [f"MED-{i:03d}" for i in range(1, 13)],
    "Consumo_kWh_Mes": [110, 130, 100, 125, 1400, 1650, 1500, 1750, 420, 480, 400, 450],
    "Electrodomesticos": [4, 5, 3, 5, 22, 26, 24, 28, 11, 13, 10, 12],
    "Tarifa": ["Subsidiada", "Bajo Consumo", "Subsidiada", "Social", "DAC (Alto Consumo)", "Comercial", "DAC (Alto Consumo)", "Residencial Lujo", "Estándar", "Media", "Estándar", "Familiar"]
}

# Ejercicio No 51: Agrupación de parcelas agrícolas por rendimiento
datos_agricultura = {
    "Parcela_ID": [f"AGR-{i:03d}" for i in range(1, 13)],
    "Humedad_Suelo_Pct": [15, 18, 14, 17, 65, 72, 68, 75, 40, 44, 38, 42],
    "Toneladas_Hectarea": [1.8, 2.1, 1.6, 2.0, 9.5, 10.2, 9.8, 10.5, 5.2, 5.6, 5.0, 5.5],
    "Sistema_Riego": ["Temporal / Secano", "Sin Riego", "Temporal / Secano", "Secano", "Goteo Automatizado", "Hidroponía", "Goteo Automatizado", "Invernadero", "Aspersión", "Gravedad", "Aspersión", "Tradicional"]
}

# Ejercicio No 52: Clasificación de vehículos por eficiencia energética
datos_autos = {
    "Auto_ID": [f"CAR-{i:03d}" for i in range(1, 13)],
    "Potencia_HP": [95, 105, 90, 110, 450, 520, 480, 550, 190, 210, 180, 220],
    "Consumo_Km_Litro": [22, 24, 21, 23, 6, 5, 6.5, 5.5, 13, 14, 12.5, 13.5],
    "Segmento_Auto": ["Compacto Urbano", "Subcompacto", "Híbrido Chico", "Compacto Urbano", "Deportivo V8", "Superauto", "Pickup Pesada", "Deportivo V8", "Sedán Mediano", "SUV Familiar", "Crossover", "Sedán Mediano"]
}

# Ejercicio No 53: Segmentación de transporte público por rutas
datos_transporte = {
    "Ruta_ID": [f"BUS-{i:03d}" for i in range(1, 13)],
    "Pasajeros_Hora": [25, 30, 20, 35, 450, 520, 480, 550, 140, 160, 130, 150],
    "Paradas_Ruta": [12, 15, 10, 14, 45, 52, 48, 55, 25, 28, 24, 26],
    "Tipo_Linea": ["Alimentadora", "Barrial", "Alimentadora", "Nocturna", "Troncal Metrobus", "Eje Central", "Troncal Metrobus", "Express Masivo", "Periférica", "Interurbana", "Periférica", "Circular"]
}

# Ejercicio No 54: Agrupación de películas en plataforma de streaming
datos_peliculas = {
    "Movie_ID": [f"MOV-{i:03d}" for i in range(1, 13)],
    "Presupuesto_Millones": [2, 3, 1.5, 4, 180, 220, 200, 250, 35, 45, 30, 40],
    "Recaudacion_Millones": [8, 12, 6, 15, 750, 920, 850, 1100, 95, 120, 85, 110],
    "Genero": ["Cine Indie", "Documental", "Cine Arte", "Terror Bajo Costo", "Superhéroes", "Ciencia Ficción", "Blockbuster", "Superhéroes", "Comedia", "Drama", "Romance", "Comedia"]
}

# Ejercicio No 55: Perfiles de canciones en Spotify por características de audio
datos_musica = {
    "Track_ID": [f"TRK-{i:03d}" for i in range(1, 13)],
    "Tempo_BPM": [65, 70, 60, 72, 138, 145, 140, 150, 105, 112, 100, 115],
    "Energia_0_100": [18, 22, 15, 25, 92, 96, 90, 98, 58, 62, 55, 65],
    "Genero_Musical": ["Lo-Fi / Chill", "Acústico", "Clásica", "Lo-Fi / Chill", "EDM / Techno", "Metal", "Drum & Bass", "EDM / Techno", "Pop", "Reggaetón", "Indie Pop", "Pop"]
}

# Ejercicio No 56: Segmentación de hoteles según tarifas y ocupación
datos_hoteles = {
    "Hotel_ID": [f"HTL-{i:03d}" for i in range(1, 13)],
    "Tarifa_Noche_USD": [35, 42, 30, 45, 380, 450, 410, 500, 120, 140, 115, 135],
    "Ocupacion_Anual_Pct": [55, 60, 50, 62, 82, 88, 85, 90, 70, 75, 68, 72],
    "Categoria_Hotel": ["Hostal", "Posada", "Económico", "Hostal", "Resort 5 Estrellas", "Boutique Lujo", "Resort 5 Estrellas", "Gran Turismo", "Ejecutivo 4 Estrellas", "Negocios", "Familiar", "Ejecutivo 4 Estrellas"]
}

# Ejercicio No 57: Agrupación de máquinas industriales por mantenimiento
datos_maquinas = {
    "Maquina_ID": [f"MAQ-{i:03d}" for i in range(1, 13)],
    "Vibracion_mm_s": [0.8, 1.0, 0.7, 1.1, 8.5, 9.8, 9.0, 10.5, 3.5, 4.0, 3.2, 4.2],
    "Temperatura_Motor_C": [42, 45, 40, 46, 95, 105, 98, 110, 65, 68, 62, 70],
    "Estado_Operativo": ["Óptimo", "Recién Calibrada", "Óptimo", "Normal", "Falla Inminente", "Sobrecalentamiento", "Falla Inminente", "Paro Urgente", "Desgaste Leve", "Programar Revisión", "Desgaste Leve", "Programar Revisión"]
}

# Ejercicio No 58: Clasificación de planetas / exoplanetas (Astronomía)
datos_exoplanetas = {
    "Planeta_ID": [f"EXO-{i:03d}" for i in range(1, 13)],
    "Masa_Tierras": [0.8, 1.2, 0.9, 1.5, 310, 380, 340, 420, 15, 18, 14, 20],
    "Radio_Tierras": [0.9, 1.1, 0.95, 1.2, 11.2, 12.5, 11.8, 13.0, 3.8, 4.2, 3.6, 4.5],
    "Tipo_Planeta": ["Rocoso", "Tipo Tierra", "Rocoso", "Super-Tierra", "Gigante Gaseoso", "Tipo Júpiter", "Gigante Gaseoso", "Júpiter Caliente", "Gigante Helado", "Tipo Neptuno", "Mini-Neptuno", "Gigante Helado"]
}

# Ejercicio No 59: Segmentación de donantes en organización sin fines de lucro
datos_donantes = {
    "Donante_ID": [f"DON-{i:03d}" for i in range(1, 13)],
    "Donacion_Promedio": [15, 20, 10, 25, 1500, 2000, 1800, 2500, 120, 150, 100, 140],
    "Donaciones_Al_Ano": [1, 2, 1, 2, 12, 12, 10, 12, 4, 6, 4, 5],
    "Tipo_Colaborador": ["Esporádico", "Evento Único", "Esporádico", "Simpatizante", "Benefactor", "Patrocinador", "Benefactor", "Fundación", "Suscriptor Mensual", "Recurrente", "Suscriptor Mensual", "Aliado"]
}

# Ejercicio No 60: Agrupación de entregas de repartidores por eficiencia
datos_delivery = {
    "Repartidor_ID": [f"RPT-{i:03d}" for i in range(1, 13)],
    "Pedidos_Por_Hora": [1.5, 1.8, 1.4, 2.0, 5.5, 6.2, 5.8, 6.5, 3.2, 3.6, 3.0, 3.5],
    "Distancia_Prom_Km": [8.5, 9.0, 8.0, 9.5, 1.5, 1.8, 1.4, 2.0, 4.2, 4.5, 4.0, 4.8],
    "Vehiculo": ["Automóvil", "Suburbano", "Automóvil", "Larga Distancia", "Bicicleta", "Scooter Eléctrico", "Bicicleta", "Centro Histórico", "Motocicleta", "Moto Urbana", "Motocicleta", "Reparto Mixto"]
}

```

---

## 💡 Sugerencia de Uso en el Aula

Puedes asignar un número de ejercicio distinto a cada alumno y pedirles que entreguen **3 resultados concretos** usando la plantilla del ejercicio anterior:

1. **Gráfica de dispersión** mostrando los 3 clústeres coloreados junto con sus centroides (`modelo_kmeans.cluster_centers_`).
2. **Interpretación de negocio / dominio:** Explicar qué significa cada grupo descubierto comparando la columna `Segmento` con la 4ta clave de texto del diccionario.
3. **Predicción para un dato nuevo:** Probar el modelo con un registro inventado usando `modelo_kmeans.predict()`.
