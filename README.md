<img width="800" alt="Los Angeles Skyline" src="la_skyline.jpg">

# 🚔 Análisis de Crímenes — LAPD

> Proyecto de Ciencia de Datos orientado a identificar patrones criminales en la ciudad de Los Ángeles, con el fin de apoyar la toma de decisiones y la asignación estratégica de recursos policiales.

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat&logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/Licencia-MIT-22c55e?style=flat)

---

## 📌 Descripción

Este proyecto analiza el dataset público del **Departamento de Policía de Los Ángeles (LAPD)**, que contiene registros detallados de crímenes ocurridos en la ciudad, incluyendo fecha, hora, zona geográfica, tipo de delito y perfil de la víctima.

A partir de este análisis se responden tres preguntas clave para la gestión policial:

- ¿En qué hora del día se concentra la mayor cantidad de crímenes?
- ¿Cuál es la zona con mayor actividad criminal nocturna?
- ¿Qué grupo etario es el más afectado por la criminalidad?

---

## 📊 Hallazgos

![Análisis de Crímenes LAPD](analisis_crimenes_lapd.png)

| Indicador | Resultado |
|:---|:---|
| 🕛 Hora pico de crímenes | **12:00 (mediodía)** |
| 🌙 Zona con más crímenes nocturnos | **Central** |
| 👤 Grupo etario más afectado | **26 – 34 años** |

---

## 🗂️ Estructura del Repositorio

```
lapd-crime-analysis/
│
├── 📓 notebook.ipynb               # Análisis completo en Jupyter Notebook
├── 📊 analisis_crimenes_lapd.png   # Visualizaciones generadas
├── 🗜️ crimes_csv.zip               # Dataset comprimido
└── 📄 README.md
```

---

## ⚙️ Instalación y Uso

**1. Clonar el repositorio**
```bash
git clone https://github.com/TU_USUARIO/lapd-crime-analysis.git
cd lapd-crime-analysis
```

**2. Instalar dependencias**
```bash
pip install pandas numpy matplotlib seaborn
```

**3. Preparar el dataset**

Descomprimir el archivo incluido en el repositorio:
```bash
unzip crimes_csv.zip
```

**4. Ejecutar el análisis**

Abrir el notebook en Jupyter:
```bash
jupyter notebook notebook.ipynb
```

---

## 📁 Fuente de Datos

Dataset oficial proporcionado por el **Los Angeles Police Department** a través de [Los Angeles Open Data](https://data.lacity.org). Se trata de una versión modificada del dataset original, manteniendo la estructura y campos principales.

---

## 📄 Licencia

Distribuido bajo la licencia [MIT](https://choosealicense.com/licenses/mit/). Se permite el uso, copia y distribución del código con fines académicos y profesionales.
