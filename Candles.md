Enhanced Methods
* [Get Candles](#get-candles)

## Get Candles
get_candles - Returns aggregated open, high, low, close, and volume information for Nomics currencies. If only currency is provided then OHLCV values are returned in USD. If both base and quote are provided, then OHLC values are returned in the quote currency and volume is returned in base currency. If exchange and market are provided, candles are provided for only that exchange. This method is a combination of  [Aggregated OHLCV Candles](https://docs.nomics.com/#operation/getCandles), [Aggregated Pair OHLCV Candles](https://docs.nomics.com/#operation/getMarketCandles), and [Exchange OHLCV Candles](https://docs.nomics.com/#operation/getExchangeCandles)

```python
# Aggregated OHLCV Candles
nomics.Candles.get_aggregated_candles(interval = '1d', currency = 'BTC')

# Aggregated Pair OHLCV Candles
nomics.Candles.get_aggregated_candles(interval = '1d', base = 'BTC', quote = 'USDT')

# Exchange OHLCV Candles
nomics.Candles.get_aggregated_candles(interval = '1d', exchange = 'binance', market = "BTCUSDT")
```