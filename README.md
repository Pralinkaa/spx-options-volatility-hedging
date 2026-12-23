# SPX Options Pricing, Volatility Surface Modelling & Dynamic Hedging

An end-to-end quantitative finance research project investigating
derivatives valuation, numerical pricing methods, implied volatility
surface calibration, static arbitrage consistency and dynamic hedging
using historical SPX options data from 2022.

## Research Objective

To investigate the trade-off between numerical accuracy, empirical
pricing performance, static arbitrage consistency and hedging
effectiveness across alternative option pricing and volatility models.

## Project Scale

| Research Metric | Value |
|---|---:|
| Original option-chain records | 2,091,610 |
| Individual call and put quotes | 4,183,220 |
| Filtered option quotes | 2,420,648 |
| Reconstructed implied volatilities | 1,120,687 |
| Daily empirical volatility surfaces | 246 |
| Calibrated SVI smiles | 4,732 |
| Held-out pricing observations | 117,301 |
| Out-of-time pricing observations | 544,041 |
| Dynamic hedging paths | 482 |

## Research Methodology

### 1. Market Data Engineering

- SQL-driven ingestion and transformation using DuckDB.
- Schema validation, missing-value diagnostics and contract checks.
- Bid-ask spread, liquidity and maturity filtering.
- Trading calendar validation.
- Historical Treasury yield integration.
- Market-implied forward and dividend yield estimation.

### 2. Derivatives Pricing

- Black-Scholes-Merton analytical valuation.
- Analytical Greeks and finite-difference verification.
- Cox-Ross-Rubinstein binomial lattice.
- Monte Carlo simulation.
- Antithetic and control variate variance reduction.
- Numerical convergence and computational efficiency analysis.

### 3. Implied Volatility

- Bisection, Brent and Newton-Raphson root-finding.
- No-arbitrage price bound checks.
- Large-scale implied volatility reconstruction.
- Comparison against vendor-reported implied volatility.

### 4. Volatility Surface Modelling

- Support-aware total variance interpolation.
- Raw SVI nonlinear least-squares calibration.
- Constrained SSVI surface calibration.
- Monotonic ATM variance estimation using isotonic regression.
- Butterfly and calendar spread arbitrage diagnostics.

### 5. Model Validation

- Held-out strike validation.
- Common-sample pricing comparisons.
- Previous-session out-of-time volatility estimation.
- Chronological fourth-quarter evaluation.
- Paired moving block bootstrap.
- Parameter and extrapolation risk diagnostics.

### 6. Dynamic Hedging

- Five-session delta hedging experiments.
- Daily hedge rebalancing.
- Financing and approximate dividend cash flows.
- Transaction cost sensitivity.
- Matched-contract pricing and hedging evaluation.
- Leave-one-cohort-out robustness analysis.

## Key Results

### Implied Volatility Surface

![SPX Volatility Surface](figures/implied_volatility_surface.png)

Implied volatility was successfully reconstructed for all
1,120,687 eligible quotes within the selected estimation sample.
Reconstructed and vendor-reported IV exhibited a correlation of 0.9938.

### Cross-Sectional Pricing

![Cross-Sectional Pricing](figures/cross_sectional_pricing.png)

| Model | IV MAE (pp) | Pricing MAE |
|---|---:|---:|
| Flat ATM IV | 5.2988 | 23.7295 |
| Linear Total Variance | 0.0232 | 0.1190 |
| Raw SVI | 0.1157 | 0.4189 |
| Constrained SSVI | 0.8686 | 4.2245 |

Linear total variance interpolation provided the strongest
cross-sectional pricing accuracy on the common validation sample.

### Static Arbitrage Consistency

![Static Arbitrage Comparison](figures/static_arbitrage_comparison.png)

| Diagnostic | Raw SVI | Constrained SSVI |
|---|---:|---:|
| Butterfly violations: calibration range | 0.80% | 0.00% |
| Butterfly violations: extended range | 28.53% | 0.00% |
| Calendar spread violations | 2.03% | 0.00% |

