# 🏡 California Housing Price Prediction

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-F7931E?logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy&logoColor=white)

An end-to-end **supervised machine learning regression project** that explores California housing data, compares regression algorithms, and predicts district-level median house values. It covers exploratory data analysis, stratified sampling, preprocessing pipelines, model evaluation, and reusable inference with Joblib.

> **Note:** The target is `median_house_value` (a district-level median), not an individual home's sale price.

## 📌 Project Overview

California housing values depend on geographical location, income, property characteristics, and population. This project aims to:

- Explore housing patterns and relationships between features and prices.
- Build reproducible preprocessing workflows for numerical and categorical data.
- Train and compare **Linear Regression**, **Decision Tree Regressor**, and **Random Forest Regressor**.
- Evaluate generalization using **root mean squared error (RMSE)** and **10-fold cross-validation**.
- Save a trained Random Forest model and preprocessing pipeline to make predictions on new CSV data without retraining each time.

## 🧰 Tech Stack

- **Language:** Python
- **Data analysis:** Pandas, NumPy
- **Visualization:** Matplotlib, Pandas plotting
- **Machine learning:** Scikit-learn
- **Model serialization:** Joblib

## 📊 Dataset

The project uses the California housing dataset stored as `housing.csv`.

| Feature | Description |
| --- | --- |
| `longitude`, `latitude` | Geographical coordinates |
| `housing_median_age` | Median age of houses in a district |
| `total_rooms` | Total rooms in a district |
| `total_bedrooms` | Total bedrooms in a district |
| `population` | District population |
| `households` | Number of households |
| `median_income` | Median income of households |
| `ocean_proximity` | Categorical proximity to the ocean |
| **`median_house_value`** | **Target: median district house value** |

## 🔄 Machine Learning Workflow

```mermaid
flowchart TD
    A[Load California housing data] --> B[Explore and visualize data]
    B --> C[Create income categories]
    C --> D[Stratified 80/20 train-test split]
    D --> E[Separate features and target]
    E --> F[Preprocessing with ColumnTransformer]
    F --> G[Median imputation and standard scaling]
    F --> H[One-hot encoding for ocean proximity]
    G --> I[Train regression models]
    H --> I
    I --> J[RMSE and 10-fold cross-validation]
    J --> K[Random Forest model]
    K --> L[Save model.pkl and pipeline.pkl]
    L --> M[Load input.csv and predict]
    M --> N[Write output.csv]
```

### 1. Exploratory Data Analysis

The exploratory sections examine dataset structure, missing values, summary statistics, geographical distributions, correlations, and relationships such as median income versus house value.

### 2. Stratified Sampling

`median_income` is divided into five income categories before performing an **80/20 stratified split** with `StratifiedShuffleSplit(random_state=42)`. This helps preserve income-group proportions in the training and test sets.

### 3. Preprocessing

A Scikit-learn `ColumnTransformer` combines:

- **Numerical features:** `SimpleImputer(strategy="median")` followed by `StandardScaler()`.
- **Categorical features:** `OneHotEncoder(handle_unknown="ignore")` for `ocean_proximity`.

The same fitted transformations are reused for inference.

### 4. Model Training and Evaluation

The model comparison script trains:

| Model | Evaluation approach |
| --- | --- |
| Linear Regression | Training RMSE and 10-fold cross-validation |
| Decision Tree Regressor | 10-fold cross-validation |
| Random Forest Regressor | Training RMSE and 10-fold cross-validation |

Cross-validation uses Scikit-learn's `neg_root_mean_squared_error` scorer, converted into positive RMSE values for interpretation. **Lower RMSE indicates smaller prediction errors.** The accompanying project documentation identifies Random Forest as the preferred model; numeric benchmark results are not included here because no verified output values are provided.

