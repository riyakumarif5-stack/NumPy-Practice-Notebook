# NumPy-Practice-Notebook
A Google Colab notebook demonstrating core NumPy concepts — array creation, indexing, reshaping, broadcasting, boolean masking, and aggregate functions for numerical data analysis.
# 🔢 NumPy for Numerical Data Analysis

A Google Colab notebook demonstrating core **NumPy** concepts for numerical data analysis — from basic array creation through indexing, reshaping, broadcasting, and aggregate statistics. Built as a hands-on reference/practice notebook, with every cell already executed so outputs are visible directly in the notebook.

## What's Covered

| Section | Concepts |
|---|---|
| 1. Creating Arrays | 1D, 2D, and 3D array creation with `np.array()` |
| 2. Dimensions & Data Types | `ndim`, `shape`, `size`, `dtype` |
| 3. Indexing & Slicing | Single-element access, ranges, `::-1` reversal, row/column slicing across 1D–3D arrays |
| 4. Reshaping | `reshape()`, `flatten()` |
| 5. Array Generation Functions | `zeros()`, `ones()`, `arange()`, `linspace()`, `eye()`, `full()` |
| 6. Mathematical & Vectorized Operations | Element-wise `+ - * /`, `**`, `sqrt()`, `exp()`, `log()` |
| 7. Boolean Masking | Conditional filtering and conditional value replacement |
| 8. Broadcasting | Row vector, column vector, and scalar broadcasting against a matrix |
| 9. Aggregate Functions | `sum()`, `mean()`, `min()`, `max()`, `median()`, `std()`, `argmax()`, `argmin()` |
| 10. Summary | Recap of all concepts demonstrated |

## Project Structure

```
NumPy_Data_Analysis.ipynb   # main notebook (open in Colab or Jupyter)
```

## How to Run

### Option 1: Google Colab (recommended)
1. Open [Google Colab](https://colab.research.google.com).
2. Go to **File → Upload notebook** and select `NumPy_Data_Analysis.ipynb`, or open it directly from this GitHub repo via **File → Open notebook → GitHub**.
3. Run all cells — outputs are already included, but you can re-run everything (**Runtime → Run all**) to confirm it yourself.

No installation needed — NumPy comes preloaded in Colab.

### Option 2: Jupyter Notebook (locally)
```bash
jupyter notebook NumPy_Data_Analysis.ipynb
```
Requires Python 3.7+ and NumPy:
```bash
pip install numpy
```

## Author

Riya
