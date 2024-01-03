PyReconstruct can be installed on just about any major operating system. While there are several ways you can install the application, we suggest using a virtual environment managed by `Conda` or Python's built-in `venv` module.

Please known that PyReconstruct is under active development at the time of writing this installation guide, and the instructions on this page will likely change. Let us know if you have any questions or if something isn't working as expected.


# Table of Contents

1.  [Install with Conda](#orge256d7c)
2.  [Install with venv](#org56be44a)
3.  [Launch PyReconstruct](#orgec90f64)
4.  [Update PyReconstruct](#orgbfe187b)
5.  [Development version](#orgdf0e252)


<a id="orge256d7c"></a>

# Install with Conda

Installing PyReconstruct with the Conda package manager is convenient, since you won't need to deal with installing many of the dependencies required to run PyReconstruct.


## 1. Install Conda

If you do not already have Conda on your local machine, follow the [instructions on the Conda website](https://conda.io/projects/conda/en/latest/user-guide/install/index.html) to install it.

We suggest installing `Miniconda`, a slimmed down version of the Conda package manager, and selecting the default options during the installation process.


## 2. Open a terminal

-   Windows: Click `START` and search for `Anaconda prompt`

-   macOS/Linux: Search for `terminal`.

You should see `(base)` appear before the terminal prompt, indicating that Conda is active and you are in the "base" environment. (If you do not see `(base)`, please refer back to the Conda website on how to initialize Conda.)


### Note for macOS/Linux users

You may not want the base environment always active when opening a terminal. In some cases, this can cause problems. To change this, simply run the following command: `conda config --set auto_activate_base false`. The next time you open the terminal, the base environment will not be activated. You can activate it by running `conda activate`.


## 3. Create a virtual environment

Create a new virtual environment named "harris" with Python 3.11 by running the following command: `conda create -n harris python=3.11 git`

Note: You can name the virtual environment anything you'd like; however, be sure to change the commands that follow with the correct environment name.


<a id="org2024a0c"></a>

## 4. Activate the virtual environment

Active the virtual environment by running the following command: `conda activate harris`

`(base)` should now be changed to `(harris)`, indicating the virtual environment named "harris" is now active in your current terminal.


## 5. Install PyReconstruct

Install PyReconstruct into the virtual environment by running the following command:

`pip install git+https://github.com/synapseweb/pyreconstruct@neu466g`

(Note: If you get an error warning you that pip is not installed, install it by running the following command: `conda install pip`. Then try pip installing PyReconstruct again using the above command.)

After installing PyReconstruct, you can skip below to [Launch PyReconstruct](#orgec90f64).


<a id="org56be44a"></a>

# Install with venv

Alternatively, installing PyReconstruct using python's built-in `venv` module is also convenient, but you will first need to make sure you are running Python 3.9, 3.10, or 3.11 and that you have `git` installed.


## 1. Check your version of Python

Open a terminal

-   Windows: Click `START` and search for `command prompt`.

-   macOS/Linux: Search for the `Terminal`.

Run the command `python --version`. This should print the version of Python evoked by the `python` command to your console.


### Error or wrong version of Python?

If the above command produces an error (likely means Python is not installed) or if you need to upgrade, you should install/re-install Python.

-   Windows: Python can be installed from the  app store.

-   macOS: You can find installers [here](https://www.python.org/downloads/macos/).

Once Python has been installed, restart your terminal and re-run `python --version`. 


## 2. Make sure you have git instaled

If you do not have `git`, please install it:

-   Windows: Follow [these instructions](https://github.com/git-guides/install-git) to install git.

-   macOS: Install the Xcode command line tools, which includes git, by running the following command in a terminal and following the prompts: `xcode-select --install`


## 3. Create a new virtual environment

-   Change the working directory to the directory where you would like to install the pyreconstruct virtual environment using the `cd` command followed by the directory.

-   Create a new virtual environment called "harris": `python -m venv harris`

-   Note: You can name the virtual environment anything you want, but be sure to change the commands below if you do.

-   You should now have a new folder called `harris` containing the virtual environment in your current working directory.


<a id="orgbcd4d5b"></a>

## 4. Activate the environement

Activate the virtual environment by running the following command(s):

-   Windows: `.\harris\Scripts\activate` (Change `activate` to `Activate.ps1` if you are using PowerShell.)

-   macOS/Linux: `source harris/bin/activate`

You should now see `(harris)` appear before the terminal prompt, indicating the virtual environment is active in the current terminal.


## 5. Install PyReconstruct

With the virtual environment active, install PyReconstruct by running the following command:

`pip install git+https://github.com/synapseweb/pyreconstruct@neu466g`


<a id="orgec90f64"></a>

# Launch PyReconstruct

With the virtual environment active (see install instructions on how to activate the virtual environment with [Conda](#org2024a0c) or with [venv](#orgbcd4d5b)), launch PyReconstruct by running the following command: `PyReconstruct`

(Note the first time launching PyReconstruct might take up to a minute depending on your system. Subsequently launching the application should be quicker.)


<a id="orgbfe187b"></a>

# Update PyReconstruct

To update PyReconstruct, make sure the virtual environment is activated and run the following command: `PyReconstruct --update`


<a id="orgdf0e252"></a>

# Development version

Please refer to the [Harris lab wiki](https://wikis.utexas.edu/display/khlab/KH+Lab+Wiki+Home) to install a developer's version of PyReconstruct, complete with Neuroglancer and scripts for exporting groups to labels.

