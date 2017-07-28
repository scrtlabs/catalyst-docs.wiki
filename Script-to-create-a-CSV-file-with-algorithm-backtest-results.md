# Script to create a CSV file with algorithm backtest results
Use this script in the analyze method to create and save a CSV file with the results form the . This file will include the default parameters of the results dataframe plus any recorded variables. 

    def analyze(context=None, results=None):
        import sys
        import os
        from os.path import basename
    
        # Save results in CSV file
        filename = os.path.splitext(basename(sys.argv[3]))[0]
        results.to_csv(filename + '.csv')