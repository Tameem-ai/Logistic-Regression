# Logistic Regression: Breast Cancer Classification

This project uses scikit-learn's built-in Breast Cancer Wisconsin Diagnostic dataset to classify tumors as malignant or benign with logistic regression.

## Project structure

```text
.
├── notebooks/
│   └── logistic_regression.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

The dataset is loaded directly from scikit-learn, so no external data files are needed.

## Run the notebook

Python 3.9 or newer is recommended.

```bash
python -m venv .venv
```

Activate the environment, then install the dependencies and launch Jupyter:

```bash
python -m pip install -r requirements.txt
jupyter notebook notebooks/logistic_regression.ipynb
```

On Windows, activate the environment with `.venv\Scripts\activate`. On macOS or Linux, use `source .venv/bin/activate`.

Run the notebook cells from top to bottom. The notebook splits the data into stratified training and test sets, scales the features in a pipeline, trains logistic regression, and reports classification metrics and plots.

## Dataset and target

The dataset contains 569 samples and 30 numeric features computed from breast-cancer cell nuclei. The target is encoded as `0` for malignant and `1` for benign.

## Dependencies

See [`requirements.txt`](requirements.txt) for the Python packages used by the notebook.
