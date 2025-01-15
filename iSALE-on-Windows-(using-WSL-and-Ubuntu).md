### Installation instructions for Windows Subsystem for Linux

First, install Windows Subsystem for Linux (WSL). This can be done from the Microsoft Store (recommended), or in Powershell:

```shell
wsl --install
```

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

```bash
sudo apt-get install build-essential gfortran g++ 
```

Second, install pre-requisites for pySALEPlot visualisation software. You can either install these with `apt-get`:

```bash
sudo apt-get install libpng-dev python3 python3-numpy python3-scipy python3-matplotlib python3-future
```

Or, you can create a `conda` environment, and install them in there using `conda` or `pip`. For example:

```bash
conda create -n iSALE python=3.11
conda activate iSALE
pip install -r requirements.txt
```

Note you will need to configure `--with-pysaleplot` to use pySALEPlot.

After installing these packages you are ready to [download and install iSALE-Dellen](Installation-instructions#installing-isale-dellen-for-scientific-use)

### Troubleshooting iSALE installation

In the majority of instances, I have found that installation fails during:

```bash
make
```

while configuring the gnuTzip library. This is due to missing libraries _rpc/rpc.h_ and others.

However, the required libraries are available within ntirpc. First install ntirpc:

```bash
sudo apt-get install libntirpc-dev
```

Then, specify the location of ntirpc in your C-path in the "make" command, i.e.:

    C_INCLUDE_PATH=/usr/include/ntirpc:$C_INCLUDE_PATH make

Then complete the install with:

```bash
make install
```

### Troubleshooting

#### [rpc.h](https://github.com/isale-code/iSALE2D/issues/33) bug

This is a known bug with Dellen that will be fixed in future releases. See also, [issue #18](https://github.com/isale-code/iSALE2D/issues/18) for more information on possible ways to fix it.

#### [make recursive errors/Python not compiling](https://github.com/isale-code/iSALE2D/issues/31) bug & the Python Environment

Python versions 3.12 and above are not recommended. 3.11 is the version that has been confirmed to work.

> I can confirm I have successfully built the Python environment using [`uv`](https://docs.astral.sh/uv/getting-started/installation/#homebrew) as well, if you would like to use it. - jgd10.
