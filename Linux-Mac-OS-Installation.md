At the moment, Catalyst has some fairly specific and strict dependency requirements.
We recommend the use of Python virtual environments if you wish to simplify the installation process, or otherwise isolate Catalyst's dependencies from your other projects.
If you don't have ``virtualenv`` installed, see our later section on Virtual Environments.

```
    $ virtualenv catalyst-venv
    $ source ./catalyst-venv/bin/activate
    $ pip install enigma-catalyst
```

**Note:** A successful installation will require several minutes in order to compile dependencies that expose C APIs.

## Dependencies

Catalyst's dependencies can be found in the ``etc/requirements.txt`` file.
If you need to install them outside of a typical ``pip install``, this is done using:

```
    $ pip install -r etc/requirements.txt
```

Though not required by Catalyst directly, our example algorithms use matplotlib to visually display backtest results.
If you wish to run any examples or use matplotlib during development, it can be installed using:

```
    $ pip install matplotlib
```

**Note:** If you plan to use matplotlib and virtualenv on Mac OS X, see our later section for additional setup instructions.