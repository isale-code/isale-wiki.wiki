### Installation instructions for Windows Subsystem for Linux

First, install Windows Subsystem for Linux (WSL). This can be done from the Microsoft Store (recommended), or in Powershell:

    wsl --install

For further details, see:
https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-11-with-gui-support#1-overview

### Installation instructions for Ubuntu on WSL

WSL supports a variety of Linux distributions. In the Microsoft Store, a variety of Ubuntu versions are available. The version labelled "Ubuntu" is the latest stable version (at time of writing Ubuntu 22.04.2 - this version was tested). Download and install Ubuntu.

Ubuntu can also be installed from Powershell, see:
https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-11-with-gui-support#3-download-ubuntu

### Troubleshooting WSL and Ubuntu installation

**_WslRegisterDistribution Failed With Error: 0x80070032?_**

First, Check that WSL is enabled using _Turn Windows features on or off_.

1. Press Windows Key.
2. Type “Turn Windows Features on or off”.
3. Now click the application to open it.
4. In the “Windows Features” windows, locate “Windows Subsystem for Linux” and check the box next to it to enable it.

Second, check that Virtual Machine is enabled using _Turn Windows features on or off_.

1. Press the Windows Start button.
2. Type “Turn Windows Features”.
3. Click on the “Turn Windows Features” on or off application to open it.
4. Now, locate “Virtual Machine Platform” and check the box next to it. This will enable it.
5. Click Ok.

### Installing iSALE

First, install pre-requisites for iSALE (this installation guide is for the Python 3 version of iSALE-Dellen):

    sudo apt-get install build-essential gfortran g++ 

Second, install pre-requisites for pySALEPlot visualisation software:

    sudo apt-get install libpng-dev python3 python3-numpy python3-scipy python3-matplotlib python3-future

Note you will need to configure `--with-pysaleplot` to use pySALEPlot.

After installing these packages you are ready to [download and install iSALE-Dellen](Installation-instructions#installing-isale-dellen-for-scientific-use)

### Troubleshooting iSALE installation

In the majority of instances, I have found that installation fails during:

    make

while configuring the gnuTzip library. This is due to missing files _rpc/rpc.h_ and others.

A workaround I found is to place the missing libraries in the rpc directory from other distributions of the rpc library. To do this:

    sudo apt-get install libntirpc-dev

Then copy the .h files into the rpc directory from the ntirpc directory:

    sudo cp -r /usr/include/ntirpc/rpc /usr/include
    sudo cp -r /usr/include/ntirpc/misc /usr/include

There are two or three extra .h files called that are not in /rpc or /misc. These files can be copied directly. Just repeatedly run "make" to identify the files and copy them over.

    sudo cp /usr/include/ntirpc/<>.h /usr/include

