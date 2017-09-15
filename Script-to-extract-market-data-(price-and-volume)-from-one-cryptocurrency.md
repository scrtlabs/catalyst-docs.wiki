# Script to create a CSV file with algorithm backtest results
Use this script to save the price and volume data of one token in a CSV file, which will be saved in the same location and with the same name as your Python file. To get custom data, simply modify the asset's symbol and the dates. Run this script directly from your development environment: `python scriptname.py`, where the contents of 'scriptname.py' are as follows: 

```Python
from catalyst.api import record, symbol, symbols

def initialize(context):
    # Portfolio assets list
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
    
import catalyst
from datetime import datetime
import pytz

# Bitcoin data is available from 2015-3-2. Dates vary for other tokens.    
start = datetime(2017, 1, 1, 0, 0, 0, 0, pytz.utc)
end = datetime(2017, 7, 31, 0, 0, 0, 0, pytz.utc) 
results = catalyst.run_algorithm(start=start, end=end, initialize=initialize, 
                                 capital_base=10000, handle_data=handle_data, 
                                 bundle='poloniex', analyze=analyze)
```