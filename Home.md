The wiki is still under construction (08/10/2025)<br>

<p align="center"><img src="https://github.com/VaSca92/NTMpy/blob/master/gui/img/logo_NTMpy.png" width="500" height="250" /></p>

## The Purpose of the Code
<p align="justify">
NTMpy is an open source code for the simulation of the 1D Two Temperature Model (TTM or 2TM) and 1D Three Temperature Model (TTM or 3TM). These models are often used in the physics of condensed matter, and in particular for experiments of ultrafast dynamics. The typical experiment consists in heating a material sample with a short laser pulse and measuring the reflectivity variation in the next few picoseconds using the pump-probe techniques. Detailed description of the physics underneath and the experimental method can be found in literature:</p>

* [Electron and lattice dynamics following optical excitation of metals](https://doi.org/10.1016/S0301-0104(99)00330-4) <br>

Considering the general case of a multi-layer material, the mathematical models are 

$$
\begin{cases}
C_{Ei}\cdot\rho_i\cdot\partial_t T_E = \partial_x(k_{Ei}\cdot\partial_xT_E)+G_{ELi}\cdot(T_L-T_E)+S(x,t)\\
C_{Li}\cdot\rho_i\cdot\partial_t T_L = \partial_x(k_{Li}\cdot\partial_xT_L)+G_{ELi}\cdot(T_E-T_L)
\end{cases}
$$

for the two temperature model, and

$$
\begin{cases}
C_{Ei}\cdot\rho_i\cdot\partial_t T_E = \partial_x(k_{Ei}\cdot\partial_xT_E)+G_{ELi}\cdot(T_L-T_E)+G_{ESi}\cdot(T_S-T_E)+S(x,t)\\
C_{Li}\cdot\rho_i\cdot\partial_t T_L = \partial_x(k_{Li}\cdot\partial_xT_L)+G_{ELi}\cdot(T_E-T_L)+G_{LSi}\cdot(T_S-T_L)\\
C_{Si}\cdot\rho_i\cdot\partial_t T_S = \partial_x(k_{Si}\cdot\partial_xT_S)+G_{ESi}\cdot(T_E-T_S)+G_{LSi}\cdot(T_L-T_S)
\end{cases}
$$

for the three temperature model. In the above equations <br>
* $T_E(x,t)$, $T_L(x,t)$, and $T_S(x,t)$ are temperature (subscripts recall Electron, Lattice, and Spin) <br>
* $\rho$ is the mass density in the $i$-th layer of material (the material properties are piecewise homogeneous) <br>
* $C_{Ki}$ and $k_{Ki}$ are the specific heat and thermal conductivity of the system $K = E,L,S$ in the $i$-th layer of material <br>
* $G_{KHi}$ is the thermal coupling coefficient between the system $K$ and $H$ (with $K,H\in \lbrace E,L,S\rbrace$) in the $i$-th layer <br>
* $S(x,t)$ is the energy generation/energy source <br>

<p align="justify">The resolution of the TTM equations often requires numerical methods. While several tools are available online (either free or paid), they generally require the user a decent programming skills or a relatively long learning time. The purpose of NTMpy is to provide a free, lightweight, and easy-to-use tool to solve the TMM equations for experimental physicist in ultrafast dynamics. </p>

## Structure of the Wiki
The [first page](https://github.com/VaSca92/NTMpy/wiki/0.-Getting-Started) of the wiki gives a quick introduction with example to both the GUI and the Python package with some simple example.<br>
The recommended workflow for the simulation is the following:</br>

<p align="center"><a href="https://github.com/VaSca92/NTMpy/wiki/1.-Material-Properties">set material properties</a> &rarr; <a href="https://github.com/VaSca92/NTMpy/wiki/2.-Heat-Source">set source properties</a> &rarr; <a href="https://github.com/VaSca92/NTMpy/wiki/3.-Run-the-Simulation">run simulation</a> &rarr; <a href="https://github.com/VaSca92/NTMpy/wiki/4.-Plots-and-Visualization">visualize results</a> &rarr; <a href="https://github.com/VaSca92/NTMpy/wiki/5.-Parameter-Fitting">fit parameters</a> (if necessary)</p>

<p align="justify"> Each step is described in a separate page of the wiki. NTMpy can be used either with a Graphical User Interface (GUI) or as Python package, writing the code you need. Each page of the guide presents the instructions for both the GUI and the Python package.</p>

Two extra pages are present:</br>
* [Other features](https://github.com/VaSca92/NTMpy/wiki/6.-Other-Features) include other available funcions, not usually needed for the experimentalist, available in the code
* [Files organization](https://github.com/VaSca92/NTMpy/wiki/7.-Files-Organization) describes the folder structure of the code, in case the user wants to retrieve some specific file or just explore the code

## Installation and dependencies

### Graphical User Interface
<p align="justify">The GUI does not require any installation. You can download the files on the repository and run on <code>launch.py</code> with Python to initialize the GUI. The GUI requires eel and jinja2, which can be installed using the command <code>pip install eel[jinja2]</code>.<br>
The other dependencies required to run the solver and visualize the results are <code>numpy</code>, <code>matplotlib</code>, <code>bspline</code> and <code>tqdm</code>. Each of these packages can be installed with the command <code>pip install</code> followed by the package name.</p>

### Python Package

## Further Development 

## Reference Material
A detailed description of NTMpy methods and validation is provided in the reference paper:<br>
[NTMpy: An open source package for solving coupled parabolic differential equations in the framework of the three-temperature model](https://www.sciencedirect.com/science/article/pii/S0010465521001028)<br>

<p align="justify">Consider that the paper refers to the <a href="https://github.com/udcm-su/NTMpy">ufficial release</a>, but the version developed on this repository has new features and some functions have different names, as described in this Wiki. In the next few subsections, the mathematical methods and validation, described in the paper, are briefly summarized.</p>

#### Mathematical Method
<p align="justify">
NTMpy uses a combination of finite element method (FEM), for the space discretization, and explicit Euler (EE) method, for the time evolution. The FEM uses splines as basis functions and the collocation method, i.e. impose the differential equation to be satisfied in a given set of points. The time step for the EE method is generated automatically considering the fastest modes obtainable in a realistic range of temperatures.</p>

#### Validation
<p align ="justify">
NTMpy validation is described in the reference paper: the validation includes comparison with analytical results for the linear case, a comparison with matlab <code>pdepe</code> function for the solution of the 2 temperature heat equation and with COMSOL for the transfer matrix method. Finally, NTMpy is also tested in real experiments, as reported in the reference paper. </p>

#### Citation
Please, cite the code using the reference [paper](https://www.sciencedirect.com/science/article/pii/S0010465521001028):</br>
```
@article{alber2020ntmpy,
    title={NTMpy: An open source package for solving coupled parabolic differential equations in the framework of the three-temperature model},
    author = {Lukas Alber and Valentino Scalera and Vivek Unikandanunni and Daniel Schick and Stefano Bonetti},
    journal = {Computer Physics Communications},
    year={2021},
    volume = {265},
    pages = {107990},
    issn = {0010-4655},
    doi = {https://doi.org/10.1016/j.cpc.2021.107990},
    url = {https://www.sciencedirect.com/science/article/pii/S0010465521001028}
}
```