Constrained SSVI eliminated all detected static arbitrage
violations on the evaluated grids, at the cost of reduced
cross-sectional pricing flexibility.

### Out-of-Time Pricing

![Out-of-Time Pricing](figures/out_of_time_pricing.png)

| Model | Q4 Pricing MAE |
|---|---:|
| Lagged Linear | 2.4307 |
| Lagged SVI | 2.4650 |
| Lagged SSVI | 4.5521 |
| Lagged Flat ATM | 13.1538 |
| Constant 20% | 19.7766 |

Lagged linear interpolation reduced pricing MAE by approximately
87.7% relative to the constant-volatility benchmark in Q4 2022.

The evaluation is conditional on contemporaneous forward prices
and discount factors, while volatility information originates
from the preceding scheduled trading session.

### Dynamic Delta Hedging

![Dynamic Delta Hedging](figures/dynamic_delta_hedging.png)

| Model | Hedging RMSE | Variance Reduction |
|---|---:|---:|
| Unhedged | 34.3312 | 0.00% |
| Constant 20% | 12.2077 | 86.86% |
| Lagged Flat ATM | 11.3082 | 88.68% |
| Lagged Linear | 11.2869 | 88.72% |
| Lagged SVI | 11.2830 | 88.73% |
| Lagged SSVI | 11.2214 | 88.85% |

Constrained SSVI achieved the lowest observed hedging RMSE
across the common sample of 482 complete option paths.

It also ranked first in nine out of ten leave-one-cohort-out
robustness experiments. Differences among advanced volatility
estimators were small and remain descriptive.

### Transaction Cost Sensitivity

![Transaction Cost Sensitivity](figures/transaction_cost_sensitivity.png)

The experiment incorporates synthetic spot transaction costs
and option bid-ask execution assumptions.

## Main Research Conclusion

The model that provides the most accurate option prices
does not necessarily provide the most economically consistent
volatility surface or the lowest observed hedging risk.

The results illustrate why quantitative model selection
must incorporate multiple evaluation objectives, including
pricing accuracy, numerical stability, structural consistency
and risk management effectiveness.

## Technology Stack

- Python
- SQL
- DuckDB
- NumPy
- Pandas
- SciPy
- Scikit-learn
- Matplotlib
- Seaborn

## Data and Reproducibility

The underlying SPX historical options dataset is not redistributed
with this repository.

The research notebook requires access to the 12 monthly 2022
SPX end-of-day source files and historical US Treasury yields:
DGS1MO, DGS3MO, DGS6MO and DGS1.

Install the main Python dependencies using:

    pip install -r requirements.txt

The notebook was developed in Kaggle. Dataset paths and execution
settings may require adaptation for local environments.

## Limitations

The empirical analysis covers one year of end-of-day market data.

Additional limitations include incomplete settlement identifiers,
approximated discount rates, model-implied dividend yields,
finite-grid arbitrage diagnostics, retrospective complete-path
selection and synthetic spot hedging exposure.

The results are intended for academic and quantitative
research purposes rather than executable trading recommendations.

## References

- Black, F. and Scholes, M. (1973).
  The Pricing of Options and Corporate Liabilities.
- Merton, R. C. (1973).
  Theory of Rational Option Pricing.
- Cox, J. C., Ross, S. A. and Rubinstein, M. (1979).
  Option Pricing: A Simplified Approach.
- Glasserman, P. (2004).
  Monte Carlo Methods in Financial Engineering.
- Gatheral, J. (2006).
  The Volatility Surface: A Practitioner's Guide.
- Gatheral, J. and Jacquier, A. (2014).
  Arbitrage-free SVI volatility surfaces.

## Author

Paulina Lange

Financial Engineering student
Poznan University of Economics and Business

Research interests: quantitative finance, econometrics,
derivatives pricing, mathematical modelling and machine learning.
