**Version 0.2.dev5** (2017-10-03)
* Fixes bug in data.history function that was formatting 'volume' data as integers, now they are returned as floats with up to 9 decimals of precision. Data bundles redone.

**Version 0.2.dev4** (2017-09-20)
* Fixes bug in the pricing resolution of 1-minute data, now set to 8 decimal places. Pricing resolution of daily data remains set to 9 decimal places.
* The current data bundle takes 340MB compressed for download, and 460MB uncompressed on disk for Catalyst to use.

**Version 0.2.dev3** (2017-09-20)
* 1-minute resolution OHLCV data bundle for backtesting from Poloniex exchange
* Implementation of trading of fractional crypto assets (i.e. 0.01 BTC)
* Minimum trade size of a coin can be configured on a per-coin basis, defaults to 0.00000001 in backtesting (most exchanges set the minimum trade to larger amounts, which will impact live trading)
* Increased pricing resolution from 3 to 9 decimal places
* The current data bundle takes 40MB compressed for download, and 99MB uncompressed on disk for Catalyst to use.

**Version 0.2.dev2** (2017-09-07)
* Fix path issue

**Version 0.2.dev1** (2017-09-03)
* Implementation of live trading:
* * Comprehensive trading functionality against exchanges Bitfinex and Bittrex.
* * Support for all trading pairs available on each exchange.
* * Multiple algorithms can trade simultaneously against a single exchange using the same account.
* * Each algorithm has a persisted state (i.e. algorithm can be stopped and restarted preserving the state without data loss) that tracks all open orders, executed transactions and portfolio positions.
Minute by minute portfolio performance metrics.
* * Daily summary performance statistics compatible with pyfolio, a Python library for performance and risk analysis of financial portfolios

**Version 0.1.dev9** (2017-08-28)
* Retrieval of crypto benchmark from bundle, instead of hitting Poloniex exchange directly
* Change of bundle storage provider from Dropbox to AWS
* Fix issue with 1/1000 scaling issue of prices in bundle

**Version 0.1.dev8** (2017-08-18)
* Fix [issue #27](https://github.com/enigmampc/catalyst/issues/27) in the creation of bundles

**Version 0.1.dev7**
* Fix issues [#16](https://github.com/enigmampc/catalyst/issues/16), [#24](https://github.com/enigmampc/catalyst/issues/24)
* Generic data bundles
* CLI UI improvements

**Version 0.1.dev6** (2017-07-13)
* Initial public release
