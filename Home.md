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
```
cd  
ls -la  
```
Zshell > .zshrc
Bash   > .bashrc

* An example for conda initialize:
```
# >>> conda initialize >>>  
# !! Contents within this block are managed by 'conda init' !!  
__conda_setup="$('/Users/yagizalp/anaconda3/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"  
if [ $? -eq 0 ]; then  
    eval "$__conda_setup"  
else  
    if [ -f "/Users/yagizalp/anaconda3/etc/profile.d/conda.sh" ]; then  
        . "/Users/yagizalp/anaconda3/etc/profile.d/conda.sh"  
    else  
        export PATH="/Users/yagizalp/anaconda3/bin:$PATH"  
    fi  
fi  
unset __conda_setup  
# <<< conda initialize <<<  
```
If you want to use conda with a different shell (bash for example) you need to run conda init.
```
source /<path to conda>/bin/activate  
conda init bash  
```
This will write conda initialize in .bash_profile.  
Close and reopen the terminal and check if you have (base) at the beginning of the terminal.   
```(base) bash-3.2$  ```
If the (base) is missing you may have to create .bashrc file in your home directory and cut conda initialize from .bash_profile paste in onto .bashrc. You can create file by running:  
```
cd  
touch .bashrc  
```

Run `echo $PATH` to check if you have anaconda / miniconda in your path.  
Run `which python` and `which python3` to make sure the python is running through anaconda / miniconda path.  
If not, check your path `sudo nano /etc/paths` and make sure to comment other python paths.  
Also check shell profiles (.bash_profile, .bashrc, .profile, .zshrc) and and comment python paths other than anaconda / miniconda.  

## Basic Conda Commands
When you open new terminal you should see (base) at the beginning of the prompt. Some useful conda commands are:  
`conda list`  shows installed packages  
`conda info --envs`  shows available environments  
`conda create -n envName python=3.8`  creates a new environment called "envName" with python 3.8  
`conda activate envName` activates envName environment  
`conda deactivate envName` deactivates envName environment
`conda env remove -n envName` deletes envName environment  
  
The reason why we use environment is that we can create a separate python builds (different version or with different modules) on the same machine without messing up the paths. This way you can activate which environment you want to work with and keep track of module versions, compatibility etc.

 
