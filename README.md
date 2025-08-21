# Turbofan RUL Prediction with MLOps

This project implements a **Remaining Useful Life (RUL) prediction system** for turbofan jet engines using the NASA CMAPSS dataset.  
It demonstrates the **end-to-end MLOps workflow**, starting from data preprocessing and model training to experiment tracking and model versioning with MLflow.

---

## 🚀 Project Overview
Predicting the **Remaining Useful Life (RUL)** of engines is critical for predictive maintenance in aviation and industrial systems.  
In this project:
- We train a machine learning model to estimate RUL from sensor data.
- We track experiments, metrics, and models using **MLflow**.
- We register models for version control and deployment readiness.

---

## 🔧 Tech Stack
- **Python** (scikit-learn, pandas, numpy, matplotlib)
- **MLflow** for experiment tracking & model registry
- **Google Colab** for initial experimentation
- **GitHub + VS Code** for project structure and version control
- Future: **Docker, FastAPI, CI/CD pipelines** for deployment

---

## 📂 Repository Structure
turbofan-rul-mlops/

│── notebooks/

│ └── turbofan_rul_experiments.ipynb # Colab notebook with training + MLflow logging

│── mlruns/ # MLflow run metadata (auto-generated)

│── models/ # Saved baseline models

│── sample_data/ # Example dataset

│── README.md # Project documentation

---

## 📊 Current Results
On **FD001 test set**:
- **RMSE:** ~34.37  
- **MAE:** ~27.37  

Sample Predictions:
Engine 1: Pred=165.0, Actual=112
Engine 2: Pred=131.9, Actual=98
Engine 3: Pred=82.9, Actual=69
...

yaml
Copy
Edit

---

## 🔮 Next Steps (MLOps Roadmap)
- [ ] Refactor notebook → modular **train.py** and **inference.py**
- [ ] Automate experiment tracking & model registry in VS Code
- [ ] Add **Dockerfile** and API for inference
- [ ] CI/CD pipeline with GitHub Actions
- [ ] Deployment (FastAPI + Docker or cloud service)

---

## 📜 References
- [NASA CMAPSS Dataset](https://data.nasa.gov/dataset/C-MAPSS-Aircraft-Engine-Simulator-Data/xaut-bemq)
- [MLflow Documentation](https://mlflow.org/docs/latest/index.html)
