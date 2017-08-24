This assumes that you have cloned the catalyst repository (use the master branch, 0.1.dev8 at least) in the catalyst folder, and you start in its parent directory. 

Edit the [last line](https://github.com/enigmampc/catalyst/blob/0ef8b341ca0ee56608ec97650419ef12869a6190/catalyst/data/bundles/poloniex.py#L167) in catalyst/catalyst/data/bundles/poloniex.py to the following:
```
register_bundle(PoloniexBundle)
```
Uninstall any prior version of Catalyst, if there was one:
```
pip uninstall enigma-catalyst
```
Install this local version of Catalyst:
```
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
