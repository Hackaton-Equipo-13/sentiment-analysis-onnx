# Pipeline de Análisis de Sentimiento (Producción)

Este repositorio contiene un modelo en formato **ONNX** diseñado para clasificar sentimientos en textos multilingües.

## Especificaciones del Modelo
- **Formato:** ONNX (skl2onnx 1.19.1)
- **Idiomas soportados:** Español, Inglés, Portugués.
- **Tipo de Modelo:** Clasificador Lineal con Vectorización TF-IDF.

## Estructura del Pipeline
El modelo procesa la entrada de la siguiente manera:
1. **Normalización:** Conversión a minúsculas y limpieza de caracteres.
2. **Tokenización:** Segmentación por palabras (regex).
3. **Vectorización:** Aplicación de TF-IDF sobre un vocabulario extenso.
4. **Clasificación:** Regresión Logística / Clasificador Lineal.

## Etiquetas de Salida (Labels)
El modelo predice dos estados posibles:
- **1 (Positivo):** Indica una valoración favorable.
- **0 (Negativo):** Indica una valoración desfavorable o queja.

## Uso Técnico
El clasificador utiliza una función de decisión lineal:
$$y = \text{post\_transform}(Wx + b)$$
[cite_start]Donde $W$ representa los coeficientes del modelo y $b$ los interceptos detectados en el archivo.