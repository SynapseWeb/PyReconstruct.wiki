PyReconstruct can be installed on just about any major operating system. While there are several ways you can install the application, we suggest using a virtual environment managed by `Conda` or Python's built-in `venv` module. Know that PyReconstruct is under active development at the time of writing this installation guide, and please contact us should you have questions.


# Table of Contents

1.  [Install](#org28a9724)
    1.  [With Conda](#org9fcc3a7)
    2.  [With venv](#orgb1fa874)
2.  [Launch](#org3aee310)
3.  [Update](#orge058737)
4.  [Development version](#orgadf1e5a)


<a id="org28a9724"></a>

# Install


<a id="org9fcc3a7"></a>

## With Conda

Installing PyReconstruct with the Conda package manager is convenient, as you will not need to deal with installing many of the dependencies required to run PyReconstruct.


### Install Conda

Install Conda onto your local machine following the [instructions on the Conda website](https://conda.io/projects/conda/en/latest/user-guide/install/index.html). (We suggest installing `Miniconda`, a slim version of the Conda package manager.)


### Open a terminal

-   In Windows, click `START` and open `Anaconda prompt`

-   In macOS/Linux, search for the terminal.

You should see `(base)` before the prompt, indicating that Conda is active and you are in the "base" environment. If you do not see that, please refer back to the Conda website on how to initialize Conda.

(For macOS/Linux users: You may not want the base environment always activated when opening a terminal. In some cases, this can cause problems. To change this, simply run the following command: `conda config --set auto_activate base false`. The next time you open the terminal, the base environment will not be activated. You can activate it by running `conda activate`.)


### Create a virtual environment

Create a new virtual environment named "pyreconstruct" with Python 3.11 by running the following command: `conda create -n pyreconstruct python=3.11`

Note: You can name the virtual environment anything you'd like; however, be sure to change the commands that follow with the correct name.


### Activate the virtual environment

Active the virtual environment by running the following command: `conda activate pyreconstruct`

`(base)` should now be changed to `(pyreconstruct)`, indicating the pyreconstruct virtual environment is now active in your current terminal.


### Install PyReconstruct

Install PyReconstruct into the virtual environment by running the following command:

`pip install git+https://github.com/synapseweb/pyreconstruct`

(Note: If you get an error warning you that pip is not installed, install it by running the following command: `conda install pip`. Then try installing pip installing PyReconstruct again.)


<a id="orgb1fa874"></a>

## With venv

Installing PyReconstruct using python built-in `venv` module is also convenient, but you will first need to ensure you are running Python 3.9, 3.10, or 3.11.


### Checking your version of Python

To check which version of Python you currently have, run the command `python --version` in a terminal.

-   Windows: Click `START` and search for `command prompt`.

-   Mac: Search for the `Terminal` app.

If there is an error (which likely means Python is not installed) or if you need to upgrade, you should install/re-install Python. In Windows, Python can be installed in the app store. In macOS, you can find an installer [here](https://apps.microsoft.com/store/detail/python-310/9PJPW5LDXLZ5).

Once Python has been installed, restart the command prompt and re-run `python --version`.


### Create a new virtual environment

-   Change the working directory to the directory where you would like to install the pyreconstruct virtual environment using the `cd` command followed by the directory.

-   Create a new virtual environment called "pyreconstruct": `python -m venv pyreconstruct`

-   Note: You can name the virtual environment anything you want, but be sure to change the commands below if you do.

-   You should now have a new folder called `pyreconstruct` containing the virtual environment in your current working directory.


### Activate the environement

Activate the virtual environment by running the following command(s):

-   In Windows: `.\pyreconstruct\Scripts\activate` (Change `activate` to `Activate.ps1` if you are using PowerShell.)

-   In macOS/Linus: `source pyreconstruct/bin/activate`

You should now see `(pyreconstruct)` before the terminal prompt, indicating the virtual environment is active in the current terminal.


### Install PyReconstruct

With the virtual environment active, install PyReconstruct by running the following command:

`pip install git+https://github.com/synapseweb/pyreconstruct`


<a id="org3aee310"></a>

# Launch

With the virtual environment active (see install instructions on how to activate the virtual environment), launch PyReconstruct by running the following command:

`PyReconstruct`

(Note the first time launching PyReconstruct might take up to a minute depending on your system. Subsequently launching the application should be quicker.)


<a id="orge058737"></a>

# Update

To update PyReconstruct, make sure the pyreconstruct virtual environment is activated and run the following command: `PyReconstruct --update`


<a id="orgadf1e5a"></a>

# Development version

Please refer to the [Harris lab wiki](https://wikis.utexas.edu/display/khlab/KH+Lab+Wiki+Home) to install a developer's version of PyReconstruct, complete with Neuroglancer and scripts for exporting groups to labels.

