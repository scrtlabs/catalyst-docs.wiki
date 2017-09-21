Use this script to save the price and volume data of one token in a CSV file, which will be saved in the same location and with the same name as your Python file. To get custom data, simply modify the asset's symbol and the dates. Run this script directly from your development environment: `python scriptname.py`, where the contents of 'scriptname.py' are as follows. Two different version are provided as an example for daily- and minute-resolution data respectively:

## Simpler case for daily data 

```Python
from catalyst.api import record, symbol, symbols

def initialize(context):
    # Portfolio assets list
    context.asset = symbol('USDT_BTC') # Bitcoin
                        
def handle_data(context, data):
    # Variables to record for a given asset: price and volume
    price = data[context.asset].price
    volume = data[context.asset].volume
    record(price=price, volume=volume)
    
def analyze(context=None, results=None):
    import os
    from os.path import basename
    
    # Generate DataFrame with Price and Volume only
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

## More versatile case for minute data
```Python
from catalyst.api import record, symbol, symbols
import os, csv

def initialize(context):
    # Portfolio assets list
    context.asset     = symbol('USDT_BTC') # Bitcoin

    # Creates a .CSV file with the same name as this script to store results
    context.csvfile   = open(os.path.splitext(os.path.basename(__file__))[0]+'.csv', 'w+')
    context.csvwriter = csv.writer(context.csvfile)

def handle_data(context, data):
    # Variables to record for a given asset: price and volume
    # Other options include 'open', 'high', 'open', 'close'
    # Please note that 'price' equals 'close'
    date   = context.blotter.current_dt     # current time for each iteration in the simulation
    price  = data[context.asset].price
    volume = data[context.asset].volume
    # Writes one line to CSV on each iteration with the chosen variables    
    context.csvwriter.writerow([date,price,volume])
    
def analyze(context=None, results=None):
   # Close open file properly at the end
    context.csvfile.close()
    
import catalyst
from datetime import datetime
import pytz

# Bitcoin data is available from 2015-3-2. Dates vary for other tokens.    
start = datetime(2017, 7, 30, 0, 0, 0, 0, pytz.utc)
end = datetime(2017, 7, 31, 0, 0, 0, 0, pytz.utc) 
results = catalyst.run_algorithm(start=start, end=end, initialize=initialize, 
                                 capital_base=10000, handle_data=handle_data, 
                                 bundle='poloniex', analyze=analyze, 
                                 data_frequency='minute')
```