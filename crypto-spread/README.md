# When ETH pulls ahead of BTC, does it give back the gains?

I looked at days when ETH was unusually expensive relative to BTC compared with the previous 60 days. I wanted to see if ETH tended to fall back the next day.

**I didn't find a reliable pattern.** In the data I used to build the model, ETH leaned toward staying ahead. On 618 later days, a strategy based on that pattern lost money, even before trading fees.

I also tried a Bayesian version that bets less when the evidence is weak. It lost **7.90% after fees**, compared with **9.57%** for the plain regression. Smaller bets helped limit the loss in this test.

[See the four-cell notebook](eth_btc_spread.ipynb) for the model, the timing of trades, and the results at different fee levels.

## Run it

```bash
python -m pip install numpy pandas yfinance jupyter
jupyter notebook eth_btc_spread.ipynb
```

The notebook downloads daily prices from Yahoo Finance. The saved results are from a historical price snapshot. To use your own snapshot, put a `prices.csv` next to the notebook with dates as the index and two header rows for price field (`Open` or `Close`) and ticker (`ETH-USD` or `BTC-USD`).
