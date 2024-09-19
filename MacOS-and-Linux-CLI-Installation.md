MacOS and linux are both UNIX compatible systems which are supported by conda, bioconda, and the required dependencies. Installation is broadly similar between both platforms. Note that **Apple silicon** (e.g. Macbooks with M1, M2, or M3 chips) **is not natively supported** by all dependencies and SACCHARIS will not work unless used with a compatibility layer such as Rosetta 2 on computers with Apple silicon. If you prefer, installation can be performed via a Graphical User Interface (GUI) through Anaconda Navigator. This guide will walk you through installing SACCHARIS via command line (CLI). If you are new to this method of interacting with your computer, note that commands shown in codeblocks in the guide are meant to be copied into a terminal and run using the enter key, sometimes with substitutions (e.g. folder names). In particular, words inside angled brackets, <>, are meant to be replaced by what is described in the brackets. E.g. ``echo <username>`` would be entered as ``echo alex`` when I execute a simple example echo command (echo simply prints the value it receives back to the terminal, hence the name) on my personal computer. 

1. First we will install conda. Begin by downloading a version appropriate for your operating system and your CPU architecture from 
https://www.anaconda.com/download#downloads. Most personal computers use the x86 architecture, with a notable exception of the latest apple silicon (e.g. M1, M2, and M3 Apple notebooks). If you are not sure what that means, you probably have an x86 computer and should use the x86 installer.

    Once the download is complete, run the installer and install conda.

    > A note about `Permission denied` errors from bash:
If you receive an error along the lines of `~bash: ./Anaconda3-2024.06-1-Linux-x86_64.sh: Permission denied` when you try to run the installer shell script, the downloaded file probably doesn't have file permissions set to allow program execution. You can change permissions to allow the file owner( i.e. your user account) to run the file by running this command in the downloaded folder: `chmod 755 Anaconda3-2024.06-1-Linux-x86_64.sh`.
I recommend [reading up about file permissions](https://linuxhandbook.com/linux-file-permissions/) and modifying them with [the chmod command](https://linuxhandbook.com/chmod-command/), as this is a common stumbling block for beginners to the command line on linux systems.


    Alternative options for conda installation include miniconda or mamba, which is left for advanced users who prefer more control over their setup and guides can be found on google or official documentation. The [mamba](https://mamba.readthedocs.io/en/latest/installation/mamba-installation.html) package manager is faster than conda at installing software, particularly helpful for older or less powerful hardware, but as it is a third party reimplementation of conda it may not be available in all institutional settings and comes with no support from the anaconda organization.

2. With conda installed, we have to add the bioconda channel to be able to download SACCHARIS, instructions
from https://bioconda.github.io/ are reproduced below. Bioconda is a repository of software dedicated to biology and related scientific disciplines. Open a terminal and execute the following commands:

    ```
    conda config --add channels defaults
    conda config --add channels bioconda
    conda config --add channels conda-forge
    conda config --set channel_priority strict
    ```

3. It's recommended to install SACCHARIS into a dedicated virtual environment to avoid compatibility issues with other 
software. You can learn more about using the conda package manager and virtual environments here:

    https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html

    With conda installed and the bioconda channel set up, you can easily install SACCHARIS directly into a brand-new dedicated virtual environment on the command line with this command:

    ``conda create -n saccharis_env saccharis``

    Alternately, you can activate an existing environment of your choice then download and install SACCHARIS with:

    ```
    conda activate <environment_name>
    conda install saccharis
    ```

4. Once SACCHARIS is installed you can start the CLI interface from a command line/terminal with `saccharis` and you can start the gui with
`saccharis-gui` (assuming WSL2 with graphics is enabled), after activating the environment.

    Starting SACCHARIS CLI:
    ``` 
    conda activate saccharis_env
    saccharis --help
    ```

    Starting SACCHARIS GUI:
    ```
    conda activate saccharis_env
    saccharis-gui
    ```

The next steps are optional setup to allow the python pipeline to automatically render graph output via R. You can also use the [rsaccharis](https://github.com/saccharis/rsaccharis) rendering package independently using RStudio, which some users prefer.

5. (OPTIONAL) Install R.
        Using conda, you can do this with: 

   ```conda install r-base ```

6. (OPTIONAL) Install "rsaccharis" rendering package in R.
    Activate R. CLI Command:

        R

    You should now be in an R CLI and be able to type R commands for installing packages.

    Install devtools if not installed already

        install.packages("devtools")

    Load devtools

        library(devtools)

    Install rsaccharis from github

        devtools::install_github("saccharis/rsaccharis")

7. (TROUBLESHOOTING) 

* If automatic rendering is not working, you might need to make "Rscript" available on the system PATH variable. 

    You can do this on linux by adding your R binary directory to the path by adding a line similar to this to the end of your ~/.bashrc file:

        export PATH="$PATH:/path/to/R/directory/R-*.*.*/bin/"

    Make sure to replace the asterisks with your R version number and the correct installation path. You can edit the ~/.bashrc file with the following command and scroll to the bottom with the arrow keys to add the line above:

        nano ~/.bashrc

     If you don't know what this means, [here is a guide for linux](https://www.digitalocean.com/community/tutorials/how-to-view-and-update-the-linux-path-environment-variable) and [here is a guide for macOS](https://techpp.com/2021/09/08/set-path-variable-in-macos-guide/) explaining editing the PATH variable in more depth.

 
 
* If you get an import error when trying to run `saccharis-gui`, this probably means some shared system dependencies are missing.

    Example Error message:
    `ImportError: libGL.so.1: cannot open shared object file: No such file or directory`

    The solution is to install pyqt5 using your default linux OS package manager. Make sure to deactivate any conda environments you have set up before installing pyqt5 with the system package manager with this command:

    ```conda deactivate```

    In ubuntu, the following command should install pyqt5 and all required system dependencies:

    ```sudo apt-get install python3-pyqt5```
