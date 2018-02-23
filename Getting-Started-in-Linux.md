### Application Users:
* Download latest "MieSimulatorGUIxxx.appImage" and double click

### Developers:
* To install on Ubuntu 16.04 or later, bring up a terminal window and type:
```
sudo apt-get update
sudo apt-get install gcc
sudo apt-get install libl1-mesa-dev
sudo apt-get install mesa-common-dev
```
* Download latest source code and copy it to a folder of your choice.
* Download and install Qt (https://www.qt.io/download)
* Run Qt Creator and open "MieSimulator.pro" file.
* In the next Window, click "Configure Project"
* Select and Click Build->Run qmake and Build->Build All

If you get any errors, check wheteher Qt and its debugger is working properly (Generate a sample Qt program and run).
