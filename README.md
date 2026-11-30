# Predicción del precio de autos usados — Rusty Bargain

Modelo que estima el valor de mercado de un auto usado a partir de sus características, para la app de Rusty Bargain. Se comparan modelos según la calidad de la predicción y la velocidad. Proyecto del bootcamp de Data Science de TripleTen.

## Resultados principales (conjunto de prueba)

| Modelo | RECM (€) | Tiempo de la celda* |
|---|---|---|
| Regresión Lineal (prueba de cordura) | 3,229.63 | 7.4 s |
| Random Forest | 2,094.76 | 12.0 s |
| **LightGBM** | **1,926.49** | **2.3 s** |

\* Tiempo real de entrenamiento y predicción medido con `%%time`.

Entre las configuraciones evaluadas, LightGBM tuvo el menor error y fue el más rápido.

## Problema de negocio

Rusty Bargain, un servicio de venta de autos usados, desarrolla una app para que sus clientes conozcan rápidamente el valor de mercado de su auto. Le interesan la calidad de la predicción, la velocidad de predicción y el tiempo de entrenamiento.

## Datos

354,369 anuncios con tipo de vehículo, año de registro, transmisión, potencia, modelo, kilometraje, tipo de combustible, marca, si el auto fue reparado y precio. Los datos los proporcionó TripleTen y no se incluyen en el repositorio.

## Metodología

1. **Preparación:** se eliminaron las columnas sin valor predictivo (fechas, código postal, número de fotos), las categorías ausentes se rellenaron con 'unknown' y se quitaron los duplicados (quedaron 309,329 filas).
2. **Codificación:** One-Hot Encoding para la Regresión Lineal y Ordinal Encoding para los modelos de árboles.
3. **Modelos:** Regresión Lineal como prueba de cordura, Random Forest y LightGBM, evaluados con la RECM (RMSE) en un conjunto de prueba del 25%.

## Siguientes pasos

Probar más combinaciones de hiperparámetros con validación cruzada y medir por separado el tiempo de entrenamiento y el de predicción.

## Tecnologías

Python · pandas · NumPy · scikit-learn · LightGBM · Jupyter

## Contenido

- `autosusadosrustybargainsprint15.ipynb`: preparación de datos, entrenamiento y comparación de los modelos.

**Autor:** David Sandoval Ulloa · [LinkedIn](https://www.linkedin.com/in/david-sandoval-u) · [Portafolio](https://app.notion.com/p/Portafolio-de-Ciencia-de-Datos-David-Sandoval-eb27fd1af3d04d18b05450c5eda5c534)
