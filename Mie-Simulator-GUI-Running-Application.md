This document describes the inputs, outputs, and execution of the Mie Simulator GUI. As illustrated below, the interface consists of a single input selection panel and five distinct output panels: number density, scattering (*µ*<sub>s</sub>), phase function, reduced scattering (*µ*<sub>s</sub>') and anisotropy (Scattering Asymmetry). 

![Mie-Application](/VirtualPhotonics/MieSimulatorGUI/wiki/images/Mie-Simulator-GUI-Running-Application-Panels.png)

## 1. Input Selection Panel
This panel allows users to define the physical properties of particles and the medium for Mie simulations. It supports both **Monodisperse** (uniform) and **Polydisperse** (variable) particle distributions across single wavelengths or spectral ranges.

### Distribution Selection

Users must first select the type of particle distribution:

* Monodisperse: All spheres share the same diameter and refractive index.
* Polydisperse: Spheres vary in size and/or attributes. This mode supports three models:
  1.  **Log-normal:** Defined by mean diameter and standard deviation for skew-normal distribution (It is common distribution in particle systems).
  2.  **Gaussian:** Defined by mean diameter and standard deviation for symmetric, "bell-curve" distributions.
  3.  **Custom:** Allows for user-defined distributions via an external file. This is the only mode that supports varying refractive indices for different spheres within the same simulation.

### Physical Dimensions and Concentration

These parameters define the size and density of the particles in the simulation volume.

* **Diameter ($d$):**
  * **Range:** $0.1\text{ nm}$ to $300\text{ µm}$. Inputs must be entered in micrometers (µm).
* **Sphere Concentration (Conc):** Enter the number of spheres per cubic millimeter ($\text{spheres/mm}^3$).
* **Volume Fraction (Vol Frac):** Represents the ratio of the volume occupied by particles to the total solution volume. for polydisperse systems, this is the sum of the volumes of all individual spheres per unit volume. The upper limit of the volume fraction is $\frac{\pi}{3\sqrt{2}}$ (~0.74). This ensures the volume fraction does not exceed the maximum packing factor for monodisperse spheres (hexagonal close-packed cubic).

**Note on Accuracy:** MieSimulatorGUI uses the Independent Scattering Approximation. This framework assumes particles are far enough apart to ignore coherent interactions. Accuracy decreases in concentrated regimes. Starting with v2.0, the tool will trigger a warning if your inputs exceed the physical limits of this approximation.

### Refractive Index

The tool uses the relative refractive index computed from the sphere and its surrounding medium. 

* **Medium Refractive Index (n<sub>med</sub>):** The refractive index of the surrounding medium.
* **Sphere Refractive Index (m<sub>sphere</sub>):** The refractive index of the sphere can be a real or complex number. A non-zero m<sub>imag</sub> indicates the sphere absorbs light. Following the Van de Hulst (1957) sign convention, m<sub>sphere</sub> is given by.
   <div align="center">m<sub>sphere</sub> = m<sub>real</sub> – j m<sub>imag</div>
* **Custom Inputs:** In Custom polydisperse mode, you can assign unique refractive indices to different spheres using the formats found in the `CustomDataSamples` folder.

### Wavelength Selection
Define the spectral range for the simulation. The tool supports the primary biomedical and atmospheric windows.
 * **Range:** $50\text{ nm}$ to $3000\text{ nm}$ ($3\text{ µm}$).
 * **Single Wavelength:** Set the `Start` and `End` values to the same number.
 * **Spectral Sweep:** Define a `Start`, `End`, and `Step` size to see how scattering properties evolve across a spectrum.

### Advanced Controls and Visualization
* **±5 Margin Slider:** After a simulation, use this to make minor adjustments to concentration or volume fraction to observe real-time changes in results without re-entering data.
* **Plot Scale Y-Axis:** Switch to `Log10` scale to better visualize high-dynamic-range data on the vertical axis..
* **Show Distribution:** (Polydisperse only) Displays the number density distribution ($1\text{ mm}^3$ volume) based on your mean and standard deviation inputs.

### Action Buttons:
* **Run Simulation:** Computes the Mie scattering results based on current inputs.
* **Display Data:** Opens a text window showing the raw numerical results.
* **Save Data:** Exports selected simulation results to a text file.
* **Close:** Exits the application.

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