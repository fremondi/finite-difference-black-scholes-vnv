# Computational Mathematics: Numerical Verification & PDE Modelling

This repository contains a self-contained Jupyter notebook developed as part of the
**Computational Mathematics (CM)** coursework at **Imperial College London (2025/26)**.

The project focuses on numerical approximation, convergence analysis, and
verification and validation (V&V) principles, culminating in the numerical solution
of the Black–Scholes–Merton (BSM) partial differential equation for European options.

The notebook is fully executed, with all figures and outputs visible.

---

## Contents Overview

The notebook is structured around three main questions, reflecting a progressive
numerical workflow from foundational methods to applied PDE modelling.

### 1. Interpolation, Model Fitting & Error Metrics
- Lagrange polynomial interpolation and polynomial regression
- Good vs bad data selection and overfitting
- Extrapolation risk
- Quantitative comparison using **MSE** and **MAE**, with discussion of outlier sensitivity

This section establishes basic approximation concepts and error interpretation.

---

### 2. Finite Differences & Convergence Analysis
- Forward, central, and higher-order finite-difference schemes
- Taylor-series derivations with explicit cancellation of terms
- Truncation error analysis and expected orders of accuracy
- Log–log convergence tests with measured numerical slopes
- Discussion of asymptotic regimes, round-off error, and floating-point limitations

This section verifies the correctness of numerical derivatives and highlights
convergence as a diagnostic tool.

---

### 3. PDE Modelling, Verification & Validation (Main Focus)
- Numerical solution of the **Black–Scholes–Merton PDE** using explicit finite differences
- Clear distinction between:
  - **Code verification** (is the PDE solved correctly?)
  - **Solution verification** (is the grid/time step sufficient?)
  - **Model validation** (financial consistency and interpretation)
- Spatial convergence tests confirming second-order accuracy
- CFL-type stability analysis and failure demonstrations
- Sensitivity tests verifying financial monotonicity with respect to
  volatility, strike, interest rate, and maturity
- Comparison against the analytical Black–Scholes solution

This section demonstrates a full verification and validation workflow for a
financial PDE model.

---

## Key Skills Demonstrated
- Numerical analysis and Taylor-series error reasoning
- Convergence diagnostics and stability constraints
- Finite-difference PDE solvers
- Verification & validation (V&V) methodology
- Financial modelling consistency checks
- Clear interpretation of numerical results

---

## Notes on Generative AI Usage
Limited use of generative AI tools was made **only** in Question 3 to assist with
debugging, numerical reasoning, and exposition.  
All usage is transparently documented in `references.md` under **Generative AI Usage Log**,
in accordance with Imperial College guidelines.

Questions 1 and 2 were completed without the use of generative AI.

---

## Author
MSc student Francesco Giuseppe Remondi, Imperial College London  
(Repository cloned from original coursework submission for portfolio purposes.)
