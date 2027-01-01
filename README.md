# ML Model Training

A collection of hands-on Jupyter notebooks covering exploratory data analysis, data cleaning, feature preprocessing, model training, and evaluation.

## Projects

### [Insurance Charges Prediction](ML%20EDA%201%20(Insurance).ipynb)

Analyzes demographic and lifestyle factors that influence medical insurance charges.

- Performs EDA and visualizes numerical and categorical features
- Checks missing values and duplicate records
- Applies encoding and BMI categorization
- Standardizes numerical features
- Uses correlation and chi-square analysis for feature selection
- Trains and evaluates a Linear Regression model

### [Ford Used-Car Price Prediction](EDA_ML_P2.ipynb)

Predicts used Ford vehicle prices from vehicle specifications.

- Cleans and explores the Ford dataset
- Uses histograms, box plots, and relationship plots
- Compares one-hot encoding and label encoding
- Standardizes numerical features
- Evaluates Linear Regression models using R-squared

### [Titanic Passenger Survival](Titanic_EDA_model.ipynb)

Predicts passenger survival using the Titanic dataset provided by Seaborn.

- Removes duplicate and redundant records
- Handles missing age values
- Encodes categorical features
- Compares Logistic Regression, KNN, Naive Bayes, Decision Tree, and SVM models
- Evaluates results with accuracy, confusion matrices, and classification reports

## Dataset and Files

| File | Description |
| --- | --- |
| `ford.csv` | Ford used-car listings |
| `ml_ready_data.csv` | Preprocessed insurance data |

The insurance notebook expects `insurance.csv`, but this file is not included in the repository. Add the original dataset to the project root or start the insurance notebook from the section that loads `ml_ready_data.csv`.

## Tools and Libraries

- Python
- Jupyter Notebook
- NumPy and Pandas
- Matplotlib and Seaborn
- Scikit-learn
- SciPy

## Getting Started

Clone the repository:

```bash
git clone https://github.com/Debojyoti-hub-tech/ML-Model-Training.git
cd ML-Model-Training
```

Create and activate a virtual environment:

```bash
python -m venv .venv
.venv\Scripts\activate
```

Install dependencies:

```bash
python -m pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter
```

Open Jupyter Notebook:

```bash
jupyter notebook
```
