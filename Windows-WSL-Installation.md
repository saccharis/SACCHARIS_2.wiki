Currently Windows Subsystem for Linux (WSL) is the preferred method of using SACCHARIS on a windows machine. If you have WSL2, you can run the Graphical User Interface (GUI) if you enable graphics support on WSL after installation. This guide will walk you through installing SACCHARIS on WSL. Installation will be done via command line interface (CLI). If you are new to this method of interacting with your computer, note that commands shown in codeblocks in the guide are meant to be copied into a terminal and run using the enter key, sometimes with substitutions (e.g. folder names). In particular, words inside angled brackets, <>, are meant to be replaced by what is described in the brackets. E.g. ``echo <username>`` would be replaced by ``echo alex`` when I execute a simple example echo command (echo simply prints the value it receives back to the terminal, hence the name) on my personal computer. 

## Step-by-step Installation

1. First make sure you have installed Windows Subsystem for Linux (WSL). Note that WSL2 is required to use the GUI through the linux subsystem. Microsoft has an introduction to installing and using WSL here: https://learn.microsoft.com/en-us/windows/wsl/about. 

2. With WSL installed, launch a WSL terminal window. This should show up in the start menu as "WSL", but if you can't find it you can also start a normal command prompt or powershell window (just search the start menu for these programs) and then launch WSL by typing the following into the command line and hitting enter:

    ```wsl```

3. Next we will install conda on WSL. We will be downloading a version appropriate for linux and your CPU architecture from 
https://www.anaconda.com/download#downloads. Most personal computers use the x86 architecture. If you are not sure what that means, you probably have an x86 computer and should use the x86 installer. At time of writing, the current download link is https://repo.anaconda.com/archive/Anaconda3-2024.02-1-Linux-x86_64.sh. Using this download link, we will download the installer file in WSL with a command that looks like this:

    ``wget <latest_linux_installer_url>``

    Which, at the time of writing, would look like this for an x86 machine:

    ```wget https://repo.anaconda.com/archive/Anaconda3-2024.02-1-Linux-x86_64.sh```
    
    Make sure to download the latest version of the installer to avoid extra updates after installation. 

    One the installer is downloaded, you can run the installer by running it, the command should look similar to this, though the date might differ with newer versions:

    ``./Anaconda3-2024.02-1-Linux-x86_64.sh``

    This should start the installation of conda and you will have to accept the licence agreement and confirm installation directory with the enter key.

> A note about `Permission denied` errors from bash:
If you receive an error along the lines of `~bash: ./Anaconda3-2024.06-1-Linux-x86_64.sh: Permission denied` when you try to run the installer shell script, the downloaded file probably doesn't have file permissions set to allow program execution. You can change permissions to allow the file owner( i.e. your user account) to run the file by running this command in the downloaded folder: `chmod 755 Anaconda3-2024.06-1-Linux-x86_64.sh`.
I recommend [reading up about file permissions](https://linuxhandbook.com/linux-file-permissions/) and modifying them with [the chmod command](https://linuxhandbook.com/chmod-command/), as this is a common stumbling block for beginners to the command line on linux systems.

After installation is finished, the terminal shell must be restarted to activate conda, which can be done either by opening a new WSL CLI window or with this command:

    ``source ~/.bashrc``

    Alternative options for conda installation include miniconda or mamba, which is left for advanced users who prefer more control over their setup and guides can be found on google.

4. With conda installed, we have to add the bioconda channel to be able to download SACCHARIS, instructions
from https://bioconda.github.io/ are reproduced below. Bioconda is a repository of software dedicated to biology and related scientific disciplines. 

    ```
    conda config --add channels defaults
    conda config --add channels bioconda
    conda config --add channels conda-forge
    conda config --set channel_priority strict
    ```

5. It's recommended to install SACCHARIS into a dedicated virtual environment to avoid compatibility issues with other 
software. You can learn more about using the conda package manager and virtual environments here:

    https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html


    With conda installed and the bioconda channel set up, you can easily install SACCHARIS directly into a brand-new dedicated virtual environment on the command line with this command:

    ``conda create -n saccharis_env saccharis``

    Alternately, you can activate an existing environment of your choice then download and install SACCHARIS with:

    ```
    conda activate <environment_name>
    conda install saccharis
    ```


6. Once SACCHARIS is installed you can start the CLI interface from command line with `saccharis` and you can start the gui with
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

The next steps are optional setup to allow the python pipeline to automatically render graph output via R. You can also use the [rsaccharis](https://github.com/saccharis/rsaccharis) rendering package independently on windows using RStudio, which some users prefer.

7. (OPTIONAL) Install R.
        Using conda, you can do this with: 

   ```conda install r-base ```

8. (OPTIONAL) Install "rsaccharis" rendering package.
    Activate R. CLI Command:

        R

    You should now be in an R CLI and be able to type R commands for installing packages.

    Install devtools if not installed already

        install.packages("devtools")

    Load devtools

        library(devtools)

    Install rsaccharis from github

        devtools::install_github("saccharis/rsaccharis")

## TROUBLESHOOTING


* If automatic rendering is not working, you might need to make "Rscript" available on the system PATH variable. 

    You can do this by adding your R binary directory to the path by adding a line similar to this to the end of your ~/.bashrc file:

        export PATH="$PATH:/path/to/R/directory/R-*.*.*/bin/"

    Make sure to replace the asterisks with your R version number and the correct installation path. You can edit the ~/.bashrc file with the following command and scroll to the bottom with the arrow keys to add the line above:

        nano ~/.bashrc

     If you don't know what this means, [here is a guide](https://www.digitalocean.com/community/tutorials/how-to-view-and-update-the-linux-path-environment-variable) explaining editing the PATH variable in more depth.

* If you get an import error when trying to run `saccharis-gui`, this probably means some shared system dependencies are missing.

    Example Error message:
    `ImportError: libGL.so.1: cannot open shared object file: No such file or directory`

    The solution is to install pyqt5 using your default linux OS package manager. Make sure to deactivate any conda environments you have set up before installing pyqt5 with the system package manager with this command:

    ```conda deactivate```

    In ubuntu, the following command should install pyqt5 and all required system dependencies:

    ```sudo apt-get install python3-pyqt5```

* If you get an error that says "cannot open display", `Error: Can't open display: :0`, or similar, the following troubleshooting steps from Microsoft may help diagnose this issue when running through GUI through WSL.
https://github.com/microsoft/wslg/wiki/Diagnosing-%22cannot-open-display%22-type-issues-with-WSLg

    In particular, check that your [x11 display socket](https://github.com/microsoft/wslg/wiki/Diagnosing-%22cannot-open-display%22-type-issues-with-WSLg#x11-display-socket) is set up correctly, as incorrect x11 forwarding can cause failure to launch the GUI on WSL.