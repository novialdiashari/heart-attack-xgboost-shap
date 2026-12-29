# Explainable XGBoost with SHAP for Troponin-Based Heart Attack Prediction

Code for the manuscript by Ashari et al., submitted to Jurnal RESTI.

## Contents

| Path | Description |
|---|---|
| `heart_attack_explainable_research.ipynb` | All experiments, tables and figures |
| `data/Heart Attack.csv` | Dataset (1,319 records) |
| `results/tables/` | Exported tables (CSV) |
| `results/figures/` | Exported figures (PNG, 300 dpi) |
| `requirements.txt` | Pinned library versions |

Notebook sections 5, 6 and 11 produce Tables 5, 6, 7 and 8 of the manuscript. Section 11 contains the robustness checks.

## Usage

```bash
pip install -r requirements.txt
jupyter notebook heart_attack_explainable_research.ipynb
```

Run all cells from the repository root. Random seeds are fixed. Small differences in the last decimals of XGBoost results can occur between operating systems.

SHAP values are computed with the TreeSHAP routine built into XGBoost (`pred_contribs=True`), so the `shap` package is not required.

## Dataset

Rashid, T. A., & Hassan, B. (2022). *Heart Attack Dataset* (Version 1). Mendeley Data. https://doi.org/10.17632/wmhctcrt5v.1

License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please cite the original dataset when reusing `data/Heart Attack.csv`.

## Disclaimer

For academic research and education only. The model is not intended for clinical diagnosis or medical decision-making.
