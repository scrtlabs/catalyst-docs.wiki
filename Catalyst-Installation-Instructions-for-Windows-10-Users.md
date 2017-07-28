# Installation Instructions for Windows 10 Users

## Requirements

**1. Anaconda (Python 2.7)**

To complete the installation, you’ll require Anaconda, a platform powered by Python. Pip does not work well for Windows because the standard pip package index site, PyPI, does not yet have Windows wheels for some packages, such as SciPy. Anaconda solves this problem because it includes a package and dependency manager.
There are two Anaconda versions. Currently, **Catalyst is only compatible with the Python 2.7 version**. However, if you already have the Python 3.6 version of Anaconda installed in your system, you can install Catalyst by creating a Python 2.7 environment. For more information about this process, click [here](https://conda.io/docs/py2or3.html#create-a-python-2-7-environment).

To download Anaconda (Python 2.7 version), click [here](https://www.continuum.io/downloads#windows).

In the installation process, select "Add Anaconda to my PATH environment variable". Otherwise, the “pip” and “conda” commands (used later in the process) won’t run in the command prompt. 
 
**2 – Microsoft Visual C++ Compiler for Python 2.7**

This package contains the compiler and set of system headers necessary for producing binary wheels for Python 2.7 packages. If it's not already in your system, download and install Microsoft Visual C++ Compiler for Python 2.7 [here](https://www.microsoft.com/en-us/download/details.aspx?id=44266).
 
## Installation Process 
1. Open the Command Prompt 
2. Update Anaconda packages 

    `conda update -all`
3. Install virtualenv

    `conda install virtualenv`
4. Create a virtual environment for Catalyst that includes Anaconda’s system packages 

    `virtualenv --system-site-packages catalyst-venv`
5. Activate the virtual environment

    `catalyst-venv\Scripts\activate`
6. Install Catalyst using pip

    `pip install enigma-catalyst`
7. Test the installation:

    a. Download the [buy_and_hodl.py](https://github.com/enigmampc/catalyst/tree/master/catalyst/examples) trading example.

    b. In the command prompt, use `cd` to get into the folder where the previous file is located and type the following:

       catalyst ingest

       catalyst run -f buy_and_hodl.py --start 2015-3-1 --end 2017-7-13 --capital-base 100000 -o bah.pickle

Any questions please reach out to @40gomez on Enigma’s slack group.