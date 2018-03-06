This document provides a brief description of inputs, outputs, and execution of the Mie Simulator GUI tool. If you want to know more about Mie, Bohren and Huffman's "Absorption and Scattering of Light by Small Particles" (1983) is a good reference. Scott Prahl also provides a short description of [Mie basics](https://github.com/scottprahl/miepython/blob/master/doc/miepython_basics.ipynb) and [Mie algorithm](https://github.com/scottprahl/miepython/blob/master/doc/miepython_algorithm.ipynb) in his [miepython](https://github.com/scottprahl/miepython) work. 

The Mie Simulator GUI tool has one input panel (input selection panel) and five output panels (µ<sub>s</sub>, µ<sub>s</sub>', number density, phase function and anisotropy panels) as shown below. 

![Mie-Application](/VirtualPhotonics/MieSimulatorGUI/wiki/images/Mie-Simulator-GUI-Running-Application-Panels.png)

## Input Selection Panel
First, users have to choose either Mono-Disperse (spherical particles of uniform size) or Polydisperse (spherical particles of different size) in this panel. 

### Parameters for Mono-Disperse Selection:

**Diameter:** The current version supports sphere diameters from 0.1nm to 300μm. The diameter of spheres must be specified in micrometers (μm). 

**Concentration/Volume Fraction:** Users can either specify concentration (number density) or volume fraction. The concentration must be specified as a number of spheres in a cubic millimeter. When the product of the concentration and the sphere volume exceeds one cubic millimeter, an error message will appear. The volume fraction that provides the ratio between total sphere volume and the cubic volume can be calculated by multiplying sphere concentration and sphere volume. When the volume fraction is greater than 1, an error message will appear. 

**Refractive index:** Users can input the refractive index of the sphere and the medium. The refractive index of the sphere can be either real or complex (real and imaginary). When it is complex, the ‘negative’ imaginary part is related to the non-dimensional representation of light absorption. We used following sign convention in our computations (van de Hulst 1957).
<p style="text-align:center">m<sub>sphere</sub> = m<sub>real</sub> – j m<sub>imag</pre></p>

**Wavelength:** Users can specify starting and ending wavelengths and wavelength step. A single wavelength can be assigned by specifying similar values to "Start" and "End" wavelengths. This tool is limited to wavelengths from 50nm to 3000nm (3µm).

### Parameters for Poly Disperse Selection:
Polydisperse allows three distributions; “**Log Normal**”, “**Gaussian**” and “**Custom**”. 

**Mean Diameter, Std. Deviation and Number of Spheres:**  Users can assign these parameters in LogNormal and Gaussian distribution selections. After setting parameters, users can click on "Show Distribution" button to check the number density distribution (number of spheres in a volume of 1mm3). In LogNormal and Gaussian setting, different spheres cannot have different refractive indexes.

**Custom:** This distribution allows users to input specific spherical parameters. Here, users have the freedom to specify different refractive indexes for different spheres. Details about custom infile format and samples are given [here](https://github.com/VirtualPhotonics/MieSimulatorGUI/wiki/Mie-Simulator-GUI-Sample-Infiles)

**Concentration/Volume Fraction, Refractive index and Wavelength**: These items have already been discussed in "Parameters for Mono-Disperse Selection"

### Run Simulation, Display Data, and Save Data Buttons:
Click on “Run Simulation” button to compute the results. Use “Display Data” button to display data in a text window or use “Save Data” button to save data. After running a simulation, if users want to introduce small changes, they can use the ±5Margin slider to increase or decrease the concentration or the volume fraction.

## Example
This example shows a single wavelength simulation for mono-disperse spheres with a complex refractive index. The results from the Mie Simulator GUI show excellent agreement with the [Scott Prahl's Mie Scattering Calculator](https://omlc.org/calc/mie_calc.html). 

#### Simulation parameters:
_Sphere Diameter: 1.0microns<br>_
_Refractive Index of Medium: 1.0<br>_
_Real Refractive Index of Sphere: 1.5<br>_
_Imaginary Refractive Index of Sphere: -0.5<br>_
_Wavelength: 632.8nm<br>_
_Number Density:1e8spheres/mm3<br>_
_Number of Angles: 360 (dtheta = π/360 = 0.5˚)_

![Mie-Application](/VirtualPhotonics/MieSimulatorGUI/wiki/images/Mie-Simulator-GUI-Running-Application-MieSimulator.png)

Comparison:

![Mie-Application](/VirtualPhotonics/MieSimulatorGUI/wiki/images/Mie-Simulator-GUI-Running-Application-DisplayData.png)

Edited: March 6, 2018