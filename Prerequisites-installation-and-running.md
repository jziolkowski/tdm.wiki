## TDM requires the following software to be installed on your computer:

### 1. [Python 3.5+](https://www.python.org/downloads/) (refer to installation instructions applicable to your operating system)

NOTE for Windows users: 
Using the Python version available in the app store is NOT recommended. When installing Python, it is recommended to elevate your user privileges and install for everyone; this helps because Python is easily accessible on (usually) C:\Python3<x>, which makes it easier to use the terminal to install the required packages

### 1a. PIP (the Package installation tool)
Comes standard on Windows installs, on Linux you might need to install it separately. Make sure to install python3-pip, if your distribution still ships Python2 to avoid version mismatch

### 2. [PyQt5](https://pypi.org/project/PyQt5/), at least 5.12

#### Linux (including Raspberry Pi)
Open a terminal of your choice and do:

    python3 -m pip install PyQt5

#### Windows:
Run cmd.exe (Win+R, type cmd.exe, press ENTER). Here's why the installation path tip from above comes handy.

    C:\<full path to python3 folder>\python.exe -m pip install PyQt5

This will install the Python bindings for QT, the GUI toolkit of TDM.
### 3. [Paho-Mqtt](https://pypi.org/project/paho-mqtt/)
Same as above:

    <python executable> -m pip install paho-mqtt


### 4. (Optional) PyQtWebEngine
This package allows you to open Tasmota's WebUI directly inside TDM as a tab. Without it, the WebUI will open in your default Web browser. To install follow the instructions above but for this package:

    <python executable> -m pip install PyQtWebEngine

### 5. Since TDM is not packaged on pypi (yet), you need to either clone it from GitHub, or download a ZIP file of the current version. In either case, to run TDM

#### Linux
In terminal, cd into the directory of the application and simply do
    
    python3 tdm.py

#### Windows
You can run it from cmd.exe and issue this command:

    cd into the TDM directory
    C:\<python3 path>\pythonw.exe tdm.py

Another option is adding a shortcut to the desktop, pointing to 

    C:\<python3 path>\pythonw.exe <path to TDM>

If any of these paths contain spaces, you must enclose that path in " "

Set the working directory to the directory where TDM is
    
