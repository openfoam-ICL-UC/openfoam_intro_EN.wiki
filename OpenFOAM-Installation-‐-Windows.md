## Windows

The most flexible and powerful way to install OpenFOAM on Windows is to install it directly within a Linux distribution inside the "Windows Subsystem for Linux" virtual machine. Additionally, we will install the Windows Terminal graphical interface to facilitate interaction with the Unix command line in Linux.

### Installing Windows Subsystem for Linux (WSL)

Windows Subsystem for Linux (WSL) allows you to install Linux distributions within Windows as a development environment. The following page is the official Microsoft tutorial for installing Windows Subsystem for Linux. These instructions install the default distribution, Ubuntu, which is suitable for subsequently installing OpenFOAM.

[Installing Linux on Windows with WSL](https://learn.microsoft.com/en-us/windows/wsl/install)

If you have never used the Linux command line or want to ensure that you configure your WSL correctly, we recommend the following tutorial (30 minutes):

[Training: Introduction to Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/about?source=recommendations)

If you haven't done so already, the first time you open Ubuntu in Windows Subsystem for Linux, you will need to create a user and password. If you encounter any issues, visit the following page: [Setting up Ubuntu on WSL](https://learn.microsoft.com/en-us/windows/wsl/setup/environment#set-up-your-linux-username-and-password)

### Installing Visual Studio Code with the WSL Extension

Visual Studio Code is a development environment that can be used for multiple languages. It is highly optimized and has become the standard in scientific programming. The capabilities of the editor can be enhanced with extensions, the most important of which is "WSL" which allows connecting the Windows editor graphical interface with the Windows Subsystem for Linux.

Follow the instructions on the following Microsoft Learn page to install Visual Studio Code with the WSL extension: [Visual Studio Code with WSL Extension](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode)

### Installing Windows Terminal

In addition to Visual Studio Code, Windows Terminal is an invaluable tool for managing your Windows Subsystem for Linux distribution. To install it, follow the instructions in the optional subsection ["Instalación de Terminal Windows (opcional)](https://learn.microsoft.com/es-es/windows/wsl/tutorials/wsl-vscode#install-windows-terminal-optional)

### Installing OpenFOAM in WSL

Now that we have WSL, we can use the easiest and most robust way to install OpenFOAM from Linux, which is to use the package manager apt-get to install a precompiled version of OpenFOAM.

1. Use Windows Terminal to open the WSL terminal.

2. Update the certificates of your Ubuntu distribution:

`sudo apt-get install ca-certificates`

`sudo apt-get update`

3. Add the OpenFOAM repository using the command:

`curl https://dl.openfoam.com/add-debian-repo.sh | sudo bash`

4. Update the repository information once more:

`sudo apt-get update`

5. Install the latest version of OpenFOAM. For this workshop:

`sudo apt-get install openfoam2406-default`

## Installing ParaView

ParaView is a visualization software for computational mechanics simulation results. This software is not installed by default in OpenFOAM, and it is necessary to visualize and analyze the results.

### Compatibility of Graphical Interfaces in WSL

To run graphical interfaces from WSL, you need to update the drivers for your video card. In the following section of the official Microsoft documentation for WSL, you will find links to download the appropriate drivers for your video card (Intel, NVIDIA, or AMD):

[Installation of GUI Application Support](https://learn.microsoft.com/en-us/windows/wsl/tutorials/gui-apps#install-support-for-linux-gui-apps)

### Direct Installation of ParaView Using the apt Package Manager

ParaView installation is done directly by typing the following line in the WSL Windows Terminal:

`sudo apt install paraview`
