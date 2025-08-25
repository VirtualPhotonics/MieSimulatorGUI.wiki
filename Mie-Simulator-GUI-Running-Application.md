This document describes the inputs, outputs, and execution of the Mie Simulator GUI tool. It features one input panel (input selection panel) and five output panels (*µ*<sub>s</sub> (scattering), *µ*<sub>s</sub>' (reduced scattering), number density, phase function and scattering anisotropy panels) as shown below. 

![Mie-Application](/VirtualPhotonics/MieSimulatorGUI/wiki/images/Mie-Simulator-GUI-Running-Application-Panels.png)

## 1. Input Selection Panel
This panel lets users choose between a monodisperse distribution (uniform spherical particles) or a polydisperse distribution (spherical particles of varying sizes). Monodisperse distributions are used for analyzing spheres with similar attributes, like size and refractive index. In contrast, polydisperse distributions allow for simulations with diverse sphere attributes.

### Parameters for Mono-Disperse Selection:

* **Diameter:** The current version supports spheres with diameters ranging from 0.1nm to 300μm. The diameter (2 x Radius) must be entered in micrometers (μm). 

* **Concentration:** Enter the concentration as the number of spheres per cubic millimeter. The tool will display an error if the total volume of all spheres exceeds one cubic millimeter.

* **Volume Fraction:** This represents the ratio of the total sphere volume to the cubic volume. It's calculated by multiplying the sphere's concentration by its individual volume. An error message will appear if the volume fraction exceeds 1.

* **Adjusting Concentration/Volume Fraction After a Simulation:**  After running a simulation, a user can use the ±5 Margin slider to make minor adjustments to either the concentration or volume fraction to visualize how the results change.

* **Refractive index:** Users can specify the refractive index for both the sphere and the medium. The tool then calculates the relative refractive index. The sphere's refractive index can be either a real or a complex number. A complex refractive index indicates that the sphere absorbs light, with the negative imaginary component representing the absorption coefficient. The simulations use the sign convention defined by Van de Hulst (1957).
 
<div align="center">m<sub>sphere</sub> = m<sub>real</sub> – j m<sub>imag</div>

* **Wavelength:** Specify the wavelength in vacuum/air (λ<sub>vacuum</sub>) and the medium refractive index (n<sub>med</sub>). The tool converts these values. A user can define a range by setting the start and end wavelengths and a step size. To specify a single wavelength, set the "Start" and "End" values to be the same. This tool supports wavelengths from 50nm to 3000nm (3µm).

* **Plot Scale Y-Axis:** "Log10" selection will change the scale of the y-axis to log10. 

### Parameters for Polydisperse Selection:
Polydisperse distribution selection offers three distributions; “**Log Normal**”, “**Gaussian**” and “**Custom**”. 

Users can set the mean diameter, standard deviation, and number of spheres for the **Log-Normal** and **Gaussian** distributions. Clicking "Show Distribution" will display the number density distribution, which represents the number of spheres in a 1mm<sup>3</sup> volume. For these distributions, all spheres must have the same refractive index. This **Custom** option allows users to specify different refractive indexes for different spheres. Starting with Version 2.0, users can also specify the refractive index of the medium, which will override the value displayed in the GUI. For details and sample formats for the custom input file, please refer to the documentation [here](https://github.com/VirtualPhotonics/MieSimulatorGUI/wiki/Mie-Simulator-GUI-Sample-Infiles). 


### Run Simulation, Display Data, Save Data, and Close Buttons:
Click the "**Run Simulation**" button to compute the results. Use the "**Display Data**" button to show the results in a text window. The "**Save Data**" button allows users to save selected results. The "**Close**" button will close the application.. 

## 2. Number Density Panel

This panel graphically presents the number density of spheres *N*<sub>s</sub> [#/mm<sup>3</sup>] used in the simulation. To properly visualize the "Log-normal" distribution, select the "Log" radio button for the x-axis below the plot. The subsequent tab displays the 'Size Parameter' defined as 2π*R* *n*<sub>med</sub> / *λ*<sub>vacuum</sub> , where *R* [µm] denotes the particle radius, *n*<sub>med</sub>  the medium's refractive index, and *λ*<sub>vacuum</sub> [µm] is the wavelength in vacuum.     

## 3. *µ*<sub>s</sub> Panel

The Mie calculations provide three important efficiency factors: the scattering efficiency (*Q*<sub>sca</sub>), the extinction efficiency (*Q*<sub>ext</sub>), and the back-scattering efficiency (*Q*<sub>back</sub>) ([Mie Scattering Efficiencies](https://miepython.readthedocs.io/en/latest/02_efficiencies.html)). These dimensionless quantities combined with the particle's cross section area (π*R*<sup>2</sup>) yield the corresponding scattering cross section *C*<sub>sca</sub> [/mm<sup>2</sup>], extinction cross section *C*<sub>ext</sub> [/mm<sup>2</sup>] and back-scattering cross section *C*<sub>back</sub> [/mm<sup>2</sup>] [Van de Hulst 1957, Bohren and Huffman 1983]. The calculated cross sections are displayed across three separate tabs. 
For mono-disperse distribution, the scattering coefficient (*µ*<sub>s</sub>)  is simply the product of the scattering cross-section *C*<sub>sca</sub> and the number density *N*<sub>s</sub>.  For poly-disperse distributions the scattering coefficient is calculated using the [discrete particle model](https://www.osapublishing.org/ao/abstract.cfm?uri=ao-37-13-2788) (Schmitt, App. Opt., 37(13), 1998) detailed in Schmitt and Kumar.


## 4. Phase Function Panel

The phase function represents the angular distribution of scattered light.  The calculated results for the phase function are displayed in this panel using polar and linear plots. These plots are derived from the complex amplitude scattering matrix elements, *S*<sub>1</sub>, and  *S*<sub>2</sub> , which describe the transformation of incident electromagnetic field to far-field scattered field `[@VandeHulst1957; @Bohren1983]`. The wavelength slider enables the user to visualize the phase function or *S*<sub>1</sub> and *S*<sub>2</sub> data at a specific wavelength. To find the phase function or S1/S2 data for a particular wavelength, use the "wavelength slider". Users can also adjust the resolution of both the phase function and S1/S2 data by changing the "dtheta(dθ)" selection.

## 5.  Anisotropy (Scattering Asymmetry) Panel

The anisotropy (scattering asymmetry) panel displays the directional properties of the scattering phase function. The first tab presents the average cosine of the phase function (*g*), which quantifies the average scattering angle which indicates the prevalence of forward (*g*>0) vs backward scattering (*g*<0). The second tab provides the integrated forward and backward scattering fractions, offering a detailed analysis of the angular scattering distribution.

## 6. *µ*<sub>s</sub>' Panel (with *µ*<sub>s</sub>' Power Law Fitting Panel)

This panel shows the reduced scattering coefficient (*µ*<sub>s</sub>'), calculated as the product of the scattering coefficient (*µ*<sub>s</sub>) and (1-*g*). *µ*<sub>s</sub>' is crucial in various fields, particularly in biomedical optics, because it allows for the non-invasive quantification of tissue properties. Users can use "µs' Power Law Fitting"  tab to compute the fitting parameters that provide a simplified functional form for the wavelength dependence of *µ*<sub>s</sub>' as described in Steve L. Jacques's review paper (Jacques, Phys. Med & Bio., 58(14), 2013).  


Last edited: August 25, 2025