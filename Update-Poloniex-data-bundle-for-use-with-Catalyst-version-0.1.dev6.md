This assumes that you have cloned the catalyst repository (use the master branch, 0.1.dev8 at least) in the catalyst folder, and you start in its parent directory. It also assumes you have catalyst installed. 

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
