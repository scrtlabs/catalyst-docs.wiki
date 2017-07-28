Catalyst is an algorithmic trading library for crypto-assets written in Python.
It allows trading strategies to be easily expressed and backtested against historical data, providing analytics and insights regarding a particular strategy's performance.
Catalyst will be expanded to support live-trading of crypto-assets in the coming months.
Please visit [enigma.co](http://enigma.co) to learn about Catalyst, or refer to the 
[whitepaper](https://www.enigma.co/enigma_catalyst.pdf) for further technical details.

Catalyst builds on top of the well-established [Zipline](https://github.com/quantopian/zipline) project.
We did our best to minimize structural changes to the general API to maximize compatibility with existing trading algorithms, developer knowledge, and tutorials.
For now, please refer to the [Zipline API Docs](http://zipline.io) as a general reference and bring any other questions you have to our #dev channel on [Slack](https://join.slack.com/enigmacatalyst/shared_invite/MTkzMjQ0MTg1NTczLTE0OTY3MjE3MDEtZGZmMTI5YzI3ZA).

Our primary contributions include the:

- Introduction of an open trading calendar that permits simulation to allow trades on weekends, holidays, and outside of normal business hours.
- Curation of OHLCV data bundle from [Poloniex's API](https://poloniex.com/support/api/), which contains daily data as early as 2/19/2015. Currently working to provide candle stick data with 1-minute resolution.
- Support for backtesting of daily trading strategies, support for 1-minute backtesting is in development.
- Addition of Bitcoin price (USDT_BTC) as a benchmark asset for comparing performance.

Interested in getting involved?
[Join us on Slack!](https://join.slack.com/enigmacatalyst/shared_invite/MTkzMjQ0MTg1NTczLTE0OTY3MjE3MDEtZGZmMTI5YzI3ZA)
