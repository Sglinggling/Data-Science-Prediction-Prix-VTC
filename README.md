# 📞 Telco Customer Churn Predictor

[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg?logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E.svg?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Flask](https://img.shields.io/badge/Flask-000000.svg?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED.svg?logo=docker&logoColor=white)](https://www.docker.com/)

Solution d'apprentissage automatique de bout en bout conçue pour prédire la résiliation des clients (churn) dans le domaine des télécommunications, déployée sous forme d'API Flask isolée par Docker.

---

## 🏗️ Architecture & Flux

```mermaid
graph TD
    Raw["📊 Données Brutes (Telco CSV)"]
    Prep["⚙️ Pipeline Scikit-Learn (Imputer + Scaler + Encoder)"]
    Model["🧠 Modèle Prédictif (Random Forest / LogReg)"]
    API["🌐 Serveur API Flask"]
    Docker["🐳 Conteneur Docker"]

    Raw --> Prep
    Prep --> Model
    Model -->|Sauvegarde pickle| API
    API -->|Déploiement| Docker
    Docker -->|Port 5000 /predict| Client["👤 Utilisateur / Application Externe"]
```

## 📂 Structure du Dépôt
- `churn_analysis.ipynb` : Carnet d'analyse exploratoire des données (EDA) et entraînements.
- `models/model.pkl` : Fichier binaire du modèle entraîné et sérialisé.
- `api/main.py` : Code serveur Flask exposant l'API de prédiction `/predict`.
- `Dockerfile` : Recette d'image Docker pour l'API Flask.
- `requirements.txt` : Dépendances Python.

---

## ⚡ Lancement Rapide (Docker)

```bash
# Construire l'image Docker
docker build -t telco-churn-api .

# Lancer le conteneur
docker run -p 5000:5000 telco-churn-api
```

---

## 👥 Auteur
- **Samy HALIT** ([@Sglinggling](https://github.com/Sglinggling))
