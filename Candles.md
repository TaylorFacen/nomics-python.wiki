Enhanced Methods
* [Get Aggregated Candles](#get-aggregated-candles)

## Get Aggregated Candles
get_aggregated_candles - Returns aggregated open, high, low, close, and volume information for Nomics currencies. If only base is provided then OHLCV values are returned in USD. If both base and quote are provided, then OHLC values are returned in the quote currency and volume is returned in base currency. This method is a combination of  [Aggregated OHLCV Candles](https://docs.nomics.com/#operation/getCandles) and [Aggregated Pair OHLCV Candles](https://docs.nomics.com/#operation/getMarketCandles)

```python
# Aggregated OHLCV Candles
nomics.Candles.get_aggregated_candles(interval = '1d', base = 'BTC')

# Aggregated Pair OHLCV Candles
nomics.Candles.get_aggregated_candles(interval = '1d', base = 'BTC', quote = 'USDT')
```