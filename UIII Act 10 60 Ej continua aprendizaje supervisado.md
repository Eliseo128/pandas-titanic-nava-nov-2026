Aquí tienes **60 diccionarios de ejercicios prácticos de Aprendizaje Semisupervisado** numerados del 1 al 60, diseñados para funcionar directamente con `SelfTrainingClassifier` o `LabelSpreading` de `scikit-learn`.

Cada diccionario sigue una estructura estándar pedagógica de **4 claves con 12 elementos por lista**:

* **Clave 1 (`ID`):** Identificador único del registro.
* **Clave 2 (`Variable_1`):** Primera característica numérica.
* **Clave 3 (`Variable_2`):** Segunda característica numérica.
* **Clave 4 (`Etiqueta`):** Etiquetas parcialmente conocidas donde **`0`** es la clase negativa/normal, **`1`** es la clase positiva/anómala (solo 2 ejemplos conocidos por clase), y **`-1`** representa los **8 registros sin etiquetar** que el algoritmo debe aprender a clasificar automáticamente.

---

## 🏦 1. Finanzas, Banca y Prevención de Fraude (1–10)

```python
# Ejercicio No 1: Detección de fraude en transacciones bancarias
datos_fraude_banco = {
    "Transaccion_ID": [f"TX-{i:03d}" for i in range(1, 13)],
    "Monto_USD": [120, 150, 1800, 2100, 110, 140, 135, 160, 1950, 2200, 1750, 2050],
    "Hora_Dia": [14, 16, 3, 2, 12, 15, 11, 17, 4, 1, 3, 2],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Legítima, 1=Fraude, -1=Sin etiquetar
}

# Ejercicio No 2: Aprobación de créditos hipotecarios
datos_credito = {
    "Solicitud_ID": [f"CR-{i:03d}" for i in range(1, 13)],
    "Ingreso_Mensual": [4500, 5000, 900, 1100, 4800, 5200, 4600, 5100, 950, 1050, 850, 1150],
    "Deuda_Actual_Pct": [15, 12, 75, 80, 14, 10, 18, 13, 72, 78, 82, 70],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Aprobado, 0=Rechazado, -1=Sin etiquetar
}

# Ejercicio No 3: Detección de lavado de dinero en transferencias
datos_lavado_dinero = {
    "Cuenta_ID": [f"CTA-{i:03d}" for i in range(1, 13)],
    "Depositos_Efectivo_Mes": [2, 3, 45, 52, 1, 3, 2, 4, 48, 55, 42, 50],
    "Paises_Destino": [1, 1, 9, 11, 1, 2, 1, 1, 8, 10, 9, 12],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Normal, 1=Sospechosa, -1=Sin etiquetar
}

# Ejercicio No 4: Predicción de impago en tarjetas de crédito (Default)
datos_default_tarjeta = {
    "Cliente_ID": [f"TC-{i:03d}" for i in range(1, 13)],
    "Dias_Atraso_Prom": [0, 2, 45, 60, 1, 0, 3, 1, 50, 55, 42, 65],
    "Uso_Linea_Credito_Pct": [25, 30, 95, 98, 20, 28, 32, 22, 92, 96, 90, 99],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Al corriente, 1=Riesgo Impago, -1=Sin etiquetar
}

# Ejercicio No 5: Fraude en reclamaciones de seguros médicos
datos_fraude_seguro = {
    "Poliza_ID": [f"SEG-{i:03d}" for i in range(1, 13)],
    "Reclamos_Anuales": [1, 0, 8, 10, 1, 1, 0, 2, 9, 11, 7, 9],
    "Monto_Reclamado_USD": [300, 150, 12000, 15000, 250, 400, 100, 350, 13500, 14500, 11000, 16000],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Válido, 1=Fraude, -1=Sin etiquetar
}

# Ejercicio No 6: Clasificación de acciones bursátiles (Alcista vs Bajista)
datos_bolsa_semi = {
    "Accion_ID": [f"STK-{i:03d}" for i in range(1, 13)],
    "Crecimiento_Ingresos_Pct": [28, 32, -12, -15, 30, 25, 35, 29, -10, -18, -14, -11],
    "Relacion_Precio_Ganancia": [18, 20, 65, 72, 19, 17, 21, 18, 68, 75, 62, 70],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Comprar, 0=Vender, -1=Sin etiquetar
}

# Ejercicio No 7: Detección de robo de identidad en apertura de cuentas
datos_robo_identidad = {
    "Registro_ID": [f"REG-{i:03d}" for i in range(1, 13)],
    "Segundos_Llenado_Form": [120, 140, 8, 10, 130, 115, 150, 125, 9, 7, 11, 8],
    "Intentos_Fallidos_OTP": [0, 1, 6, 8, 0, 0, 1, 0, 7, 9, 5, 7],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Humano Real, 1=Bot/Robo, -1=Sin etiquetar
}

# Ejercicio No 8: Fuga de clientes bancarios (Churn)
datos_churn_banco = {
    "Usuario_ID": [f"USR-{i:03d}" for i in range(1, 13)],
    "Operaciones_App_Mes": [22, 25, 1, 2, 20, 24, 28, 21, 0, 1, 2, 1],
    "Quejas_CallCenter": [0, 0, 5, 6, 0, 1, 0, 0, 4, 7, 5, 6],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Retenido, 1=Abandona, -1=Sin etiquetar
}

# Ejercicio No 9: Detección de facturas falsas en contabilidad
datos_facturas = {
    "Factura_ID": [f"FAC-{i:03d}" for i in range(1, 13)],
    "Diferencia_Orden_Compra": [0.0, 0.5, 450.0, 520.0, 0.0, 0.2, 0.0, 0.8, 480.0, 600.0, 410.0, 550.0],
    "Antiguedad_Proveedor_Dias": [720, 850, 3, 5, 680, 900, 750, 810, 2, 4, 6, 1],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Auténtica, 1=Apócrifa, -1=Sin etiquetar
}

# Ejercicio No 10: Evaluación de rentabilidad de sucursales
datos_sucursales = {
    "Sucursal_ID": [f"SUC-{i:03d}" for i in range(1, 13)],
    "Clientes_Nuevos_Mes": [180, 210, 25, 30, 195, 220, 175, 200, 20, 35, 28, 22],
    "Costo_Operativo_Miles": [40, 42, 85, 90, 38, 45, 41, 39, 88, 92, 82, 95],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Rentable, 0=Déficit, -1=Sin etiquetar
}

```

