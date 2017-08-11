The following simple script saves the price and volume data of one token in a CSV file. You can run this script directly from your development environment. Just change the symbol and dates to get the data that you want.

```
from catalyst.api import record, symbol, symbols
import catalyst
from datetime import datetime
import pytz

def initialize(context):
    context.asset = symbol('USDT_BTC') # Bitcoin
                        
def handle_data(context, data):

    price = data[context.asset].price
    volume = data[context.asset].volume
    
    record(price=price, volume=volume)
    
def analyze(context=None, results=None):
    import os
    from os.path import basename
    
    # Form DataFrame with Price and Volume only
    data = results[['price','volume']]
    
    # Save results in CSV file
    filename = os.path.splitext(os.path.basename(__file__))[0]
    data.to_csv(filename + '.csv')
    
start = datetime(2017, 1, 1, 0, 0, 0, 0, pytz.utc)
end = datetime(2017, 7, 31, 0, 0, 0, 0, pytz.utc) 
results = catalyst.run_algorithm(start=start, end=end, initialize=initialize, capital_base=10000, handle_data=handle_data, bundle='poloniex', analyze=analyze)
```