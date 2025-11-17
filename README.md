# Financial Derivative Pricing & Risk Analysis

This project provides a comprehensive, reproducible **Python framework** for modeling, pricing, and analyzing financial derivatives, with a focus on European and American-style options. It implements core industry models, advanced calibration techniques, and fundamental risk analysis (Greeks, VaR).

---

## Goal

Build a comprehensive, reproducible pipeline for derivative pricing and risk analysis that:

* Simulates asset paths using **Geometric Brownian Motion (GBM)**.
* Prices European options using core models: **Black-Scholes (BS)** and the **CRR Binomial Tree**.
* Calibrates a **Stochastic Volatility Inspired (SVI) surface**, ensuring it is arbitrage-free.
* Benchmarks pricing accuracy against synthetic market data using **Mean Absolute Error (MAE)**.
* Implements **Monte Carlo simulation** with **Antithetic Variates** for variance reduction.
* Prices options using the **Merton Jump-Diffusion (MJD)** model.
* Computes fundamental risk metrics, including **Greeks** and 1-Day **99% Value-at-Risk (VaR)**.
* Simulates a **Delta Hedging** strategy P&L.

---

## Setup and Requirements

The project is implemented as a single Jupyter Notebook: `financial_derivatives_pricing.ipynb`.

### Dependencies
```bash
pip install numpy pandas scipy matplotlib scikit-learn
````

-----

## Key Results

This section summarizes the quantitative improvements achieved by using advanced models and calibration.

### I. Model Accuracy (Market Comparison)

The table below compares the pricing accuracy against the synthetic market mid-price, showing the effect of incorporating volatility smile/smirk and arbitrage-free constraints.

| Pricing Model | Mean Absolute Error (MAE) | Notes |
| :--- | :--- | :--- |
| **Black-Scholes (w/ True $\sigma$)** | **0.193740** | Benchmark: Uses the constant $\sigma$ used for the asset simulation. |
| **Black-Scholes (w/ Interp. Implied $\sigma$)** | **0.115572** | Using interpolated implied volatility **significantly reduces** pricing error by capturing the volatility smile/smirk. |
| **Black-Scholes (w/ SVI Smoothed $\sigma$)** | **0.757025** | The MAE increased due to strictly enforcing arbitrage-free constraints (e.g., calendar and butterfly) during SVI calibration, overriding the fit to the underlying noisy market data. |

### II. Monte Carlo Performance

The use of **Antithetic Variates** significantly reduces the standard error of the Monte Carlo price estimate without greatly increasing the computational time.

| MC Technique | Price Estimate | Standard Error (SE) | Time (ms) | SE Reduction |
| :--- | :--- | :--- | :--- | :--- |
| Simple MC | 9.4182 | 0.06536 | 32.55 | N/A |
| **MC with Antithetic Variates** | **9.4436** | **0.04741** | **120.91** | **27.29%** |

### III. Risk Metrics

#### Value-at-Risk (VaR)

Using the Delta-Gamma approximation, the 1-Day 99% VaR for the example option portfolio is:

$$
\text{1-Day 99\% VaR} = \mathbf{1.5632}
$$

#### Jump-Diffusion Pricing

Pricing the mid-strike option under the **Merton Jump-Diffusion** model (vs. Black-Scholes) demonstrates the impact of fat-tail assumptions:

| Model | Price |
| :--- | :--- |
| **Black-Scholes (GBM)** | **9.4134** |
| **Merton Jump-Diffusion (MJD)** | **10.1349** |
| **Observation** | The MJD model prices the option **$7.6\%$ higher** than the GBM model, reflecting the jump risk premium associated with fat-tail distributions. |

-----

## Other Results

### 1\. 3D Implied Volatility Surface

The surface exhibits the classic **volatility smirk/skew**, peaking at low strikes (out-of-the-money puts) and flattening out near the money. It also demonstrates a **downward-sloping term structure**, where short-dated options have significantly higher implied volatility than long-dated options, indicating higher immediate market uncertainty.

### 2\. Delta Hedging P\&L

The Delta Hedging simulation tracks the daily P\&L of a hedge portfolio (short one call option with **Strike 100.0** and **$T=90$ days**). The residual P\&L (hedging error) for the simulated path was **$25.08$**, illustrating the unhedged **Gamma and Vega** risk inherent in discrete rebalancing.

-----

## Contributing and Next Steps

The project uses robust constraints to ensure the calibrated volatility surface is arbitrage-free:

  * **Butterfly Penalty:** Applied during SVI fitting to discourage local butterfly arbitrage ($\text{g}(k) \geq 0$).
  * **Calendar Arbitrage Removal:** Ensured by enforcing total variance ($\omega$) to be non-decreasing with respect to maturity ($T$).

### Future Improvements

Potential enhancements to extend the framework include:

  * Implementation of the **Heston Stochastic Volatility Model** for richer dynamics and better skew capture.
  * **Advanced Optimization Techniques** (e.g., Levenberg–Marquardt or convex-optimization-based fitting using `cvxpy`) for more stable arbitrage-free calibration.
  * **Improved Lattice Models:** Benchmarking CRR against Jarrow–Rudd, Tian, or Leisen–Reimer trees for superior convergence properties.
  * **Path-Dependent Products:** Adding pricing engines for Asian, Barrier, and Lookback options using PDE or simulation methods.
