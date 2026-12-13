# sprint7-final-project-Análisis ConnectaTel

Este repositorio contiene el análisis realizado durante el Sprint 7 del caso ConnectaTel.


## Objetivo del análisis

- Identificar problemas de calidad de datos
- Analizar comportamientos, distribuciones y outliers
- Generar insights para el equipo de Estrategia e Integración de ConnectaTel

##DataSets utilizados
-El dataset `plans` incluye los datos tecnicos sobre los planes que manejan la compania
-El dataset `users_latam` incluye los datos de los clientes como el nombre, edad, ciudad y tipo de plan
-El dataset `usage` incluye el el tipo de accion que realiza el cliente, la duracion de las llamadas y la longitud de los mensajes

## Etapas del analisis
-Cargar las libreria y DataSets
-Realizar un analisis del contenido con la funcion .Head
-Identificar problñemas en la calidad de datos y realizar su limpieza utilizando valores nulos y sentinels.
-Estandarizacion de datos como fechas
-Agrupar por usuario para obtener un conteo completo de los datos
-Unir los datasets usage y users a traves de el user_id para tener un dataset mas completo con los datos que usaremos
-Resumen estadistico usando la funcion describe
-Visualizacion de ditribucion
-Identificacion de ouliers usando boxplot
-Segmentacion de clientes por uso y edad
-Visualizacion de la segmentaciones
-Insight ejecutivo


## Cómo abrir el notebook en Google Colab

Haz clic en el siguiente botón:

[![Open In Colab]([https://colab.research.google.com/assets/colab-badge.svg)](URL_DEL_NOTEBOOK_EN_GITHUB](https://colab.research.google.com/drive/1vsOkQIf5SHzR0QxfMWsi6b1IKfQaLKRM?usp=sharing))




## 📘 Cómo reproducir el análisis

1. Abre `notebooks/everpeak_analysis.ipynb`
2. Ejecuta las celdas en orden
3. El notebook carga automáticamente el dataset
