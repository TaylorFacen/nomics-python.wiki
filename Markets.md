# Markets

Standard Methods
* [Get Markets](#get-markets)
* [Get Market Cap History](#get-market-cap-history)

## Get Markets
[get_markets](https://docs.nomics.com/#operation/getMarkets) - The markets endpoint returns information on the exchanges and markets that Nomics supports, in addition to the Nomics currency identifiers for the base and quote currency.

```python
# No Required Arguments
nomics.Markets.get_markets()

# All Arguments
nomics.Markets.get_markets(
    exchange = "binance",
    base = ["BTC", "ETH", "LTC"],
    quote = ["BNB"]
)
```

## Get Market Cap History
[get_market_cap_history](https://docs.nomics.com/#operation/getMarketCapHistory) - MarketCap History is the total market cap for all cryptoassets at intervals between the requested time period.

```python
# Required Arguments
nomics.Markets.get_market_cap_history(
    start = "2018-04-14T00:00:00Z"
)

# All Arguments
nomics.Markets.get_market_cap_history(
    start = "2018-04-14T00:00:00Z",
    end = "2018-06-14T00:00:00Z"
)
```
