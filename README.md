# Hospital Quality Metrics Analysis

A data science project analyzing the relationship between emergency department wait times and patient mortality rates across US hospitals using CMS hospital quality data.

## Overview

This project investigates whether there is a correlation between emergency department (ED) wait times and patient death rates for various conditions including heart attacks, CABG surgery, COPD, heart failure, pneumonia, and stroke. The analysis includes regional comparisons across the United States and employs linear regression modeling to assess potential relationships.

## Dataset

The analysis uses two primary datasets from the Centers for Medicare & Medicaid Services (CMS):

- **Timely and Effective Care - Hospital**: Contains metrics on hospital quality of care, including emergency department wait times
- **Complications and Deaths - Hospital**: Contains mortality rates for various conditions and procedures

Both datasets are located in the `hospitals_current_data/` directory.

## Key Features

- **Data Integration**: Combines multiple CMS datasets by facility ID
- **Death Rate Analysis**: Calculates and analyzes death rates across six major conditions:
  - Heart attack patients
  - CABG surgery patients
  - COPD patients
  - Heart failure patients
  - Pneumonia patients
  - Stroke patients
- **Regional Analysis**: Groups hospitals by US geographic regions (Northeast, Southeast, Midwest, Southwest, West)
- **Regression Modeling**: Linear regression analysis to test correlation between wait times and mortality
- **Visualization**: Comprehensive plots showing regional trends and condition-specific correlations

## Installation

### Prerequisites

- Python 3.x
- Jupyter Notebook or JupyterLab

### Required Libraries

```bash
pip install pandas numpy seaborn matplotlib scikit-learn
```

## Usage

1. Clone this repository:
```bash
git clone https://github.com/luisamantilla/ed-wait-time-vs-mortality.git
cd ed-wait-time-vs-mortality
```

2. Open the Jupyter notebook:
```bash
jupyter notebook hospital-data-analysis.ipynb
```

3. Run all cells to reproduce the analysis

## Analysis Results

The regression analysis reveals:
- **R² Score**: 0.097 (approximately 10% of variance explained)
- **Interpretation**: Weak correlation between ED wait times and death rates
- **Regional Variations**: Different regions show varying average death rates and wait times

The analysis suggests that while there is a statistically measurable relationship, emergency department wait times alone are not a strong predictor of patient mortality rates. Other factors likely play more significant roles in patient outcomes.

## Project Structure

```
compsci-216-ds-project/
├── README.md
├── hospital-data-analysis.ipynb    # Main analysis notebook
└── hospitals_current_data/
    ├── Timely_and_Effective_Care-Hospital.csv
    └── Complications_and_Deaths-Hospital.csv
```

## Collaborators

This project was completed as part of CompSci 216 (Data Science) at Duke University.

**Team Members:**
- Luisa Mantilla - [@luisamantilla](https://github.com/luisamantilla)
- Jack Regan - jfr29@duke.edu
- Maya Melese - mtm88@duke.edu

## Methodology

1. **Data Loading**: Import CMS hospital quality datasets
2. **Data Cleaning**: Standardize facility IDs, remove invalid entries, handle missing values
3. **Feature Engineering**: Calculate death rates from scores and denominators
4. **Data Transformation**: Pivot death rate data by condition type
5. **Regional Mapping**: Classify hospitals by US geographic region
6. **Statistical Analysis**: Train/test split (30/70), linear regression modeling
7. **Visualization**: Generate regional comparisons and correlation plots

## Limitations

- The linear regression model shows relatively low predictive power (R² = 0.097)
- Significant data loss occurs when removing facilities with missing values (from 4,591 to 863 facilities)
- Analysis does not account for hospital size, patient volume, or case complexity
- Correlation does not imply causation

## Future Work

Potential extensions of this analysis could include:
- Polynomial or non-linear regression models
- Additional variables such as hospital ratings, staff-to-patient ratios, or facility size
- Time-series analysis to track changes over multiple years
- Machine learning approaches (random forests, gradient boosting) for better predictions

## License

This project is available for educational and research purposes.

## Acknowledgments

- Data provided by the Centers for Medicare & Medicaid Services (CMS)
- Course: CompSci 216 - Data Science, Duke University
