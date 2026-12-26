# Portfolio VaR and Expected Shortfall: Estimation and Backtesting

Which model best measures the one-day market risk of a hypothetical **$1,000,000 equal-weight portfolio of 10 US-listed stocks** (HSBC, JPM, JNJ, LLY, MSFT, AAPL, BA, UPS, XOM, CVX)?

I estimate Value at Risk (VaR) and Expected Shortfall (ES) with five methods, then test each one out-of-sample with a rolling 250-day window.

## Data
- Daily adjusted closing prices from Yahoo Finance (`yfinance`)
- 5,026 daily returns, 4 January 2007 to 24 December 2026 (includes the 2008 crisis and the 2020 crash)
- Equal weights (10% each); simple returns; only days when all 10 stocks have data

## Methods
| Method | Idea |
|---|---|
| Historical | Empirical quantile of the last 250 portfolio returns |
| Normal (parametric) | Mean and standard deviation of the last 250 returns |
| Student-t (parametric) | Fat-tailed distribution fitted to the last 250 returns |
| EWMA Normal | Normal VaR with a time-varying volatility (decay 0.94) |
| Filtered Historical Simulation (FHS) | Historical quantile of volatility-standardised returns, rescaled by today's EWMA volatility |

Monte Carlo (Normal and Student-t, 100,000 simulations) is used for current estimates only.

**Backtests:** Kupiec test (is the number of exceptions right?) and Christoffersen independence test (do exceptions cluster?). Both are read at the 5% level.

## Results

### Backtest at 99% (about 47.8 exceptions expected over 4,776 days)
| Model | Exceptions | Kupiec p | Christoffersen p |
|---|---|---|---|
| Historical | 65 | 0.018 | <0.001 |
| Normal | 118 | <0.001 | <0.001 |
| Student-t | 85 | <0.001 | <0.001 |
| EWMA Normal | 113 | <0.001 | <0.001 |
| **FHS** | **57** | **0.192** | **0.188** |

**FHS is the only model that passes both tests at 99%.** A likely reason: rolling-window models (Historical, Normal, Student-t) react slowly when volatility jumps and stay too high after it calms, while EWMA Normal reacts quickly but its Normal tails are too thin. FHS combines time-varying volatility with the empirical tail shape.
At 95%, every model, including FHS, fails the independence test, so exceptions still cluster.

![Backtest: daily losses against 99% VaR](backtest_chart.png)

### Current risk (last 250 days, 99%)
| Method | VaR | ES |
|---|---|---|
| Historical | $18,489 | $23,943 |
| Normal | $18,596 | $21,403 |
| Student-t | $20,568 | $26,282 |
| Monte Carlo Normal | $18,660 | $21,271 |
| Monte Carlo Student-t | $20,446 | $26,049 |

The Normal model gives a lower ES than the fat-tailed models, because it understates the size of losses beyond VaR.

### Risk decomposition (last 250 days, 99%)
BA, LLY and HSBC contribute most to Normal VaR. LLY, MSFT and JPM contribute most to historical ES, but that estimate rests on only 3 tail days.

![Share of 99% portfolio risk](risk_share_chart.png)

## Limitations
- The stocks were chosen with hindsight (survivorship and selection bias).
- Weights are assumed to be rebalanced to equal every day.
- ES is estimated but not backtested.
- Component ES uses very few tail observations (3 days).
- The EWMA volatility has a short warm-up period at the start of the sample.
- Results come from data pulled up to 24 December 2026; rerunning later will change the numbers slightly.

## Possible extensions
- Backtest ES (for example with the Acerbi-Szekely test)
- Basel traffic-light classification of the exception counts
- Compare model performance in stress periods only (2008, 2020)
- Add a GARCH volatility model to the FHS

## Run it
```bash
pip install -r requirements.txt
jupyter notebook portfolio_var_backtesting.ipynb
```
No API key is needed.

## Files
- `portfolio_var_backtesting.ipynb`: full analysis (data, estimation, backtesting, decomposition)
- `backtest_chart.png`, `risk_share_chart.png`: charts used above
