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

## Virtual Environments

Here we will provide a brief tutorial for installing ``virtualenv`` and its basic usage.
For more information regarding ``virtualenv``, please refer to this [virtualenv guide](http://python-guide-pt-br.readthedocs.io/en/latest/dev/virtualenvs/).

The ``virtualenv`` command can be installed using:

```
    $ pip install virtualenv
```

To create a new virtual environment, choose a directory, e.g. ``/path/to/venv-dir``, where project-specific packages and files will be stored.  The environment is created by running:

```
    $ virtualenv /path/to/venv-dir
```

To enter an environment, run the ``bin/activate`` script located in ``/path/to/venv-dir`` using:

```
    $ source /path/to/venv-dir/bin/activate
```

Exiting an environment is accomplished using ``deactivate``, and removing it entirely is done by deleting ``/path/to/venv-dir``.

### OS X + virtualenv + matplotlib

A note about using matplotlib in virtual enviroments on OS X: it may be necessary to run

```
    echo "backend: TkAgg" > ~/.matplotlib/matplotlibrc
```

in order to override the default ``macosx`` backend for your system, which may not be accessible from inside the virtual environment.
This will allow Catalyst to open matplotlib charts from within a virtual environment, which is useful for displaying the performance of your backtests.  To learn more about matplotlib backends, please refer to the
[matplotlib backend documentation](https://matplotlib.org/faq/usage_faq.html#what-is-a-backend).

## Amazon Linux AMI Installation

The packages `pip` and `setuptools` that come shipped by default are very outdated. Thus, you first need to run:
```
pip install --upgrade pip setuptools
```
The default installation is also missing the C and C++ compilers, which you install by:
```
sudo yum install gcc gcc-c++
```

Then you should follow the regular install instructions outlined at the beginning of this page.

## Troubleshooting Installation

**Issue**: Package enigma-catalyst cannot be found  
***Solution***: Make sure you have the most up-to-date version of pip installed, by running: 
```
pip install --upgrade pip
```
On Windows, the recommended command is:
```
python -m pip install --upgrade pip
```

---

**Issue**: Package enigma-catalyst fails to install because of outdated setuptools  
***Solution***: Upgrade to the most up-to-date setuptools package by running: 
```
pip install --upgrade pip setuptools
```

---

**Issue**: Missing required packages  
***Solution***: Use `requirements.txt` to install all the required dependencies by running:
```
pip install -r requirements.txt
```
