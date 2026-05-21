# 🤖 Agente Inteligente de Retención de Clientes y Predicción de Churn (TFG)

Este repositorio contiene el código fuente, los notebooks de desarrollo y la documentación de mi **Trabajo de Fin de Grado (TFG)**. El proyecto consiste en el desarrollo de un sistema de extremo a extremo (End-to-End) para predecir la fuga de clientes (*Churn*) en una plataforma de comercio electrónico y la integración de un **Agente Inteligente** capaz de automatizar e individualizar las estrategias de retención.

---

## 📊 Descripción del Proyecto

La retención de clientes es uno de los pilares financieros más críticos para cualquier negocio digital. Este proyecto aborda el problema dividiéndolo en dos grandes fases:
1. **Fase Analítica e Inteligencia de Datos:** Construcción de un pipeline robusto de Machine Learning para predecir qué clientes tienen un alto riesgo de abandonar la plataforma.
2. **Fase de Acción Automatizada:** Creación de un agente conversacional inteligente basado en Modelos de Lenguaje (LLMs) que interactúa con la base de datos de clientes, analiza los riesgos y genera campañas/correos electrónicos de retención personalizados y automatizados (p. ej., ofertas adaptadas o incentivos específicos).

---

## 📂 Estructura del Repositorio

El proyecto está organizado de la siguiente manera:

```text
├── docs/                            # Documentación formal y memoria del TFG (ej. Pruebas_Agente.pdf)
├── notebooks/                       # Ciclo de vida del dato, scripts y datasets
│   ├── 01_Extracción_Limpieza_Datos.html
│   ├── 02_Exploración_Análisis_Datos.html
│   ├── 03_Preprocesamiento_Datos.html
│   ├── 04_Modelado.html
│   └── DATOS/                       # Directorio de datasets en sus distintas fases
│       ├── ETL/                     # Datos limpios tras la extracción (ecommerce_cleaned.pkl)
│       ├── EDA/                     # Datos analizados (ecommerce_analysed.pkl)
│       └── Preprocesamiento/        # Matrices y datos listos para el entrenamiento
├── .gitignore                       # Archivo de exclusión para Git (archivos pesados/caché)
├── README.md                        # Presentación principal del proyecto
└── requirements.txt                 # Dependencias y librerías del proyecto
````
## ⚙️ Fases del Pipeline de Datos (Notebooks)
El flujo de trabajo técnico se divide de forma modular en 4 fases secuenciales:

El flujo de trabajo técnico se divide de forma modular en 4 fases secuenciales ubicadas en la carpeta `notebooks/`:

* 🧹 **01. Extracción y Limpieza de Datos (ETL):** Importación del dataset sintético *Ecommerce Customer Behavior*, y comprobación de consistencia.
* 🔍 **02. Exploración y Análisis de Datos (EDA):** Análisis estadístico (monovariable y multivariable) para descubrir patrones y variables de fricción.
* 🛠 **03. Preprocesamiento de Datos y Feature Engineering:** Tratamiento de nulos mediante imputación predictiva KNN, creación de nuevas variables de alto valor predictivo (como *Spend_Velocity* y *Digital_Activity_Score*) y selección de atributos basada en la ganancia de información (Entropía/Información Mutua).
* 🤖 **04. Modelado y Despliegue del Agente:** Optimización bayesiana de hiperparámetros con *Optuna*, entrenamiento de los clasificadores, evaluación de métricas y despliegue de la lógica del Agente de IA.

---

## 🚀 Capacidades del Agente Inteligente

El agente no es un modelo pasivo, sino un consultor estratégico automatizado que obedece a 4 reglas clave:
1. **Rankings de Alto Riesgo:** Extrae bajo demanda el *top* de clientes más propensos a la fuga evaluando la base de datos completa.
2. **Diagnóstico Individual (XAI Local):** Utiliza SHAP para examinar a un usuario concreto y desglosar visualmente qué variables exactas están provocando su riesgo de fuga (ej. exceso de llamadas a atención al cliente).
3. **Diagnóstico Global (XAI Global):** Evalúa e informa sobre las fricciones o problemas operativos que causan la mayor pérdida de clientes a nivel empresa.
4. **Redacción de Correos de Retención:** Redacta automáticamente correos persuasivos y personalizados ofreciendo soluciones (o descuentos) basados en el motivo matemático real de la predicción de fuga.

---

## 🛠 Tecnologías y Librerías Utilizadas

El *core* tecnológico se fundamenta en el ecosistema de **Python 3.13.3**:
* **Manipulación y Análisis de Datos:** `pandas`, `numpy`, `matplotlib`.
* **Machine Learning y Preprocesamiento:** `scikit-learn`, algoritmo `XGBoost`.
* **Optimización de Hiperparámetros:** `optuna`.
* **IA Explicable (XAI):** `shap`.
* **Interfaz de Usuario / Agente:** `gradio` (interfaz interactiva) y `LMStudio` (para conectar el LLM en local).

---

## 💻 Instalación y Uso Local

Para replicar este proyecto en tu entorno local, sigue estos pasos:

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/teerueel/AgenteRetencionClientes.git
   cd AgenteRetencionClientes
2. **Instalar dependencias:**
   ```bash
   pip install -r requirements.txt
3. **Despliegue del LLM: Inicia LMStudio localmente, descarga el modelo Meta-Llama-8B-Instruct y activa el servidor local en el puerto correspondiente.**
4. Ejecutar los scripts. Al ejecutar 04_Modelado.ipynb se abrirá el agente en el navegador.
   

✒️ Autor
Antonio - Desarrollo e Investigación del TFG - GitHub: teerueel

Desarrollado como parte del Trabajo de Fin de Grado en Informática por la Universidad de Murcia.
