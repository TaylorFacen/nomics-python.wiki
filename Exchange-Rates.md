Standard Methods
* [Get Rates](#get-rates)
* [Get History](#get-history)

## Get Rates
[get_rates](https://docs.nomics.com/#tag/Exchange-Rates) - The exchange rates endpoint returns the current exchange rates used by Nomics to convert prices from markets into USD. This contains Fiat currencies as well as a BTC and ETH quote prices.

```python
nomics.ExchangeRates.get_rates()
```

## Get History
[get_history](https://docs.nomics.com/#operation/getExchangeRatesHistory) - Exchange rates for every point in a time range. This endpoint can be used with other interval endpoints to convert values into a desired quote currency.

```
nomics.ExchangeRates.get_history(
    currency = "ETH",
    start = "2018-04-14T00:00:00Z",
    end = "2018-06-14T00:00:00Z"
)
```