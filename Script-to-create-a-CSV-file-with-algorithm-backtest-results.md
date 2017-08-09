# Script to create a CSV file with algorithm backtest results
Add this script to the analyze method to create and save a CSV file with the results form the trading algorithm. This file will include the default parameters of the results dataframe plus any recorded variables. 
The exact script that you need to use depends on the interface that you are using to run your trading algorithm.

1. Script for CLI

    def analyze(context=None, results=None):
        import sys
        import os
        from os.path import basename
    
        # Save results in CSV file
        filename = os.path.splitext(basename(sys.argv[3]))[0]
        results.to_csv(filename + '.csv')

2. Script for Python Interpreter

    def analyze(context=None, results=None):
        import os
        from os.path import basename
    
        # Save results in CSV file
        filename = os.path.splitext(os.path.basename(__file__))[0]
        results.to_csv(filename + '.csv')
