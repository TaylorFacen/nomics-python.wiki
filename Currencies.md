# Currencies
* Standard Methods
  * [Get Currencies](#get-currencies)
  * [Get Metadata](#get-metadata)
  * [Get Sparkline](#get-sparkline)
  * [Get Supplies Interval](#get-supplies-interval)

## Get Currencies
[get_currencies](https://docs.nomics.com/#operation/getCurrenciesTicker) - Price, volume, market cap, and rank for all currencies across 1 hour, 1 day, 7 day, 30 day, 365 day, and year to date intervals. Current prices are updated every 10 seconds.

```python
# No Required Arguments
nomics.Currencies.get_currencies()

# All arguments
nomics.Currencies.get_currencies(
    ids = ["BTC", "ETH"],
    interval = ["1d", "ytd"],
    convert = "EUR",
    include_transparency = True
)
```

## Get Metadata
[get_metadata](https://docs.nomics.com/#operation/getCurrencies) - The currencies endpoint returns all the currencies and their metadata that Nomics supports.
```python
# No Required Arguments
nomics.Currencies.get_metadata()

# All arguments
nomics.Currencies.get_metadata(
    ids = ["BTC", "ETH"],
    attributes = ["id", "name", "logo_url"]
)
```

## Get Sparkline
[get_sparkline](https://docs.nomics.com/#operation/getCurrenciesSparkline) - The currencies sparkline endpoint returns prices for all currencies within a customizable time interval suitable for sparkline charts.

```python
# Required arguments
nomics.Currencies.get_sparkline(
    start = "2018-04-14T00:00:00Z"
)

# All arguments
nomics.Currencies.get_sparkline(
    start = "2018-04-14T00:00:00Z",
    end = "2018-06-14T00:00:00Z"
)
```

## Get Supplies Interval
[get_supplies_interval](http://docs.nomics.com/#operation/getSuppliesInterval) - The supplies interval endpoint returns the open and close suplly information for all currencies between a customizable time interval.

```python
# Required arguments
nomics.Currencies.get_supplies_interval(
    start = "2018-04-14T00:00:00Z"
)

# All arguments
nomics.Currencies.get_supplies_interval(
    start = "2018-04-14T00:00:00Z",
    end = "2018-06-14T00:00:00Z"
)
```