# sprint7-final-project
Este proyecto tiene como objetivo analizar el comportamiento de uso de los clientes de ConnectaTel en términos de llamadas y mensajes, con el fin de identificar patrones, segmentar usuarios y generar recomendaciones que optimicen la oferta comercial.

** Datasets utilizados**
users_latam.csv: Contiene información de los usuarios: edad, ciudad, fecha de registro y plan contratado.
usage.csv: Registra la actividad de los usuarios: llamadas (duración) y mensajes (longitud).
plans.csv: Incluye los detalles de los planes disponibles: precio, beneficios y costos adicionales.

**Etapas del análisis**
1. Exploración de datos
Revisión de estructura, tipos de datos y valores nulos.
2. Limpieza de datos
Reemplazo de valores inválidos (ej. -999 en edad)
Conversión de fechas a formato adecuado
Identificación de nulos estructurales en el dataset de uso
3. Transformación de datos
Creación de métricas por usuario (mensajes, llamadas, minutos)
Integración de datasets mediante merge
4. Análisis exploratorio
Estadísticas descriptivas
Visualización de distribuciones
Identificación de outliers
5. Segmentación de clientes
Por nivel de uso (bajo, medio, alto)
Por edad (joven, adulto, adulto mayor)
6. Insights y recomendaciones
Interpretación de resultados para proponer mejoras en la oferta comercial.

**Guía de reproducción**
1. Cargar los datasets
2. Realizar la limpieza de datos
3. Crear las métricas agregadas por usuario
4. Unir datasets en un solo dataframe (user_profile)
5. Ejecutar análisis exploratorio
6. Generar visualizaciones
7. Aplicar segmentación
8. Revisar insights finales
