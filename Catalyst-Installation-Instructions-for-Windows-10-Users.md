This provides Windows specific instructions, that you may use for troubleshooting. We recommend you start with the more generic [Installation for Linux, MacOS and Windows using Conda](Catalyst-Installation-For-Linux,-MacOS,-and-Windows-platforms-(Conda)).

## Requirements

**1. Anaconda**

To complete the installation, you’ll require Anaconda, a platform powered by Python. The reason is that Pip does not work well for Windows (the standard pip package index site, PyPI, does not yet have Windows wheels for some packages, such as SciPy). Anaconda solves this problem because it includes a package and dependency manager.
There are two Anaconda versions. We recommend downloading and installing the Python 3.6 version. However, **Catalyst is only compatible with Python 2.7**. For this reason, you'll need to create a Python 2.7 virtual environment later in the process.

To download Anaconda (Python 3.6 version), click [here](https://www.continuum.io/downloads#windows).

In the installation process, select "Add Anaconda to my PATH environment variable". Otherwise, the “pip” and “conda” commands (used later in the process) won’t run in the command prompt. 
 
**2 – Microsoft Visual C++ Compiler for Python 2.7**

This package contains the compiler and set of system headers necessary for producing binary wheels for Python 2.7 packages. If it's not already in your system, download and install Microsoft Visual C++ Compiler for Python 2.7 [here](https://www.microsoft.com/en-us/download/details.aspx?id=44266).
 
## Installation Process 
1. Open the Command Prompt 
2. Update Anaconda 

    `conda update conda`

3. Create a Python 2.7 virtual environment for Catalyst 

    `conda create -n catalyst-venv python=2.7 anaconda`
4. Activate the virtual environment

    `activate catalyst-venv`
5. Install Catalyst using pip

    `pip install enigma-catalyst`
6. Test the installation:

    a. Download the [buy_and_hodl.py](https://github.com/enigmampc/catalyst/tree/master/catalyst/examples) trading example.

    b. In the command prompt, use `cd` to get into the folder where the previous file is located and type the following:

       catalyst ingest

       catalyst run -f buy_and_hodl.py --start 2015-3-2 --end 2017-7-31 --capital-base 100000 -o bah.pickle

Any questions please reach out to @40gomez on Enigma’s slack group.