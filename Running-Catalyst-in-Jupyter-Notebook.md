(Feel free to check out the actual Notebook file [here](https://github.com/enigmampc/catalyst-docs/blob/master/docs/running_catalyst_in_jupyter_notebook.ipynb))

The [Jupyter Notebook](https://jupyter.org/) is a very powerful browser-based interface to a Python interpreter. As it is already the de-facto interface for most quantitative researchers, `catalyst` provides an easy way to run your algorithm inside the Notebook without requiring you to use the CLI.

To use it you have to write your algorithm in a cell and let `catalyst` know that it is supposed to run this algorithm. This is done via the `%%catalyst` IPython magic command that is available after you import `catalyst` from within the Notebook. This magic takes the same arguments as the command line interface. Thus to run the algorithm just supply the same parameters as the CLI but without the -f and -o arguments. We just have to execute the following cell after importing `catalyst` to register the magic.


```python
# Register the catalyst magic
%load_ext catalyst
```


```python
# Setup matplotlib to display graphs inline in this Notebook
%matplotlib inline
```

Note below that we do not have to specify an input file (-f) since the magic will use the contents of the cell and look for your algorithm functions.


```python
%%catalyst --start 2015-3-2 --end 2017-6-28 --capital-base 100000

from catalyst.finance.slippage import VolumeShareSlippage

from catalyst.api import (
    order_target_value,
    symbol,
    record,
    cancel_order,
    get_open_orders,
)

def initialize(context):
    context.ASSET_NAME = 'USDT_BTC'
    context.TARGET_HODL_RATIO = 0.8
    context.RESERVE_RATIO = 1.0 - context.TARGET_HODL_RATIO

    # For all trading pairs in the poloniex bundle, the default denomination
    # currently supported by Catalyst is 1/1000th of a full coin. Use this
    # constant to scale the price of up to that of a full coin if desired.
    context.TICK_SIZE = 1000.0

    context.is_buying = True
    context.asset = symbol(context.ASSET_NAME)

    context.i = 0

def handle_data(context, data):
    context.i += 1

    starting_cash = context.portfolio.starting_cash
    target_hodl_value = context.TARGET_HODL_RATIO * starting_cash
    reserve_value = context.RESERVE_RATIO * starting_cash

    # Cancel any outstanding orders
    orders = get_open_orders(context.asset) or []
    for order in orders:
        cancel_order(order)
    
    # Stop buying after passing the reserve threshold
    cash = context.portfolio.cash
    if cash <= reserve_value:
        context.is_buying = False

    # Retrieve current asset price from pricing data
    price = data[context.asset].price

    # Check if still buying and could (approximately) afford another purchase
    if context.is_buying and cash > price:
        # Place order to make position in asset equal to target_hodl_value
        order_target_value(
            context.asset,
            target_hodl_value,
            limit_price=price*1.1,
            stop_price=price*0.9,
        )

    record(
        price=price,
        volume=data[context.asset].volume,
        cash=cash,
        starting_cash=context.portfolio.starting_cash,
        leverage=context.account.leverage,
    )

def analyze(context=None, results=None):
    import matplotlib.pyplot as plt

    # Plot the portfolio and asset data.
    ax1 = plt.subplot(611)
    results[['portfolio_value']].plot(ax=ax1)
    ax1.set_ylabel('Portfolio Value (USD)')

    ax2 = plt.subplot(612, sharex=ax1)
    ax2.set_ylabel('{asset} (USD)'.format(asset=context.ASSET_NAME))
    (context.TICK_SIZE * results[['price']]).plot(ax=ax2)

    trans = results.ix[[t != [] for t in results.transactions]]
    buys = trans.ix[
        [t[0]['amount'] > 0 for t in trans.transactions]
    ]
    ax2.plot(
        buys.index,
        context.TICK_SIZE * results.price[buys.index],
        '^',
        markersize=10,
        color='g',
    )

    ax3 = plt.subplot(613, sharex=ax1)
    results[['leverage', 'alpha', 'beta']].plot(ax=ax3)
    ax3.set_ylabel('Leverage ')

    ax4 = plt.subplot(614, sharex=ax1)
    results[['starting_cash', 'cash']].plot(ax=ax4)
    ax4.set_ylabel('Cash (USD)')

    results[[
        'treasury',
        'algorithm',
        'benchmark',
    ]] = results[[
        'treasury_period_return',
        'algorithm_period_return',
        'benchmark_period_return',
    ]]

    ax5 = plt.subplot(615, sharex=ax1)
    results[[
        'treasury',
        'algorithm',
        'benchmark',
    ]].plot(ax=ax5)
    ax5.set_ylabel('Percent Change')

    ax6 = plt.subplot(616, sharex=ax1)
    results[['volume']].plot(ax=ax6)
    ax6.set_ylabel('Volume (mCoins/5min)')

    plt.legend(loc=3)

    # Show the plot.
    plt.gcf().set_size_inches(18, 8)
    plt.show()
```

    [2017-08-11 07:19:46.411748] INFO: Loader: Loading benchmark data for 'USDT_BTC' from 1989-12-31 00:00:00+00:00 to 2017-08-09 00:00:00+00:00
    [2017-08-11 07:19:46.418983] INFO: Loader: Loading data for /Users/<snipped>/.catalyst/data/USDT_BTC_benchmark.csv failed with error [Unknown string format].
    [2017-08-11 07:19:46.419740] INFO: Loader: Cache at /Users/<snipped>/.catalyst/data/USDT_BTC_benchmark.csv does not have data from 1990-01-01 00:00:00+00:00 to 2017-08-09 00:00:00+00:00.
    
    [2017-08-11 07:19:46.420770] INFO: Loader: Downloading benchmark data for 'USDT_BTC' from 1989-12-31 00:00:00+00:00 to 2017-08-09 00:00:00+00:00
    [2017-08-11 07:19:50.060244] WARNING: Loader: Still don't have expected data after redownload!
    [2017-08-11 07:19:50.097334] WARNING: Loader: Refusing to download new treasury data because a download succeeded at 2017-08-11 06:56:49+00:00.
    [2017-08-11 07:19:54.618399] INFO: Performance: Simulated 851 trading days out of 851.
    [2017-08-11 07:19:54.619301] INFO: Performance: first open: 2015-03-01 00:00:00+00:00
    [2017-08-11 07:19:54.620430] INFO: Performance: last close: 2017-06-28 23:59:00+00:00



![png](https://i.imgur.com/DS5w47q.png)




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>algo_volatility</th>
      <th>algorithm_period_return</th>
      <th>alpha</th>
      <th>benchmark_period_return</th>
      <th>benchmark_volatility</th>
      <th>beta</th>
      <th>capital_used</th>
      <th>cash</th>
      <th>ending_cash</th>
      <th>ending_exposure</th>
      <th>...</th>
      <th>starting_cash</th>
      <th>starting_exposure</th>
      <th>starting_value</th>
      <th>trading_days</th>
      <th>transactions</th>
      <th>treasury_period_return</th>
      <th>volume</th>
      <th>treasury</th>
      <th>algorithm</th>
      <th>benchmark</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2015-03-01 23:59:00+00:00</th>
      <td>NaN</td>
      <td>0.000000</td>
      <td>NaN</td>
      <td>0.045833</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>0.000000</td>
      <td>100000.000000</td>
      <td>100000.000000</td>
      <td>0.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>0.000</td>
      <td>0.000</td>
      <td>1</td>
      <td>[]</td>
      <td>0.0200</td>
      <td>317</td>
      <td>0.0200</td>
      <td>0.000000</td>
      <td>0.045833</td>
    </tr>
    <tr>
      <th>2015-03-02 23:59:00+00:00</th>
      <td>0.000278</td>
      <td>-0.000025</td>
      <td>0.011045</td>
      <td>0.120833</td>
      <td>0.290503</td>
      <td>-0.000956</td>
      <td>-85544.474955</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>85542.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>0.000</td>
      <td>0.000</td>
      <td>2</td>
      <td>[{u'commission': None, u'amount': 318, u'sid':...</td>
      <td>0.0208</td>
      <td>98063</td>
      <td>0.0208</td>
      <td>-0.000025</td>
      <td>0.120833</td>
    </tr>
    <tr>
      <th>2015-03-03 23:59:00+00:00</th>
      <td>0.051796</td>
      <td>-0.005688</td>
      <td>-1.197544</td>
      <td>0.113416</td>
      <td>0.633538</td>
      <td>0.077239</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>84975.642</td>
      <td>...</td>
      <td>100000.0</td>
      <td>85542.000</td>
      <td>85542.000</td>
      <td>3</td>
      <td>[]</td>
      <td>0.0212</td>
      <td>442983</td>
      <td>0.0212</td>
      <td>-0.005688</td>
      <td>0.113416</td>
    </tr>
    <tr>
      <th>2015-03-04 23:59:00+00:00</th>
      <td>0.342118</td>
      <td>0.034955</td>
      <td>0.401861</td>
      <td>0.166666</td>
      <td>0.524400</td>
      <td>0.181468</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>89040.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>84975.642</td>
      <td>84975.642</td>
      <td>4</td>
      <td>[]</td>
      <td>0.0212</td>
      <td>245889</td>
      <td>0.0212</td>
      <td>0.034955</td>
      <td>0.166666</td>
    </tr>
    <tr>
      <th>2015-03-05 23:59:00+00:00</th>
      <td>0.637226</td>
      <td>-0.038185</td>
      <td>-3.914003</td>
      <td>0.070834</td>
      <td>0.976896</td>
      <td>0.550520</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>81726.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>89040.000</td>
      <td>89040.000</td>
      <td>5</td>
      <td>[]</td>
      <td>0.0211</td>
      <td>117440</td>
      <td>0.0211</td>
      <td>-0.038185</td>
      <td>0.070834</td>
    </tr>
    <tr>
      <th>2015-03-06 23:59:00+00:00</th>
      <td>0.580521</td>
      <td>-0.028645</td>
      <td>-3.100822</td>
      <td>0.083333</td>
      <td>0.874082</td>
      <td>0.546703</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>82680.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>81726.000</td>
      <td>81726.000</td>
      <td>6</td>
      <td>[]</td>
      <td>0.0224</td>
      <td>84197</td>
      <td>0.0224</td>
      <td>-0.028645</td>
      <td>0.083333</td>
    </tr>
    <tr>
      <th>2015-03-07 23:59:00+00:00</th>
      <td>0.530557</td>
      <td>-0.028645</td>
      <td>-2.625704</td>
      <td>0.083333</td>
      <td>0.802793</td>
      <td>0.536589</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>82680.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>82680.000</td>
      <td>82680.000</td>
      <td>7</td>
      <td>[]</td>
      <td>0.0224</td>
      <td>181</td>
      <td>0.0224</td>
      <td>-0.028645</td>
      <td>0.083333</td>
    </tr>
    <tr>
      <th>2015-03-08 23:59:00+00:00</th>
      <td>0.491628</td>
      <td>-0.028645</td>
      <td>-2.276841</td>
      <td>0.083333</td>
      <td>0.746605</td>
      <td>0.529163</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>82680.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>82680.000</td>
      <td>82680.000</td>
      <td>8</td>
      <td>[]</td>
      <td>0.0224</td>
      <td>30900</td>
      <td>0.0224</td>
      <td>-0.028645</td>
      <td>0.083333</td>
    </tr>
    <tr>
      <th>2015-03-09 23:59:00+00:00</th>
      <td>0.467885</td>
      <td>-0.015925</td>
      <td>-1.895269</td>
      <td>0.100000</td>
      <td>0.698764</td>
      <td>0.532652</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>83952.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>82680.000</td>
      <td>82680.000</td>
      <td>9</td>
      <td>[]</td>
      <td>0.0220</td>
      <td>128367</td>
      <td>0.0220</td>
      <td>-0.015925</td>
      <td>0.100000</td>
    </tr>
    <tr>
      <th>2015-03-10 23:59:00+00:00</th>
      <td>0.626552</td>
      <td>0.069935</td>
      <td>-1.625285</td>
      <td>0.212500</td>
      <td>0.800983</td>
      <td>0.676289</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>92538.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>83952.000</td>
      <td>83952.000</td>
      <td>10</td>
      <td>[]</td>
      <td>0.0214</td>
      <td>54961</td>
      <td>0.0214</td>
      <td>0.069935</td>
      <td>0.212500</td>
    </tr>
    <tr>
      <th>2015-03-11 23:59:00+00:00</th>
      <td>0.644515</td>
      <td>0.022235</td>
      <td>-1.727710</td>
      <td>0.150000</td>
      <td>0.834650</td>
      <td>0.684052</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>87768.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>92538.000</td>
      <td>92538.000</td>
      <td>11</td>
      <td>[]</td>
      <td>0.0211</td>
      <td>42511</td>
      <td>0.0211</td>
      <td>0.022235</td>
      <td>0.150000</td>
    </tr>
    <tr>
      <th>2015-03-12 23:59:00+00:00</th>
      <td>0.614650</td>
      <td>0.022235</td>
      <td>-1.573455</td>
      <td>0.150000</td>
      <td>0.798403</td>
      <td>0.680882</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>87768.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>87768.000</td>
      <td>87768.000</td>
      <td>12</td>
      <td>[]</td>
      <td>0.0210</td>
      <td>2909</td>
      <td>0.0210</td>
      <td>0.022235</td>
      <td>0.150000</td>
    </tr>
    <tr>
      <th>2015-03-13 23:59:00+00:00</th>
      <td>0.588942</td>
      <td>0.019405</td>
      <td>-1.454733</td>
      <td>0.146291</td>
      <td>0.767688</td>
      <td>0.677881</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>87484.980</td>
      <td>...</td>
      <td>100000.0</td>
      <td>87768.000</td>
      <td>87768.000</td>
      <td>13</td>
      <td>[]</td>
      <td>0.0213</td>
      <td>57613</td>
      <td>0.0213</td>
      <td>0.019405</td>
      <td>0.146291</td>
    </tr>
    <tr>
      <th>2015-03-14 23:59:00+00:00</th>
      <td>0.565911</td>
      <td>0.019373</td>
      <td>-1.344915</td>
      <td>0.146250</td>
      <td>0.739230</td>
      <td>0.675665</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>87481.800</td>
      <td>...</td>
      <td>100000.0</td>
      <td>87484.980</td>
      <td>87484.980</td>
      <td>14</td>
      <td>[]</td>
      <td>0.0213</td>
      <td>48310</td>
      <td>0.0213</td>
      <td>0.019373</td>
      <td>0.146250</td>
    </tr>
    <tr>
      <th>2015-03-15 23:59:00+00:00</th>
      <td>0.551394</td>
      <td>0.041659</td>
      <td>-1.191436</td>
      <td>0.175450</td>
      <td>0.714876</td>
      <td>0.680484</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>89710.344</td>
      <td>...</td>
      <td>100000.0</td>
      <td>87481.800</td>
      <td>87481.800</td>
      <td>15</td>
      <td>[]</td>
      <td>0.0213</td>
      <td>29454</td>
      <td>0.0213</td>
      <td>0.041659</td>
      <td>0.175450</td>
    </tr>
    <tr>
      <th>2015-03-16 23:59:00+00:00</th>
      <td>0.541846</td>
      <td>0.019055</td>
      <td>-1.188212</td>
      <td>0.145833</td>
      <td>0.706049</td>
      <td>0.680281</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>87450.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>89710.344</td>
      <td>89710.344</td>
      <td>16</td>
      <td>[]</td>
      <td>0.0210</td>
      <td>25564</td>
      <td>0.0210</td>
      <td>0.019055</td>
      <td>0.145833</td>
    </tr>
    <tr>
      <th>2015-03-17 23:59:00+00:00</th>
      <td>0.524682</td>
      <td>0.019055</td>
      <td>-1.115149</td>
      <td>0.145833</td>
      <td>0.684599</td>
      <td>0.678870</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>87450.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>87450.000</td>
      <td>87450.000</td>
      <td>17</td>
      <td>[]</td>
      <td>0.0206</td>
      <td>9</td>
      <td>0.0206</td>
      <td>0.019055</td>
      <td>0.145833</td>
    </tr>
    <tr>
      <th>2015-03-18 23:59:00+00:00</th>
      <td>0.532621</td>
      <td>-0.021999</td>
      <td>-1.180440</td>
      <td>0.092041</td>
      <td>0.696261</td>
      <td>0.685307</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>83344.620</td>
      <td>...</td>
      <td>100000.0</td>
      <td>87450.000</td>
      <td>87450.000</td>
      <td>18</td>
      <td>[]</td>
      <td>0.0193</td>
      <td>164911</td>
      <td>0.0193</td>
      <td>-0.021999</td>
      <td>0.092041</td>
    </tr>
    <tr>
      <th>2015-03-19 23:59:00+00:00</th>
      <td>0.518811</td>
      <td>-0.013234</td>
      <td>-1.096387</td>
      <td>0.103526</td>
      <td>0.676861</td>
      <td>0.686186</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>84221.028</td>
      <td>...</td>
      <td>100000.0</td>
      <td>83344.620</td>
      <td>83344.620</td>
      <td>19</td>
      <td>[]</td>
      <td>0.0198</td>
      <td>713904</td>
      <td>0.0198</td>
      <td>-0.013234</td>
      <td>0.103526</td>
    </tr>
    <tr>
      <th>2015-03-20 23:59:00+00:00</th>
      <td>0.505168</td>
      <td>-0.017324</td>
      <td>-1.050273</td>
      <td>0.098170</td>
      <td>0.659945</td>
      <td>0.685070</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>83812.080</td>
      <td>...</td>
      <td>100000.0</td>
      <td>84221.028</td>
      <td>84221.028</td>
      <td>20</td>
      <td>[]</td>
      <td>0.0193</td>
      <td>132725</td>
      <td>0.0193</td>
      <td>-0.017324</td>
      <td>0.098170</td>
    </tr>
    <tr>
      <th>2015-03-21 23:59:00+00:00</th>
      <td>0.492384</td>
      <td>-0.018494</td>
      <td>-1.002051</td>
      <td>0.096637</td>
      <td>0.643679</td>
      <td>0.684283</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>83695.056</td>
      <td>...</td>
      <td>100000.0</td>
      <td>83812.080</td>
      <td>83812.080</td>
      <td>21</td>
      <td>[]</td>
      <td>0.0193</td>
      <td>201155</td>
      <td>0.0193</td>
      <td>-0.018494</td>
      <td>0.096637</td>
    </tr>
    <tr>
      <th>2015-03-22 23:59:00+00:00</th>
      <td>0.482998</td>
      <td>-0.004744</td>
      <td>-0.927947</td>
      <td>0.114653</td>
      <td>0.629319</td>
      <td>0.686478</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>85070.088</td>
      <td>...</td>
      <td>100000.0</td>
      <td>83695.056</td>
      <td>83695.056</td>
      <td>22</td>
      <td>[]</td>
      <td>0.0193</td>
      <td>64378</td>
      <td>0.0193</td>
      <td>-0.004744</td>
      <td>0.114653</td>
    </tr>
    <tr>
      <th>2015-03-23 23:59:00+00:00</th>
      <td>0.477523</td>
      <td>-0.026505</td>
      <td>-0.935352</td>
      <td>0.086139</td>
      <td>0.623502</td>
      <td>0.687025</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>82894.014</td>
      <td>...</td>
      <td>100000.0</td>
      <td>85070.088</td>
      <td>85070.088</td>
      <td>23</td>
      <td>[]</td>
      <td>0.0192</td>
      <td>61850</td>
      <td>0.0192</td>
      <td>-0.026505</td>
      <td>0.086139</td>
    </tr>
    <tr>
      <th>2015-03-24 23:59:00+00:00</th>
      <td>0.504086</td>
      <td>-0.084215</td>
      <td>-1.021023</td>
      <td>0.010523</td>
      <td>0.655188</td>
      <td>0.701025</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>77122.950</td>
      <td>...</td>
      <td>100000.0</td>
      <td>82894.014</td>
      <td>82894.014</td>
      <td>24</td>
      <td>[]</td>
      <td>0.0188</td>
      <td>490180</td>
      <td>0.0188</td>
      <td>-0.084215</td>
      <td>0.010523</td>
    </tr>
    <tr>
      <th>2015-03-25 23:59:00+00:00</th>
      <td>0.497690</td>
      <td>-0.068474</td>
      <td>-0.952786</td>
      <td>0.031148</td>
      <td>0.644272</td>
      <td>0.704251</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>78697.050</td>
      <td>...</td>
      <td>100000.0</td>
      <td>77122.950</td>
      <td>77122.950</td>
      <td>25</td>
      <td>[]</td>
      <td>0.0193</td>
      <td>90862</td>
      <td>0.0193</td>
      <td>-0.068474</td>
      <td>0.031148</td>
    </tr>
    <tr>
      <th>2015-03-26 23:59:00+00:00</th>
      <td>0.489730</td>
      <td>-0.084215</td>
      <td>-0.943240</td>
      <td>0.010523</td>
      <td>0.634965</td>
      <td>0.703738</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>77122.950</td>
      <td>...</td>
      <td>100000.0</td>
      <td>78697.050</td>
      <td>78697.050</td>
      <td>26</td>
      <td>[]</td>
      <td>0.0201</td>
      <td>2299</td>
      <td>0.0201</td>
      <td>-0.084215</td>
      <td>0.010523</td>
    </tr>
    <tr>
      <th>2015-03-27 23:59:00+00:00</th>
      <td>0.495916</td>
      <td>-0.049785</td>
      <td>-0.857592</td>
      <td>0.055636</td>
      <td>0.636644</td>
      <td>0.713671</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>80565.936</td>
      <td>...</td>
      <td>100000.0</td>
      <td>77122.950</td>
      <td>77122.950</td>
      <td>27</td>
      <td>[]</td>
      <td>0.0195</td>
      <td>663</td>
      <td>0.0195</td>
      <td>-0.049785</td>
      <td>0.055636</td>
    </tr>
    <tr>
      <th>2015-03-28 23:59:00+00:00</th>
      <td>0.488469</td>
      <td>-0.064490</td>
      <td>-0.848769</td>
      <td>0.036368</td>
      <td>0.627920</td>
      <td>0.713212</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>79095.504</td>
      <td>...</td>
      <td>100000.0</td>
      <td>80565.936</td>
      <td>80565.936</td>
      <td>28</td>
      <td>[]</td>
      <td>0.0195</td>
      <td>7061</td>
      <td>0.0195</td>
      <td>-0.064490</td>
      <td>0.036368</td>
    </tr>
    <tr>
      <th>2015-03-29 23:59:00+00:00</th>
      <td>0.479671</td>
      <td>-0.066903</td>
      <td>-0.822844</td>
      <td>0.033205</td>
      <td>0.616787</td>
      <td>0.712868</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>78854.142</td>
      <td>...</td>
      <td>100000.0</td>
      <td>79095.504</td>
      <td>79095.504</td>
      <td>29</td>
      <td>[]</td>
      <td>0.0195</td>
      <td>8526</td>
      <td>0.0195</td>
      <td>-0.066903</td>
      <td>0.033205</td>
    </tr>
    <tr>
      <th>2015-03-30 23:59:00+00:00</th>
      <td>0.476306</td>
      <td>-0.046605</td>
      <td>-0.769239</td>
      <td>0.059803</td>
      <td>0.610002</td>
      <td>0.716464</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>80883.936</td>
      <td>...</td>
      <td>100000.0</td>
      <td>78854.142</td>
      <td>78854.142</td>
      <td>30</td>
      <td>[]</td>
      <td>0.0196</td>
      <td>29654</td>
      <td>0.0196</td>
      <td>-0.046605</td>
      <td>0.059803</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>2017-05-30 23:59:00+00:00</th>
      <td>0.495432</td>
      <td>5.949752</td>
      <td>-0.016611</td>
      <td>7.916664</td>
      <td>0.554369</td>
      <td>0.888883</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>680519.682</td>
      <td>...</td>
      <td>100000.0</td>
      <td>701826.000</td>
      <td>701826.000</td>
      <td>822</td>
      <td>[]</td>
      <td>0.0221</td>
      <td>40157964723</td>
      <td>0.0221</td>
      <td>5.949752</td>
      <td>7.916664</td>
    </tr>
    <tr>
      <th>2017-05-31 23:59:00+00:00</th>
      <td>0.495243</td>
      <td>6.102328</td>
      <td>-0.017086</td>
      <td>8.154164</td>
      <td>0.554182</td>
      <td>0.888844</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>695777.322</td>
      <td>...</td>
      <td>100000.0</td>
      <td>680519.682</td>
      <td>680519.682</td>
      <td>823</td>
      <td>[]</td>
      <td>0.0221</td>
      <td>31098652109</td>
      <td>0.0221</td>
      <td>6.102328</td>
      <td>8.154164</td>
    </tr>
    <tr>
      <th>2017-06-01 23:59:00+00:00</th>
      <td>0.495836</td>
      <td>6.504967</td>
      <td>-0.014668</td>
      <td>8.644144</td>
      <td>0.554541</td>
      <td>0.889303</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>736041.210</td>
      <td>...</td>
      <td>100000.0</td>
      <td>695777.322</td>
      <td>695777.322</td>
      <td>824</td>
      <td>[]</td>
      <td>0.0221</td>
      <td>40944880757</td>
      <td>0.0221</td>
      <td>6.504967</td>
      <td>8.644144</td>
    </tr>
    <tr>
      <th>2017-06-02 23:59:00+00:00</th>
      <td>0.495948</td>
      <td>6.801995</td>
      <td>-0.013641</td>
      <td>9.033331</td>
      <td>0.554581</td>
      <td>0.889440</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>765744.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>736041.210</td>
      <td>736041.210</td>
      <td>825</td>
      <td>[]</td>
      <td>0.0215</td>
      <td>22364557424</td>
      <td>0.0215</td>
      <td>6.801995</td>
      <td>9.033331</td>
    </tr>
    <tr>
      <th>2017-06-03 23:59:00+00:00</th>
      <td>0.495729</td>
      <td>6.952409</td>
      <td>-0.013100</td>
      <td>9.230418</td>
      <td>0.554317</td>
      <td>0.889470</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>780785.400</td>
      <td>...</td>
      <td>100000.0</td>
      <td>765744.000</td>
      <td>765744.000</td>
      <td>826</td>
      <td>[]</td>
      <td>0.0215</td>
      <td>23687278961</td>
      <td>0.0215</td>
      <td>6.952409</td>
      <td>9.230418</td>
    </tr>
    <tr>
      <th>2017-06-04 23:59:00+00:00</th>
      <td>0.495450</td>
      <td>7.042244</td>
      <td>-0.012768</td>
      <td>9.348122</td>
      <td>0.553999</td>
      <td>0.889479</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>789768.900</td>
      <td>...</td>
      <td>100000.0</td>
      <td>780785.400</td>
      <td>780785.400</td>
      <td>827</td>
      <td>[]</td>
      <td>0.0215</td>
      <td>21332021248</td>
      <td>0.0215</td>
      <td>7.042244</td>
      <td>9.348122</td>
    </tr>
    <tr>
      <th>2017-06-05 23:59:00+00:00</th>
      <td>0.496148</td>
      <td>7.524987</td>
      <td>-0.011320</td>
      <td>9.980649</td>
      <td>0.554578</td>
      <td>0.889805</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>838043.208</td>
      <td>...</td>
      <td>100000.0</td>
      <td>789768.900</td>
      <td>789768.900</td>
      <td>828</td>
      <td>[]</td>
      <td>0.0218</td>
      <td>22372229837</td>
      <td>0.0218</td>
      <td>7.524987</td>
      <td>9.980649</td>
    </tr>
    <tr>
      <th>2017-06-06 23:59:00+00:00</th>
      <td>0.497592</td>
      <td>8.194835</td>
      <td>-0.009554</td>
      <td>10.858330</td>
      <td>0.555841</td>
      <td>0.890368</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>905028.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>838043.208</td>
      <td>838043.208</td>
      <td>829</td>
      <td>[]</td>
      <td>0.0214</td>
      <td>81923184446</td>
      <td>0.0214</td>
      <td>8.194835</td>
      <td>10.858330</td>
    </tr>
    <tr>
      <th>2017-06-07 23:59:00+00:00</th>
      <td>0.498895</td>
      <td>7.557258</td>
      <td>-0.011975</td>
      <td>10.022932</td>
      <td>0.557003</td>
      <td>0.890845</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>841270.272</td>
      <td>...</td>
      <td>100000.0</td>
      <td>905028.000</td>
      <td>905028.000</td>
      <td>830</td>
      <td>[]</td>
      <td>0.0218</td>
      <td>49070430356</td>
      <td>0.0218</td>
      <td>7.557258</td>
      <td>10.022932</td>
    </tr>
    <tr>
      <th>2017-06-08 23:59:00+00:00</th>
      <td>0.499349</td>
      <td>8.010395</td>
      <td>-0.010676</td>
      <td>10.616664</td>
      <td>0.557357</td>
      <td>0.891092</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>886584.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>841270.272</td>
      <td>841270.272</td>
      <td>831</td>
      <td>[]</td>
      <td>0.0219</td>
      <td>34013412940</td>
      <td>0.0219</td>
      <td>8.010395</td>
      <td>10.616664</td>
    </tr>
    <tr>
      <th>2017-06-09 23:59:00+00:00</th>
      <td>0.499063</td>
      <td>8.099750</td>
      <td>-0.010386</td>
      <td>10.733746</td>
      <td>0.557033</td>
      <td>0.891098</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>895519.482</td>
      <td>...</td>
      <td>100000.0</td>
      <td>886584.000</td>
      <td>886584.000</td>
      <td>832</td>
      <td>[]</td>
      <td>0.0221</td>
      <td>25275425996</td>
      <td>0.0221</td>
      <td>8.099750</td>
      <td>10.733746</td>
    </tr>
    <tr>
      <th>2017-06-10 23:59:00+00:00</th>
      <td>0.498769</td>
      <td>8.086143</td>
      <td>-0.010416</td>
      <td>10.715915</td>
      <td>0.556705</td>
      <td>0.891098</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>894158.760</td>
      <td>...</td>
      <td>100000.0</td>
      <td>895519.482</td>
      <td>895519.482</td>
      <td>833</td>
      <td>[]</td>
      <td>0.0221</td>
      <td>30620792046</td>
      <td>0.0221</td>
      <td>8.086143</td>
      <td>10.715915</td>
    </tr>
    <tr>
      <th>2017-06-11 23:59:00+00:00</th>
      <td>0.498971</td>
      <td>8.484533</td>
      <td>-0.009305</td>
      <td>11.237914</td>
      <td>0.556827</td>
      <td>0.891266</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>933997.800</td>
      <td>...</td>
      <td>100000.0</td>
      <td>894158.760</td>
      <td>894158.760</td>
      <td>834</td>
      <td>[]</td>
      <td>0.0221</td>
      <td>30830678595</td>
      <td>0.0221</td>
      <td>8.484533</td>
      <td>11.237914</td>
    </tr>
    <tr>
      <th>2017-06-12 23:59:00+00:00</th>
      <td>0.503448</td>
      <td>7.320494</td>
      <td>-0.014065</td>
      <td>9.712706</td>
      <td>0.560936</td>
      <td>0.892695</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>817593.900</td>
      <td>...</td>
      <td>100000.0</td>
      <td>933997.800</td>
      <td>933997.800</td>
      <td>835</td>
      <td>[]</td>
      <td>0.0221</td>
      <td>88704710635</td>
      <td>0.0221</td>
      <td>7.320494</td>
      <td>9.712706</td>
    </tr>
    <tr>
      <th>2017-06-13 23:59:00+00:00</th>
      <td>0.503565</td>
      <td>7.656697</td>
      <td>-0.013054</td>
      <td>10.153225</td>
      <td>0.560981</td>
      <td>0.892830</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>851214.132</td>
      <td>...</td>
      <td>100000.0</td>
      <td>817593.900</td>
      <td>817593.900</td>
      <td>836</td>
      <td>[]</td>
      <td>0.0221</td>
      <td>42251296767</td>
      <td>0.0221</td>
      <td>7.656697</td>
      <td>10.153225</td>
    </tr>
    <tr>
      <th>2017-06-14 23:59:00+00:00</th>
      <td>0.506845</td>
      <td>6.734516</td>
      <td>-0.016873</td>
      <td>8.944917</td>
      <td>0.563995</td>
      <td>0.893862</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>758996.040</td>
      <td>...</td>
      <td>100000.0</td>
      <td>851214.132</td>
      <td>851214.132</td>
      <td>837</td>
      <td>[]</td>
      <td>0.0215</td>
      <td>63183088135</td>
      <td>0.0215</td>
      <td>6.734516</td>
      <td>8.944917</td>
    </tr>
    <tr>
      <th>2017-06-15 23:59:00+00:00</th>
      <td>0.506562</td>
      <td>6.695367</td>
      <td>-0.016991</td>
      <td>8.893622</td>
      <td>0.563678</td>
      <td>0.893865</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>755081.142</td>
      <td>...</td>
      <td>100000.0</td>
      <td>758996.040</td>
      <td>758996.040</td>
      <td>838</td>
      <td>[]</td>
      <td>0.0216</td>
      <td>104677533974</td>
      <td>0.0216</td>
      <td>6.695367</td>
      <td>8.893622</td>
    </tr>
    <tr>
      <th>2017-06-16 23:59:00+00:00</th>
      <td>0.506404</td>
      <td>6.887855</td>
      <td>-0.016343</td>
      <td>9.145831</td>
      <td>0.563472</td>
      <td>0.893913</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>774330.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>755081.142</td>
      <td>755081.142</td>
      <td>839</td>
      <td>[]</td>
      <td>0.0216</td>
      <td>43479966625</td>
      <td>0.0216</td>
      <td>6.887855</td>
      <td>9.145831</td>
    </tr>
    <tr>
      <th>2017-06-17 23:59:00+00:00</th>
      <td>0.507407</td>
      <td>7.435283</td>
      <td>-0.014812</td>
      <td>9.863113</td>
      <td>0.564341</td>
      <td>0.894311</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>829072.746</td>
      <td>...</td>
      <td>100000.0</td>
      <td>774330.000</td>
      <td>774330.000</td>
      <td>840</td>
      <td>[]</td>
      <td>0.0216</td>
      <td>36800919715</td>
      <td>0.0216</td>
      <td>7.435283</td>
      <td>9.863113</td>
    </tr>
    <tr>
      <th>2017-06-18 23:59:00+00:00</th>
      <td>0.507740</td>
      <td>7.070069</td>
      <td>-0.016112</td>
      <td>9.384581</td>
      <td>0.564605</td>
      <td>0.894482</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>792551.400</td>
      <td>...</td>
      <td>100000.0</td>
      <td>829072.746</td>
      <td>829072.746</td>
      <td>841</td>
      <td>[]</td>
      <td>0.0216</td>
      <td>46411759478</td>
      <td>0.0216</td>
      <td>7.070069</td>
      <td>9.384581</td>
    </tr>
    <tr>
      <th>2017-06-19 23:59:00+00:00</th>
      <td>0.507754</td>
      <td>7.358645</td>
      <td>-0.015226</td>
      <td>9.762694</td>
      <td>0.564557</td>
      <td>0.894583</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>821408.946</td>
      <td>...</td>
      <td>100000.0</td>
      <td>792551.400</td>
      <td>792551.400</td>
      <td>842</td>
      <td>[]</td>
      <td>0.0219</td>
      <td>28294406623</td>
      <td>0.0219</td>
      <td>7.358645</td>
      <td>9.762694</td>
    </tr>
    <tr>
      <th>2017-06-20 23:59:00+00:00</th>
      <td>0.507705</td>
      <td>7.628795</td>
      <td>-0.014414</td>
      <td>10.116664</td>
      <td>0.564451</td>
      <td>0.894665</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>848424.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>821408.946</td>
      <td>821408.946</td>
      <td>843</td>
      <td>[]</td>
      <td>0.0216</td>
      <td>36903854052</td>
      <td>0.0216</td>
      <td>7.628795</td>
      <td>10.116664</td>
    </tr>
    <tr>
      <th>2017-06-21 23:59:00+00:00</th>
      <td>0.507531</td>
      <td>7.476155</td>
      <td>-0.014900</td>
      <td>9.916664</td>
      <td>0.564238</td>
      <td>0.894696</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>833160.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>848424.000</td>
      <td>848424.000</td>
      <td>844</td>
      <td>[]</td>
      <td>0.0216</td>
      <td>43815656010</td>
      <td>0.0216</td>
      <td>7.476155</td>
      <td>9.916664</td>
    </tr>
    <tr>
      <th>2017-06-22 23:59:00+00:00</th>
      <td>0.507315</td>
      <td>7.645891</td>
      <td>-0.014372</td>
      <td>10.139065</td>
      <td>0.563979</td>
      <td>0.894725</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>850133.568</td>
      <td>...</td>
      <td>100000.0</td>
      <td>833160.000</td>
      <td>833160.000</td>
      <td>845</td>
      <td>[]</td>
      <td>0.0215</td>
      <td>22304647568</td>
      <td>0.0215</td>
      <td>7.645891</td>
      <td>10.139065</td>
    </tr>
    <tr>
      <th>2017-06-23 23:59:00+00:00</th>
      <td>0.507020</td>
      <td>7.635155</td>
      <td>-0.014388</td>
      <td>10.124997</td>
      <td>0.563652</td>
      <td>0.894725</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>849060.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>850133.568</td>
      <td>850133.568</td>
      <td>846</td>
      <td>[]</td>
      <td>0.0215</td>
      <td>13090231864</td>
      <td>0.0215</td>
      <td>7.635155</td>
      <td>10.124997</td>
    </tr>
    <tr>
      <th>2017-06-24 23:59:00+00:00</th>
      <td>0.507936</td>
      <td>7.105628</td>
      <td>-0.016304</td>
      <td>9.431173</td>
      <td>0.564463</td>
      <td>0.895061</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>796107.276</td>
      <td>...</td>
      <td>100000.0</td>
      <td>849060.000</td>
      <td>849060.000</td>
      <td>847</td>
      <td>[]</td>
      <td>0.0215</td>
      <td>34088563732</td>
      <td>0.0215</td>
      <td>7.105628</td>
      <td>9.431173</td>
    </tr>
    <tr>
      <th>2017-06-25 23:59:00+00:00</th>
      <td>0.507675</td>
      <td>7.036714</td>
      <td>-0.016515</td>
      <td>9.340880</td>
      <td>0.564168</td>
      <td>0.895069</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>789215.898</td>
      <td>...</td>
      <td>100000.0</td>
      <td>796107.276</td>
      <td>796107.276</td>
      <td>848</td>
      <td>[]</td>
      <td>0.0215</td>
      <td>41560204433</td>
      <td>0.0215</td>
      <td>7.036714</td>
      <td>9.340880</td>
    </tr>
    <tr>
      <th>2017-06-26 23:59:00+00:00</th>
      <td>0.507780</td>
      <td>6.761571</td>
      <td>-0.017485</td>
      <td>8.980368</td>
      <td>0.564221</td>
      <td>0.895175</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>761701.584</td>
      <td>...</td>
      <td>100000.0</td>
      <td>789215.898</td>
      <td>789215.898</td>
      <td>849</td>
      <td>[]</td>
      <td>0.0214</td>
      <td>73840480752</td>
      <td>0.0214</td>
      <td>6.761571</td>
      <td>8.980368</td>
    </tr>
    <tr>
      <th>2017-06-27 23:59:00+00:00</th>
      <td>0.508048</td>
      <td>7.126355</td>
      <td>-0.016390</td>
      <td>9.458331</td>
      <td>0.564409</td>
      <td>0.895349</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>798180.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>761701.584</td>
      <td>761701.584</td>
      <td>850</td>
      <td>[]</td>
      <td>0.0221</td>
      <td>62426319778</td>
      <td>0.0221</td>
      <td>7.126355</td>
      <td>9.458331</td>
    </tr>
    <tr>
      <th>2017-06-28 23:59:00+00:00</th>
      <td>0.507750</td>
      <td>7.135895</td>
      <td>-0.016340</td>
      <td>9.470831</td>
      <td>0.564078</td>
      <td>0.895349</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>799134.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>798180.000</td>
      <td>798180.000</td>
      <td>851</td>
      <td>[]</td>
      <td>0.0222</td>
      <td>39676839183</td>
      <td>0.0222</td>
      <td>7.135895</td>
      <td>9.470831</td>
    </tr>
  </tbody>
</table>
<p>851 rows × 45 columns</p>
</div>



Also, instead of defining an output file we are accessing it via the "_" variable that will be created in the name space and contain the performance DataFrame.


```python
_.head()
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>algo_volatility</th>
      <th>algorithm_period_return</th>
      <th>alpha</th>
      <th>benchmark_period_return</th>
      <th>benchmark_volatility</th>
      <th>beta</th>
      <th>capital_used</th>
      <th>cash</th>
      <th>ending_cash</th>
      <th>ending_exposure</th>
      <th>...</th>
      <th>starting_cash</th>
      <th>starting_exposure</th>
      <th>starting_value</th>
      <th>trading_days</th>
      <th>transactions</th>
      <th>treasury_period_return</th>
      <th>volume</th>
      <th>treasury</th>
      <th>algorithm</th>
      <th>benchmark</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2015-03-01 23:59:00+00:00</th>
      <td>NaN</td>
      <td>0.000000</td>
      <td>NaN</td>
      <td>0.045833</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>0.000000</td>
      <td>100000.000000</td>
      <td>100000.000000</td>
      <td>0.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>0.000</td>
      <td>0.000</td>
      <td>1</td>
      <td>[]</td>
      <td>0.0200</td>
      <td>317</td>
      <td>0.0200</td>
      <td>0.000000</td>
      <td>0.045833</td>
    </tr>
    <tr>
      <th>2015-03-02 23:59:00+00:00</th>
      <td>0.000278</td>
      <td>-0.000025</td>
      <td>0.011045</td>
      <td>0.120833</td>
      <td>0.290503</td>
      <td>-0.000956</td>
      <td>-85544.474955</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>85542.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>0.000</td>
      <td>0.000</td>
      <td>2</td>
      <td>[{u'commission': None, u'amount': 318, u'sid':...</td>
      <td>0.0208</td>
      <td>98063</td>
      <td>0.0208</td>
      <td>-0.000025</td>
      <td>0.120833</td>
    </tr>
    <tr>
      <th>2015-03-03 23:59:00+00:00</th>
      <td>0.051796</td>
      <td>-0.005688</td>
      <td>-1.197544</td>
      <td>0.113416</td>
      <td>0.633538</td>
      <td>0.077239</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>84975.642</td>
      <td>...</td>
      <td>100000.0</td>
      <td>85542.000</td>
      <td>85542.000</td>
      <td>3</td>
      <td>[]</td>
      <td>0.0212</td>
      <td>442983</td>
      <td>0.0212</td>
      <td>-0.005688</td>
      <td>0.113416</td>
    </tr>
    <tr>
      <th>2015-03-04 23:59:00+00:00</th>
      <td>0.342118</td>
      <td>0.034955</td>
      <td>0.401861</td>
      <td>0.166666</td>
      <td>0.524400</td>
      <td>0.181468</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>89040.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>84975.642</td>
      <td>84975.642</td>
      <td>4</td>
      <td>[]</td>
      <td>0.0212</td>
      <td>245889</td>
      <td>0.0212</td>
      <td>0.034955</td>
      <td>0.166666</td>
    </tr>
    <tr>
      <th>2015-03-05 23:59:00+00:00</th>
      <td>0.637226</td>
      <td>-0.038185</td>
      <td>-3.914003</td>
      <td>0.070834</td>
      <td>0.976896</td>
      <td>0.550520</td>
      <td>0.000000</td>
      <td>14455.525045</td>
      <td>14455.525045</td>
      <td>81726.000</td>
      <td>...</td>
      <td>100000.0</td>
      <td>89040.000</td>
      <td>89040.000</td>
      <td>5</td>
      <td>[]</td>
      <td>0.0211</td>
      <td>117440</td>
      <td>0.0211</td>
      <td>-0.038185</td>
      <td>0.070834</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 45 columns</p>
</div>


