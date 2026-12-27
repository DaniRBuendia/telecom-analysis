# Análisis de Clientes y Patrones de Uso - ConnectaTel

## 🎯 Objetivo del Proyecto
Analizar el comportamiento, perfil demográfico y patrones de consumo de los clientes de **ConnectaTel** para identificar segmentos clave, evaluar el rendimiento de los planes actuales (*Básico* y *Premium*) y proponer recomendaciones comerciales accionables.

## 📊 Datasets Utilizados
* **`users`:** Información demográfica y contractual de los usuarios (`user_id`, `age`, `city`, `reg_date`, `plan`).
* **`usage`:** Registros transaccionales de actividad de los clientes (`user_id`, `date`, `type`, `duration`, `length`).

## 🛠️ Etapas del Análisis Realizadas
1. **Limpieza y Preprocesamiento de Datos:** Conversión de formatos de fecha (`datetime`), tratamiento de valores atípicos/faltantes disfrazados (`-999`, `"?"`, fechas futuras) y diagnóstico de nulos estructurales (MAR).
2. **Ingeniería de Características y Agregación:** Consolidación de métricas de uso por usuario (cantidad de mensajes, cantidad de llamadas y minutos totales) e integración en la tabla maestra `user_profile`.
3. **Análisis Exploratorio (EDA) y Detección de Outliers:** Estadísticas descriptivas, visualización de distribuciones mediante histogramas y detección de valores extremos mediante *boxplots* y método IQR.
4. **Segmentación de Clientes:** Clasificación de usuarios por nivel de consumo (`grupo_uso`: *Bajo uso*, *Uso medio*, *Alto uso*) y rango etario (`grupo_edad`: *Joven*, *Adulto*, *Adulto Mayor*).
5. **Insights Ejecutivos:** Síntesis de hallazgos y recomendaciones estratégicas de *upselling* y diseño de planes.

## 🚀 Cómo Ejecutar y Reproducir el Notebook
1. Abre el archivo `S7 Version-Estudiante-Project-ConnectaTel.ipynb` directamente desde este repositorio o cárgalo en **Google Colab** (`Archivo -> Subir cuaderno`).
2. Asegúrate de tener cargados los archivos originales de datos (`users` y `usage`) en la ruta indicada en la primera sección del notebook.
3. Ejecuta todas las celdas en orden secuencial desde el menú: **`Entorno de ejecución -> Ejecutar todas`** (`Runtime -> Run all`).
4. **Librerías requeridas:** `pandas`, `numpy`, `matplotlib`, `seaborn`.
