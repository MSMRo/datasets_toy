# Datasets TOY
## Autor: Mag. Ing. CIP Moises Meza Rodriguez

Repositorio de datasets pequeños ("toy datasets") diseñados para el aprendizaje práctico de:

- Machine Learning (ML)
- Deep Learning (DL)
- TinyML
- Procesamiento Digital de Señales
- Visión por Computadora
- Inteligencia Artificial aplicada

El objetivo es proporcionar conjuntos de datos simples y de fácil comprensión para que estudiantes y profesionales puedan concentrarse en aprender algoritmos, técnicas de preprocesamiento y evaluación de modelos sin la complejidad de datasets masivos.

---

## Objetivos del repositorio

Este repositorio busca facilitar:

- Aprendizaje de conceptos fundamentales de IA.
- Desarrollo de ejercicios prácticos en cursos y talleres.
- Implementación rápida de ejemplos reproducibles.
- Experimentación con modelos de ML y DL.
- Desarrollo de proyectos académicos y demostrativos.

---

## Datasets disponibles

### 1. Toy Dataset de Clasificación Multiclase

**Archivo:** `toy_3_class.csv`

**Tipo de datos:** Tabular

**Tarea:** Clasificación supervisada

**Clases:** 3

**Aplicaciones:**

- Árboles de decisión
- Random Forest
- SVM
- KNN
- Redes neuronales densas (DNN)

---

### 2. ECG Sintético - 70 BPM

**Archivo:** `ecg_70bpm.wav`

**Tipo de datos:** Señal biomédica

**Frecuencia cardíaca:** 70 BPM

**Aplicaciones:**

- Procesamiento digital de señales
- Extracción de características
- Clasificación de señales
- CNN 1D

---

### 3. ECG Sintético - 90 BPM

**Archivo:** `ecg_90bpm.wav`

**Tipo de datos:** Señal biomédica

**Frecuencia cardíaca:** 90 BPM

**Aplicaciones:**

- Clasificación de señales ECG
- Aprendizaje profundo para series temporales
- Detección de patrones

---

### 4. ECG Sintético - 120 BPM

**Archivo:** `ecg_120bpm.wav`

**Tipo de datos:** Señal biomédica

**Frecuencia cardíaca:** 120 BPM

**Aplicaciones:**

- Clasificación de ritmo cardíaco
- Procesamiento de audio biomédico
- TinyML para señales

---

## Casos de uso sugeridos

### Machine Learning

- Clasificación binaria
- Clasificación multiclase
- Regresión
- Selección de características
- Validación cruzada

### Deep Learning

- Redes neuronales densas
- CNN 1D
- CNN 2D
- Autoencoders
- Transfer Learning

### TinyML

- Conversión a TensorFlow Lite
- Cuantización
- Inferencia en microcontroladores
- Optimización de memoria

---

## Ejemplo de carga de un dataset tabular

```python
import pandas as pd

df = pd.read_csv("toy_3_class.csv")

print(df.head())
```

---

## Ejemplo de lectura de una señal ECG

```python
from scipy.io import wavfile

fs, signal = wavfile.read("ecg_70bpm.wav")

print("Frecuencia de muestreo:", fs)
print("Número de muestras:", len(signal))
```

---

## Público objetivo

- Estudiantes de Ingeniería Informática
- Estudiantes de Ingeniería Biomédica
- Estudiantes de Ciencia de Datos
- Investigadores principiantes
- Docentes de IA
- Participantes de hackathons y talleres

---

## Contribuciones

Las contribuciones son bienvenidas.

Puedes colaborar agregando:

- Nuevos datasets tabulares
- Señales biomédicas
- Imágenes
- Audio
- Texto
- Ejemplos en Python
- Notebooks de Google Colab

---

## Licencia

Este repositorio se distribuye con fines educativos y de investigación.