---

## 👁️ 2. Visión Artificial e Inspección de Imágenes (11–20)

```python
# Ejercicio No 11: Detección de imágenes borrosas vs nítidas
datos_nitidez_img = {
    "Imagen_ID": [f"IMG-{i:03d}" for i in range(1, 13)],
    "Varianza_Laplaciano": [650, 720, 35, 42, 680, 750, 620, 700, 28, 40, 32, 45],
    "Gradiente_Bordes": [85, 90, 12, 15, 88, 92, 82, 89, 10, 14, 11, 16],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Nítida, 0=Borrosa, -1=Sin etiquetar
}

# Ejercicio No 12: Control de calidad de manzanas por visión artificial
datos_manzanas_cv = {
    "Fruta_ID": [f"FRU-{i:03d}" for i in range(1, 13)],
    "Porcentaje_Color_Rojo": [88, 92, 25, 30, 85, 90, 87, 94, 22, 28, 20, 32],
    "Manchas_Oscuras_Px": [10, 15, 450, 520, 12, 8, 18, 14, 480, 550, 420, 500],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Exportación, 0=Rechazo, -1=Sin etiquetar
}

# Ejercicio No 13: Detección de placas vehiculares legibles en cámaras viales
datos_placas_cv = {
    "Captura_ID": [f"PLT-{i:03d}" for i in range(1, 13)],
    "Contraste_Caracteres": [0.85, 0.90, 0.18, 0.22, 0.88, 0.82, 0.91, 0.86, 0.15, 0.20, 0.19, 0.24],
    "Angulo_Inclinacion": [4, 6, 48, 55, 5, 3, 7, 4, 52, 60, 45, 50],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Legible OCR, 0=Ilegible, -1=Sin etiquetar
}

# Ejercicio No 14: Clasificación de rayos X pulmonares (Sano vs Neumonía)
datos_rayosx = {
    "Placa_ID": [f"RX-{i:03d}" for i in range(1, 13)],
    "Opacidad_Pulmonar_Pct": [12, 15, 68, 75, 14, 11, 16, 13, 70, 78, 65, 72],
    "Simetria_Hemisferios": [0.95, 0.93, 0.58, 0.52, 0.94, 0.96, 0.92, 0.95, 0.55, 0.50, 0.60, 0.54],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Sano, 1=Anomalía, -1=Sin etiquetar
}

# Ejercicio No 15: Detección de uso de casco de seguridad en obra
datos_cascos_cv = {
    "Obrero_ID": [f"OBR-{i:03d}" for i in range(1, 13)],
    "Brillo_Zona_Superior": [210, 225, 45, 50, 215, 230, 205, 220, 40, 55, 42, 48],
    "Circularidad_Contorno": [0.88, 0.91, 0.42, 0.48, 0.89, 0.92, 0.86, 0.90, 0.40, 0.45, 0.44, 0.47],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Con Casco, 0=Sin Casco, -1=Sin etiquetar
}

# Ejercicio No 16: Detección de incendios forestales en imágenes satelitales
datos_incendios_sat = {
    "Sector_ID": [f"SAT-{i:03d}" for i in range(1, 13)],
    "Intensidad_Infrarroja": [40, 48, 240, 252, 42, 38, 45, 50, 235, 248, 242, 255],
    "Indice_Vegetacion_NDVI": [0.78, 0.82, 0.08, 0.05, 0.80, 0.75, 0.81, 0.79, 0.06, 0.04, 0.09, 0.07],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Bosque Sano, 1=Fuego Activo, -1=Sin etiquetar
}

# Ejercicio No 17: Verificación de autenticidad de billetes por escáner óptico
datos_billetes_cv = {
    "Billete_ID": [f"BIL-{i:03d}" for i in range(1, 13)],
    "Reflectancia_UV": [18, 22, 185, 200, 20, 16, 21, 19, 190, 210, 180, 195],
    "Grosor_Micro_mm": [0.11, 0.11, 0.16, 0.17, 0.11, 0.12, 0.11, 0.11, 0.16, 0.18, 0.15, 0.17],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Auténtico, 0=Falso, -1=Sin etiquetar
}

# Ejercicio No 18: Clasificación de defectos en tarjetas electrónicas (PCB)
datos_pcb_cv = {
    "Placa_ID": [f"PCB-{i:03d}" for i in range(1, 13)],
    "Soldaduras_Detectadas": [48, 48, 41, 39, 48, 48, 48, 48, 42, 40, 43, 38],
    "Area_Cobre_Expuesto": [120, 125, 680, 750, 118, 122, 121, 124, 710, 780, 650, 730],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Aprobada, 0=Defectuosa, -1=Sin etiquetar
}

# Ejercicio No 19: Detección de somnolencia en conductores por cámara facial
datos_somnolencia = {
    "Frame_ID": [f"DRV-{i:03d}" for i in range(1, 13)],
    "Apertura_Ojos_EAR": [0.34, 0.36, 0.12, 0.10, 0.35, 0.33, 0.37, 0.34, 0.11, 0.09, 0.13, 0.10],
    "Inclinacion_Cabeza_Deg": [3, 5, 28, 32, 4, 2, 6, 4, 30, 35, 26, 31],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Alerta, 1=Fatiga/Sueño, -1=Sin etiquetar
}

# Ejercicio No 20: Clasificación de residuos reciclables en banda óptica
datos_reciclaje_cv = {
    "Objeto_ID": [f"REC-{i:03d}" for i in range(1, 13)],
    "Transparencia_Optica": [0.85, 0.90, 0.05, 0.08, 0.88, 0.82, 0.91, 0.86, 0.04, 0.06, 0.07, 0.05],
    "Brillo_Especular": [190, 210, 40, 45, 195, 185, 205, 200, 35, 42, 38, 48],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Botella PET, 0=Cartón, -1=Sin etiquetar
}

```

