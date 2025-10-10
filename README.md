# 📊 Telecom X – Análisis de Evasión de Clientes (Churn)

Este proyecto corresponde al **Challenge 2 de Data Science LATAM**, donde se analiza el fenómeno de evasión de clientes (*churn*) en una empresa ficticia de telecomunicaciones: **Telecom X**. A partir de datos extraídos desde una API, se realiza un análisis exploratorio detallado para detectar patrones de abandono, extraer insights accionables y proponer recomendaciones estratégicas.

---

## 🎯 Propósito del Análisis

- Entender el comportamiento de los clientes que abandonan el servicio.
- Identificar qué variables influyen más en la evasión (contrato, servicios, edad, etc.).
- Explorar correlaciones entre variables numéricas y la variable objetivo `Churn`.
- Apoyar el diseño de campañas de retención o segmentación inteligente.
- Dejar el terreno preparado para un modelo predictivo de churn en una futura fase.

---

## 📁 Estructura del Proyecto

TelecomX-Churn-Analysis/
│
├── Challange2_TelecomX_LATAM_FOV.ipynb # Notebook principal con todo el análisis
├── README.md # Este archivo descriptivo
├── img/ # Carpeta opcional con capturas de gráficos
│ ├── churn-distribution.png
│ ├── churn-vs-contract.png
│ ├── correlation-matrix.png
│ └── ...
└── requirements.txt # Lista de dependencias (librerías necesarias)


---

## 📊 Ejemplos de Gráficos e Insights

- 🧮 **Distribución de churn**: 26.5% de los clientes se dieron de baja.
- 📉 **Clientes con contrato mensual** tienen mayor propensión a cancelar.
- 💳 **Cheque electrónico como método de pago** se asocia a más evasión.
- 📦 **A menor cantidad de servicios contratados, mayor churn**.
- ⏳ **Los clientes con menor `tenure` y menor `Charges_Total` tienden a irse más**.

---

## 🧪 Cómo Ejecutar el Proyecto

### 🔧 Requisitos

- Python 3.8+
- Google Colab
- Librerías necesarias:
  - `pandas`
  - `numpy`
  - `seaborn`
  - `matplotlib`
  - `requests`

## Instalación y ejecución

Clona este repositorio  
   ```bash
   git clone https://github.com/FranOlivec/Challange2_TelecomX_AluraLATAM.git
   cd Challange2_TelecomX_AluraLATAM

## Puedes instalarlas ejecutando:

```bash
pip install -r requirements.txt

