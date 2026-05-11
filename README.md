# 🏸 BWF World Ranking Prediction System

<p align="center">
  <img src="https://img.shields.io/badge/Status-Active-brightgreen" />
  <img src="https://img.shields.io/badge/Model-Hybrid_XGBoost-blue" />
  <img src="https://img.shields.io/badge/Visualization-Power_BI-yellow" />
</p>

## 🚀 Overview
This project is a comprehensive **AI-driven Analytics Platform** designed to predict World Badminton Rankings. It combines historical tournament data, player performance metrics, and advanced machine learning to provide accurate ranking forecasts across all five categories (MS, WS, MD, WD, XD).

## 🏗️ Architecture: The 5-Layer Agent Stack
This repository follows the **Agent Dev Kit** structure, ensuring professional-grade scalability and automation:
- **Layer 1 (Memory)**: Project-specific rules and context.
- **Layer 2 (Skills)**: Specialized ML training and data ingestion scripts.
- **Layer 3 (Hooks)**: Guardrails for safe tool execution and auto-linting.
- **Layer 4 (Subagents)**: Delegated agents for code review and testing.
- **Layer 5 (Plugins)**: Team-wide installation and alignment tools.

## 📊 Data Visualization with Power BI
The core of our decision support system is a powerful **Power BI Dashboard** that provides:
- **Trend Analysis**: Visualizing ranking fluctuations over time.
- **Performance Comparison**: Deep-dive into head-to-head player metrics.
- **Tournament Impact**: Tracking how specific tournament wins affect global standings.
- **Interactive Dashboards**: Dynamic filters for categories, regions, and timeframes.

## 🛠️ Tech Stack
- **AI/ML**: Python, Scikit-learn, XGBoost, MLflow.
- **Backend**: FastAPI, Docker.
- **Frontend**: React.js (Live Prediction Dashboard).
- **Big Data/ETL**: Apache Airflow, HDFS, Impala.
- **BI**: Microsoft Power BI.

## ⚙️ Installation & Usage
1. Clone the repository: `git clone https://github.com/WooCSSIN/Badminton-Rankings.git`
2. Install dependencies: `pip install -r requirements.txt`
3. Run the API: `uvicorn api.main:app --reload`
4. Access the dashboard: Open Power BI file in `/reports/PowerBI/`.

---
*Developed by **WooCSSIN** & Team 8*