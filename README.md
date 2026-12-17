# Hybrid Machine Learning Framework for Predictive Maintenance in Industrial Systems

**Mohan V S** · Artificial Intelligence & Robotics · Dayananda Sagar University, Bengaluru  
[GitHub](https://github.com/Mohan404040) · [LinkedIn](https://www.linkedin.com/in/mohan077/)

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python) ![ML](https://img.shields.io/badge/Research-Predictive_Maintenance-blueviolet) ![Dataset](https://img.shields.io/badge/Dataset-AI4I_2020-informational)

## Project overview

This research compares seven classifiers for machine-failure prediction using the **AI4I 2020 Predictive Maintenance dataset** (10,000 simulated industrial operating records). The framework investigates domain-informed feature engineering, stratified data splitting and ensemble approaches to fault detection.

## Models compared

Decision Tree · Random Forest · Support Vector Machine · Gradient Boosting · Soft Voting · Weighted Voting · Stacking.

## Reported paper results

| Model | Accuracy | Recall | ROC-AUC |
|---|---:|---:|---:|
| Random Forest | **90.10%** | **93.62%** | 96.02% |
| Stacking | 90.10% | 92.87% | 95.49% |
| Weighted Voting | 89.85% | 92.68% | **96.15%** |

*These results are quoted from the research manuscript, not independently re-run from code in this repository.*

## Feature engineering

- Temperature difference: process temperature minus air temperature.
- Tool-wear rate: tool wear divided by rotational speed.
- Torque-speed ratio: torque divided by rotational speed.

## Reproducibility

The notebook will be added to `notebooks/Predictive_Maintenance.ipynb` from Google Colab. The paper and supporting datasets/code can be uploaded separately. Until those files are present, the results in this README document the manuscript rather than a reproducible GitHub experiment.

**Dataset:** [UCI AI4I 2020](https://archive.ics.uci.edu/dataset/601/ai4i)

**Limitation:** This work studies simulated tabular records, not validated deployment on operating industrial machinery. The manuscript's sample/class-count and confusion-matrix reporting should be reconciled before treating the reported metrics as verified.

## Research attribution

**Mohan V S**, Department of Artificial Intelligence and Robotics, Dayananda Sagar University, Bengaluru, India.
