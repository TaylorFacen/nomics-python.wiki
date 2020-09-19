# Currencies
Standard Methods
* [Get Currencies](#get-currencies)
* [Get Metadata](#get-metadata)
* [Get Sparkline](#get-sparkline)

Enhanced Methods
* [Get Supplies Interval](#get-supplies-interval) (deprecated)

## Get Currencies
[get_currencies](https://docs.nomics.com/#operation/getCurrenciesTicker) - Price, volume, market cap, and rank for the currencies provided across 1 hour, 1 day, 7 day, 30 day, 365 day, and year to date intervals. Current prices are updated every 10 seconds.

```python
nomics.Currencies.get_currencies(ids = "BTC, "ETC")
```

## Get Metadata
[get_metadata](https://docs.nomics.com/#operation/getCurrencies) - The currencies endpoint returns all the currencies and their metadata that Nomics supports.
```python
nomics.Currencies.get_metadata()
```

## Get Sparkline
[get_sparkline](https://docs.nomics.com/#operation/getCurrenciesSparkline) - The currencies sparkline endpoint returns prices for all currencies within a customizable time interval suitable for sparkline charts.

```python
nomics.Currencies.get_sparkline(
    start = "2018-04-14T00:00:00Z"
)
```

## Get Supplies Interval
[get_supplies_interval](http://docs.nomics.com/#operation/getSuppliesInterval) - The supplies interval endpoint returns the open and close suplly information for all currencies between a customizable time interval.

```python
nomics.Currencies.get_supplies_interval(
    start = "2018-04-14T00:00:00Z"
)
```