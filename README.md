# UM- Machine Learning Notebooks

A set of Jupyter notebooks that work through core machine learning ideas with NumPy, pandas, matplotlib and scikit-learn. They cover vector math, univariate linear regression with gradient descent, logistic regression, regularized cost and gradient functions, and a small neural network.

## Notebooks

| Notebook | Topic |
|---|---|
| `Module_1_Numpy_Worksheet.ipynb` | NumPy basics: creating arrays, reshaping, element-wise arithmetic, dot products, matrix inverse, and universal functions (`sqrt`, `sum`, `max`). |
| `Module 2.ipynb` | Univariate linear regression on a small house-price dataset: the cost function, its gradient, and gradient descent, with predictions for several house sizes. |
| `Model 3.ipynb` | Logistic regression: the sigmoid function, plotting a decision boundary, and training `sklearn.linear_model.LogisticRegression`. **Requires a `utils.py` file that is not in this repository** (see below). |
| `Model 4.ipynb` | Regularized cost and gradient functions for linear and logistic regression, each checked against an expected output value. |
| `Model 5.ipynb` | A small two-layer neural network trained with forward propagation and backpropagation on a 4-sample XOR-style dataset for 5000 epochs, with an error-vs-epoch plot. |

## Setup

Requires Python 3.9 or later.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Running the notebooks

Start Jupyter from the repository folder:

```bash
jupyter notebook
```

Then open a notebook in the browser and run the cells in order (**Kernel → Restart & Run All**). Alternatively, use JupyterLab with `jupyter lab`.

To run a notebook from the command line without opening it:

```bash
jupyter nbconvert --to notebook --execute "Module 2.ipynb" --output executed.ipynb
```

## Known issues

- `Model 3.ipynb` begins with `from utils import plot_data`. The `utils.py` helper module that defines `plot_data` is not included in this repository, so the notebook stops with `ModuleNotFoundError: No module named 'utils'` until that file is added to the same folder.
- `Module_1_Numpy_Worksheet.ipynb` contains a comment noting that the worksheet's printed value of 3059 for the dot product is a typo; the correct value for that example is 3509.
