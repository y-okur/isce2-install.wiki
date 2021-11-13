# Manual for ISCE installation with Anaconda / Miniconda

There are several ways to install ISCE on MacOS Machine with Anaconda / Miniconda.
* Install from conda-forge repositories
* Build from source code with cmake

First, a conda distribution must be installed.

There are two versions you can choose from.
Anaconda
It comes with a lot of python modules preinstalled (numpy, pandas, matplotlib etc.). You can choose this if you have enough disk space on your disk. Also, it installs anaconda-navigator which has various tools such as DataLore, JupyterLab & Notebook, Spyder IDE, VS Code, etc.  
Miniconda
It only installs conda environment with basic python packages. You can install all the other packages or tools later.

## What should you choose? Anaconda or Miniconda?
Choose Anaconda if you:
1. Are new to conda or Python.
2. Like the convenience of having Python and over 1,500 scientific packages automatically installed at once.
3. Have the time and disk space---a few minutes and 3 GB.
4. Do not want to individually install each of the packages you want to use.
5. Wish to use a curated and vetted set of packages.

Choose Miniconda if you:
1. Do not mind installing each of the packages you want to use individually.
2. Do not have time or disk space to install over 1,500 packages at once.
3. Want fast access to Python and the conda commands and you wish to sort out the other programs later.

Download either Anaconda or Miniconda:

For Anaconda:
* You can either choose graphical or command line installer from >https://www.anaconda.com/products/individual#macos 
 
* Direct link for 2021.05 version > https://repo.anaconda.com/archive/Anaconda3-2021.05-MacOSX-x86_64.sh
* Make sure to verify hash code after downloading. Link to check hash codes > https://docs.anaconda.com/anaconda/install/hashes/index.html 
* Run `shasum -a 256 filename` on the terminal.

For Miniconda:
* You can either choose graphical or command line installer form > https://docs.conda.io/en/latest/miniconda.html
* Direct link for latest version > https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh

## Installling Anaconda / Miniconda
* Run `bash Miniconda3-latest-MacOSX-x86_64.sh` or `bash Anaconda3-2021.05-MacOSX-x86_64.sh` on the terminal to install from command line.
* Choose "yes" for prompts. This will install Anaconda / Miniconda in your home directory.

## Checking the Installation
The installation will write conda initialize in your default shell profile. You can find the shell profile in your home directory by running:
`cd
la -la`


