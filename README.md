# Evaluating Mean–Variance Portfolio Optimization Out-of-Sample

### A Comparative Analysis of Global Minimum Variance, Maximum Sharpe, and Equal-Weight Strategies

---

## Overview

This research investigates the empirical performance of classical mean–variance portfolio optimization under out-of-sample (OOS) evaluation.

The study compares three portfolio construction strategies:

1. **Global Minimum Variance (GMV)** — minimizes portfolio variance without targeting a specific expected return.
2. **Maximum Sharpe Ratio (MSR)** — maximizes the portfolio's excess return relative to its volatility.
3. **Equal-Weight (EW)** — allocates capital equally across all assets, serving as a naive benchmark.

The central objective is to examine whether theoretically optimized portfolios deliver superior realized performance compared with a simple diversification benchmark when evaluated on unseen market data.

Rather than relying exclusively on in-sample optimization results, this project emphasizes out-of-sample performance, estimation uncertainty, and portfolio robustness.

## Research Objectives

The research addresses the following questions:

- Does mean–variance optimization provide superior out-of-sample performance compared with equal-weight allocation?
- How sensitive are optimized portfolios to expected-return and covariance estimation?
- How does the choice of risk-free rate affect Maximum Sharpe portfolio allocation?
- How robust are portfolio performance estimates under resampling and alternative estimation assumptions?
- Do theoretically efficient portfolios remain efficient when evaluated using realized returns?

## Methodology

### 1. Portfolio Construction

The study implements three portfolio allocation frameworks:

| Strategy | Objective |
|---|---|
| GMV | Minimize portfolio variance |
| Maximum Sharpe | Maximize the Sharpe ratio |
| Equal-Weight | Allocate equally across assets |

### 2. Covariance Estimation

Portfolio risk is estimated using covariance matrix methodologies, including the Ledoit–Wolf shrinkage estimator.

Shrinkage estimation is incorporated to improve covariance estimation stability and mitigate the effects of noisy sample covariance matrices.

### 3. Constrained Optimization

The optimization framework considers portfolio weight constraints and numerical validation.

The mathematical framework follows classical Markowitz mean–variance portfolio theory.

### 4. Out-of-Sample Evaluation

Portfolio strategies are evaluated using returns outside the estimation period.

The analysis distinguishes between estimated in-sample characteristics and realized out-of-sample performance.

### 5. Robustness Analysis

Additional experiments investigate the sensitivity and stability of portfolio results through:

- Alternative estimation windows.
- Alternative risk-free rate assumptions.
- Covariance estimation sensitivity.
- Bootstrap-based performance uncertainty.
- Numerical and optimization validation.

## Performance Metrics

The evaluation framework considers:

| Metric | Purpose |
|---|---|
| CAGR | Annualized compounded growth |
| Annualized Volatility | Realized portfolio risk |
| Sharpe Ratio | Risk-adjusted performance |
| Maximum Drawdown | Largest peak-to-trough decline |
| Portfolio Weights | Capital allocation structure |
| Bootstrap Distribution | Performance uncertainty |

## Repository Structure

```text
mean-variance-portfolio-optimization/
│
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── portfolio_optimization.ipynb
│
├── src/
│
├── data/
│
├── outputs/
│   ├── figures/
│   └── tables/
│
├── tests/
│
└── docs/
    └── methodology.md
```

*The structure above describes the intended organization; individual directories should correspond to files actually included in the repository.*

## Technology Stack

- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Reproducibility

The project is developed using Python-based numerical and statistical computing tools.

To reproduce the computational environment:

```bash
git clone https://github.com/YOUR_USERNAME/mean-variance-portfolio-optimization.git

cd mean-variance-portfolio-optimization

python -m venv .venv

source .venv/bin/activate

pip install -r requirements.txt
```

Run the research notebook through Jupyter:

```bash
jupyter notebook
```

The exact execution sequence and data requirements should be documented alongside the finalized notebook.

## Research Findings

The empirical findings, comparative performance tables, robustness experiments, and bootstrap analysis are documented in the research notebook and associated outputs.

The results should be interpreted with consideration of estimation uncertainty, transaction costs, market conditions, and the limitations of historical backtesting.

## Limitations

Mean–variance optimization is sensitive to estimation errors in expected returns and covariance matrices.

Historical out-of-sample performance does not guarantee future investment performance. The results are also conditional on the selected asset universe, sample period, portfolio constraints, and evaluation methodology.

## Academic Context

This repository presents a quantitative research project focused on empirical portfolio optimization, statistical estimation, numerical optimization, and out-of-sample financial performance evaluation.

The project is intended for academic research, quantitative finance education, and methodological experimentation.

---

**Author:** YOUR NAME

**Field:** Quantitative Finance

**Institution:** Institut Teknologi Sepuluh Nopember (ITS)

**Repository:** mean-variance-portfolio-optimization

**Status:** Research Project
