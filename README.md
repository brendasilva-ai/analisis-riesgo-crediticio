# Análisis de riesgo crediticio | Power BI

## Vista previa del dashboard

<img width="2340" height="1703" alt="dashboard_resumen" src="https://github.com/user-attachments/assets/0c044da1-1adb-4b8f-aab8-862bba145e92" />


### Hallazgos y recomendaciones

<img width="2340" height="1121" alt="dashboard_hallazgos" src="https://github.com/user-attachments/assets/97528e86-d732-410f-b0f0-65981fe11014" />


## 1. Descripción del proyecto

Proyecto de análisis de datos aplicado al sector financiero, orientado a identificar patrones de incumplimiento de pago en una cartera de 30,000 clientes de tarjetas de crédito.

Se desarrolló un dashboard ejecutivo interactivo que permite evaluar el comportamiento de pago, la utilización del crédito y las características demográficas de los clientes.

## 2. Objetivos

- Evaluar la tasa de incumplimiento de la cartera crediticia.
- Identificar segmentos con mayores tasas de incumplimiento.
- Analizar la relación entre los retrasos de pago y el incumplimiento.
- Evaluar el comportamiento de los clientes según la utilización del crédito.
- Formular recomendaciones para la gestión preventiva del riesgo crediticio.

## 3. Herramientas utilizadas

| Herramienta | Aplicación |
|---|---|
| Power BI Desktop | Visualización y diseño del dashboard |
| Power Query | Limpieza y transformación de datos |
| DAX | Creación de medidas e indicadores |
| Microsoft Excel | Formato de origen de los datos |

## 4. Fuente de datos

- Dataset: Default of Credit Card Clients.
- Fuente: UCI Machine Learning Repository.
- Registros: 30,000 clientes.
- País: Taiwán.
- Periodo: 2005.
- Moneda: nuevos dólares taiwaneses (NT$).

[Consultar dataset original](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients)

## 5. Metodología

### Limpieza y transformación de datos

- Verificación de valores nulos, errores y duplicados.
- Validación de identificadores únicos.
- Revisión y asignación de tipos de datos.
- Recodificación de variables categóricas.
- Segmentación de clientes por grupos de edad.
- Clasificación de los niveles de utilización del crédito.
- Análisis de las variables relacionadas con el comportamiento de pago.

### Modelado y análisis

- Creación de medidas mediante DAX.
- Cálculo de indicadores financieros.
- Análisis descriptivo del incumplimiento.
- Aplicación de formato condicional.
- Implementación de segmentadores interactivos por sexo, nivel educativo y grupo de edad.

## 6. Principales indicadores (KPIs)

| Indicador | Resultado |
|---|---:|
| Total de clientes | 30,000 |
| Clientes con incumplimiento | 6,636 |
| Clientes sin incumplimiento | 23,364 |
| Tasa de incumplimiento | 22.12% |
| Límite total de crédito | NT$ 5,024,529,680 |
| Límite promedio de crédito | NT$ 167,484.32 |
| Utilización promedio del crédito | 42.38% |

## 7. Principales hallazgos

### Comportamiento de pago

Los clientes con dos meses de retraso registran una tasa de incumplimiento del 69.14%, frente al 22.12% de la cartera total.

### Utilización del crédito

Los clientes que superan su límite crediticio presentan una tasa de incumplimiento del 30.07%, frente al 16.93% de aquellos con baja utilización.

### Perfil de los clientes

El grupo de 60 años a más registra la mayor tasa de incumplimiento por edad, con un 28.32%. Este resultado debe interpretarse considerando el tamaño del segmento.

## 8. Recomendaciones de negocio

- Implementar mecanismos de alerta temprana ante los primeros retrasos de pago.
- Monitorear a los clientes con alta utilización del crédito.
- Evaluar conjuntamente el comportamiento de pago y la utilización del crédito.
- Orientar las estrategias de seguimiento y cobranza preventiva mediante indicadores de riesgo.

## 9. Dashboard ejecutivo

El informe está compuesto por dos páginas:

- Resumen ejecutivo: indicadores financieros, gráficos de incumplimiento y segmentadores interactivos.
- Hallazgos y recomendaciones: interpretación de resultados, propuestas de gestión y limitaciones del análisis.

## 10. Limitaciones

El análisis utiliza información histórica de clientes de tarjetas de crédito de Taiwán correspondiente al año 2005.

Los resultados no son directamente generalizables al sistema financiero peruano actual. Asimismo, el análisis es descriptivo y permite identificar asociaciones, pero no establecer relaciones de causalidad ni estimar probabilidades individuales de incumplimiento.

## 11. Competencias aplicadas

- Limpieza y transformación de datos (ETL).
- Análisis exploratorio de datos.
- Modelado y cálculo de indicadores mediante DAX.
- Business Intelligence.
- Visualización de datos.
- Análisis de riesgo crediticio.
- Comunicación de resultados orientados al negocio.

## Autora

Brenda Silva López

Estudiante de Economía Internacional — Universidad Nacional Mayor de San Marcos.

Interés profesional en análisis de datos, sector financiero y Business Intelligence.
