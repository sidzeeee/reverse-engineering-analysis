# Reverse Engineering Analysis

Given a mystery dataset with columns `a`, `b`, `c`, the goal was to reverse-engineer the underlying mathematical relationship between the variables — without any prior knowledge of the formula.

## Problem Statement

A CSV file (`brain_teaser_assignment.csv`) contains numerical data with no labels or context. The task: discover the hidden equation that generated it purely through exploratory analysis.

## Approach

1. **Exploratory plots** — scatter plots of all variable pairs to visually identify curve shape
2. **Correlation testing** — tested linear, inverse, and square-root transformations to find the strongest correlation
3. **Transformation discovery** — identified that `c` follows an inverse relationship with `b`
4. **Curve fitting** — used `scipy.optimize.curve_fit` to fit the exact equation and recover the coefficients

## Key Finding

The data follows a hyperbolic (inverse) relationship: `c = k / b`, confirmed by near-perfect correlation between `c` and `1/b`.

## Tech Stack

- Python, pandas, NumPy
- matplotlib (visualization)
- scipy.optimize (curve fitting)

## Files

```
reverse-engineering-analysis/
├── reveng.ipynb               # Main analysis notebook
├── reveng1.ipynb              # Extended analysis
└── brain_teaser_assignment.csv
```

## Run

```bash
pip install pandas numpy matplotlib scipy jupyter
jupyter notebook reveng.ipynb
```
