[8/4/17] This is Work in Progress, currently will only work for one currency pair USDT_BTC and daily data, a few changes in the code are required to get it working with all pairs, which will pushed in the next few days.
***


This assumes that you have cloned the catalyst repository in the catalyst folder, and you start in its parent directory. Checkout the latest stable branch that ingests local files (as of 07/25/17):

```
cd catalyst
git reset --hard c494ac64ca9c8704ad4d38b38ef17a493bdf23e2
```

Comment out L39 in catalyst/data/bundles/poloniex.py to disable 5-min data:

```
cd ..
pip uninstall enigma-catalyst
pip install catalyst/
```

Note trailing ‘/’ in the line above to install Catalyst from local directory. Use 'sudo' above with pip if not installed within a virtual environment.

Download Poloniex data and temporarily store it in /var/tmp/catalyst/data/poloniex/. This can take 20 or 30min the first time, and much less the next time around, as it will add to the last update on disk:

`python catalyst/catalyst/curate/poloniex.py`

Ingest local data, thereby creating a bundle:

`catalyst ingest -c`

If this is for your own use, you are done and you can run your algos with the latest bundle (by default Catalyst will use the most recent bundle in the directory).

For distribution:

```
cd ~/.catalyst/data/poloniex/<latest-date>
tar cvf poloniex-bundle.tar *
```

And upload poloniex-bundle.tar to Dropbox to make it available to all users. Remove the local .tar file when done.
