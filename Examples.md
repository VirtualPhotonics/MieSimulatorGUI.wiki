### Example 1: Monodisperse Distribution (Single Wavelength) –Comparison with an alternative Mie Tool

This example presents a single-wavelength simulation for monodisperse spheres possessing a complex refractive index. The results from the Mie Simulator GUI demonstrate excellent agreement with Scott Prahl's [Mie Scattering Calculator](https://omlc.org/calc/mie_calc.html); minor discrepancies primarily attributed to rounding.

#### Simulation parameters:
_Sphere Diameter: 1.0microns<br>_
_Refractive Index of Medium: 1.33<br>_
_Real Refractive Index of Sphere: 1.5<br>_
_Imaginary Refractive Index of Sphere: -0.5<br>_
_Wavelength: 632.8nm<br>_
_Number Density: 1e8spheres/mm3<br>_
_Number of Angles: 360 (dtheta = π/360 = 0.5˚)_

![Mie-Example1](/VirtualPhotonics/MieSimulatorGUI/wiki/images/Mie-Simulator-GUI-Running-Application-MieSimulator.png)

Comparison:

![Mie-Example1](/VirtualPhotonics/MieSimulatorGUI/wiki/images/Mie-Simulator-GUI-Running-Application-DisplayData.png)

--------------------------------------------------------------------------------------------------
### Example 2: Polydisperse Distribution (Multi-Wavelength) – Scattering of Intralipid Phantoms

To demonstrate the tool's scientific utility, we characterize Intralipid 20%, a standard tissue phantom used in biomedical optics ([DiNinni2011](https://doi.org/10.1088/0031-9155/56/2/N01)). Intralipid 20% (w/w) corresponds to a volume fraction of 0.227 ([Aernouts2013](https://doi.org/10.1364/OE.21.032450)). Following [Raju2017](https://doi.org/10.1364/AO.56.001157), we assumed a mean particle diameter and standard deviation of 0.22 µm and 0.4 µm, respectively.

#### Simulation parameters:
_Poly Disperse Distribution: Log Normal<br>_
_Mean Diameter: 0.22 microns<br>_
_Std. Deviation: 0.4 microns<br>_
_Number of Sph. Sizes: 101<br>_
_Refractive Index of Medium: 1.33<br>_
_Real Refractive Index of Sphere: 1.47<br>_
_Imaginary Refractive Index of Sphere: 0<br>_
_Wavelength: 600 nm to 1000 nm in 10 nm steps<br>_
_Volume Fraction: 0.227 <br>_
_Number of Angles: 360 (dtheta = π/360 = 0.5˚)_

![Mie-Example2](/VirtualPhotonics/MieSimulatorGUI/wiki/images/Mie-Simulator-GUI-Running-Application2-MieSimulator.png)

![Mie-Example2](/VirtualPhotonics/MieSimulatorGUI/wiki/images/Mie-Simulator-GUI-Running-Application2-DisplayData.png)

Even though these values may deviate from independent scattering approximation, they remain comparable to experimental data ([Aernouts2013](https://doi.org/10.1364/OE.21.032450)) and can be exported as text data files for further analysis.
