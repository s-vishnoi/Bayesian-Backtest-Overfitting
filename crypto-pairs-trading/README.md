# Crypto Pairs Trading

BTC, ETH, and LINK often move together. I wanted to know if a pair that drifts apart actually comes back together often enough to trade.

I tested all three pairs. At the start of each quarter, I used the previous year of prices to decide which pairs to trade and how to size each side. Then I ran that rule on the next quarter. I also cut the data off early and reran the backtest to see if any earlier trade decisions changed. They didn't.

**What happened:** BTC/ETH never gave me a trade. BTC/LINK never passed the initial test. ETH/LINK was the only pair I traded in the backtest. It lost about 28% after modeled trading costs, with a 29% peak-to-trough decline. I wouldn't trade this version.

[Open the Python notebook](Crypto_Pairs_Trading.ipynb) for the cointegration tests, quarter-by-quarter backtest, and check for look-ahead bias. The notebook shows the results from my historical price snapshot and can also pull daily bars from Yahoo Finance.
