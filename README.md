# Why Players Leave — Churn Prediction from Game Logs

This repository contains the code and experiments for predicting **player churn (churn vs. non-churn)** from game logs using an **interpretable preprocessing + feature construction pipeline**. The main contribution is the **behavior-centric aggregation** and **Low–Medium–High behavioral segmentation** used to preserve heterogeneity during modeling and evaluation.

## What’s inside
- Log-to-user aggregation (actions + users → user-level features)
- Behavioral segmentation (Low / Medium / High)
- Binary classification benchmarks (multiple standard ML models)
- Explainability analyses to inspect nonlinear thresholds and key drivers

## Quick start
```bash
# 1) Create environment (optional)
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 2) Install dependencies
pip install -r requirements.txt

# 3) Run (edit paths/entry file as needed)
python main.py
