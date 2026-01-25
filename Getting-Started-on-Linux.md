## Getting the MieSimulatorGUI App from GitHub:
### Compressed Application Package:
* Download the latest ["**MieSimulatorGUI_vX_X.tar.xz**"](https://github.com/VirtualPhotonics/MieSimulatorGUI/releases) file.
* Type
  * ```./MieSimulatorGUI_vX_X.sh &``` to execute (Version 1.1 and after) .
  * ```./MieSimulator_vX_X &``` to execute (Up to version 1.0.8).  
If Qt is not installed, you may have to install Qt. Bring up a terminal window and type: 
``` sudo apt install qt6-base-dev ```. Depending on your Linux distribution, you may need to grant execute permissions by running the command ```chmod 755 MieSimulator_vX_X```.

### AppImage:
* Download the latest ["**MieSimulatorGUI_vX_X.AppImage**"](https://github.com/VirtualPhotonics/MieSimulatorGUI/releases).
* Type ```chmod 755 MieSimulatorGUI_vX_X.AppImage```.
* If ```libfuse2t64``` library is not available, type ```sudo apt install libfuse2t64```.
* Double-click or type ```./MieSimulatorGUI_vX_X.AppImage &``` to execute.

## Getting the MieSimulatorGUI Source Code from GitHub:
### Installing Prerequisites
These instructions are for [Ubuntu](https://ubuntu.com/desktop) 16.04 or later. If you are using a different Linux distribution, adapt the syntax as needed.
* Update and install System Dependencies: Open a terminal and execute the following commands to ensure your compiler and graphics libraries are up to date.
``` 
sudo apt-get update
sudo apt-get install gcc
sudo apt-get install libgl1-mesa-dev
sudo apt-get install mesa-common-dev
sudo apt-get install build-essential
```
* [Install Qt 6](https://doc.qt.io/qt-6/linux.html): Use one of the following two methods:
   * **Terminal Installation:** Run the following command to install the development libraries and the IDE directly. `sudo apt install qt6-base-dev qtcreator`
   * **Manual Installation:** Visit the [Qt download page](https://www.qt.io/development/download-open-source) and select **Qt 6 Desktop gcc 64-bit** or a version compatible with your environment. Run the Installer and follow the setup prompts to install Qt 6. Ensure that the Qt Creator IDE is selected during the installation process.
* Obtain the Source Code: Use one of the following two methods:
  * **git Clone:** Clone the source code from GitHub using the command: `git clone https://github.com/VirtualPhotonics/MieSimulatorGUI.git`. This will create a 'MieSimulatorGUI' directory in your current directory.
  * **ZIP Download:** Navigate to the [GitHub repository](https://github.com/VirtualPhotonics/MieSimulatorGUI) and select Code > Download ZIP. Extract the files to your preferred directory.

### Building the Project
* Launch **Qt Creator** and open the "**MieSimulatorGUI.pro**" file.
* In the next window, select proper project kit and click **Configure Project**.
* Select **Build > Run qmake**, and then select **Build > Build Project "MieSimulatorGUI"** or press **CTRL+B**.

### Running Tests and the Application
* **To run tests**: Select **Tools > Tests > Run All Tests**.
* **To run the application**: Select **Build > Run** or press **CTRL+R**.

### Building and Running Tests from the Command Line
* Open **Terminal**
* From the root directory of the project (where **MieSimulatorGUI.pro** is located), run the following commands: 
```
chmod +x MieSimulatorGUI.pro
mkdir -p build
cd build
qmake ../MieSimulatorGUI.pro
make -j$(nproc)
cd test
chmod +x MieSimulatorGUI_test
./MieSimulatorGUI_test
```

_Note:_<br>
_- If you get lGL error, bring up a terminal window and type "sudo apt-get install libgl1-mesa-dev" to install "GL" library._<br>
_- If you get any errors, check whether Qt and its debugger is working properly (Generate a sample Qt program and run)._