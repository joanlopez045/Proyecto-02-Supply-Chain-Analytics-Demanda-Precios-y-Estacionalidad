# 📈 Proyecto 02 — Supply Chain Analytics: Demanda, Precios y Estacionalidad

Este proyecto analiza un dataset simulado de ventas de una distribuidora mayorista de máquinas y herramientas, con el objetivo de comprender patrones de demanda, estacionalidad, precios y desempeño por SKU y proveedor, utilizando **Excel y Power BI**. Incluye un modelo de datos relacional y un dashboard interactivo que permite análisis por año, mes, categoría y proveedor.

---

## 📦 Contenido del repositorio

- **dataset/**
  - `inventario_dataset.xlsx` (base de datos original, si corresponde)
  - `ventas_simuladas.xlsx` (dataset de ventas con estacionalidad)
  - `Productos.xlsx` (tabla de productos y base de demanda)
  - `Proveedores.xlsx` (tabla de proveedores)
  - `Calendario.xlsx` (si es que está por separado)
- **dashboard/**
  - `Proyecto-02-Demanda-Precios-y-Estacionalidad.pbix` (archivo de Power BI)
- **img/**
  - `dashboard_demanda.png` (captura del dashboard final)
- **README.md** (este archivo)

---

## 📊 Objetivo del proyecto

El propósito de este análisis es:

- Identificar patrones de ventas en función de la estacionalidad y SKU.
- Comprender cómo varían los ingresos y unidades vendidas por año y por categoría.
- Evaluar el impacto de distintos proveedores.
- Construir un modelo visual interactivo para la toma de decisiones en Supply Chain.

---

## 📌 Detalles del dataset

Las tablas principales son:

### 🧾 **Productos**
Contiene información de los SKU:
- SKU
- Nombre
- Categoría
- Costo unitario
- Precio unitario
- Stock mínimo
- Proveedor
- Base de demanda

### 👨‍💼 **Proveedores**
Contiene información de proveedores:
- ID de proveedor
- Nombre
- País
- Lead time (días)
- Costo logístico

### 🗓 **Ventas**
Contiene registro mensual de ventas por SKU:
- Fecha
- Mes
- Año
- SKU
- Base de demanda
- Estacionalidad
- Unidades vendidas
- Precio unitario
- Ingreso

### 🕐 **Calendario**
Tabla de fechas para permitir análisis temporal:
- Fecha
- Año
- Mes
- Nombre del mes

---

## 📈 Métricas (DAX) utilizadas

Algunas de las medidas principales creadas en Power BI:

- **Ingreso_Total** = SUM(‘para Ventas’[ingreso])  
- **Unidades_Totales** = SUM(‘para Ventas’[unidades vendidas])  
- **Precio_Promedio** = AVERAGE(Productos[Precio_Unitario])  
- **Ingreso_por_SKU** = SUM(‘para Ventas’[ingreso])

---

## 🖥 Visualizaciones principales

El dashboard incluye:

- KPI cards de ingreso total, unidades vendidas y precio promedio.
- Línea de tiempo de ingresos por mes y año.
- Gráfico de barras de top SKUs por ingreso.
- Análisis de ingresos por categoría.
- Análisis de ingresos por proveedor.
- Slicers interactivos para filtro por año y categoría.

---

## 🧠 Conclusiones clave

- El proyecto permite detectar patrones estacionales (picos y caídas).
- Se observan diferencias claras entre categorías y proveedores.
- El modelo puede ser utilizado para pronósticos y planificación de inventario.
- El dashboard es un soporte visual para toma de decisiones.

---

## 🧪 Tecnologías utilizadas

- Microsoft Excel (para simulación y cálculo de tabla de ventas)
- Power BI (para construcción de modelo de datos y visualizaciones)
- DAX (para cálculos de medidas y KPIs)

---

## 🔗 Enlaces de interés

- 📂 **GitHub Repo:** https://github.com/joanlopez045/Proyecto-02-Supply-Chain-Analytics-Demanda-Precios-y-Estacionalidad  
- 📊 **Descargar PBIX:** disponible en la carpeta dashboard

---

## 🧑‍💼 Autor

**Joan Ariel López**  
Analista de Datos y Supply Chain  
📧 joanariel045@gmail.com  
📍 Ezeiza, Argentina  
