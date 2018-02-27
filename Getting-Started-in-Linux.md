## Application Users:
#### AppImage:
* Download latest "MieSimulatorGUI_vX_XX.AppImage".
* Double-click or type ```./MieSimulatorGUI_v1_06.AppImage &``` to execute.

#### Compressed Application Package:
* Download latest "MieSimulatorGUI_vX_XX.tar.xz" and extract it to a folder of your choice.
* Double-click on "AppRun" or type ```./AppRun &``` to execute.

## Developers:
* To install on Ubuntu 16.04 or later, bring up a terminal window and type:
```
sudo apt-get update
sudo apt-get install gcc
sudo apt-get install libl1-mesa-dev
sudo apt-get install libglu1-mesa-dev
sudo apt-get install mesa-common-dev
```
* Download latest source code and copy it to a folder of your choice.
* Visit Qt downloads (https://www.qt.io/download), download and install Qt.
* Run Qt Creator and open "MieSimulator.pro" file.
* In the next Window, click "Configure Project"
* Select and Click "Build->Run qmake" and "Build->Build All", respectively.

If you get any errors, check whether Qt and its debugger is working properly (Generate a sample Qt program and run).