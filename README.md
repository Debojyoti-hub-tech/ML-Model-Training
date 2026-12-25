# ML Model Training

A hands-on collection of machine learning experiments using real-world datasets. This repository documents my learning journey through exploratory data analysis (EDA), data cleaning, feature engineering, preprocessing, and regression model training.

## Projects

### Insurance Charges Analysis

Notebook: [ML EDA 1 (Insurance).ipynb](ML%20EDA%201%20(Insurance).ipynb)

Explores the factors that influence individual medical insurance charges.

- Explored numerical and categorical features
- Visualized distributions and correlations
- Removed duplicate records and checked for missing values
- Encoded sex, smoker status, region, and BMI categories
- Standardized numerical features
- Used Pearson correlation and chi-square tests for feature selection
- Exported a prepared dataset to `ml_ready_data.csv`
- Trained a linear regression model for insurance charges

### Ford Used-Car Price Prediction

Notebook: [EDA_ML_P2.ipynb](EDA_ML_P2.ipynb)

Predicts used Ford vehicle prices from vehicle specifications.

- Checked and cleaned the dataset
- Performed EDA with histograms and box plots
- Applied one-hot encoding and label encoding
- Standardized numerical features
- Compared linear regression models using different encoding approaches
- Evaluated models with R-squared and adjusted R-squared

## Dataset Files

| File | Description |
| --- | --- |
| `ford.csv` | Ford used-car listings |
| `ml_ready_data.csv` | Preprocessed insurance data ready for model training |

The insurance notebook currently loads `insurance.csv`, so it is documented here as the expected original source for that notebook. The repository currently includes the processed output as `ml_ready_data.csv`.

## Main Topics Covered

- Exploratory Data Analysis
- Missing value and duplicate checks
- Descriptive statistics
- Histograms, count plots, box plots, and heatmaps
- Label encoding and one-hot encoding
- Feature scaling with `StandardScaler`
- BMI categorization
- Pearson correlation and chi-square feature analysis
- Linear regression
- Train-test splitting
- R-squared and adjusted R-squared evaluation

## Technologies

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Debojyoti-hub-tech/ML-Model-Training.git
cd ML-Model-Training
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

macOS/Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open either notebook and run the cells. Keep the CSV files in the repository root so their relative paths work.


**This repository is for practical learning and experimentation. Models and results may evolve as new techniques are added.**
