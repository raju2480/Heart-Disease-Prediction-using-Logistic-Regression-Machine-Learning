# Heart Disease Prediction using Logistic Regression

## Project Overview

This project uses **Logistic Regression**, a supervised machine learning classification algorithm, to predict the presence or absence of heart disease from patient health measurements.

The notebook loads a heart-disease dataset, separates the input features from the target column, splits the data into training and testing sets, trains a Logistic Regression model, and evaluates its predictions using accuracy and precision.

> **Important:** This is an educational machine learning project. It is not a medical diagnostic tool and must not be used to make healthcare decisions.

## Dataset

The notebook expects a CSV file named **`1-heart.csv`** in the same directory as the notebook.

- Rows: 303
- Columns: 14
- Input features: 13
- Target column: `target`

The input columns used by the notebook are:

`age`, `sex`, `cp`, `trestbps`, `chol`, `fbs`, `restecg`, `thalach`, `exang`, `oldpeak`, `slope`, `ca`, `thal`

The `target` column contains two classes (0 and 1). The notebook does not define the clinical meaning or encoding of each value, so refer to the dataset's documentation for its exact interpretation.

**Note:** The CSV dataset is required to run the notebook and is not included in this project upload.

## Technologies and Libraries

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Scikit-learn

## Project Workflow

1. Import the required Python libraries.
2. Load `1-heart.csv` into a Pandas DataFrame.
3. Inspect the dataset using `head()`, `columns`, and `info()`.
4. Separate the features (`X`) and target (`y`).
5. Split the data into training and testing sets using an 80:20 split.
6. Train a Logistic Regression model.
7. Generate predictions and calculate accuracy and precision.
8. Apply `StandardScaler` to scale the feature values.
9. Train the model again using the scaled training data.

## Installation

Make sure Python is installed. Install the required packages:

```bash
pip install numpy pandas scikit-learn jupyter
```

## How to Run

1. Download or clone this project.
2. Place `1-heart.csv` in the same folder as `logistic_regression_Project.ipynb`.
3. Open a terminal in the project folder.
4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `logistic_regression_Project.ipynb`.
6. Run the notebook cells from top to bottom.

## Evaluation Metrics

The notebook uses:

- **Accuracy:** The proportion of correct predictions among all predictions.
- **Precision:** Of the cases predicted as positive, the proportion that were actually positive.

The saved notebook output reports the following values for predictions made on the **training data**:

| Metric | Reported result |
|---|---:|
| Accuracy | 86.36% |
| Precision | 84.72% |

These are training-set results, not test-set performance. They should not be treated as an estimate of how well the model performs on unseen data.

## Notes and Recommended Improvements

The notebook is a learning project and can be improved before using it for a reliable evaluation:

- Evaluate predictions on `x_test` and `y_test`, rather than reporting only training-set metrics.
- Fit `StandardScaler` on `x_train` only, then use `transform()` on `x_test`. The current notebook fits a separate scaler on the test data.
- Use `stratify=y` in `train_test_split` to help preserve class proportions in both splits.
- Consider a confusion matrix, recall, F1-score, and cross-validation for a fuller evaluation.
- Confirm the dataset's source, feature definitions, and target-label meaning.

## Project File

- `logistic_regression_Project.ipynb` — Jupyter Notebook containing the data loading, preprocessing, model training, and evaluation workflow.
- `1-heart.csv` — Required input dataset (must be supplied separately).

## Disclaimer

This project is for educational purposes only. Predictions from this notebook are not medical advice, a diagnosis, or a substitute for assessment by a qualified healthcare professional.