---

## 🛡️ 3. Ciberseguridad, Redes y Sistemas (21–30)

```python
# Ejercicio No 21: Detección de intrusiones en firewall (Tráfico Normal vs Ataque)
datos_firewall = {
    "Conexion_ID": [f"NET-{i:03d}" for i in range(1, 13)],
    "Bytes_Por_Paquete": [512, 600, 64, 48, 540, 580, 500, 620, 56, 40, 60, 52],
    "Frecuencia_SYN_Seg": [2, 3, 850, 920, 1, 2, 4, 2, 880, 950, 810, 900],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Normal, 1=SYN Flood, -1=Sin etiquetar
}

# Ejercicio No 22: Detección de sitios web de Phishing
datos_phishing = {
    "URL_ID": [f"URL-{i:03d}" for i in range(1, 13)],
    "Longitud_URL": [24, 28, 115, 130, 22, 30, 25, 27, 120, 140, 110, 125],
    "Antiguedad_Dominio_Dias": [1800, 2200, 4, 2, 1950, 2500, 1700, 2100, 3, 1, 5, 2],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Segura, 1=Phishing, -1=Sin etiquetar
}

# Ejercicio No 23: Detección de Ransomware por actividad de archivos
datos_ransomware = {
    "Proceso_ID": [f"PID-{i:03d}" for i in range(1, 13)],
    "Archivos_Modificados_Min": [3, 5, 420, 500, 2, 4, 6, 3, 450, 520, 390, 480],
    "Entropia_Escritura": [3.2, 3.5, 7.9, 8.0, 3.1, 3.4, 3.6, 3.3, 7.8, 8.0, 7.7, 7.9],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Proceso Sano, 1=Ransomware, -1=Sin etiquetar
}

# Ejercicio No 24: Clasificación de reseñas falsas (Bots) en e-commerce
datos_resenas_bots = {
    "Review_ID": [f"REV-{i:03d}" for i in range(1, 13)],
    "Longitud_Palabras": [65, 80, 6, 8, 70, 75, 60, 85, 5, 7, 9, 6],
    "Resenas_Mismo_Dia": [1, 1, 35, 42, 1, 2, 1, 1, 38, 45, 30, 40],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Comprador Real, 1=Bot Spam, -1=Sin etiquetar
}

# Ejercicio No 25: Detección de fuga de datos internos (Data Exfiltration)
datos_exfiltracion = {
    "Empleado_ID": [f"EMP-{i:03d}" for i in range(1, 13)],
    "MB_Subidos_Nube_Dia": [45, 60, 8500, 9200, 50, 40, 55, 65, 8800, 9500, 8100, 9000],
    "Accesos_Fuera_Horario": [0, 1, 14, 18, 0, 0, 1, 0, 15, 20, 12, 16],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Normal, 1=Fuga Datos, -1=Sin etiquetar
}

# Ejercicio No 26: Predicción de fallo en discos duros (SMART)
datos_discos_duros = {
    "Disco_ID": [f"HDD-{i:03d}" for i in range(1, 13)],
    "Sectores_Reasignados": [0, 1, 180, 220, 0, 0, 2, 1, 195, 240, 170, 210],
    "Temperatura_C": [34, 36, 56, 60, 33, 35, 37, 34, 58, 62, 55, 59],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Saludable, 1=Fallo Inminente, -1=Sin etiquetar
}

# Ejercicio No 27: Detección de cuentas falsas en redes sociales
datos_cuentas_fake = {
    "Perfil_ID": [f"USR-{i:03d}" for i in range(1, 13)],
    "Seguidos_Total": [320, 410, 4800, 5000, 350, 390, 300, 430, 4900, 5000, 4600, 4950],
    "Seguidores_Total": [290, 380, 12, 18, 310, 360, 280, 400, 15, 10, 20, 14],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Real, 1=Cuenta Falsa, -1=Sin etiquetar
}

# Ejercicio No 28: Clasificación de consumo de memoria (Memory Leak en apps)
datos_memory_leak = {
    "Servicio_ID": [f"SVC-{i:03d}" for i in range(1, 13)],
    "Crecimiento_RAM_MB_Hr": [0.5, 0.8, 120.0, 145.0, 0.4, 0.6, 0.9, 0.5, 130.0, 150.0, 115.0, 140.0],
    "Recolecciones_GC_Min": [2, 3, 45, 52, 2, 2, 4, 3, 48, 55, 42, 50],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Estable, 1=Memory Leak, -1=Sin etiquetar
}

# Ejercicio No 29: Detección de ataques de fuerza bruta SSH
datos_ssh_ataque = {
    "IP_ID": [f"IP-{i:03d}" for i in range(1, 13)],
    "Intentos_Login_Min": [1, 2, 95, 110, 1, 1, 2, 1, 100, 120, 88, 105],
    "Usuarios_Distintos": [1, 1, 25, 30, 1, 1, 1, 1, 28, 32, 22, 27],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Admin Legítimo, 1=Fuerza Bruta, -1=Sin etiquetar
}

# Ejercicio No 30: Clasificación de paquetes VoIP (Llamada clara vs Congestión)
datos_voip = {
    "Llamada_ID": [f"CALL-{i:03d}" for i in range(1, 13)],
    "Jitter_ms": [8, 12, 95, 110, 9, 10, 14, 7, 100, 120, 90, 105],
    "Perdida_Paquetes_Pct": [0.2, 0.5, 14.0, 18.0, 0.3, 0.1, 0.4, 0.2, 15.0, 19.0, 12.0, 16.0],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Audio HD, 0=Cortes/Mala, -1=Sin etiquetar
}

```

