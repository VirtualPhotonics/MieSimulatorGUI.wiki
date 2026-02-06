## Example 1: Monodisperse Distribution (Single Wavelength) –Comparison with an alternative Mie Tool

This example presents a single-wavelength simulation for monodisperse spheres possessing a complex refractive index. The results from the Mie Simulator GUI demonstrate excellent agreement with Scott Prahl's [Mie Scattering Calculator](https://omlc.org/calc/mie_calc.html); minor discrepancies primarily attributed to rounding.

### Simulation parameters:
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
## Example 2: Polydisperse Distribution (Multi-Wavelength) – Scattering of Intralipid Phantoms

To demonstrate the tool's scientific utility, we considered the characterization of Intralipid, a standard tissue phantom in biomedical optics ([DiNinni2011](https://doi.org/10.1088/0031-9155/56/2/N01)). Based on Intralipid particle distribution profiles in the literature  [Raju2017](https://doi.org/10.1364/AO.56.001157), we assumed a polydisperse `Log Normal` particle distribution with a mean diameter of 0.22 $\text{µm}$ and a standard deviation of 0.37 $\text{µm}$. We set the refractive indices to 1.47 for the soybean oil droplets and 1.33 for the surrounding medium, while assigning a value of 101 to the `Num. sph. sizes` field. 

To analyze different concentrations ranging from 0.2% to 20% ([Aernouts2013](https://doi.org/10.1364/OE.21.032450), [vanStaveren1991](https://opg.optica.org/ao/fulltext.cfm?uri=ao-30-31-4507)), volume fractions were scaled using a baseline value of 0.227 for a 20% (w/w) Intralipid concentration ([Aernouts2013](https://doi.org/10.1364/OE.21.032450)). Upon executing the simulation across the 400–2250 $\text{nm}$ spectral range, `MieSimulatorGUI` calculates $\mu_{s}$, $\mu_{s}'$ and $g$. 


### Simulation parameters used to compare the equations in the plots with Eq. (1) in [Aernouts2013](https://doi.org/10.1364/OE.21.032450):
_Poly Disperse Distribution: Log Normal<br>_
_Mean Diameter: 0.22 microns<br>_
_Std. Deviation: 0.37 microns<br>_
_Number of Sph. Sizes: 101<br>_
_Refractive Index of Medium: 1.33<br>_
_Real Refractive Index of Sphere: 1.47<br>_
_Imaginary Refractive Index of Sphere: 0<br>_
_Wavelength: 500 nm to 2250 nm in 10 nm steps<br>_
_Volume Fraction: 0.227 (20% IL)<br>_
_Number of Angles: 360 (dtheta = π/360 = 0.5˚)_

![Mie-Example2](/VirtualPhotonics/MieSimulatorGUI/wiki/images/Mie-Simulator-GUI-Running-Application2-MieSimulator.png)

![Mie-Example2](/VirtualPhotonics/MieSimulatorGUI/wiki/images/Mie-Simulator-GUI-Running-Application2-OPs.png)

### Simulation parameters for comparing Eqs. (12) and (13) in [van Staveren (1991)](https://opg.optica.org/ao/fulltext.cfm?uri=ao-30-31-4507):
_Poly Disperse Distribution: Log Normal<br>_
_Mean Diameter: 0.22 microns<br>_
_Std. Deviation: 0.37 microns<br>_
_Number of Sph. Sizes: 101<br>_
_Refractive Index of Medium: 1.33<br>_
_Real Refractive Index of Sphere: 1.47<br>_
_Imaginary Refractive Index of Sphere: 0<br>_
_Wavelength: 400 nm to 1100 nm in 10 nm steps<br>_
_Volume Fraction: 0.1135 (10% IL)<br>_
_Number of Angles: 360 (dtheta = π/360 = 0.5˚)_

![Mie-Example2](/VirtualPhotonics/MieSimulatorGUI/wiki/images/Mie-Simulator-GUI-Running-Application3-MieSimulator.png)

![Mie-Example2](/VirtualPhotonics/MieSimulatorGUI/wiki/images/Mie-Simulator-GUI-Running-Application3-OPs.png)



While the selected volume fractions may exceed independent scattering limits established in the literature ([Tien1987](https://doi.org/10.1615/AnnualRevHeatTransfer.v1.30), [Galy2020](https://doi.org/10.1016/j.jqsrt.2020.106924), [Yalcin2022](https://doi.org/10.1021/acsphotonics.2c00664)), the results show strong agreement with established bulk scattering properties ([Aernouts2013](https://doi.org/10.1364/OE.21.032450), [vanStaveren1991](https://opg.optica.org/ao/fulltext.cfm?uri=ao-30-31-4507)). The slight differences may be attributed to dependent scattering, as well as discrepancies between the actual Intralipid particle distribution and our assumed `Log Normal` distribution.

Last edited: Feb 6, 2026