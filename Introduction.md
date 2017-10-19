Catalyst is an algorithmic trading library for crypto-assets written in Python.
It allows trading strategies to be easily expressed and backtested against historical data (with daily and minute resolution), providing analytics and insights regarding a particular strategy's performance. Since version 0.2.dev1, Catalyst supports live-trading of crypto-assets starting with two exchanges (Bitfinex and Bittrex, with more being added over time).
Please visit [enigma.co](http://enigma.co) to learn about Catalyst, or refer to the 
[whitepaper](https://www.enigma.co/enigma_catalyst.pdf) for further technical details.

Catalyst builds on top of the well-established [Zipline](https://github.com/quantopian/zipline) project.
We did our best to minimize structural changes to the general API to maximize compatibility with existing trading algorithms, developer knowledge, and tutorials.
For now, please refer to the [Zipline API Docs](http://zipline.io) as a general reference and bring any other questions you have to our #dev channel on [Slack](https://join.slack.com/enigmacatalyst/shared_invite/MTkzMjQ0MTg1NTczLTE0OTY3MjE3MDEtZGZmMTI5YzI3ZA) (as of Sept 2017, new Slack sign ups are currently closed. Join us on [Discord](https://discord.gg/SJK32GY) where we have a #catalyst_dev channel, as well) .

Our primary contributions include the:

- Introduction of an open trading calendar that permits simulation to allow trades on weekends, holidays, and outside of normal business hours.
- Curation of OHLCV data bundle from [Poloniex's API](https://poloniex.com/support/api/), which contains daily and minute data as early as 3/2/2015.
- Support for backtesting and live trading of strategies.
- Addition of Bitcoin price (USDT_BTC) as a benchmark asset for comparing performance.
- Implementation of trading of partial shares.
The full list of features implemented over time can be found on our [ChangeLog](Version-change-log).

Interested in getting involved?
[Join us on Slack!](https://join.slack.com/enigmacatalyst/shared_invite/MTkzMjQ0MTg1NTczLTE0OTY3MjE3MDEtZGZmMTI5YzI3ZA) and look for the *#dev* channel.
