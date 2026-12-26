# Clenow Momentum on the NIFTY 500

A backtest of the momentum strategy from Andreas Clenow's *Stocks on the Move*, applied to Indian equities from January 2015 to March 2026.

**Finding:** the strategy beats the NIFTY 500 index in this backtest, but the test has no trading costs and uses a recent list of index members. Treat the result as an upper estimate.

![Equity curve and drawdown](figures/equity_and_drawdown.png)

The chart's rupee axis is ten times too high. The backtest starts with INR 1 crore, not 10 crore.

## Strategy

- **Ranking:** 90-day exponential regression slope multiplied by R-squared.
- **Stock filter:** price above its 100-day average, with no gap above 15%.
- **Market filter:** new positions only when the index is above its 200-day average.
- **Position size:** based on 20-day average true range, risking 0.1% of capital a day per stock.
- **Trading:** weekly, on Wednesdays.

## Results

| | Strategy | NIFTY 500 |
|---|---|---|
| Annual return | 23.8% | 11.3% |
| Total return | 983.1% | 231.7% |
| Annual volatility (corrected) | 16.1% | 15.9% |
| Sharpe ratio (corrected, zero risk-free rate) | 1.47 | 0.79 |
| Maximum drawdown (weekly data) | -18.4% | -33.3% |

**Correction:** the notebook prints Sharpe ratios of 3.24 and 1.74. It annualises weekly returns with 252 periods instead of 52, which overstates Sharpe and volatility by a factor of about 2.2. The table above corrects both. Returns and drawdowns are not affected.

## Limitations

- **No trading costs, taxes or slippage.** A weekly strategy would pay a meaningful amount.
- **Survivorship bias.** The stock list is from 2024, so companies that failed or left the index earlier are missing. Of 490 tickers, 386 had usable data.
- **Same-close trading.** Signals and fills use the same closing price.

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```

Prices are downloaded from Yahoo Finance. The end date is set to today, so a new run will not match the saved results exactly.
