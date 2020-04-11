# Markets

Standard Methods
 * [Get Markets](#get-markets)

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

