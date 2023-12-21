PyReconstruct can be installed on just about any major operating system. Installing PyReconstruct is a 3-step process:

1.  Make sure you have `Python 3.9`, `Python 3.10`, or `Python 3.11` and `git`.
2.  Clone the PyReconstruct repository to your local machine.
3.  Install PyReconstruct's dependencies, which are found in `src/requirements.txt`.

A detailed installation guide follows below.

<a id="checking-your-version-of-python"></a>

# Checking your version of Python

To check which version of Python you currently have, run the command `python --version` in a terminal.

-   Windows: Click `START` and search for `command prompt`.

-   Mac: Search  for the `Terminal` app.

If there is an error (which likely means Python is not installed) or if you need to upgrade, you should install/re-install Python.

-   Windows: Python can be downloaded [here](https://apps.microsoft.com/store/detail/python-310/9PJPW5LDXLZ5) in the Microsoft app store. Be sure to download Python 3.10. (During installation, if prompted, add Python to Path by clicking the checkbox.)

-   Mac: Python can be downloaded [here](https://www.python.org/downloads/release/python-3109/). Scroll to the bottom of the page and find the macOS installer.

Once Python has been downloaded, restart the command prompt and re-run `python --version` to see if you have successfully installed Python.


<a id="installing-git"></a>

# Installing git

Installing `git` is very simple.

-   Windows: `git` can be downloaded [here](https://git-scm.com/download/win). (On most modern computers, use the 64-bit installer.)

-   Mac: `git` can be found [here](https://git-scm.com/download/mac). We recommend using the binary installer.

During installation, you can accept all defaults or customize the installation as you see fit.


<a id="cloning-this-repository"></a>

# Cloning this repository

*Cloning* is similar to copying the code in a repository onto your local machine. However, unlike copying the code directly, a clone remains "linked" to the repository hosted on GitHub. Any changes we make remotely can be incorporated into your cloned copy.

Cloning can be done through automated install scripts or through `git`'s command line interface. You can clone the repository anywhere you like on your machine.


## Automated installation

(If you have not already been provided an install script, it can be found in your operating system's folder under the `launch` directory.)

-   Place the install script anywhere where you'd like the PyReconstruct source code to live.

-   Mac users must explicitly give the user permission to execute this script.
    
    To do this, right-click and copy the path of the install script. Then, open the Terminal app and run the following command:
    
    `chmod u+x <path to install script>`
    
    (For example, `chmod u+x Desktop/install.command`.)

-   For both Windows and Mac users, run the install script by double-clicking on the file.


## Command line

Cloning the repository via `git` is even simpler if you're comfortable using the command line: `git clone https://www.github.com/SynapseWeb/PyReconstruct /destination/path/to/a/new/local/repo`


<a id="launching-pyreconstruct-the-first-time"></a>

# Launching PyReconstruct for the first time

PyReconstruct depends on other Python packages to run (hence, "dependencies"). Installing and checking dependencies is done automatically, but they can be downloaded manually if you prefer managing them yourself.


## Automated installation

If you don't want to hassle with installing dependencies manually, we have written convenience scripts that do this for you.

1.  Open the PyReconstruct repository. (This is the location where the original install script was stored).

2.  Open the `launch` subdirectory and find your operating system's directory.

3.  Double-click on the `run` script.

4.  A console window will open and installation will begin if necessary.

5.  After installation, PyReconstruct will open.

6.  Any time you'd like to run PyReconstruct, you can reopen the launch script. (This script will automatically check for any updates and download them.)

7.  Make a shortcut/alias of the `run` script and place it anywhere on your computer you'd like. (Note: Only move the shortcut and not the launch script itself.)


## Manual installation

Dependencies needed to run pyReconstruct can be found at `src/requirements.txt`. You can install dependencies via Pip:

`pip install -r src/requirements.txt`

Virtual environments like Python's built-in *venv* module are an excellent way of managing dependencies needed to run PyReconstruct. Here is an example of installing dependencies in a newly created virtual environment on Linux and Mac machines:

1.  Change the current working directory to your local copy of this repo:
    
    `cd /path/to/local/repo`

2.  Create a virtual environment (for this example, we will call it `env`):
    
    `python -m venv env`

3.  Activate the virtual environment:
    
    `source env/bin/activate`

4.  Install dependencies:
    
    `pip install -r src/requirements.txt`

The instructions above can be tailored to your own purposes. You do you.

Launch the application by running the following: `python src/pyReconstruct.py`


<a id="updating"></a>

# Updating

We are in the process of making many changes to PyReconstruct and having a way of easily updating the program on your local machine is crucial. Like cloning the repository, incorporating the newest changes on your local machine can be done using git's command line interface or through the GitHub Desktop application. In either case, changes hosted in this GitHub repository will be reflected in your local clone.

Updates are automatically installed when running the `run` scripts. However, you can update your repo manually using the command line.


## Git command line interface

1.  In a terminal, navigate to the cloned PyReconstruct repository: `cd /path/to/repo`

2.  Fetch changes from the remote: `git fetch`

3.  Pull changes into your local repository: `git pull`

(If there are conflicts and you'd like to reset everything to the most up-to-date version of the repository, you can hard reset from the remote main branch: `git fetch --all && git reset --hard origin/main`. Be thee forewarned: This will destroy any changes you've made to the local repository.)


<a id="uninstalling"></a>

# Uninstalling

If you'd like to uninstall PyReconstruct, simply delete the entire PyReconstruct repository on your local machine.
