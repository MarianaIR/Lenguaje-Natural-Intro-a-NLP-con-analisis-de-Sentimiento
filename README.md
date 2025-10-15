# 💬 LENGUAJE NATURAL: INTRODUCCIÓN A NLP CON ANÁLISIS DE SENTIMIENTO

[![NLP](https://img.shields.io/badge/NLP-4285F4?style=flat&logo=TensorFlow&logoColor=white)](https://es.wikipedia.org/wiki/Procesamiento_de_lenguaje_natural)
[![Análisis de Sentimiento](https://img.shields.io/badge/Sentimiento-DB4437?style=flat&logo=twitter&logoColor=white)](https://es.wikipedia.org/wiki/An%C3%A1lisis_de_sentimientos)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=Python&logoColor=white)](https://www.python.org/)

Este proyecto es una introducción práctica al **Procesamiento de Lenguaje Natural (NLP)**, centrado en la construcción de un **Analizador de Sentimiento**. Se utiliza un conjunto de datos de **Twitter** para clasificar textos y medir el sentimiento (positivo o negativo) de los usuarios en un contexto real de elecciones presidenciales.

---

## 🧠 Contenido del Proyecto

### 1️⃣ Datos Textuales y Análisis de Sentimiento
- **Introducción al Problema:** Se explora la importancia del **Análisis de Sentimiento** en escenarios como campañas presidenciales (para medir la opinión de electores en redes sociales) o en la interacción con Chatbots.
- **Dataset:** Se trabaja con un conjunto de datos real de **tweets** recopilados durante las elecciones presidenciales en Colombia.
- **Clasificación y Exploración:** Se abordan los conceptos iniciales para la clasificación de datos textuales.

### 2️⃣ Preprocesamiento y Mejoras con NLP
- **Tratamiento de Texto:** Se compara el *score* de un clasificador con y sin el debido tratamiento de texto para ilustrar su impacto en el rendimiento del modelo.
- **Word Cloud (Nube de Palabras):** Se utiliza la herramienta de **Nube de Palabras** para el análisis exploratorio y para demostrar cómo puede ayudar a mejorar los resultados del Análisis de Sentimientos.

---

## 🛠️ Librerías Utilizadas

| Librería | Uso principal |
|:---:|:---:|
| **Pandas** | Carga y manipulación de datos del dataset de Twitter. |
| **Scikit-learn** | Implementación y evaluación del **modelo de clasificación** de sentimiento. |
| **WordCloud (o similar)** | Generación de la **Nube de Palabras** para la exploración de datos textuales. |

---

## 🎯 Objetivo del Proyecto
El objetivo principal es **construir y evaluar un modelo de Inteligencia Artificial para el Análisis de Sentimiento** a partir de datos textuales (tweets). Además, se busca:
- Entender el proceso de **preparación y limpieza** de datos textuales para mejorar la precisión de los modelos.
- Demostrar el impacto de las **técnicas de NLP** en el rendimiento de un clasificador.
- Proveer una base teórica y práctica para la implementación de un **Analizador de Sentimiento** desde cero.

---

## 📈 Resultados Clave
- **Clasificador de Sentimiento Operacional:** Se logra construir un modelo funcional que asigna una polaridad (positiva/negativa) a los textos.
- **Impacto del Preprocesamiento:** Se demuestra que la aplicación de técnicas de NLP (tratamiento) mejora el **score de clasificación** del modelo, pasando de un score sin tratamiento a uno superior después del mismo.
- **Visualización Clave:** Se aplica la **Nube de Palabras (*Word Cloud*)** para obtener *insights* visuales sobre las palabras más frecuentes y su relación con el sentimiento analizado.
