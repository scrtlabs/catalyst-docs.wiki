# Script to create a CSV file with algorithm backtest results
Add this script to the analyze method to create and save a CSV file with the results form the trading algorithm. This file will include the default parameters of the results DataFrame plus any recorded variables and will be saved in the same location where your trading algorithm is saved.
The exact script that you need to use depends on the interface that you are using to run your trading algorithm, which could be the CLI or a Python Interpreter.

**1. Script to use with CLI:**

```Python
def analyze(context=None, results=None):
    import sys
    import os
    from os.path import basename
    
    # Save results in CSV file
    filename = os.path.splitext(basename(sys.argv[3]))[0]
    results.to_csv(filename + '.csv')
```
**2. Script to use with Python Interpreter:**
```Python
def analyze(context=None, results=None):
    import os
    from os.path import basename
    
    # Save results in CSV file
    filename = os.path.splitext(os.path.basename(__file__))[0]
    results.to_csv(filename + '.csv')
```