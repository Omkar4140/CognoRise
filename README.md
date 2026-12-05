# CognoRise Machine Learning Internship Projects

![Language](https://img.shields.io/badge/language-Jupyter%20Notebook-orange)
![Machine Learning](https://img.shields.io/badge/focus-Machine%20Learning-blue)

This repository contains three end-to-end machine learning projects developed as part of the **CognoRise InfoTech internship**. The notebooks demonstrate data loading and exploration, preprocessing, model training, prediction, and evaluation using Python and common data science libraries.

> The source files are Jupyter Notebooks (`.ipynb`) and can be opened in Google Colab or Jupyter Notebook.

## Projects

| Task | Notebook | Problem type | Dataset | Main model(s) |
|---|---|---|---|---|
| 1 | [Task 1 House price prediction.ipynb](Task%201%20House%20price%20prediction.ipynb) | Regression | House sales dataset | Linear Regression and related regression experiments |
| 2 | [Task_2_Breast_Cancer_Classification.ipynb](Task_2_Breast_Cancer_Classification.ipynb) | Binary classification | Breast cancer dataset | Machine learning classifiers |
| 3 | [Task_3_Diabetes.ipynb](Task_3_Diabetes.ipynb) | Binary classification | Pima Indians diabetes dataset | Logistic Regression and related classification models |

## Repository structure

```text
CognoRise/
├── Task 1 House price prediction.ipynb
├── Task_2_Breast_Cancer_Classification.ipynb
├── Task_3_Diabetes.ipynb
└── README.md
```

---

## 1. House Price Prediction

**Notebook:** [`Task 1 House price prediction.ipynb`](Task%201%20House%20price%20prediction.ipynb)

### Objective

Predict the sale price of a house from property and location-related features.

### Dataset

The notebook uses a house-price dataset loaded from CSV or through an external source in Google Colab. The exact dataset file or URL is documented inside the notebook. It contains numerical and categorical attributes that describe properties and their sale values.

### Typical workflow

- Import NumPy, pandas, visualization libraries, and scikit-learn.
- Load and inspect the dataset.
- Explore distributions, relationships, and missing values.
- Perform data cleaning and preprocessing.
- Convert categorical values when required.
- Split the data into training and testing sets.
- Train a regression model.
- Generate price predictions.
- Compare actual and predicted values using regression metrics.

### Techniques and models

The notebook applies supervised **regression**, primarily using **linear-model or regression-based approaches** from scikit-learn. Review the notebook's code cells for the final selected model and hyperparameters.

### Evaluation

Regression performance is typically reported using metrics such as:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² score

---

## 2. Breast Cancer Classification

**Notebook:** [`Task_2_Breast_Cancer_Classification.ipynb`](Task_2_Breast_Cancer_Classification.ipynb)

### Objective

Classify a tumor as **malignant** or **benign** based on measured characteristics of the tumor.

### Dataset

The notebook uses a breast-cancer classification dataset containing diagnostic features calculated from digitized images of breast masses. The notebook may obtain the data from scikit-learn's built-in dataset or an uploaded CSV file.

### Typical workflow

- Import the required Python libraries.
- Load and explore the breast cancer dataset.
- Check feature types, class labels, and class distribution.
- Apply feature scaling or preprocessing where appropriate.
- Divide records into training and testing subsets.
- Train one or more classification models.
- Predict tumor classes for test records.
- Evaluate predictions using classification metrics.

### Techniques and models

The notebook uses supervised machine learning classification models supported by scikit-learn. The final model and exact hyperparameters should be confirmed from the model-training cell in the notebook.

### Evaluation

Classification performance may include:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- Classification report

---

## 3. Diabetes Prediction

**Notebook:** [`Task_3_Diabetes.ipynb`](Task_3_Diabetes.ipynb)

### Objective

Predict whether a patient is likely to have diabetes based on medical and diagnostic measurements.

### Dataset

The project uses the **Pima Indians Diabetes Dataset**, which commonly contains features such as:

- Number of pregnancies
- Glucose level
- Blood pressure
- Skin thickness
- Insulin level
- Body mass index (BMI)
- Diabetes pedigree function
- Age
- Diabetes outcome (`0` = no diabetes, `1` = diabetes)

The notebook loads this data from an uploaded or externally referenced CSV source. Refer to the data-loading cell for the exact source used.

### Typical workflow

- Load the required libraries and dataset.
- Inspect rows, columns, data types, and missing or invalid values.
- Clean the data and handle invalid zero values when present.
- Scale or transform features if required.
- Split the data into training and testing sets.
- Train a supervised classification model.
- Predict outcomes for test data.
- Evaluate model performance.

### Techniques and models

The notebook implements a binary classification approach, commonly using **Logistic Regression** with scikit-learn and preprocessing steps such as scaling or train/test splitting.

### Evaluation

Possible classification metrics include:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- Classification report
- ROC/AUC, if included in the notebook

---

## Common tools and libraries

The notebooks use a combination of the following Python libraries:

- **NumPy** — numerical operations
- **pandas** — data loading and tabular data manipulation
- **Matplotlib / Seaborn** — visualization and exploratory analysis
- **scikit-learn** — preprocessing, models, data splitting, and evaluation

## How to run

### Google Colab

1. Open the notebook from this repository.
2. Click **Open in Colab** or upload the `.ipynb` file to Google Colab.
3. Upload the required CSV dataset when the notebook prompts for it, or use the data source already specified in the notebook.
4. Run all cells from top to bottom.

### Jupyter Notebook

```bash
git clone https://github.com/Omkar4140/CognoRise.git
cd CognoRise
python -m pip install jupyter numpy pandas matplotlib seaborn scikit-learn
jupyter notebook
```

Then open any `.ipynb` file and run the cells in sequence.

## Notes

- Google Colab may require mounting Google Drive or uploading a CSV file before execution.
- Dataset column names and model details should be checked directly in the corresponding notebook if a dataset source has changed.
- Results can vary slightly based on library versions and train/test splits.
- This repository is intended for learning and may be improved with parameter tuning, cross-validation, stronger preprocessing, and saved trained models.

## Disclaimer

These projects are educational demonstrations of machine learning workflows. They must not be used as professional medical or financial advice. Predictions from the breast cancer and diabetes notebooks do not replace diagnosis or medical consultation.

## Author

**Omkar Lokhande**

GitHub: [@Omkar4140](https://github.com/Omkar4140)
