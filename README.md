# Proyecto Integrador de Big Data - OXXO

## Universidad de Guadalajara

Centro Universitario de Ciencias Economico Administrativas
(CUCEA).

Ingenieria en Negocios.

Materia: Big Data.

## Descripcion del proyecto

Analisis y prediccion de ventas para apoyar la planeacion
de inventarios en un caso academico aplicado a OXXO.

## Dataset

- 120,000 registros de venta.
- 39 variables originales.
- 50 tiendas sinteticas.
- 6 municipios.
- 120 productos.
- 10 categorias.
- Periodo simulado: enero a diciembre de 2026.

Los datos son sinteticos y no representan operaciones
oficiales de OXXO.

## Metodologia

1. Ingesta de datos.
2. Exploracion inicial.
3. Auditoria y limpieza.
4. Arquitectura Bronze, Silver y Gold.
5. Procesamiento Batch.
6. Simulacion de Streaming.
7. Analisis exploratorio.
8. Analitica descriptiva y diagnostica.
9. Feature Engineering.
10. Machine Learning.
11. Segmentacion K-Means.
12. Evaluacion de modelos.
13. Dashboard interactivo.
14. Exportacion y documentacion.

## Resultados principales

- Ventas sinteticas: $3,725,316.23 MXN.
- Unidades vendidas: 144,526.
- Tickets: 72,000.
- Ticket promedio: $51.74 MXN.
- Modelo seleccionado: Regresion Lineal.
- MAE: 2.1905 unidades.
- RMSE: 3.1096 unidades.
- R2: 0.7132.
- WAPE: 37.91%.
- Reduccion del MAE frente al Baseline: 8.61%.
- Segmentacion: 3 clusters.
- Silhouette: 0.2001.

## Limitaciones

El modelo presenta dificultades para anticipar incrementos
estacionales y tiende a subestimar las ventas acumuladas.

El Baseline obtuvo mejores resultados al evaluar las
ventas semanales acumuladas de toda la red.

La segmentacion K-Means es exploratoria, debido a la
separacion limitada entre los grupos.

El procesamiento Streaming es una simulacion.

Hadoop, HDFS y Spark corresponden a una propuesta de
infraestructura empresarial no desplegada.

## Instrucciones de ejecucion

1. Descargar el archivo CSV comprimido de la carpeta datos.
2. Descomprimir el archivo.
3. Abrir el notebook en Google Colab.
4. Ejecutar las celdas en orden.
5. Cargar el CSV cuando se solicite.
6. Conectar Google Drive para guardar los resultados.
7. Ejecutar las etapas de procesamiento y modelado.
8. Abrir el dashboard HTML en un navegador.

Las celdas de recuperacion solo son necesarias cuando
se retoma una sesion desconectada de Colab.

Las celdas de exportacion permiten preparar el repositorio.

## Herramientas

Python, Google Colab, Pandas, NumPy, Matplotlib,
Seaborn, Scikit-learn, Plotly y Google Drive.

## Naturaleza del proyecto

Prototipo academico sin afiliacion oficial con OXXO.