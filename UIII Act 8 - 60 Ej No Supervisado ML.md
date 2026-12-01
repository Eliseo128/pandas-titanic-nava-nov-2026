Aquí tienes 60 ejemplos diferentes, numerados del 1 al 60, diseñados para practicar algoritmos de **aprendizaje no supervisado** (como Clustering/K-Means, Detección de Anomalías/Isolation Forest, Reducción de Dimensionalidad/PCA, o Reglas de Asociación). 

He mantenido un tamaño de 4 a 6 registros por ejemplo para que el código sea compacto, legible y fácil de copiar, pero con la complejidad suficiente para encontrar patrones.

```python
# ejercicio No 1 : Simulamos datos de 12 clientes de una tienda en línea (Clustering de clientes)
datos_ecommerce = {
    "Cliente_ID": [f"C-{i:03d}" for i in range(1, 13)],
    "Gasto_Mensual": [150, 180, 200, 1200, 1350, 1500, 500, 550, 600, 1400, 170, 520],
    "Frecuencia_Pedidos": [1, 2, 1, 12, 14, 15, 5, 6, 5, 13, 2, 6],
    "Categoria_Favorita": ["Accesorios", "Hogar", "Accesorios", "Laptops", "Smartphones", "Audio Pro", "Ropa", "Calzado", "Deportes", "Laptops", "Hogar", "Ropa"]
}

# ejercicio No 2 : Productos de supermercado para segmentar líneas de productos (Clustering)
datos_supermercado = {
    "Producto": ["Yogur Light", "Chocolate", "Leche Almendras", "Refresco", "Agua Mineral", "Galletas Integral"],
    "Calorias_100g": [45, 530, 15, 42, 0, 410],
    "Azucar_g": [4, 50, 0, 10, 0, 12],
    "Precio_USD": [1.2, 2.5, 3.1, 1.5, 0.8, 2.8]
}

# ejercicio No 3 : Transacciones bancarias para detectar fraudes (Detección de Anomalías)
datos_transacciones = {
    "Transaccion_ID": ["T-01", "T-02", "T-03", "T-04", "T-05"],
    "Monto_USD": [45.0, 52.5, 15000.0, 60.0, 48.2],
    "Hora_Dia": [14, 15, 3, 16, 14],
    "Pais": ["España", "España", "Rusia", "España", "España"]
}

# ejercicio No 4 : Estudiantes universitarios para agrupar perfiles de estudio (Clustering)
datos_estudiantes = {
    "Estudiante": ["Ana", "Luis", "Carla", "Pedro", "Sofia"],
    "Horas_Estudio": [25, 5, 20, 2, 22],
    "Asistencia_Pct": [95, 40, 90, 30, 98],
    "Promedio_Nota": [9.2, 5.5, 8.8, 4.0, 9.5]
}

# ejercicio No 5 : Pacientes en urgencias para triaje automático (Clustering / Anomalías)
datos_urgencias = {
    "Paciente_ID": ["P-101", "P-102", "P-103", "P-104"],
    "Edad": [25, 78, 30, 82],
    "Frecuencia_Cardiaca": [80, 120, 75, 135],
    "Temperatura_C": [36.6, 39.2, 36.8, 39.5],
    "Presion_Sistolica": [120, 160, 115, 170]
}

# ejercicio No 6 : Empleados para evaluar clima laboral y retención (Clustering)
datos_rrhh = {
    "Empleado": ["E-01", "E-02", "E-03", "E-04", "E-05"],
    "Antiguedad_Anios": [2, 10, 1, 12, 3],
    "Salario_K": [45, 85, 40, 90, 48],
    "Dias_Vacaciones_Tomados": [15, 5, 20, 2, 18],
    "Satisfaccion_1a10": [7, 9, 4, 10, 6]
}

# ejercicio No 7 : Inmuebles para segmentar zonas de la ciudad (Clustering espacial)
datos_inmuebles = {
    "Zona": ["Norte", "Sur", "Centro", "Este", "Oeste"],
    "Precio_M2": [3500, 1800, 5200, 2200, 2500],
    "Criminalidad_Indice": [2, 8, 5, 6, 3],
    "Distancia_Centro_Km": [8, 12, 0, 10, 9]
}

# ejercicio No 8 : Sensores de maquinaria industrial para mantenimiento predictivo (Detección de Anomalías)
datos_sensores = {
    "Maquina": ["M-A", "M-B", "M-C", "M-D"],
    "Vibracion_mm": [0.2, 0.3, 4.5, 0.2],
    "Temperatura_C": [45, 48, 95, 46],
    "Horas_Uso": [1200, 1500, 1300, 1100]
}

# ejercicio No 9 : Artículos de un blog para agrupar temáticas (Clustering de texto/temas)
datos_blog = {
    "Articulo": ["A1", "A2", "A3", "A4", "A5"],
    "Palabras_Tecnologia": [15, 2, 20, 1, 18],
    "Palabras_Cocina": [0, 18, 1, 22, 0],
    "Palabras_Viajes": [2, 15, 0, 12, 3],
    "Tiempo_Lectura_Min": [5, 8, 4, 10, 6]
}

# ejercicio No 10 : Vehículos en un concesionario para categorizar inventario (Clustering)
datos_coches = {
    "Modelo": ["Sedan A", "SUV B", "Deportivo C", "Compacto D", "Pickup E"],
    "Precio_K": [25, 45, 80, 18, 50],
    "Consumo_L_100km": [6.5, 8.0, 10.5, 5.0, 9.5],
    "Plazas": [5, 7, 2, 5, 5]
}

# ejercicio No 11 : Suscriptores de streaming para recomendar contenido (Clustering)
datos_streaming = {
    "Usuario": ["U-1", "U-2", "U-3", "U-4"],
    "Horas_Peliculas": [20, 2, 15, 5],
    "Horas_Series": [5, 25, 10, 20],
    "Horas_Documentales": [15, 1, 2, 0]
}

# ejercicio No 12 : Cultivos agrícolas para optimizar riego (Clustering)
datos_cultivos = {
    "Parcela": ["P-1", "P-2", "P-3", "P-4"],
    "Humedad_Suelo_Pct": [30, 60, 25, 65],
    "Temperatura_Ambiente_C": [32, 22, 35, 20],
    "Tipo_Suelo": ["Arcilloso", "Franco", "Arenoso", "Franco"]
}

# ejercicio No 13 : Vuelos comerciales para detectar retrasos inusuales (Detección de Anomalías)
datos_vuelos = {
    "Vuelo": ["V-101", "V-102", "V-103", "V-104"],
    "Retraso_Min": [5, 10, 180, 15],
    "Distancia_Km": [500, 1200, 8000, 600],
    "Aerolinea": ["A", "B", "A", "C"]
}

# ejercicio No 14 : Huéspedes de hotel para personalizar servicios (Clustering)
datos_hotel = {
    "Huesped": ["H-1", "H-2", "H-3", "H-4"],
    "Noches_Estancia": [1, 14, 2, 7],
    "Gasto_Extra_USD": [0, 500, 20, 150],
    "Uso_Spa": ["No", "Si", "No", "Si"],
    "Tipo_Viaje": ["Negocios", "Ocio", "Negocios", "Ocio"]
}

# ejercicio No 15 : Logs de acceso a servidor para ciberseguridad (Detección de Anomalías)
datos_logs = {
    "IP_Origen": ["192.168.1.1", "10.0.0.5", "203.0.113.5", "192.168.1.2"],
    "Intentos_Fallidos": [0, 1, 500, 0],
    "Hora_Acceso": [10, 14, 3, 11],
    "Peticiones_Min": [5, 12, 10000, 8]
}

# ejercicio No 16 : Rutinas de gimnasio para agrupar tipos de entrenamiento (Clustering)
datos_gym = {
    "Cliente": ["G-1", "G-2", "G-3", "G-4"],
    "Minutos_Cardio": [40, 10, 45, 5],
    "Minutos_Pesas": [10, 50, 5, 60],
    "Frecuencia_Semanal": [5, 3, 6, 4]
}

# ejercicio No 17 : Menús de restaurantes para ingeniería de menú (Clustering)
datos_menu = {
    "Platillo": ["Ensalada", "Bistec", "Pasta", "Sopa", "Postre"],
    "Calorias": [250, 800, 650, 150, 400],
    "Tiempo_Prep_Min": [5, 20, 15, 10, 5],
    "Margen_Ganancia_Pct": [70, 40, 60, 80, 75]
}

# ejercicio No 18 : Acciones bursátiles para construir portafolios (Clustering / PCA)
datos_acciones = {
    "Ticker": ["AAPL", "XOM", "JNJ", "TSLA", "KO"],
    "Volatilidad_Pct": [25, 15, 10, 60, 12],
    "Rendimiento_Anual_Pct": [15, 5, 8, 40, 4],
    "Sector": ["Tech", "Energia", "Salud", "Tech", "Consumo"]
}

# ejercicio No 19 : Calidad del aire en distintas ciudades (Clustering ambiental)
datos_aire = {
    "Ciudad": ["CDMX", "Madrid", "Londres", "Bogota"],
    "PM25": [45, 12, 15, 30],
    "NO2": [35, 20, 25, 22],
    "Temperatura_Prom_C": [18, 14, 11, 15]
}

# ejercicio No 20 : Videojuegos para recomendar a jugadores (Clustering)
datos_juegos = {
    "Juego": ["J-1", "J-2", "J-3", "J-4"],
    "Horas_Prom_Completar": [10, 80, 15, 120],
    "Precio_USD": [20, 60, 30, 70],
    "Genero": ["Puzzle", "RPG", "Accion", "RPG"]
}

# ejercicio No 21 : Envíos de paquetería para optimizar rutas (Clustering geoespacial)
datos_envios = {
    "Paquete": ["E-1", "E-2", "E-3", "E-4"],
    "Peso_Kg": [2, 15, 1, 25],
    "Volumen_m3": [0.1, 0.5, 0.05, 1.2],
    "Zona_Destino": ["Norte", "Sur", "Norte", "Sur"]
}

# ejercicio No 22 : Anuncios publicitarios para segmentar audiencias (Clustering)
datos_ads = {
    "Campana": ["A-1", "A-2", "A-3", "A-4"],
    "Impresiones_K": [500, 1200, 300, 800],
    "CTR_Pct": [2.5, 1.1, 4.0, 1.8],
    "Costo_Por_Clic": [0.5, 0.2, 1.2, 0.3]
}

# ejercicio No 23 : Registros médicos de sueño (Clustering de patrones de sueño)
datos_sueno = {
    "Paciente": ["S-1", "S-2", "S-3", "S-4"],
    "Horas_Totales": [7.5, 5.0, 8.0, 4.5],
    "Sueno_Profundo_Pct": [20, 10, 25, 8],
    "Despertares": [1, 5, 0, 6]
}

# ejercicio No 24 : Insectos en una trampa ecológica (Clustering biológico)
datos_insectos = {
    "Muestra": ["I-1", "I-2", "I-3", "I-4"],
    "Longitud_Alas_mm": [15, 30, 12, 35],
    "Peso_mg": [20, 80, 15, 90],
    "Especie_Conocida": ["A", "B", "A", "B"] # Para validar clustering
}

# ejercicio No 25 : Consumo de agua en hogares (Detección de fugas / Anomalías)
datos_agua = {
    "Hogar": ["H-1", "H-2", "H-3", "H-4"],
    "Litros_Dia": [300, 320, 1500, 280],
    "Personas_Hogar": [3, 3, 2, 2],
    "Mes": ["Enero", "Enero", "Enero", "Enero"]
}

# ejercicio No 26 : Películas para sistema de recomendación (Clustering de géneros/estilos)
datos_peliculas = {
    "Pelicula": ["M-1", "M-2", "M-3", "M-4"],
    "Duracion_Min": [120, 90, 150, 85],
    "Presupuesto_M": [200, 20, 150, 15],
    "Calificacion_IMDB": [8.5, 6.0, 7.8, 5.5]
}

# ejercicio No 27 : Tarjetas de crédito para riesgo de impago (Clustering de riesgo)
datos_tarjetas = {
    "Cliente": ["TC-1", "TC-2", "TC-3", "TC-4"],
    "Limite_Credito": [5000, 20000, 3000, 15000],
    "Saldo_Actual": [4800, 2000, 2900, 1000],
    "Pagos_Minimos_Meses": [5, 0, 8, 0]
}

# ejercicio No 28 : Cafeterías de una cadena para evaluar rendimiento (Clustering)
datos_cafeterias = {
    "Sucursal": ["S-A", "S-B", "S-C", "S-D"],
    "Ventas_Diarias": [1500, 3000, 1200, 3500],
    "Ticket_Promedio": [5, 8, 4, 9],
    "Empleados": [4, 8, 3, 10]
}

# ejercicio No 29 : Correo electrónico para filtrar spam (Clustering / Anomalías)
datos_emails = {
    "Email_ID": ["E-1", "E-2", "E-3", "E-4"],
    "Palabras_Clave_Spam": [0, 5, 0, 8],
    "Enlaces_Urls": [1, 4, 2, 6],
    "Remitente_Desconocido": ["No", "Si", "No", "Si"]
}

# ejercicio No 30 : Atletas de maratón para agrupar estrategias de carrera (Clustering)
datos_maraton = {
    "Corredor": ["R-1", "R-2", "R-3", "R-4"],
    "Tiempo_Final_Hrs": [3.5, 5.0, 3.2, 5.5],
    "Frecuencia_Cardiaca_Prom": [160, 140, 165, 135],
    "Pasos_Totales": [35000, 45000, 34000, 48000]
}

# ejercicio No 31 : Inventarios de librería para reordenar stock (Clustering)
datos_libreria = {
    "Libro": ["L-1", "L-2", "L-3", "L-4"],
    "Paginas": [300, 150, 800, 200],
    "Precio": [20, 10, 40, 15],
    "Stock_Actual": [5, 50, 2, 30],
    "Ventas_Mes": [15, 5, 20, 2]
}

# ejercicio No 32 : Clima y rendimiento de paneles solares (Reducción de dimensionalidad / PCA)
datos_solar = {
    "Dia": ["Lun", "Mar", "Mie", "Jue"],
    "Radiacion_W_m2": [800, 400, 900, 850],
    "Temperatura_Panel_C": [45, 30, 50, 48],
    "Energia_Generada_KWh": [12, 6, 14, 13]
}

# ejercicio No 33 : Encuestas de satisfacción de clientes (Análisis de correspondencia)
datos_encuesta = {
    "Cliente": ["C-1", "C-2", "C-3", "C-4"],
    "Calidad_1a5": [5, 2, 4, 5],
    "Precio_1a5": [2, 4, 3, 2],
    "Atencion_1a5": [5, 3, 5, 4]
}

# ejercicio No 34 : Mascotas en una veterinaria (Clustering de razas/tamaños)
datos_vet = {
    "Mascota": ["M-1", "M-2", "M-3", "M-4"],
    "Peso_Kg": [5, 35, 3, 40],
    "Edad_Anios": [2, 8, 1, 10],
    "Especie": ["Perro", "Perro", "Gato", "Perro"]
}

# ejercicio No 35 : Tráfico en intersecciones para semáforos inteligentes (Clustering temporal)
datos_trafico = {
    "Hora": ["08:00", "12:00", "18:00", "03:00"],
    "Coches_Por_Min": [40, 15, 45, 2],
    "Peatones_Por_Min": [20, 10, 25, 0],
    "Dia_Semana": ["Lunes", "Lunes", "Lunes", "Lunes"]
}

# ejercicio No 36 : Vinos de una bodega para cata a ciegas (Clustering sensorial)
datos_vinos = {
    "Vino": ["V-1", "V-2", "V-3", "V-4"],
    "Acidez": [3.2, 4.5, 3.0, 4.8],
    "Taninos_1a10": [8, 4, 9, 3],
    "Azucar_Residual": [2, 15, 1, 20]
}

# ejercicio No 37 : Aplicaciones móviles para categorizar en tienda (Clustering de uso)
datos_apps = {
    "App": ["App-1", "App-2", "App-3", "App-4"],
    "Tamano_MB": [150, 40, 300, 20],
    "Uso_Diario_Min": [45, 10, 120, 5],
    "Categoria": ["Juego", "Utilidad", "Juego", "Social"]
}

# ejercicio No 38 : Pacientes con diabetes para subtipificar enfermedad (Clustering médico)
datos_diabetes = {
    "Paciente": ["D-1", "D-2", "D-3", "D-4"],
    "Glucosa_Ayunas": [110, 250, 105, 280],
    "IMC": [24, 35, 22, 38],
    "Edad_Diagnostico": [50, 35, 55, 30]
}

# ejercicio No 39 : Billetes de avión para detectar precios anómalos (Detección de Anomalías)
datos_boletos = {
    "Vuelo": ["B-1", "B-2", "B-3", "B-4"],
    "Precio_USD": [250, 260, 1500, 240],
    "Dias_Antelacion": [30, 32, 1, 28],
    "Clase": ["Economica", "Economica", "Economica", "Economica"]
}

# ejercicio No 40 : Árboles en un bosque para estudio ecológico (Clustering espacial)
datos_bosque = {
    "Arbol_ID": ["A-1", "A-2", "A-3", "A-4"],
    "Altura_m": [15, 5, 18, 4],
    "Diametro_Tronco_cm": [40, 15, 45, 12],
    "Especie": ["Roble", "Arbusto", "Roble", "Arbusto"]
}

# ejercicio No 41 : Rendimiento de baterías de autos eléctricos (Detección de degradación)
datos_baterias = {
    "Auto": ["EV-1", "EV-2", "EV-3", "EV-4"],
    "Ciclos_Carga": [500, 510, 2000, 480],
    "Capacidad_Restante_Pct": [95, 94, 60, 96],
    "Temperatura_Prom_C": [22, 23, 35, 21]
}

# ejercicio No 42 : Recetas de cocina para generar menús balanceados (Clustering nutricional)
datos_recetas = {
    "Receta": ["R-1", "R-2", "R-3", "R-4"],
    "Proteina_g": [30, 10, 35, 5],
    "Carbohidratos_g": [20, 60, 15, 70],
    "Grasas_g": [15, 20, 25, 10]
}

# ejercicio No 43 : Estaciones de bicicletas públicas para reubicación (Clustering geoespacial)
datos_bicis = {
    "Estacion": ["E-1", "E-2", "E-3", "E-4"],
    "Uso_Prom_Dia": [120, 20, 150, 15],
    "Capacidad": [30, 30, 40, 30],
    "Zona": ["Centro", "Residencial", "Centro", "Parque"]
}

# ejercicio No 44 : Certificados digitales para detectar suplantación (Detección de Anomalías)
datos_certificados = {
    "Dominio": ["google.com", "g00gle.com", "apple.com", "micros0ft.com"],
    "Dias_Desde_Creacion": [3000, 2, 5000, 1],
    "Longitud_Nombre": [10, 10, 9, 13],
    "Caracteres_Especiales": [0, 0, 0, 0]
}

# ejercicio No 45 : Hoteles en una ciudad para guías turísticas (Clustering de precios/servicios)
datos_hoteles = {
    "Hotel": ["H-1", "H-2", "H-3", "H-4"],
    "Estrellas": [5, 2, 4, 3],
    "Precio_Noche": [300, 60, 180, 100],
    "Tiene_Piscina": ["Si", "No", "Si", "No"]
}

# ejercicio No 46 : Partículas en un acelerador (Reducción de dimensionalidad / PCA)
datos_particulas = {
    "Evento": ["Ev-1", "Ev-2", "Ev-3", "Ev-4"],
    "Energia_GeV": [120, 125, 10, 118],
    "Momento": [80, 85, 5, 79],
    "Masa_Invariante": [90, 92, 2, 88]
}

# ejercicio No 47 : Compras en tienda de conveniencia (Reglas de asociación)
datos_conveniencia = {
    "Ticket": ["T-1", "T-2", "T-3", "T-4"],
    "Compra_Cafe": ["Si", "Si", "No", "Si"],
    "Compra_Pan": ["Si", "No", "Si", "Si"],
    "Compra_Cigarrillos": ["No", "Si", "No", "Si"]
}

# ejercicio No 48 : Rendimiento de servidores en la nube (Detección de cuellos de botella)
datos_servidores = {
    "Servidor": ["Srv-1", "Srv-2", "Srv-3", "Srv-4"],
    "CPU_Pct": [45, 98, 30, 50],
    "RAM_Pct": [60, 95, 40, 65],
    "Disco_IO": [20, 100, 15, 25]
}

# ejercicio No 49 : Estudiantes de idiomas para asignar nivel (Clustering)
datos_idiomas = {
    "Estudiante": ["I-1", "I-2", "I-3", "I-4"],
    "Test_Gramatica": [90, 40, 85, 35],
    "Test_Oral": [80, 50, 88, 45],
    "Horas_Practica": [100, 20, 120, 15]
}

# ejercicio No 50 : Contenedores de basura inteligentes para rutas de recolección (Clustering)
datos_basura = {
    "Contenedor": ["C-1", "C-2", "C-3", "C-4"],
    "Nivel_Llenado_Pct": [90, 30, 95, 20],
    "Dias_Desde_Ultima_Rec": [5, 2, 6, 1],
    "Tipo_Zona": ["Comercial", "Residencial", "Comercial", "Residencial"]
}

# ejercicio No 51 : Análisis de sentimientos en reseñas (Clustering de opiniones)
datos_resenas = {
    "Resena_ID": ["R-1", "R-2", "R-3", "R-4"],
    "Palabras_Positivas": [5, 0, 8, 1],
    "Palabras_Negativas": [0, 6, 1, 5],
    "Estrellas": [5, 1, 5, 2]
}

# ejercicio No 52 : Cultivos hidropónicos para ajustar nutrientes (Clustering)
datos_hidroponia = {
    "Bancal": ["B-1", "B-2", "B-3", "B-4"],
    "pH_Solucion": [6.0, 7.5, 5.8, 7.2],
    "Conductividad_Electrica": [1.5, 2.5, 1.2, 2.8],
    "Temperatura_Raiz_C": [20, 25, 19, 26]
}

# ejercicio No 53 : Patrones de uso de ascensores para optimizar energía (Clustering temporal)
datos_ascensor = {
    "Hora": ["08:00", "10:00", "13:00", "18:00"],
    "Viajes_Por_Hora": [120, 30, 50, 130],
    "Peso_Prom_Kg": [70, 50, 80, 75],
    "Pisos_Prom": [10, 5, 8, 12]
}

# ejercicio No 54 : Datos de terremotos para agrupar magnitudes/zonas (Clustering)
datos_sismos = {
    "Sismo": ["S-1", "S-2", "S-3", "S-4"],
    "Magnitud": [3.5, 7.2, 4.0, 8.1],
    "Profundidad_Km": [10, 150, 15, 30],
    "Zona": ["Costa", "Mar", "Costa", "Mar"]
}

# ejercicio No 55 : Clientes de gimnasio para detectar abandono (Detección de Anomalías / Clustering)
datos_gym_abandono = {
    "Cliente": ["GY-1", "GY-2", "GY-3", "GY-4"],
    "Dias_Ultima_Visita": [2, 45, 1, 60],
    "Meses_Inscrito": [12, 2, 24, 1],
    "Clases_Reservadas_Mes": [8, 0, 10, 0]
}

# ejercicio No 56 : Calzado deportivo para diseñar nuevas líneas (Clustering de morfología)
datos_zapatillas = {
    "Modelo": ["Z-1", "Z-2", "Z-3", "Z-4"],
    "Drop_mm": [8, 4, 10, 0],
    "Amortiguacion_1a10": [8, 4, 9, 2],
    "Peso_g": [250, 180, 280, 150]
}

# ejercicio No 57 : Consumo de electricidad por barrio (Detección de fraude/errores)
datos_luz = {
    "Medidor": ["M-1", "M-2", "M-3", "M-4"],
    "Consumo_KWh": [300, 320, 50, 310],
    "Tamano_Casa_m2": [100, 110, 100, 105],
    "Personas": [4, 4, 4, 4]
}

# ejercicio No 58 : Especies de aves por canto (Clustering acústico)
datos_aves = {
    "Muestra": ["A-1", "A-2", "A-3", "A-4"],
    "Frecuencia_Prom_Hz": [2000, 5000, 2200, 4800],
    "Duracion_Canto_Seg": [2.5, 1.0, 2.8, 1.2],
    "Repeticiones": [5, 15, 4, 18]
}

# ejercicio No 59 : Viajes de negocios para aprobar viáticos (Detección de Anomalías)
datos_viaticos = {
    "Empleado": ["VB-1", "VB-2", "VB-3", "VB-4"],
    "Monto_Total": [500, 550, 5000, 480],
    "Dias_Viaje": [3, 3, 4, 3],
    "Ciudad": ["Madrid", "Madrid", "Madrid", "Madrid"]
}

# ejercicio No 60 : Galaxias en un telescopio para clasificación astronómica (Clustering / Reducción dimensionalidad)
datos_galaxias = {
    "Galaxia": ["G-1", "G-2", "G-3", "G-4"],
    "Brillo_Magnitud": [12, 15, 11, 16],
    "Color_Indice": [0.5, 1.2, 0.4, 1.1],
    "Redshift": [0.05, 0.2, 0.04, 0.25]
}
```

### 💡 Consejos para usar estos ejemplos:
1. **Clustering (K-Means, DBSCAN, Hierarchical):** Usa los ejemplos con variables numéricas continuas (ej. #2, #4, #8).
2. **Detección de Anomalías (Isolation Forest, One-Class SVM):** Busca los ejemplos donde hay un valor "raro" o extremo comparado con el resto (ej. #3, #13, #15, #59).
3. **Reducción de Dimensionalidad (PCA, t-SNE):** Ideales para ejemplos con muchas variables numéricas correlacionadas (ej. #18, #32, #46).
4. **Datos Mixtos (K-Prototypes, Gower):** Ejemplos que combinan texto/categorías con números (ej. #1, #7, #20).
