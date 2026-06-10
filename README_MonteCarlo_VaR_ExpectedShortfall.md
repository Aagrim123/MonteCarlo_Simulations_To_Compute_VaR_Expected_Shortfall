# Monte Carlo Simulations for VaR and Expected Shortfall

## The Idea

Every trading desk, risk manager, and regulator asks the same fundamental question: *how bad can it get?* **Value at Risk (VaR)** is the industry-standard answer  a single number that captures the worst loss you'd expect to suffer with a given confidence level over a given time horizon.

But VaR has a well-known blind spot: it tells you *where* the tail begins, not *how bad* the tail is. **Expected Shortfall (CVaR)** fills that gap by averaging over everything beyond the VaR threshold. Together, they give a much more complete picture of downside risk.

This project computes both metrics for **Alphabet (GOOG)** stock using three progressively sophisticated methods: historical simulation, parametric (Gaussian), and Monte Carlo simulation — then applies Monte Carlo to simulate future price paths for **Apple (AAPL)**.

---

## Architecture & Framework

### Data Pipeline
- **Source:** Yahoo Finance via `yfinance`
- **Ticker:** `GOOG` for risk analysis, `AAPL` for price simulation
- **Period:** ~4 years of daily adjusted close data (roughly `4 × 252` trading days)
- **Returns:** Daily percentage change on adjusted close prices

### Returns Characterization
Before computing any risk metrics, the distribution of returns is analyzed:

| Statistic | Description |
|-----------|-------------|
| Mean (μ) | Average daily return |
| Std Dev (σ) | Daily volatility |
| Annualized Return | `(1 + μ)^252 - 1` |
| Annualized Volatility | `σ × √252` |
| Skewness | Asymmetry in the return distribution |
| Excess Kurtosis | Fat-tail thickness (vs. normal distribution) |

A **Shapiro-Wilk test** checks whether returns are normally distributed. The result here (typically a rejection of normality) is why relying on pure parametric methods can be dangerous.

---

## Three Methods for VaR & CVaR

### Method 1 — Historical Simulation
The simplest and most assumption-free approach: sort actual observed returns and read off the 5th percentile.

- **VaR(95):** The negative of the 5th percentile of historical returns
- **CVaR(95):** The average of all returns *below* the VaR threshold

No distribution is assumed. Whatever the market actually did is the model.

### Method 2 — Parametric (Gaussian)
Uses the mean and standard deviation of returns and assumes normality:

```python
pvar_95 = norm.ppf(0.05, mu, vol)
```

The `norm.ppf()` function gives the inverse cumulative distribution i.e., the return level at the 5th percentile under a normal distribution. CVaR is then the mean of all returns below this cut-off.

This method is fast and elegant, but assumes symmetry and thin tails - an assumption the Shapiro-Wilk test typically rejects on real return data.

### Method 3 — Monte Carlo Simulation
The most powerful and flexible method:

1. **Set seed** for reproducibility (`np.random.seed(2022)`)
2. **1,000 simulations**, each generating **252 trading days** of random returns drawn from `N(μ, σ²)`
3. Flatten all simulated returns into a single distribution
4. Compute **VaR(95)** as the 5th percentile of simulated returns
5. Compute **CVaR(95)** as the mean of simulated returns below VaR

Monte Carlo captures the randomness of financial markets probabilistically. With enough simulations, it approximates any return distribution — not just a normal one.

### Time-Scaled VaR
Using the square-root-of-time rule:

$$\text{VaR}_{t\text{-day}} = \text{VaR}_{1\text{-day}} \times \sqrt{t}$$

The project plots how 1-day VaR(95) scales across a full year (252 days), showing how risk accumulates over time.

---

## Price Path Simulation

The final section extends Monte Carlo from returns to **price paths** for AAPL:

- Starting price `S₀` = first adjusted close in the dataset
- Each simulation: `forecasted_values = S₀ × cumprod(1 + random_returns)`
- 100 paths plotted over 252 trading days

The fan of simulated paths gives an intuitive picture of the range of possible futures — from optimistic bull runs to significant drawdowns.

---

## Key Takeaways

1. **VaR alone is incomplete** — it sets a threshold but ignores the severity of losses beyond it. CVaR (Expected Shortfall) is the more informative risk measure and is increasingly preferred by regulators (Basel III/IV).

2. **Normality is usually a lie** — Real stock returns have fat tails and negative skew. The Shapiro-Wilk test makes this explicit. Parametric VaR systematically underestimates tail risk.

3. **Monte Carlo is the most honest** — It doesn't assume a distribution. By generating thousands of scenarios, it captures the full spectrum of outcomes, including the rare but catastrophic ones.

4. **Scaling VaR in time** — The square-root-of-time rule is a practical tool for translating daily risk metrics to weekly or monthly horizons, though it assumes i.i.d. returns (which is also an approximation).

5. **Visualizing simulated price paths** is arguably as important as the numbers — seeing the dispersion of outcomes builds genuine intuition about the uncertainty embedded in any position.

---

## Final Remarks

Risk management is ultimately the practice of taking uncertainty seriously. This project builds that practice from the ground up — starting with raw return data, stress-testing distributional assumptions, and arriving at risk metrics through three independent methods. The convergence (or divergence) of those methods is itself informative. Monte Carlo earns its place at the end not just as a computational technique, but as a philosophical stance: the future is a distribution of possibilities, not a single forecast. Building intuition around that idea is perhaps the most valuable output of this entire notebook.