---

## 🏥 4. Medicina, Salud y Biotecnología (31–40)

```python
# Ejercicio No 31: Detección temprana de diabetes tipo 2
datos_diabetes = {
    "Paciente_ID": [f"PAC-{i:03d}" for i in range(1, 13)],
    "Glucosa_Ayunas": [85, 90, 165, 180, 88, 82, 92, 86, 170, 190, 158, 175],
    "Indice_Masa_Corporal": [22.5, 23.0, 33.5, 35.0, 22.0, 21.8, 23.5, 22.8, 34.0, 36.2, 32.8, 34.5],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Sano, 1=Riesgo Diabetes, -1=Sin etiquetar
}

# Ejercicio No 32: Clasificación de tumores mamarios por biopsia celular
datos_biopsia = {
    "Muestra_ID": [f"BIO-{i:03d}" for i in range(1, 13)],
    "Radio_Nucleo_um": [11.2, 12.0, 22.5, 24.0, 11.5, 10.8, 12.2, 11.0, 23.0, 25.1, 21.8, 23.5],
    "Irregularidad_Borde": [0.12, 0.15, 0.68, 0.75, 0.13, 0.11, 0.16, 0.14, 0.70, 0.78, 0.65, 0.72],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Benigno, 1=Maligno, -1=Sin etiquetar
}

# Ejercicio No 33: Detección de apnea del sueño por oximetría nocturna
datos_apnea = {
    "Estudio_ID": [f"SLP-{i:03d}" for i in range(1, 13)],
    "Saturacion_O2_Min": [96, 95, 78, 75, 97, 95, 96, 94, 80, 74, 82, 76],
    "Pausas_Respiratorias_Hr": [2, 3, 32, 38, 1, 2, 3, 2, 35, 40, 29, 36],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Normal, 1=Apnea Severa, -1=Sin etiquetar
}

# Ejercicio No 34: Diagnóstico de hipertensión arterial
datos_hipertension = {
    "Paciente_ID": [f"HTA-{i:03d}" for i in range(1, 13)],
    "Presion_Sistolica": [115, 118, 155, 165, 112, 120, 116, 114, 160, 170, 152, 162],
    "Presion_Diastolica": [75, 78, 98, 105, 72, 79, 76, 74, 100, 108, 96, 102],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Normotenso, 1=Hipertenso, -1=Sin etiquetar
}

# Ejercicio No 35: Clasificación de arritmias cardíacas por ECG
datos_ecg = {
    "Registro_ID": [f"ECG-{i:03d}" for i in range(1, 13)],
    "Frecuencia_Cardiaca": [68, 72, 145, 160, 70, 65, 74, 69, 150, 165, 140, 155],
    "Variabilidad_RR_ms": [45, 50, 180, 210, 48, 42, 52, 46, 190, 220, 175, 200],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Ritmo Sinusal, 1=Arritmia, -1=Sin etiquetar
}

# Ejercicio No 36: Detección de anemia mediante biometría hemática
datos_anemia = {
    "Analisis_ID": [f"LAB-{i:03d}" for i in range(1, 13)],
    "Hemoglobina_g_dL": [14.5, 15.0, 8.5, 9.0, 14.8, 14.2, 15.2, 14.6, 8.2, 9.2, 8.8, 8.0],
    "Hematocrito_Pct": [44, 46, 27, 29, 45, 43, 47, 44, 26, 30, 28, 25],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Normal, 1=Anemia, -1=Sin etiquetar
}

# Ejercicio No 37: Riesgo de lesión muscular en atletas de alto rendimiento
datos_lesion_deporte = {
    "Atleta_ID": [f"ATL-{i:03d}" for i in range(1, 13)],
    "Carga_Entrenamiento": [450, 480, 920, 980, 460, 440, 490, 470, 950, 1000, 900, 960],
    "Horas_Recuperacion": [9, 8.5, 4.5, 4.0, 8.8, 9.2, 8.4, 8.7, 4.2, 3.8, 4.8, 4.1],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Óptimo, 1=Riesgo Lesión, -1=Sin etiquetar
}

# Ejercicio No 38: Detección de deshidratación severa en urgencias
datos_deshidratacion = {
    "Paciente_ID": [f"URG-{i:03d}" for i in range(1, 13)],
    "Sodio_Serico_mEq": [138, 140, 154, 158, 139, 137, 141, 138, 155, 160, 152, 156],
    "Turgencia_Piel_Seg": [1, 1, 5, 6, 1, 1, 1, 1, 5, 7, 4, 6],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Hidratado, 1=Deshidratado, -1=Sin etiquetar
}

# Ejercicio No 39: Evaluación de eficacia de fármaco en ensayo clínico
datos_ensayo_clinico = {
    "Sujeto_ID": [f"SUB-{i:03d}" for i in range(1, 13)],
    "Reduccion_Inflamacion": [65, 70, 8, 12, 68, 62, 72, 66, 10, 5, 14, 9],
    "Nivel_Proteina_C": [1.2, 1.0, 8.5, 9.2, 1.1, 1.4, 0.9, 1.3, 8.8, 9.5, 8.1, 9.0],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Responde, 0=No Responde, -1=Sin etiquetar
}

# Ejercicio No 40: Detección de fatiga visual digital
datos_fatiga_visual = {
    "Usuario_ID": [f"EYE-{i:03d}" for i in range(1, 13)],
    "Parpadeos_Por_Min": [16, 18, 4, 5, 17, 15, 19, 16, 3, 6, 4, 5],
    "Horas_Pantalla_Continua": [1.5, 2.0, 7.5, 8.5, 1.8, 1.2, 2.2, 1.6, 8.0, 9.0, 7.0, 8.2],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Saludable, 1=Síndrome Visual, -1=Sin etiquetar
}

```

