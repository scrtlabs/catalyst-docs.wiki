# Catalyst Installation using Conda

To install catalyst you will first need to download and install Miniconda on your computer. Miniconda is a smaller footprint (fewer packages and smaller size) than its big brother Anaconda. If you already have Anaconda install there is no need to install Miniconda again. I prefer Miniconda because of its smaller size and it still contains the main packages needed.


### Installing Miniconda: [Skip if you already have Anaconda or Miniconda installed]
1. Download: [MiniConda](https://conda.io/miniconda.html)
   * _Select either Python 2.7 or Python 3.6 for your OS. Make sure to select the correct OS. I chose Python 3.6_
   * _The Python version doesn't matter at this point. Catalyst only works with Python 2.7, BUT the miniconda version you select is independent of the catalyst version you will install. For example, I installed Miniconda Python 3.6 version but using Python 2.7 inside my conda environment. That's the beauty of it._
2. Install MiniConda:
   * _See_ [Installation Instructions](https://conda.io/docs/user-guide/install/index.html) _if you need help._
3. Ensure correct installation:
   * _Type_ `conda list` _in a terminal (the equivalent terminal for your OS)_
   * _It should print the list of packages installed with conda._

### Catalyst Installation:
1. Download file: [python2.7-environment.yml](https://github.com/enigmampc/catalyst/blob/master/etc/python2.7-environment.yml)
   * _To download, simply click on the 'Raw' button and save the file locally to a folder you can remember._
2. Open Terminal and enter [`cd/dir`] into the directory where you save the `python2.7-environment.yml` file
3. Inside Terminal:
   * Install using `.yml` file. _This can take about 5-10 minutes to install_
      * `conda env create -f python2.7-environment.yml`
      * _Windows:_ `activate catalyst`
      * _Linux or MacOS:_ `source activate catalyst`
   * __Skip this if installation worked__ [`python2.7-environment.yml`]. If not follow step by step installation.
      * `conda create --name catalyst python=2.7 scipy`
      * _Windows:_ `activate catalyst`
      * _Linux or MacOS:_ `source activate catalyst`
      * `conda install -c statiskit python-dev`
      * `pip install matplotlib`
      * `pip install enigma-catalyst`
4. Congrats you now have Catalyst Installed. Remember to always activate the environment __(Step 3.)__ in order to run your script

### Test Catalyst Installation:

Now that you have installed Catalyst, you can [run your first trading algorithm](Simple-buy-and-hodl-strategy)!