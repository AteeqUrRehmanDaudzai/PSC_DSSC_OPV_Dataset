# PSC, DSSC, and OPV Materials Dataset

A compact simulated photovoltaic materials dataset for experimenting with exploratory data analysis, regression models, and feature-importance studies around power conversion efficiency (PCE).

The repository currently contains one CSV file:

- `Simulated_PV_Materials_Data.csv` - 500 simulated material/device records with physical/material descriptors and `PCE` as the prediction target.

## Dataset Overview

This dataset includes simulated examples across three photovoltaic material categories:

| Material type | Records |
| --- | ---: |
| Perovskite | 173 |
| Organic | 169 |
| DSSC | 158 |

Each row describes one simulated material/device configuration. The target variable is `PCE`, which represents power conversion efficiency.

## Columns

| Column | Type | Description |
| --- | --- | --- |
| `Bandgap` | Numeric | Simulated bandgap value for the photovoltaic material. |
| `Thickness` | Numeric | Simulated active-layer thickness value. |
| `Mobility` | Numeric | Simulated charge-carrier mobility value. |
| `Recombination` | Numeric | Simulated recombination-related parameter. |
| `Hysteresis` | Numeric | Simulated hysteresis factor. |
| `ThermalConductivity` | Numeric | Simulated thermal-conductivity value. |
| `materialTypeStr` | Categorical | Material class: `Perovskite`, `Organic`, or `DSSC`. |
| `PCE` | Numeric | Power conversion efficiency target value. |

> Note: Units are not documented in the dataset file. Treat the numeric fields as simulated feature values unless you have separate metadata from the dataset creator.

## Summary Statistics

| Column | Min | Max | Mean |
| --- | ---: | ---: | ---: |
| `Bandgap` | 1.2000 | 1.7997 | 1.5161 |
| `Thickness` | 201.1532 | 799.3858 | 496.4976 |
| `Mobility` | 0.1066 | 4.9919 | 2.6128 |
| `Recombination` | 101312.1811 | 9952435.5896 | 4764890.9851 |
| `Hysteresis` | 0.1008 | 0.9992 | 0.5437 |
| `ThermalConductivity` | 0.2026 | 0.9989 | 0.5974 |
| `PCE` | 0.2577 | 16.1509 | 8.4069 |

## Quick Start

```python
import pandas as pd

url = "https://raw.githubusercontent.com/AteeqUrRehmanDaudzai/PSC_DSSC_OPV_Dataset/main/Simulated_PV_Materials_Data.csv"
df = pd.read_csv(url)

print(df.head())
print(df.info())
print(df.groupby("materialTypeStr")["PCE"].describe())
```

## Example ML Workflow

```python
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import mean_absolute_error, r2_score
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder

url = "https://raw.githubusercontent.com/AteeqUrRehmanDaudzai/PSC_DSSC_OPV_Dataset/main/Simulated_PV_Materials_Data.csv"
df = pd.read_csv(url)

X = df.drop(columns=["PCE"])
y = df["PCE"]

numeric_features = [
    "Bandgap",
    "Thickness",
    "Mobility",
    "Recombination",
    "Hysteresis",
    "ThermalConductivity",
]
categorical_features = ["materialTypeStr"]

preprocess = ColumnTransformer(
    transformers=[
        ("categorical", OneHotEncoder(handle_unknown="ignore"), categorical_features),
        ("numeric", "passthrough", numeric_features),
    ]
)

model = Pipeline(
    steps=[
        ("preprocess", preprocess),
        ("regressor", RandomForestRegressor(random_state=42)),
    ]
)

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42,
)

model.fit(X_train, y_train)
predictions = model.predict(X_test)

print("MAE:", mean_absolute_error(y_test, predictions))
print("R2:", r2_score(y_test, predictions))
```

## Suggested Uses

- Exploratory data analysis for photovoltaic material properties.
- Regression modeling to estimate `PCE` from simulated material/device parameters.
- Feature-importance and sensitivity analysis.
- Educational demonstrations for data preprocessing, categorical encoding, and model evaluation.

## Repository Structure

```text
.
|-- README.md
`-- Simulated_PV_Materials_Data.csv
```

## Data Notes

- The dataset is simulated, so model results should not be interpreted as validated experimental performance.
- Check for assumptions around units, simulation method, and intended scope before using the data in research claims.
- When reporting results, clearly state that the data is simulated.

## Data Availability

This repository provides a compact public version of the dataset. A larger dataset may be made available by contacting the corresponding author of the related paper. Access to the larger dataset is intended for eligible researchers and may be subject to review or additional conditions.

## Citation

If you use this dataset, please cite the related paper:

```text
Rehman, A., Corasaniti, S., Petracci, I. et al. Numerical and Machine Learning Methods to Predict the Thermal Behaviour of New Photovoltaic Cells in Order to Increase Their Efficiency. International Journal of Thermophysics 47, 66 (2026). https://doi.org/10.1007/s10765-026-03744-4
```

You may also cite this repository when referring specifically to the public dataset file:

```text
Ateeq Ur Rehman Daudzai. PSC_DSSC_OPV_Dataset. GitHub repository.
https://github.com/AteeqUrRehmanDaudzai/PSC_DSSC_OPV_Dataset
```

## License

No license file is currently included in this repository. Until a license is added, reuse rights are not explicitly defined. Consider adding an open-source license if you want others to reuse, modify, or redistribute the dataset.
