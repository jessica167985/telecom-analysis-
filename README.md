Objetivo del Proyecto
El objetivo de este proyecto es analizar el comportamiento de los clientes de la empresa de telecomunicaciones **ConnectaTel** en Latinoamérica utilizando datos registrados hasta el año 2024.  

A través de este análisis se busca:
- Identificar patrones de uso de los servicios.
- Detectar problemas de calidad en los datos.
- Segmentar clientes según su comportamiento y características.
- Encontrar oportunidades de negocio para mejorar los planes ofrecidos por la empresa.

________________________________________________________________________________________________________________________________________________________________________________________________________________
Datasets Utilizados

El proyecto utiliza tres datasets principales:

1. `plans.csv`
Contiene información sobre los planes disponibles en la empresa.

Columnas principales:
- `plan`: nombre del plan
- `price`: precio del plan
- `minutes_included`: minutos incluidos
- `gb_included`: gigabytes incluidos
- `cost_per_extra`: costo por consumo adicional
_____________________________________________________________________________________________________________________________________________________________
2. `users.csv`
Contiene información demográfica y de registro de los clientes.

Columnas principales:
- `user_id`: identificador del usuario
- `age`: edad del usuario
- `city`: ciudad del usuario
- `first_name`, `last_name`: nombre del usuario
- `reg_date`: fecha de registro
- `tariff` o `plan`: plan contratado
- `churn_date`: fecha de cancelación del servicio (si aplica)
  ________________________________________________________________________________________________________________________________________________________________________________
3. `usage.csv`
Contiene información detallada del uso de los servicios por parte de los usuarios.

Columnas principales:
- `id`: identificador del registro
- `user_id`: identificador del usuario
- `type`: tipo de uso (`call` o `text`)
- `date`: fecha del uso
- `duration`: duración de la llamada
- `length`: longitud del mensaje
  ______________________________________________________________________________________________________________________________________
Etapas del Análisis

El análisis se realizó siguiendo varias etapas:

1️⃣ Exploración de datos
- Revisión de la estructura de los datasets.
- Identificación de tipos de datos y tamaño de las tablas.

2️⃣ Evaluación de calidad de datos
- Detección de valores nulos.
- Identificación de valores inválidos o sentinels.
- Revisión y estandarización de fechas.

3️⃣ Limpieza de datos
- Reemplazo de valores sentinels.
- Manejo de valores nulos.
- Corrección de fechas fuera de rango.

4️⃣ Creación de métricas de uso
- Agregación de datos por usuario.
- Cálculo de:
  - número total de mensajes
  - número total de llamadas
  - total de minutos de llamadas

5️⃣ Análisis exploratorio
- Resúmenes estadísticos.
- Visualización de distribuciones.
- Identificación de outliers.

6️⃣ Segmentación de clientes
- Segmentación por nivel de uso:
  - Bajo uso
  - Uso medio
  - Alto uso
- Segmentación por grupos de edad.
  
7️⃣ Insights para el negocio
- Identificación de patrones de consumo.
- Recomendaciones para mejorar la oferta de planes.
