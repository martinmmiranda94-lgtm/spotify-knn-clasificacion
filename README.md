# Clasificación de canciones de Spotify con KNN

Proyecto de Machine Learning para clasificar canciones de Spotify según la variable `target`, a partir de sus atributos de audio.

## Qué hace

- Análisis de cada atributo con AUC, umbral óptimo, sensibilidad, especificidad y balanced accuracy
- Test t de Welch para comparar grupos
- Boxplots de danceability, loudness y valence
- Comparación de correlaciones entre train y test
- Modelo KNN con StandardScaler
- Selección de K con validación cruzada y GridSearchCV
- Evaluación final con matriz de confusión, AUC, accuracy, sensibilidad y especificidad

## Resultados del análisis de atributos

| Atributo | AUC |
| --- | --- |
| instrumentalness | 0.655 |
| danceability | 0.614 |
| speechiness | 0.591 |
| duration_ms | 0.581 |
| valence | 0.562 |

## Tecnologías

Python, pandas, NumPy, Matplotlib, Seaborn, SciPy y scikit-learn.

## Cómo ejecutarlo

Abrir `spotify_project.ipynb` en Google Colab o Jupyter y ejecutar las celdas en orden.
