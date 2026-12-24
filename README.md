# Numerical Analysis Algorithms

Numerical analysis algorithms and methods studied in the Numerical Analysis (Cálculo Numérico) class at Universidade de Brasília (UnB) in the first semester of 2021.

## Available Algorithms

The notebooks are divided in three parts: "e1", "e2" and "e3". The division was made based on the course program, starting from the basics of numerical analysis.

You can see the list below of what is available in this repository:

### E1 Algorithms
 <ul>
  <li>Bisection method</li>
  <li>Newton's method</li>
  <li>Fixed-point iteration</li>
</ul>

### E2 Algorithms
 <ul>
  <li>Solve upper triangular system</li>
  <li>Gaussian elimination (with and without a pivot)</li>
  <li>Gauss-Jacobi method</li>
  <li>Gauss-Seidel method</li>
  <li>LU decomposition</li>
</ul>

### E3 Algorithms
 <ul>
  <li>Divided differences</li>
</ul>

## Running

Requires Python 3.

```bash
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab notebooks
```

## License
[MIT](https://choosealicense.com/licenses/mit/)

---

> **About this version:** the original project was written without AI. On December 24, 2026, the repository was revitalized with the help of AI (Claude). [See the original version](https://github.com/ciriatico/Numerical-Analysis-Algorithms/tree/v1.0.0).
>
> What the AI did:
> - Ran every notebook on Python 3.12, and added `requirements.txt` and running instructions. The notebooks did not change.
