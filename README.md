# 🚖 RideFare — Uber & Lyft Price Analysis

## 📌 Descripción del Proyecto

RideFare es un proyecto de análisis de datos enfocado en comprender los factores que influyen en el precio de viajes de transporte por aplicación (Uber y Lyft), utilizando información de viajes y condiciones climáticas.

El proyecto integra múltiples fuentes de datos, aplica procesos de limpieza y transformación, y desarrolla visualizaciones que permiten identificar patrones de precios, comportamiento de la demanda y diferencias competitivas entre plataformas.

Este trabajo fue desarrollado como parte del Bootcamp de Data Analytics de ESPOL.

---

## 🎯 Objetivos

- Analizar qué variables influyen en el precio de los viajes.
- Comparar el comportamiento de tarifas entre Uber y Lyft.
- Evaluar el impacto del clima en la variación de precios.
- Identificar patrones de demanda por zonas y categorías de servicio.
- Generar insights que apoyen decisiones estratégicas en plataformas de movilidad.

---

## 📊 Dataset

El proyecto utiliza dos conjuntos de datos principales:

### Ride Dataset (Viajes)

- 693,071 registros
- Variables:
  - price
  - distance
  - cab_type
  - source
  - destination
  - surge_multiplier
  - name (tipo de servicio)
  - time_stamp
  - product_id
  - id

### Weather Dataset (Clima)

- 6,276 registros
- Variables:
  - temp
  - rain
  - humidity
  - wind
  - pressure
  - clouds
  - location
  - time_stamp

Los timestamps fueron estandarizados debido a diferencias de unidades entre datasets (milisegundos vs segundos).

---

## 🧹 Procesamiento y Limpieza de Datos

Principales acciones realizadas:

- Conversión de timestamps a formato datetime.
- Eliminación de registros con precios nulos correspondientes a Taxi.
- Imputación de valores faltantes en lluvia con 0.
- Detección y eliminación de outliers mediante método IQR.
- Creación de datasets limpios para análisis.

Estas transformaciones permitieron mejorar la calidad y confiabilidad del análisis posterior.

---

## 📈 Análisis Realizados

El proyecto aborda dos líneas principales:

### 1️⃣ Impacto del clima y la demanda temporal en el precio

Variables consideradas:

- Precio del viaje
- Surge multiplier
- Temperatura
- Lluvia
- Hora del día
- Día de la semana
- Plataforma (Uber vs Lyft)

### 2️⃣ Eficiencia de costos y competencia entre plataformas

Variables consideradas:

- Distancia
- Precio
- Tipo de servicio
- Ruta (origen — destino)
- Precio por kilómetro

---

## 🔍 Insights Principales

Entre los hallazgos más relevantes:

- Lyft presenta precios promedio más altos y mayor variabilidad.
- Uber tiende a tener precios más económicos, pero con picos extremos debido a tarifas dinámicas.
- La lluvia incrementa los precios en ambas plataformas.
- La temperatura tiene menor impacto en el precio que el tipo de servicio.
- Las rutas de alta demanda se concentran en zonas similares para ambas plataformas.
- El tipo de servicio es uno de los factores más influyentes en el precio final.

---

## 📊 Visualizaciones

Se desarrollaron múltiples gráficos para respaldar los análisis:

- Comparación de precios Uber vs Lyft
- Relación precio — distancia
- Distribución de viajes por zonas
- Impacto del clima en tarifas
- Precios por categorías de servicio

Las visualizaciones fueron utilizadas para construir storytelling analítico y comunicar hallazgos de manera clara.

---

## 🛠️ Tecnologías Utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📁 Estructura del Proyecto

```text
RideFare/
│
├── NOTEBOOK G9.ipynb
├── Presentación G9.pdf
├── Reporte G9.pdf
└── README.md
```

---

## 🚀 Cómo Ejecutar

1. Clonar el repositorio:

```bash
git clone https://github.com/usuario/ridefare.git
```

2. Abrir el notebook:

```text
NOTEBOOK G9.ipynb
```

3. Ejecutar las celdas en orden.

---

## 📚 Aprendizajes Clave

- Integración de múltiples fuentes de datos.
- Limpieza avanzada y tratamiento de outliers.
- Análisis exploratorio de datos (EDA).
- Visualización y storytelling con datos.
- Interpretación de patrones de negocio en movilidad urbana.

---

## 👥 Autores

Grupo 9

- Luis Mora  
- David Ramírez  
- Madelayne Morante  
- Romina Intriago  
- Samira Piguabe  
