## Version 2.0
* ### Installers 

  * **Windows Installer:** [MieSimulatorGUI_v2_0.exe](https://github.com/VirtualPhotonics/MieSimulatorGUI/releases/download/Version_2.0/MieSimulatorGUI_v2_0.exe)  

  * **MacOS Installer:** [MieSimulatorGUI_v2_0.app.zip](https://github.com/VirtualPhotonics/MieSimulatorGUI/releases/download/Version_2.0/MieSimulatorGUI_v2_0.app.zip)  

* ### Stand-alone Packages
  * **Windows Compressed Application Package:** [MieSimulatorGUI_v2_0.zip](https://github.com/VirtualPhotonics/MieSimulatorGUI/releases/download/Version_2.0/MieSimulatorGUI_v2_0.zip)

  * **MacOS Disk Image:** [MieSimulatorGUI_v2_0.dmg](https://github.com/VirtualPhotonics/MieSimulatorGUI/releases/download/Version_2.0/MieSimulatorGUI_v2_0.dmg)

 <!--- * **Linux AppImage:** [MieSimulatorGUI_v1_3-x86_64.AppImage](https://github.com/VirtualPhotonics/MieSimulatorGUI/releases/download/Version_2.0/MieSimulatorGUI_v2_0-x86_64.AppImage) -->

## Source Codes 
  * **Visit** [Latest Releases](https://github.com/VirtualPhotonics/MieSimulatorGUI/releases)

## Getting Started 
* [Windows](https://github.com/VirtualPhotonics/MieSimulatorGUI/wiki/Getting-Started-in-Windows)
<!---* [Linux](https://github.com/VirtualPhotonics/MieSimulatorGUI/wiki/Getting-Started-in-Linux)  -->
* [MacOS](https://github.com/VirtualPhotonics/MieSimulatorGUI/wiki/Getting-Started-in-Mac)

## Release Notes
* Upgraded from Qt 5 to Qt 6 (version 6.2.4).
* Upgraded from QCustomPlot from version 2.0.1 to version 2.1.1
* Replaced the Qwt library with QCustomPlot for the polar plot and the QSlider for vertical sliders. Users can now zoom and hover over the polar plot to view values on the curve. This replacement eliminated the requirement of using the Qwt library.  
* Implemented unit tests for all C++ computational functions. The project structure now includes separate directories for application code (app/) and tests (test/), each with its own project file (.pro) to ensure independent and streamlined builds.
* Added push buttons to save each plot as a .png, .jpg, .bmp, or .pdf file.
* Corrected a bug in the forward/backward scattering percentage calculation. The angle range was previously set from 0 to 179 degrees for forward scattering but is now correctly defined as 0 to 180 degrees, resolving a slight discrepancy in the reported percentages. 
* Fixed tab spacing in saved phase function data.
* Updated the code to read a new column that contains the information of medium refractive indices in the "Custom" selection. Also added two sample files: CustomSample3.txt and CustomSample4.txt.
* Changed the coefficient in the power law equation from 'a' to 'A'