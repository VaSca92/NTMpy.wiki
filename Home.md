<p align="center"><img src="https://github.com/VaSca92/NTMpy/blob/master/gui/img/logo_NTMpy.png" width="500" height="250" /></p>

## The Purpose of the Code
NTMpy is an open source code for the simulation of the 1D Two Temperature Model (TTM or 2TM) and 1D Three Temperature Model (TTM or 3TM). These models are often used in the physics of condensed matter, and in particular for experiments of ultrafast dynamics.<br>
The mathematical model are 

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
* $S(x,t)$ is the energy generation/ source <br>

## Structure of the Wiki
## Graphical User Interface
### Installation
## Python Package
### Installation
## Further Development 
## Reference and Validation
## Citation