> **Evaluation note:** In the current comparison script, preprocessing is fitted before cross-validation. For stricter validation without preprocessing leakage, fit the entire preprocessing-and-model pipeline inside each cross-validation fold.

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Sankethks27/California-Housing-Price-Prediction.git
cd California-Housing-Price-Prediction
```

### 2. Create and activate a virtual environment (recommended)

```bash
python -m venv .venv
```

**Windows:**
```powershell
.venv\Scripts\activate
```

**macOS / Linux:**
```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install pandas numpy matplotlib scikit-learn joblib
```

### 4. Run model training and inference

The runnable Joblib example lives in:

```text
California Housing Price Prediction/
└── Model Persistence and Inference with Joblib/
    └── 1750581370858-s14v19/
        ├── main.py
        ├── housing.csv
        ├── input.csv
        └── output.csv
```

Navigate to that folder (quotes are needed because the path contains spaces):

```bash
cd "California Housing Price Prediction/Model Persistence and Inference with Joblib/1750581370858-s14v19"
```

**First run — train and save:**

```bash
python main.py
```

When `model.pkl` does not exist, the script trains a Random Forest regressor and saves:

- `model.pkl` — fitted Random Forest model
- `pipeline.pkl` — fitted preprocessing pipeline
- `input.csv` — a CSV produced from the held-out portion of the original data

**Second run — generate predictions:**

```bash
python main.py
```

When `model.pkl` already exists, the script loads the saved model and pipeline, reads `input.csv`, and writes **`output.csv`** with a `median_house_value` prediction column.

> **Important:** Run the script from its own folder because it uses relative file paths. For new predictions, place the required feature columns in `input.csv` and run the script with the saved model files present. The script does not perform inference during its first training run.

### Run the model comparison script (optional)

The comparison script is located at:

[`Training ML Algorithms on Preprocessed Data/1750581284006-main.py`](California%20Housing%20Price%20Prediction/Training%20ML%20Algorithms%20on%20Preprocessed%20Data/1750581284006-main.py)

It expects a `housing.csv` in the current working directory. Run it from a directory containing that file, or copy the dataset alongside the script before executing it.

## 📁 Repository Organization

The [`California Housing Price Prediction`](California%20Housing%20Price%20Prediction) directory contains topic-focused examples, including:

- **Analyzing the Data (EDA)** and **Visualizing the Data**
- **Creating a Test Set** and **Stratified Shuffle Split**
- **Further Preprocessing & Handling Missing Data**
- **Handling Categorical Values** and **Feature Scaling in Sklearn**
- **Constructing Pipelines in Sklearn**
- **Column Transformer and Consolidating the Pipeline**
- **Training ML Algorithms on Preprocessed Data**
- **Model Persistence and Inference with Joblib**
- **Predicting California City House Prices**

For a walkthrough of the concepts and example code, see the [project PDF](California%20Housing%20Price%20Prediction/California%20Housing%20Price%20Prediction.pdf).

## ✅ Key Learnings

- How stratified sampling reduces the risk of an unrepresentative income distribution in the test set.
- How numerical imputation, scaling, and categorical encoding fit into reusable pipelines.
- Why training errors alone can be misleading when models overfit.
- How to compare regression algorithms with cross-validation and RMSE.
- How Joblib enables repeatable predictions using a saved estimator and preprocessing pipeline.

## 🔭 Possible Improvements

- Combine preprocessing and estimators into a single pipeline for leakage-safe cross-validation.
- Tune Random Forest hyperparameters and report held-out test-set RMSE and MAE.
- Add a pinned `requirements.txt`, automated tests, and sample inference inputs.
- Replace the existence-based training/inference switch with separate explicit commands.
- Build an interactive app or API for submitting feature values and viewing predictions.

## 👤 Author

**Sanketh KS** — [@Sankethks27](https://github.com/Sankethks27)

If this project is helpful, consider giving the [repository](https://github.com/Sankethks27/California-Housing-Price-Prediction) a ⭐.

## 📧 **Contact**

**Sanketh Ks**  
- GitHub: [@Sankethks27](https://github.com/Sankethks27)
- LinkedIn: [Sanketh Ks](https://www.linkedin.com/in/sanketh-ks-181962273/)
- Email: sankethks27@gmail.com

---

⭐ **If you find this portfolio helpful or inspiring, please give it a star!** ⭐

---
