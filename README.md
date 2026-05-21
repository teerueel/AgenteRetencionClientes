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
⚙️ Fases del Pipeline de Datos (Notebooks)
El flujo de trabajo técnico se divide de forma modular en 4 fases secuenciales:

🧹 01. Extracción y Limpieza de Datos (ETL)
Objetivo: Importación del dataset bruto de e-commerce, tratamiento de valores nulos o duplicados, y estandarización de variables estructurales.

Resultado: Exportación del dataset inicial saneado en formato optimizado a la carpeta DATOS/ETL/.

🔍 02. Exploración y Análisis de Datos (EDA)
Objetivo: Análisis estadístico y visualización profunda de comportamientos de compra, correlaciones ocultas y variables críticas asociadas al abandono del cliente.

Resultado: Descubrimiento de patrones clave y exportación del conjunto analizado a la carpeta DATOS/EDA/.

🛠️ 03. Preprocesamiento de Datos y Feature Engineering
Objetivo: Transformación de variables categóricas (Encoding), escalado de variables numéricas, técnicas de balanceo de datos (si aplica) y partición matricial de conjuntos de entrenamiento y test (X_train, X_test, y_train, y_test).

Resultado: Datos listos para el entrenamiento guardados en DATOS/Preprocesamiento/.

🤖 04. Modelado y Despliegue del Agente
Objetivo: Entrenamiento de algoritmos predictivos de clasificación, evaluación mediante métricas estándar de Machine Learning (Accuracy, Recall, F1-Score, ROC-AUC) y la posterior integración del modelo con la lógica del Agente de IA.

🚀 Capacidades Demostradas del Agente Inteligente
El agente no es solo un modelo predictivo pasivo; actúa como un gestor de retención automatizado. El sistema es capaz de:

Rankings de Alto Riesgo en Tiempo Real: Extracción bajo demanda del top de clientes más propensos a la fuga con porcentajes de confianza exactos (ej. Cliente ID: 5354 | Riesgo: 99.6%).

Diagnóstico de Cliente Individual: Capacidad para examinar el historial analítico de un usuario y desglosar las razones cuantitativas de su puntuación de churn.

Generación Automatizada de Copywriting de Retención: Redacción automatizada de correos electrónicos adaptados. Si detecta un cliente valioso en riesgo, diseña propuestas personalizadas (como cupones de descuento o incentivos de lealtad) sin intervención humana directa.

🛠️ Tecnologías y Librerías Utilizadas
El core tecnológico de este desarrollo se fundamenta en el ecosistema de Python:

Manipulación de Datos: pandas, numpy

Machine Learning & Preprocesamiento: scikit-learn

Serialización de Modelos: pickle / os

Interfaz de Usuario / Agente: Gradio (para interfaz interactiva), integración de LLMs.

💻 Instalación y Uso Local
Para replicar este proyecto en tu entorno local, sigue estos pasos:

Clonar el repositorio:

Bash
git clone [https://github.com/teerueel/AgenteRetencionClientes.git](https://github.com/teerueel/AgenteRetencionClientes.git)
cd AgenteRetencionClientes
Crear y activar un entorno virtual:

Bash
python -m venv venv
venv\Scripts\activate  # Comando para Windows
Instalar las dependencias requeridas:

Bash
pip install -r requirements.txt
✒️ Autor
Antonio - Desarrollo e Investigación del TFG - GitHub: teerueel

Desarrollado como parte del plan de estudios oficial para la obtención del Título de Grad
