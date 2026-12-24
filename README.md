# Predicción de abandono de clientes en telecomunicaciones

## Descripción del proyecto

Este proyecto utiliza modelos de Machine Learning para identificar clientes con riesgo de cancelar sus servicios en una empresa de telecomunicaciones.

## Objetivo de negocio

Desarrollar un modelo de clasificación binaria que permita identificar clientes con riesgo de cancelación y apoyar el diseño de estrategias de retención.

La métrica principal de evaluación es AUC-ROC, complementada con Accuracy y Recall.

## Datos

El proyecto utiliza cuatro conjuntos de datos proporcionados por TripleTen:

- contract.csv: información contractual y cargos.
- internet.csv: servicios de internet contratados.
- personal.csv: características demográficas.
- phone.csv: servicios telefónicos.

Después del preprocesamiento, se utilizaron 7,032 registros.

## Metodología

- Análisis exploratorio de datos (EDA).
- Limpieza y preprocesamiento de datos.
- Integración de datasets mediante Left Join.
- Creación de la variable objetivo (Churn).
- Codificación de variables categóricas mediante One-Hot Encoding.
- División de datos: 60% entrenamiento, 20% validación y 20% prueba.
- Entrenamiento y comparación de modelos.
- Optimización de hiperparámetros.
- Manejo del desbalance de clases mediante ajuste de pesos.

## Resultados de validación

| Modelo | Accuracy | AUC-ROC | Recall |
|---|---:|---:|---:|
| Decision Tree | 72.33% | 0.6619 | 51.90% |
| Random Forest | 80.51% | 0.8273 | 51.09% |
| Random Forest optimizado | 76.03% | 0.8516 | 80.16% |

## Resultados finales en el conjunto de prueba

- Modelo seleccionado: Random Forest.
- Número de estimadores: 40.
- Profundidad máxima: 10.
- Accuracy: 75.69%.
- AUC-ROC: 0.8221.
- Recall: 75.20%.

## Conclusiones

- Los clientes con contratos mensuales presentan una mayor tasa de cancelación.
- Los clientes que cancelaron presentan generalmente cargos mensuales superiores.
- Los clientes con servicio de fibra óptica presentan una mayor tasa de cancelación.
- El modelo final logró identificar aproximadamente al 75% de los clientes que cancelaron sus servicios.
- El modelo superó el AUC-ROC mínimo de 0.75 establecido en el proyecto.

Los resultados corresponden a una evaluación académica con datos históricos. Su aplicación en un entorno real requeriría validación adicional.

## Recomendaciones de negocio

- Priorizar campañas de retención para clientes con riesgo de cancelación.
- Evaluar promociones para contratos de mayor duración.
- Investigar las causas de cancelación entre clientes con fibra óptica.
- Medir la efectividad de las estrategias de retención.

## Tecnologías utilizadas

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Instrucciones de ejecución

1. Descargar o clonar el repositorio.
2. Instalar las dependencias con `pip install -r requirements.txt`.
3. Abrir el archivo `telecom_churn_prediction.ipynb`.
4. Ejecutar las celdas del notebook en orden.

## Autor

Carlos Esquivel

Proyecto final del bootcamp de Data Science de TripleTen.
