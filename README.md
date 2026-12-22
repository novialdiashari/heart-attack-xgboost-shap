# Heart Attack Prediction using XGBoost and SHAP

This repository contains the source code accompanying the research manuscript submitted to **Jurnal RESTI** by Ashari et al.

The project implements an explainable machine learning approach using **XGBoost** and **SHAP** for troponin-based heart attack prediction.

## Repository Contents

- `data/Heart Attack.csv` – Heart attack dataset.
- `heart_attack_explainable_research.ipynb` – Jupyter Notebook containing data preprocessing, model development, evaluation, and SHAP analysis.

## Requirements

- Python 3.x
- pandas
- NumPy
- scikit-learn
- XGBoost
- SHAP
- Matplotlib
- Seaborn

Install dependencies:

```bash
pip install pandas numpy scikit-learn xgboost shap matplotlib seaborn jupyter
```

Run the notebook:

```bash
jupyter notebook heart_attack_explainable_research.ipynb
```

## Dataset Source and License

Rashid, T. A., & Hassan, B. (2022). *Heart Attack Dataset* (Version 1). Mendeley Data.

https://doi.org/10.17632/wmhctcrt5v.1

License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Please cite the original dataset when reusing `data/Heart Attack.csv`.

## Publication

**Manuscript:** Explainable XGBoost with SHAP for Troponin-Based Heart Attack Prediction

**Journal:** Jurnal RESTI

**Status:** Submitted

## Disclaimer

This repository is intended for academic research and educational purposes only. The model is not intended for clinical diagnosis or medical decision-making.