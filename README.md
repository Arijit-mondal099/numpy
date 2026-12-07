# NumPy Learning Project

A hands-on collection of Jupyter notebooks for learning NumPy fundamentals — from creating arrays and slicing them to boolean filtering, aggregations, and a small data-analysis practice project. Plots are rendered with Matplotlib.

## Project structure

```
numpy/
├── main.py                     # Minimal Python entry point
├── pyproject.toml              # Project metadata and dependencies
├── requirements.txt            # pip-compatible dependency list
├── src/
│   ├── numpy_array.ipynb       # Array basics: creation, dtypes, reshape, transpose
│   ├── array_operations.ipynb  # Indexing, slicing, sorting, masking, np.where, stacking
│   └── practices.ipynb         # Practice: restaurant sales analysis + chart
└── uv.lock                     # Locked dependency versions (uv)
```

## Requirements

- Python 3.14+
- NumPy
- Matplotlib
- ipykernel

## Setup

This project uses [uv](https://docs.astral.sh/uv/) and ships with a lock file, so syncing is the fastest way to get started:

```bash
uv sync
```

Alternatively, with `pip`:

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # macOS / Linux
pip install -r requirements.txt
```

## Usage

Run the entry point:

```bash
uv run main.py
```

Open the notebooks in VS Code (or any Jupyter-compatible editor) and select the project's `.venv` as the kernel. To run them in the browser instead:

```bash
uv add jupyterlab
uv run jupyter lab
```

## What you'll learn

| Notebook | Topics |
| --- | --- |
| `numpy_array.ipynb` | Creating arrays, NumPy vs. Python lists (speed and element-wise math), `zeros` / `ones` / `full` / `random` / `arange`, vectors, matrices, tensors, `dtype`, `reshape`, `.T`, `flatten` |
| `array_operations.ipynb` | Indexing and slicing, negative indices, 2D indexing, `np.sort` with `axis`, boolean masks, fancy indexing, `np.where`, concatenation, `vstack`, `hstack` |
| `practices.ipynb` | Analyzing a 5-restaurant sales dataset: `sum` / `min` / `max` / `average` across rows and columns, `cumsum`, and plotting results with Matplotlib |

## Quick examples

```python
import numpy as np

# Create and transform arrays
arr = np.arange(10)
matrix = arr.reshape(2, 5)
print(matrix.T)

# Filter with a boolean mask
evens = arr[arr % 2 == 0]

# Conditional selection
result = np.where(arr > 5, arr * 2, arr)

# Aggregate by axis
sales = np.array([[150, 180, 220], [120, 140, 160]])
print(sales.sum(axis=0))   # total per year
print(sales.mean(axis=1))  # average per restaurant
```

## License

No license has been specified for this project.
