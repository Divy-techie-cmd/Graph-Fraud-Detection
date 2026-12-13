
<!-- ===================================================== -->
<!-- DIGITAL TWIN PREDICTIVE MAINTENANCE | ANIMATED README -->
<!-- ===================================================== -->

<div align="center">

# ⚙️ DIGITAL TWIN PREDICTIVE MAINTENANCE

### 🤖 Machine Learning-Based Remaining Useful Life Prediction

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=00D9FF&center=true&vCenter=true&width=850&lines=Predictive+Maintenance+with+Machine+Learning;Remaining+Useful+Life+Prediction;Industrial+Sensor+Data+Analytics;AI+%7C+Machine+Learning+%7C+Predictive+Analytics" alt="Typing Animation"/>

<br/>

<img src="https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Machine-Learning-orange?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/Predictive-Maintenance-purple?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>

<br/><br/>

**An end-to-end machine learning regression system that estimates equipment remaining life using simulated industrial sensor data and engineered operational features.**

<br/>

</div>

---

## 🚀 Project Overview

Digital Twin Predictive Maintenance is a machine learning regression project designed to estimate the remaining operational life of industrial equipment using sensor readings and operating conditions.

The project generates **2,000 synthetic records** and predicts `remaining_life_hours` using multiple regression algorithms.

It demonstrates how machine learning can analyze equipment-related sensor patterns and support predictive maintenance workflows.

> **Important:** This is a simulated predictive maintenance project, not a physics-based digital twin. It does not connect to physical equipment or real-time IoT sensors. Model scores measure recovery of simulated patterns, not real-world equipment performance.

---

## ✨ Key Features

<table>
<tr>
<td width="50%">

### ⚙️ Industrial Analytics
- Vibration monitoring
- Temperature analysis
- Operating hours tracking
- Equipment load analysis
- Sensor feature engineering

</td>
<td width="50%">

### 🤖 Machine Learning
- Linear Regression
- Random Forest
- Extra Trees
- Gradient Boosting
- RMSE-based model selection

</td>
</tr>
<tr>
<td width="50%">

### 📊 Interactive Dashboard
- Equipment life prediction
- Sensor analytics
- Operational insights
- Prediction visualization
- CSV download

</td>
<td width="50%">

### 📁 Model Management
- Model comparison
- 3-fold cross-validation
- Best model selection
- Saved model artifacts
- Automated output generation

</td>
</tr>
</table>

---

## 🔬 Input Features

| Feature | Description |
|---|---|
| `vibration_mm_s` | Equipment vibration level in mm/s |
| `temperature_c` | Operating temperature in Celsius |
| `operating_hours` | Total equipment operating hours |
| `load_pct` | Equipment operating load percentage |

### ⚡ Engineered Features

```python
thermal_load = temperature_c * load_pct

vibration_hours = vibration_mm_s * operating_hours
```

These engineered features combine sensor readings with operating conditions to help models identify simulated equipment degradation patterns.

---

## 🏗️ Machine Learning Workflow

```mermaid
flowchart TD
    A["📡 Synthetic Sensor Data Generation"] --> B["🧹 Data Loading"]
    B --> C["⚙️ Feature Engineering"]
    C --> D["✂️ Train-Test Split"]
    D --> E["🤖 Train Regression Models"]
    E --> F["📊 3-Fold Cross Validation"]
    F --> G["🏆 Best Model Selection"]
    G --> H["📈 Held-Out Test Evaluation"]
    H --> I["💾 Save Model & Results"]
    I --> J["🌐 Streamlit Dashboard"]
    J --> K["⚙️ Remaining Life Prediction"]

    style A fill:#164e63,color:#fff
    style G fill:#166534,color:#fff
    style J fill:#6b21a8,color:#fff
    style K fill:#92400e,color:#fff
```

---

## 🤖 Machine Learning Models

| Algorithm | Purpose |
|---|---|
| Linear Regression | Regression baseline |
| Random Forest | Ensemble regression |
| Extra Trees | Randomized tree ensemble |
| Gradient Boosting | Sequential boosting regression |

**Model selection:** The model with the lowest 3-fold cross-validated RMSE is selected. Its performance is then evaluated using the held-out test dataset.

---

## 📊 Model Evaluation

The project generates:

- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² Score
- Actual vs Predicted visualization
- Model comparison leaderboard
- Prediction analytics

All generated results are saved inside the `outputs/` directory.

---

## 🖥️ Dashboard Preview

<div align="center">

<img src="https://placehold.co/1000x500/0d1117/00d9ff?text=Digital+Twin+Predictive+Maintenance+Dashboard" width="90%" alt="Predictive Maintenance Dashboard"/>

**Interactive Equipment Health & Remaining Life Prediction Dashboard**

</div>

Replace this placeholder with your actual Streamlit dashboard screenshot.

---

## 📈 Predictive Maintenance Workflow

The application demonstrates a simplified predictive maintenance process:

1. Generate simulated industrial sensor readings.
2. Analyze vibration, temperature and operating conditions.
3. Engineer additional operational features.
4. Estimate remaining equipment life using trained regression models.
5. Visualize model performance and predictions.

---

## 📂 Project Structure

```text
Digital-Twin-Predictive-Maintenance/
│
├── README.md
├── app.py
├── main.py
├── requirements.txt
├── LICENSE
├── .gitignore
│
├── outputs/
│   └── .gitkeep
│
└── src/
    ├── __init__.py
    ├── generate_data.py
    ├── data_loader.py
    └── model.py
```

---

## ⚡ Installation & Execution

### 1. Clone Repository

```bash
git clone https://github.com/Divya-techie-cmd/Digital-Twin-Predictive-Maintenance.git

cd Digital-Twin-Predictive-Maintenance
```

### 2. Create Virtual Environment

```bash
python -m venv .venv
```

### 3. Activate Environment

**Windows:**

```bash
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Generate Synthetic Sensor Dataset

```bash
python -m src.generate_data
```

### 6. Train & Evaluate Models

```bash
python main.py
```

### 7. Launch Streamlit Dashboard

```bash
streamlit run app.py
```

---

## 🛠️ Technology Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,sklearn,numpy,pandas,git,github,vscode" alt="Technology Stack"/>

<br/><br/>

<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square"/>
<img src="https://img.shields.io/badge/Joblib-3776AB?style=flat-square"/>
<img src="https://img.shields.io/badge/Industrial_Analytics-Predictive_Maintenance-blue?style=flat-square"/>

</div>

---

## 🎯 Project Objectives

- Understand predictive maintenance concepts.
- Analyze industrial sensor data.
- Explore simulated equipment degradation patterns.
- Apply feature engineering to operational parameters.
- Compare multiple regression algorithms.
- Optimize model selection using cross-validation.
- Estimate remaining equipment life.
- Build an interactive predictive analytics dashboard.

---

## 👨‍💻 Author

<div align="center">

### Divytosh Upadhyay

**AI Engineer | Machine Learning | Data Science | Predictive Analytics**

<a href="https://github.com/Divya-techie-cmd">
<img src="https://img.shields.io/badge/GitHub-Divya--techie--cmd-181717?style=for-the-badge&logo=github"/>
</a>

<a href="https://linkedin.com/in/divytosh-upadhyay-250387290">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin"/>
</a>

<br/><br/>

**Building intelligent systems through Machine Learning, AI and Automation.**

</div>

---

<div align="center">

### ⭐ If you find this project useful, consider giving it a star!

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00D9FF,100:7B2FF7&height=120&section=footer" width="100%"/>

</div>
