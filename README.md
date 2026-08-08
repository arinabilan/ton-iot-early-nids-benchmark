# Detección No Supervisada de Anomalías en el Dataset TON_IoT

Este repositorio contiene el pipeline experimental y el código correspondiente a la **Actividad 3: Metodología e Implementación** de la asignatura Taller de Investigación. Se implementa un modelo de referencia (*baseline*) no supervisado utilizando **Isolation Forest** y un **Autoencoder** sobre el dataset TON_IoT (`train_test_network.csv`), diseñado para prevenir el fugado de datos (*data leakage*) y la inspección anticipada (*data snooping*).

---

## 📋 Tabla de Contenidos
1. [Descripción del Proyecto](#descripción-del-proyecto)
2. [Estructura del Repositorio](#estructura-del-repositorio)
3. [Requisitos y Dependencias](#requisitos-y-dependencias)
4. [Configuración de los Datos](#configuración-de-los-datos)
5. [Instrucciones de Ejecución](#instrucciones-de-ejecución)
6. [Resultados Esperados](#resultados-esperados)
7. [Declaración del Uso de Herramientas de IA](#declaración-del-uso-de-herramientas-de-ia)

---

## 🎯 Descripción del Proyecto
El objetivo central de esta implementación es establecer un modelo base no supervisado entrenado exclusivamente con tráfico benigno, permitiendo evaluar el rendimiento en la detección de vectores de ataque en redes IoT sin comprometer la separación de datos.

* **Dataset:** TON_IoT (`train_test_network.csv`)
* **Enfoque:** Aprendizaje No Supervisado (Isolation Forest y Autoencoder optimizado con Optuna)
* **Métricas:** MCC, F1-Macro, Balanced Accuracy, ROC-AUC, AUPRC, FPR, TPR y Latencia de Inferencia (ms/muestra).

---

## 📁 Estructura del Repositorio

```text
.
├── data/
│   └── train_test_network.csv      # Archivo de datos (colocar archivo raw aquí)
├── notebooks/
│   └── baseline_ton_iot.ipynb      # Notebook ejecutable con el pipeline completo
├── requirements.txt                # Dependencias del entorno Python
└── README.md                       # Documentación de ejecución y uso de IA
```

---

## 🛠️ Requisitos y Dependencias

### Entorno de Ejecución
* **Versión de Python:** 3.10 o superior
* **Librerías requeridas:**
  * `numpy`
  * `pandas`
  * `scikit-learn`
  * `tensorflow` (v2.10+)
  * `optuna`
  * `matplotlib`
  * `seaborn`

Para instalar las dependencias necesarias, ejecuta:

```bash
pip install -r requirements.txt
```

---

## 💾 Configuración de los Datos

1. Descarga el dataset TON_IoT (`train_test_network.csv`) desde la fuente oficial.
2. Ubica el archivo en el directorio `data/`:

```text
data/train_test_network.csv
```

> **Nota sobre rutas:** Si ejecutas el código en Google Colab o de forma local, verifica que la variable `CSV_PATH` dentro del notebook coincida con la ruta de tu entorno (`./data/train_test_network.csv` o `/content/data/train_test_network.csv`).

---

## 🚀 Instrucciones de Ejecución

### Opción A: Entorno Local (Jupyter Lab / Notebook)
1. Clona este repositorio:

```bash
git clone [https://github.com/](https://github.com/)[TU_USUARIO]/[TU_REPOSITORIO].git
cd [TU_REPOSITORIO]
```

2. Activa tu entorno virtual e instala los paquetes:

```bash
pip install -r requirements.txt
```

3. Inicia Jupyter:

```bash
jupyter lab
```

4. Abre `notebooks/baseline_ton_iot.ipynb` y ejecuta todas las celdas en orden.

---

### Opción B: Google Colab
1. Carga `notebooks/baseline_ton_iot.ipynb` en Google Colab.
2. Sube el archivo `train_test_network.csv` a la sesión de Colab o conecta tu Google Drive.
3. Ejecuta todas las celdas del cuaderno.

---

## 📊 Resultados Esperados

Al finalizar la ejecución, los artefactos generados se guardarán automáticamente en la carpeta `outputs/`:

1. **`outputs/tables/`**:
   * Archivos CSV/LaTeX con las métricas de evaluación sobre el conjunto de prueba (MCC, F1-macro, ROC-AUC, AUPRC, FPR, TPR) calculadas bajo el umbral no reactivo ($Q_{95}$).
   * Clasificación de importancia de características por permutación.
2. **`outputs/figures/`**:
   * Gráficos en alta resolución de las curvas ROC y Precision-Recall (PR).
   * Histogramas de distribución del error de reconstrucción y puntajes de anomalía.

---

## 🤖 Declaración del Uso de Herramientas de IA

En conformidad con las políticas de integridad académica del curso, se declara el uso de herramientas de Inteligencia Artificial durante el desarrollo de esta actividad:

* **Herramientas Utilizadas:**
  * LLMs locales mediante Ollama (Llama 3 / DeepSeek-Coder)
* **Tareas en las que se empleó IA:**
  1. **Asistencia de Código:** Generación de estructura inicial para pruebas con Optuna y funciones auxiliares de graficación en Python.
  2. **Edición LaTeX:** Corrección gramatical del borrador en inglés técnico y estructuración de tablas según el formato IEEE.
* **Control de Calidad y Verificación:**
  * Todo el código generado fue auditado, modificado y validado de manera manual.
  * Se verificó la lógica del pipeline para garantizar la ausencia de fugado de datos (*data leakage*), validando el escalamiento independiente y el cálculo del umbral no reactivo.

---

### Archivo de Dependencias (`requirements.txt`)

Crea este archivo en la raíz de tu repositorio con el siguiente contenido:

```text
numpy>=1.21.0
pandas>=1.4.0
scikit-learn>=1.1.0
tensorflow>=2.10.0
optuna>=3.0.0
matplotlib>=3.5.0
seaborn>=0.11.0