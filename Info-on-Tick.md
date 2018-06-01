# Ticker Tape

> *noun*  
> - a paper strip on which messages are recorded in a telegraphic tape machine
> - a device that shows stock symbols and numbers to convey information about trade


### Sample

A sample `tick` object in JSON

```json
{
  "key": "bitfinex_btc-usd",
  "datetime": "2018-06-01 13:12:22",
  "broker": "bitfinex",
  "symbol": "btc-usd",
  "bid_price": 7580,
  "bid_quantity": 45.37790865,
  "ask_price": 7580.8,
  "ask_quantity": 53.64472534
}
```

**Details**

- `key` - Identifier for the ticker source. Useful as primary key for data stores like Redis and to ensure group/order across Kafka partitions.
- `ts` - Timestamp in format `yyyy-MM-dd HH:mm:ss[.SSS]`, displays moment the ticker produced/received.
- `broker` - Identifier for market, like "bitfinex", "cexio" ...
- `symbol` - Identifier for [currency pair][currency pair x] in format `base-quote`, like `btc-usd`
- `bid_price` - Best (highest) buying price
- `bid_quantity` - Amount of assets at best buying price
- `ask_price` - Best (lowest) selling price
- `ask_quantity` - Amount of assets at best selling price

[currency pair x]: https://www.investopedia.com/terms/c/currencypair.asp