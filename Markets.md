# Markets

Standard Methods
* [Get Markets](#get-markets)
* [Get Market Cap History](#get-market-cap-history)

Enhanced Methods
* [Get Exchange Markets Ticker](#get-exchange-markets-ticker)

## Get Markets
[get_markets](https://docs.nomics.com/#operation/getMarkets) - The markets endpoint returns information on the exchanges and markets that Nomics supports, in addition to the Nomics currency identifiers for the base and quote currency.

```python
# Must provide at least one `exchange`, `currency`, `base`, or `quote` filtering parameter
nomics.Markets.get_markets(exchange = 'binance')
```

## Get Market Cap History
[get_market_cap_history](https://docs.nomics.com/#operation/getMarketCapHistory) - MarketCap History is the total market cap for all cryptoassets at intervals between the requested time period.

```python
# All Arguments
nomics.Markets.get_market_cap_history(
    start = "2018-04-14T00:00:00Z",
    end = "2018-06-14T00:00:00Z"
)
```

## Get Exchange Markets Ticker
[get_exchange_markets_ticker](https://docs.nomics.com/#operation/getExchangeMarketsTicker) - The Exchange Markets Ticker provides high level information about individual markets on exchanges integrated with Nomics. It provides metadata, the type of market, aggregation information, current financial data, and financial data over preset intervals.

```python
# Must provide at least one `exchange`, `currency`, `base`, or `quote` filtering parameter
nomics.Markets. get_exchange_markets_ticker(exchange = 'binance')
```
