# Predicción electoral por condado (EE. UU., 2020)

¿Se puede anticipar qué partido gana cada condado de Estados Unidos usando solo datos sociodemográficos? Entrené dos modelos con las elecciones de 2008, 2012 y 2016, y los evalué sobre 2020.

Caso práctico individual, con datos públicos.

## Resultados

| Método | Acierto en 2020 | ROC-AUC |
|---|---|---|
| Predecir siempre la clase más frecuente | 51,5% | – |
| Regresión logística | 77,7% | 0,915 |
| Random Forest | 80,0% | 0,925 |
| Repetir el ganador de 2016 | **93,3%** | – |

- La demografía informa bastante: el Random Forest supera ampliamente a la clase más frecuente.
- **El historial de voto informa más.** Repetir el resultado anterior acierta más que cualquiera de los modelos, así que no los usaría solos para anticipar una elección.
- El error principal del modelo es no reconocer condados republicanos (74 de 209).

![Importancia de cada variable en el Random Forest](img/importancia_variables.png)

## Cómo lo hice

1. **Exploración:** qué representa cada fila, qué años tienen resultados y qué falta.
2. **Preparación:** separación por año y exclusión de los votos, para que el modelo no vea el resultado que tiene que predecir.
3. **Modelado:** regresión logística y Random Forest, comparados con dos reglas sin machine learning.
4. **Evaluación:** accuracy, precision, recall, F1, ROC-AUC y análisis de errores.

## Limitaciones

- Cubre 431 condados, no todo el país.
- Solo hay tres elecciones para entrenar.
- Los datos demográficos de 2020 no habrían estado disponibles antes de la elección.
- Las relaciones encontradas son asociaciones entre condados, no causas.

## Cómo ejecutarlo

1. Descargá los dos CSV de [Kaggle](https://www.kaggle.com/datasets/minhbtnguyen/us-census-for-election-predictions-20002020) y ponelos en una carpeta `data/`.
2. Instalá las librerías y abrí el notebook:

```bash
pip install -r requirements.txt
jupyter notebook prediccion_electoral.ipynb
```

## Uso de IA

Usé Claude y Gemini como apoyo para el código, la revisión de resultados y la redacción.
