# Heart Attack Prediction

This project uses logistic regression to predict the presence of heart disease
from patient health measurements. The complete workflow is contained in a
Jupyter notebook and includes data cleaning, model training, evaluation, and an
example prediction for a new patient.

## Project Files

- `heart-attack-prediction.ipynb` - model training and evaluation notebook
- `heart.csv` - dataset containing 303 patient records

## Features

The model uses the following input columns:

| Column | Description |
| --- | --- |
| `age` | Age |
| `sex` | Sex |
| `cp` | Chest pain type |
| `trestbps` | Resting blood pressure |
| `chol` | Serum cholesterol |
| `fbs` | Fasting blood sugar indicator |
| `restecg` | Resting electrocardiogram result |
| `thalach` | Maximum heart rate achieved |
| `exang` | Exercise-induced angina |
| `oldpeak` | ST depression induced by exercise |
| `slope` | Slope of the peak exercise ST segment |
| `ca` | Number of major vessels |
| `thal` | Thalassemia-related test result |

The `target` column is the value predicted by the model:

- `0` - no heart disease detected
- `1` - heart disease detected

## Setup

Python 3 and Jupyter Notebook or JupyterLab are required.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install pandas scikit-learn seaborn matplotlib jupyter
```

## Run the Notebook

Keep `heart.csv` in the same directory as the notebook, then start Jupyter:

```powershell
jupyter notebook heart-attack-prediction.ipynb
```

Run the notebook cell to:

1. Clean and load the dataset.
2. Split the data into training and test sets.
3. Scale the features and train a logistic regression model.
4. Display a confusion matrix, accuracy, and classification report.
5. Predict heart disease risk and probability for an example patient.

To test different patient data, update the values in the `new_patient`
DataFrame near the end of the notebook.

## Model Details

- Algorithm: logistic regression
- Preprocessing: standard feature scaling
- Test set: 25% of the dataset
- Split seed: `1234`
- Class balance: preserved with stratified sampling

## Results

![Model results showing confusion matrix, accuracy, classification report, and new patient prediction](assets/actual_value_vs_prediction.png)

![Model results showing confusion matrix, accuracy, classification report, and new patient prediction](assets/model-results.png)

## Disclaimer

This project is for educational purposes only. Its predictions are not medical
advice and should not be used for diagnosis or treatment decisions.
