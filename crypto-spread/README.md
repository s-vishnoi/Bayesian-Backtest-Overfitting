# Does a wide ETH/BTC spread tend to narrow?

I started with a simple idea: if ETH gets unusually expensive relative to BTC, does it give some of that move back? I used a 60-day z-score of the log price ratio and asked whether it predicted the next tradable day's ETH return minus BTC return.

**The data gave me little reason to trade it.** The training slope was positive, the opposite of what mean reversion predicts. A zero-centered Bayesian prior pulled it from +8.08 to +6.30 basis points per z-score unit. The approximate 95% credible interval ran from −2.89 to +15.49 bp.

| Fixed signal | Holdout return, no fees | Holdout return, 5 bp per dollar traded | Max drawdown at 5 bp |
|---|---:|---:|---:|
| OLS | −6.19% | −9.57% | −16.55% |
| Bayesian shrinkage | −4.96% | −7.90% | −13.69% |

Shrinking the slope reduced exposure and made the loss smaller. Both variants lost money before fees, and the result gives no reason to prefer the spread signal to sitting in cash.

## Read the notebook

[ETH/BTC spread study](eth_btc_spread.ipynb) goes from prices to signal, posterior, and backtest in four code cells. It uses daily BTC and ETH data from 2019 to September 2024. The fit uses trades ending before January 2023. The holdout has 618 entries. Each signal uses the close, trades at the next open, and pays for turnover on both legs. Borrow, funding, and market impact are excluded.

## Run it

```bash
python -m pip install numpy pandas yfinance jupyter
jupyter notebook eth_btc_spread.ipynb
```

The saved outputs use a supplied historical price snapshot. The notebook downloads bars from Yahoo Finance by default, so a data revision can change the results. To use a local snapshot, place `prices.csv` alongside the notebook with a date index and two column-header rows: field (`Open` or `Close`), then ticker (`ETH-USD` or `BTC-USD`).
