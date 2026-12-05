# diabetes-risk-classification

DS 4021 final project: predicting whether a person has diabetes or prediabetes (`Diabetes_binary`) from the CDC BRFSS 2015 health and lifestyle survey indicators, comparing a penalized logistic regression, an SVM, a random forest, a boosting model, and a PyTorch neural network.

## Repository contents

This repository holds everything for the project: the data (working set and held-out reporting set), the script that creates them, the descriptive analysis, each member's modeling notebook, the final reporting-set evaluation, outputs, and the final report.

### Section 1: Software and platform

- **Python:** 3.13
- **Notebooks:** Jupyter (JupyterLab 4.6, ipykernel 7.4)
- **Packages:** pandas 3.1, NumPy 2.5, scikit-learn 1.9, matplotlib 3.11, seaborn 0.13, PyTorch (≥ 2.11), kagglehub 1.0 (data download), imbalanced-learn 0.14. Exact versions are pinned in `requirements.txt`.
- **Operating system:** macOS

#### Setting up the environment

From the root of the repository, create a virtual environment and install the packages with **one** of the options below.

**Option A: standard `venv` + `pip`**

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**Option B: `uv`**

```bash
uv venv --python 3.13
source .venv/bin/activate
uv pip install -r requirements.txt
```

Then launch Jupyter with `jupyter lab` and select the `.venv` kernel.

#### Getting the data

`Data/working_set.csv` and `Data/reporting_set.csv` are already in the repository. To recreate them, or to download the full dataset locally (it is git-ignored), run:

```bash
python Data/download_split.py
```

The script downloads `diabetes_binary_health_indicators_BRFSS2015.csv` from [Kaggle](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset) and makes a stratified 80/20 split (`random_state=42`). Existing files are never overwritten.

### Section 2: Map of the documentation

```
diabetes-risk-classification/
├── README.md                      # this file
├── requirements.txt               # pinned Python packages
├── .gitignore
├── Data/
│   ├── download_split.py          # downloads the Kaggle CSV and creates the 80/20 split
│   ├── working_set.csv            # 80% working/training set (202,944 rows), used for EDA and model training
│   └── reporting_set.csv          # 20% held-out reporting set (50,736 rows), used ONLY in the final evaluation
├── NOTEBOOKS/
│   ├── initial_eda.ipynb          # dataset description for the project prerequisite document
│   ├── descriptive_analysis.ipynb # group: exploratory visualizations and summary statistics (working set)
│   ├── logreg_svm.ipynb           # Hailey Kim: penalized logistic regression + SVM
│   ├── ensemble_models.ipynb      # Lydia Lee: Random Forest + Histogram-Based Gradient Boosting
│   └── Neural_Network.ipynb       # Yahya Naeem: PyTorch neural network
├── OUTPUTS/
│   └── place.txt                  # placeholder; figures and tables will be saved here
└── Project-Instructions/
    ├── project_goal_and_dataset_establishment.md
    ├── final_project_individual_component.md
    ├── final_project_group_component.md
    └── plce.txt                   # placeholder
```

### Section 3: Group member responsibilities

| Group member | Modeling assignment |
|---|---|
| Hailey Kim | Penalized logistic regression and Support Vector Machine |
| Lydia Lee | Random Forest (bagging) and Histogram-Based Gradient Boosting (boosting) |
| Yahya Naeem | Neural network implemented and trained in PyTorch |
