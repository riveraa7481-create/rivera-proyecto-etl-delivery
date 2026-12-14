
<p align="center">
  <img src="Banner/banner_food_delivery.png" width="100%">
</p>

<h1 align="center">Proyecto Final Python – Pipeline ETL e Inteligencia de Mercado (Food Delivery)</h1>

## 📌 Descripción del proyecto

Este proyecto consiste en desarrollar un pipeline ETL utilizando Python y Databricks para procesar y transformar información de restaurantes y menús de Uber Eats en Estados Unidos.

El objetivo fue preparar los datos para analizar el mercado de Food Delivery, identificar las ciudades con mayor presencia de restaurantes, conocer la distribución de los rangos de precios, comparar los precios promedio de los menús y evaluar la relación entre precio y calidad.

Durante el desarrollo trabajé con Pandas para la limpieza y transformación de datos, Spark para almacenar la información en Unity Catalog y SQL para realizar consultas y obtener resultados que posteriormente fueron representados mediante gráficos.

## 🛠️ Herramientas utilizadas

- **Python:** lenguaje utilizado para desarrollar el proceso ETL.
- **Pandas:** exploración, limpieza, transformación y procesamiento de datos.
- **PySpark:** conversión y procesamiento de datos mediante Spark.
- **SQL:** consultas, agrupaciones, cálculos y análisis de información.
- **Databricks:** entorno utilizado para desarrollar y ejecutar el proyecto.
- **Matplotlib:** creación de gráficos y visualizaciones.
- **GitHub:** almacenamiento y documentación del proyecto.

## 📂 Fuente de datos

Los datos utilizados fueron obtenidos de Kaggle:

🔗 https://www.kaggle.com/datasets/ahmedshahriarsakib/uber-eats-usa-restaurants-menus

El conjunto de datos contiene información sobre restaurantes y sus respectivos menús en Estados Unidos.

Se utilizaron dos archivos CSV:

| Archivo | Descripción |
|---|---|
| `restaurants.csv` | Información de restaurantes, direcciones, ciudades, puntuaciones y rangos de precios. |
| `restaurant-menus.csv` | Información de los platos disponibles en los menús y sus respectivos precios. |

## ⚙️ Desarrollo del proyecto

Durante el desarrollo realicé diferentes actividades organizadas en cuatro etapas:

### 1. 📥 EXTRACT – Extracción y exploración

- Lectura de los archivos CSV desde el Volumen de Databricks utilizando Pandas.
- Creación de DataFrames para restaurantes y menús.
- Exploración inicial de los datos mediante dimensiones, tipos de datos y valores nulos.
- Identificación de las características y estructura de ambos conjuntos de datos.

### 2. 🧹 TRANSFORM – Limpieza y transformación

- Conversión de los rangos de precios representados mediante símbolos a categorías descriptivas.
- Separación de las direcciones para obtener las columnas de calle, ciudad y estado.
- Limpieza de espacios y estandarización de categorías.
- Eliminación de registros sin puntuación o con valores no válidos.
- Conversión de los precios de los menús de texto a valores numéricos.
- Aplicación de filtros para conservar restaurantes con más de 100 calificaciones.
- Unión de los DataFrames mediante `pd.merge()` utilizando el identificador del restaurante.
- Creación del DataFrame final `df_master`.

### 3. 💾 LOAD – Carga al Lakehouse

- Conversión del DataFrame de Pandas a un DataFrame de Spark mediante `spark.createDataFrame()`.
- Almacenamiento de los datos procesados como una tabla permanente en Unity Catalog.
- Utilización de la tabla `cursodataacademy.curso_python.master_food_data`.
- Persistencia de la información para realizar consultas SQL.

### 4. 📊 BUSINESS INTELLIGENCE – Consultas y visualización

Se realizaron consultas SQL en Databricks para responder cuatro preguntas relacionadas con el mercado de restaurantes:

**1. Penetración geográfica**

Identificación de las cinco ciudades con mayor cantidad de restaurantes consolidados.

Gráfico utilizado: barras horizontales.

**2. Oportunidad de precio**

Distribución general de los restaurantes según sus rangos de precios: Económico, Moderadamente caro, Caro y Muy caro.

Gráfico utilizado: circular (Pie Chart).

**3. Estrategia de menú por ciudad**

Cálculo y comparación del precio promedio de los platos en las tres ciudades con mayor cantidad de restaurantes.

Gráfico utilizado: barras comparativas.

**4. Correlación precio-calidad**

Cálculo del puntaje promedio de los restaurantes agrupados por rango de precios para evaluar si un mayor precio representa necesariamente una mejor puntuación.

Gráfico utilizado: barras comparativas.

## 📈 Principales resultados

A partir de las consultas SQL realizadas, se obtuvieron los siguientes resultados:

**1. Ciudades con mayor presencia de restaurantes**

Se identificaron las siguientes ciudades destacadas:

- Seattle.
- Lynnwood.
- Milwaukee.

**2. Precio promedio de los menús por ciudad**

| Ciudad | Precio promedio (USD) |
|---|---:|
| Seattle | 11.98 |
| Lynnwood | 10.82 |
| Milwaukee | 9.53 |

Seattle presentó el mayor precio promedio de los platos entre las tres ciudades comparadas.

**3. Relación entre precio y calidad**

Los resultados obtenidos para los rangos de precios mostraron los siguientes puntajes promedio:

| Rango de precios | Puntaje promedio |
|---|---:|
| Moderadamente caro | 4.62 |
| Económico | 4.61 |
| Caro | 4.43 |

Los resultados muestran que un precio más elevado no necesariamente representa una mejor puntuación promedio.

## 🎯 Conclusión

Este proyecto me permitió aplicar los conocimientos de Python en un proceso ETL completo, desde la extracción y exploración de archivos CSV hasta la limpieza, transformación y almacenamiento de información en Databricks.

Además, reforcé el uso de Pandas para manipular DataFrames, PySpark para trabajar con datos en Spark y SQL para consultar información almacenada en Unity Catalog.

Finalmente, mediante las visualizaciones pude representar los resultados y comprender mejor el comportamiento de los precios, las ciudades y las puntuaciones de los restaurantes dentro del mercado de Food Delivery.

Este trabajo representa una oportunidad para seguir desarrollando mis habilidades en procesamiento, transformación y gestión de datos.

---

<p align="center">
  <b>Proyecto desarrollado con Python y Databricks</b>
</p>