---

## 🏭 5. Industria, Educación y Medio Ambiente (41–60)

```python
# Ejercicio No 41: Mantenimiento predictivo de motores industriales
datos_motores = {
    "Motor_ID": [f"MTR-{i:03d}" for i in range(1, 13)],
    "Vibracion_Hz": [12, 14, 65, 72, 13, 11, 15, 12, 68, 75, 62, 70],
    "Temperatura_Rodamiento": [45, 48, 92, 98, 46, 44, 49, 47, 95, 102, 90, 96],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Operativo, 1=Falla Próxima, -1=Sin etiquetar
}

# Ejercicio No 42: Control de calidad en botellas de vidrio (Línea de producción)
datos_botellas = {
    "Lote_ID": [f"BOT-{i:03d}" for i in range(1, 13)],
    "Presion_Soportada_Bar": [18, 19, 7, 8, 18.5, 17.8, 19.2, 18.2, 6.5, 8.2, 7.2, 7.8],
    "Microfisuras_Detectadas": [0, 0, 4, 5, 0, 0, 0, 0, 5, 6, 3, 4],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Aprobada, 0=Defectuosa, -1=Sin etiquetar
}

# Ejercicio No 43: Detección de deserción escolar universitaria
datos_desercion = {
    "Alumno_ID": [f"ALU-{i:03d}" for i in range(1, 13)],
    "Asistencia_Pct": [92, 95, 45, 50, 90, 94, 88, 96, 48, 40, 52, 44],
    "Tareas_Entregadas_Pct": [90, 95, 30, 35, 88, 92, 85, 94, 28, 25, 38, 32],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Continúa, 1=Riesgo Abandono, -1=Sin etiquetar
}

# Ejercicio No 44: Detección de plagio en entregas de código de programación
datos_plagio_codigo = {
    "Entrega_ID": [f"COD-{i:03d}" for i in range(1, 13)],
    "Similitud_AST_Pct": [12, 15, 94, 98, 14, 10, 18, 13, 95, 99, 91, 96],
    "Tiempo_Edicion_Min": [85, 95, 4, 3, 90, 80, 100, 88, 5, 2, 6, 4],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Original, 1=Copia, -1=Sin etiquetar
}

# Ejercicio No 45: Clasificación de potabilidad de agua en planta tratadora
datos_agua_potable = {
    "Muestra_ID": [f"H2O-{i:03d}" for i in range(1, 13)],
    "Turbidez_NTU": [1.2, 1.5, 14.0, 16.5, 1.3, 1.1, 1.6, 1.4, 15.0, 18.0, 13.5, 16.0],
    "Cloro_Residual_mg": [1.5, 1.8, 0.05, 0.02, 1.6, 1.4, 1.7, 1.5, 0.04, 0.01, 0.06, 0.03],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Potable, 0=Contaminada, -1=Sin etiquetar
}

# Ejercicio No 46: Detección de fugas en tuberías de agua potable
datos_fugas_agua = {
    "Tramo_ID": [f"TUB-{i:03d}" for i in range(1, 13)],
    "Presion_PSI": [55, 58, 22, 25, 56, 54, 59, 57, 20, 26, 23, 21],
    "Ruido_Acustico_dB": [15, 18, 72, 78, 16, 14, 19, 17, 75, 82, 70, 76],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Intacta, 1=Fuga Activa, -1=Sin etiquetar
}

# Ejercicio No 47: Predicción de alerta sísmica (Ruido ambiental vs Onda P)
datos_sismos = {
    "Sensor_ID": [f"SIS-{i:03d}" for i in range(1, 13)],
    "Aceleracion_cm_s2": [0.2, 0.3, 18.5, 22.0, 0.25, 0.18, 0.32, 0.22, 20.0, 24.5, 17.0, 21.0],
    "Frecuencia_Dominante": [25, 28, 3.5, 2.8, 26, 24, 29, 27, 3.2, 2.5, 4.0, 3.0],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Tráfico/Ruido, 1=Sismo Real, -1=Sin etiquetar
}

# Ejercicio No 48: Detección de robo de electricidad (Diablitos / Bypass)
datos_robo_luz = {
    "Contrato_ID": [f"CFE-{i:03d}" for i in range(1, 13)],
    "Consumo_Facturado_kWh": [350, 380, 45, 50, 360, 340, 390, 370, 40, 55, 48, 42],
    "Carga_Instantanea_Amp": [4.5, 5.0, 18.0, 21.0, 4.8, 4.2, 5.2, 4.6, 19.5, 22.0, 17.5, 20.0],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Normal, 1=Alterado, -1=Sin etiquetar
}

# Ejercicio No 49: Clasificación de suelos aptos para cultivo de aguacate
datos_suelo_agricola = {
    "Terreno_ID": [f"TER-{i:03d}" for i in range(1, 13)],
    "Nivel_pH": [6.2, 6.5, 8.4, 8.7, 6.3, 6.1, 6.6, 6.4, 8.5, 8.9, 8.3, 8.6],
    "Drenaje_mm_Hr": [45, 50, 5, 8, 48, 42, 52, 46, 6, 4, 9, 7],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Apto, 0=No Apto, -1=Sin etiquetar
}

# Ejercicio No 50: Detección de plagas en invernadero por sensores ambientales
datos_plagas = {
    "Nave_ID": [f"INV-{i:03d}" for i in range(1, 13)],
    "Humedad_Relativa_Pct": [58, 62, 92, 95, 60, 56, 64, 59, 93, 96, 90, 94],
    "Mordeduras_Hoja_Prom": [0, 1, 14, 18, 0, 0, 1, 0, 15, 19, 12, 16],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=Sano, 1=Brote Plaga, -1=Sin etiquetar
}

# Ejercicio No 51: Clasificación de calidad de granos de café tostado
datos_cafe = {
    "Muestra_ID": [f"CAF-{i:03d}" for i in range(1, 13)],
    "Humedad_Grano_Pct": [10.5, 11.0, 16.5, 17.2, 10.8, 10.2, 11.2, 10.6, 16.8, 17.5, 16.0, 17.0],
    "Defectos_Por_300g": [2, 3, 28, 34, 2, 1, 4, 2, 30, 36, 25, 32],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Especialidad, 0=Comercial Bajo, -1=Sin etiquetar
}

# Ejercicio No 52: Detección de retrasos críticos en vuelos comerciales
datos_vuelos = {
    "Vuelo_ID": [f"FLT-{i:03d}" for i in range(1, 13)],
    "Velocidad_Viento_Nudos": [8, 12, 42, 48, 10, 7, 14, 9, 45, 50, 39, 44],
    "Visibilidad_Km": [10.0, 9.5, 1.2, 0.8, 10.0, 9.8, 9.2, 10.0, 1.0, 0.5, 1.5, 1.1],
    "Etiqueta": [0, 0, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1]  # 0=A Tiempo, 1=Demora/Cancelado, -1=Sin etiquetar
}

# Ejercicio No 53: Evaluación de desgaste de neumáticos en flotilla de camiones
datos_neumaticos = {
    "Llanta_ID": [f"TIR-{i:03d}" for i in range(1, 13)],
    "Profundidad_Dibujo_mm": [8.5, 9.0, 1.8, 1.5, 8.8, 8.2, 9.2, 8.6, 1.6, 1.2, 2.0, 1.7],
    "Km_Recorridos_Miles": [15, 12, 95, 105, 14, 18, 10, 16, 98, 110, 90, 100],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Segura, 0=Cambio Urgente, -1=Sin etiquetar
}

# Ejercicio No 54: Detección de botellas mal tapadas por torque y nivel
datos_embotelladora = {
    "Botella_ID": [f"EMB-{i:03d}" for i in range(1, 13)],
    "Nivel_Llenado_ml": [500, 501, 465, 470, 500, 499, 502, 500, 468, 460, 472, 466],
    "Torque_Tapa_Nm": [1.8, 1.9, 0.6, 0.7, 1.85, 1.75, 1.95, 1.82, 0.65, 0.5, 0.75, 0.62],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Sellada OK, 0=Merma, -1=Sin etiquetar
}

# Ejercicio No 55: Clasificación de candidatos en reclutamiento técnico
datos_reclutamiento = {
    "Candidato_ID": [f"HR-{i:03d}" for i in range(1, 13)],
    "Puntaje_Prueba_Codigo": [88, 92, 35, 42, 90, 85, 94, 89, 38, 30, 45, 40],
    "Anos_Experiencia_Tech": [4, 5, 0, 1, 4.5, 3.5, 5.5, 4, 0.5, 0, 1, 0.5],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Entrevista Final, 0=Descartado, -1=Sin etiquetar
}

# Ejercicio No 56: Detección de anomalías en paneles solares
datos_paneles_solares = {
    "Panel_ID": [f"SOL-{i:03d}" for i in range(1, 13)],
    "Voltaje_Salida_V": [38.5, 39.0, 14.0, 16.5, 38.8, 38.2, 39.2, 38.6, 15.0, 12.5, 17.0, 14.5],
    "Temperatura_Celda_C": [42, 44, 78, 82, 43, 41, 45, 42, 80, 85, 76, 79],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Generando OK, 0=Celda Dañada, -1=Sin etiquetar
}

# Ejercicio No 57: Predicción de viralidad de videos cortos
datos_videos_virales = {
    "Video_ID": [f"VID-{i:03d}" for i in range(1, 13)],
    "Retencion_3_Seg_Pct": [82, 86, 22, 26, 84, 80, 88, 83, 24, 18, 28, 25],
    "Compartidos_Por_1000": [95, 110, 4, 6, 100, 90, 115, 98, 5, 3, 7, 4],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Viral, 0=Bajo Alcance, -1=Sin etiquetar
}

# Ejercicio No 58: Detección de baterías de litio defectuosas en fábrica
datos_baterias_fab = {
    "Celda_ID": [f"BAT-{i:03d}" for i in range(1, 13)],
    "Resistencia_Interna_mOhm": [14, 15, 58, 65, 14.5, 13.8, 15.2, 14.2, 60, 68, 55, 62],
    "Capacidad_Real_mAh": [3200, 3250, 2100, 1950, 3220, 3180, 3280, 3210, 2050, 1900, 2150, 2000],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Grado A, 0=Rechazo, -1=Sin etiquetar
}

# Ejercicio No 59: Clasificación de rutas de entrega óptimas vs congestionadas
datos_logistica_rutas = {
    "Viaje_ID": [f"LOG-{i:03d}" for i in range(1, 13)],
    "Velocidad_Promedio_KmH": [48, 52, 11, 14, 50, 46, 54, 49, 12, 9, 15, 13],
    "Paradas_Semaforo_Km": [1, 1, 9, 11, 1, 2, 1, 1, 10, 12, 8, 10],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Fluida, 0=Atasco Severo, -1=Sin etiquetar
}

# Ejercicio No 60: Detección de fallos en impresoras 3D por extrusión
datos_impresion_3d = {
    "Pieza_ID": [f"3DP-{i:03d}" for i in range(1, 13)],
    "Flujo_Filamento_Pct": [100, 101, 62, 68, 99, 100, 102, 100, 65, 58, 70, 64],
    "Variacion_Temp_Boquilla": [0.5, 0.8, 12.0, 15.0, 0.6, 0.4, 0.9, 0.7, 13.5, 16.0, 11.0, 14.0],
    "Etiqueta": [1, 1, 0, 0, -1, -1, -1, -1, -1, -1, -1, -1]  # 1=Impresión Limpia, 0=Atasco/Fallo, -1=Sin etiquetar
}

```

---

## 💡 Dinámica Recomendada para Evaluar en Clase

1. **Asignación individual:** Entrega 1 diccionario distinto a cada alumno (ej. Alumno 1 $\rightarrow$ `datos_fraude_banco`, Alumno 12 $\rightarrow$ `datos_manzanas_cv`).
2. **Entrenamiento:** El alumno debe transformar el diccionario en un `DataFrame`, escalar las 2 columnas numéricas con `StandardScaler()` y entrenar `SelfTrainingClassifier(RandomForestClassifier(random_state=42), threshold=0.80)`.
3. **Entregable:** Mostrar en consola los **8 registros marcados inicialmente como `-1**` junto con la etiqueta `0` o `1` que el modelo descubrió automáticamente, más su gráfica de dispersión en `matplotlib`.
