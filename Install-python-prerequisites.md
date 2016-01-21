Opacplot2 requires Python 2.7 or 3.3-3.5 with numpy and pytables which can be installed as follows.

## On Linux

You could just use your system Python distribution and install `numpy`, `pytables`, `six`, `periodictable` with the system package manager. On Debian-based systems (Ubuntu, etc) this can be archived with:

    sudo apt-get install python-numpy python-tables python-six python-setuptools 
    sudo pip install periodictable


## On Mac OS and Windows 

The recommended way is to use Anaconda Python distribution (although as long as you install the required packages this hardly matters):
  
  1. [Download](https://www.continuum.io/downloads)  and install Anaconda Python 3.5 (or 2.7) 

  2. Install the required packages:
    
        conda install numpy tables six setuptools
        pip install periodictable

Next step: [install opacplot2](/luli/opacplot2/wiki/Installing-opacplot2)