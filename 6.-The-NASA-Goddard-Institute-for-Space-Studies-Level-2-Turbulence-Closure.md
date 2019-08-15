<h1 align="center"> The NASA Goddard Institute for Space Studies Level 2 Turbulence Closure </h1>

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The GISS model was developed at the NASA Goddard Institute for Space Studies, and, and is briefly summarized here. Further details of this model are presented in Canuto et al. (2001; 2002). A. Howard and V. Canuto of GISS provided the one-dimensional code.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;In this local Reynolds stress model, temperature, scalar, and momentum diffusivities are parameterized as follows:

![$image 1$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/6_NASA/NASA_Eq1.png)

where _R_ is the density ration given by

![$image 2$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/6_NASA/NASA_Eq2.png)

_N_ is the Brunt-Vaisala frequency given by

![$image 3$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/6_NASA/NASA_Eq3.png)

Ri<sup>T</sup> is a gradient Richardson number where both large-scale (resolved) and small-scale (unresolved) flow contributes to the vertical shear &Sigma;<sup>2</sup><sub>T</sub> = &Sigma;<sup>2</sup> + &Sigma;<sup>'2</sup>:

![$image 4$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/6_NASA/NASA_Eq4.png)

and **e** is the turbulent kinetic energy dissipation rate. The resolved wind-driven shear makes the dominant contribution to Ri<sup>T</sup> in the mixed layer while the unresolved shear, resulting primarily from internal waves, makes the dominant contribution in the interior ocean. Given the dominance of unresolved shear in the interior ocean, the GISS model specifies Ri<sup>T</sup> as a function of the density ratio:

![$image 5$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/6_NASA/NASA_Eq5.png)

so that the interior ocean parameterization of the diffusivity coefficients become:

![$image 6$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/6_NASA/NASA_Eq6.png)

This mixing model is valid for the following four cases (Canuto _et al_., 2002): doubly stable (&part;_T_ / &part;_z_ > 0, &part;_S_ / &part;_z_ < 0, _R_ < O, _Ri<sub>T</sub>_ > 0), doubly unstable (&part;_T_ / &part;_z_ < 0, &part;_S_ / &part;_z_ > 0, _R_ > O, _Ri<sub>T</sub>_ < 0), salt fingering (&part;_T_ / &part;_z_ > 0, &part;_S_ / &part;_z_ > 0, _R_ > 0, _Ri<sub>T</sub>_ > 0), and diffusive convection (&part;_T_ / &part;_z_ < 0, &part;_S_ / &part;_z_ < 0, _R_ > O, _Ri<sub>T</sub>_ > 0).

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To implement the model, the diffusivities are represented by the following functional forms:

![$image 7$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/6_NASA/NASA_Eq7.png)

where &Gamma;<sub>M</sub>, &Gamma;<sub>T</sub>, &Gamma;<sub>S</sub> represent mixing efficiencies, t = 2_E_/**e**, with _E_ representing turbulent kinetic energy, is the dynamical timescale, and _S_<sub>M</sub>, _S_<sub>T</sub>, _S_<sub>S</sub> are structure functions. It is then necessary to evaluate the functions _E_, **e**, &Gamma;, and _S_ to derive the diffusivity profiles. This is achieved in the GISS model by deriving and solving the equations for second order moments. Details of this procedure are presented in Canuto et al., 2002). It must be emphasized that the model is solved differently in two domains depending on whether resolved or unresolved shear has the dominant influence on stability [Equations (1) and (6)]. The former domain represents the surface boundary layer while the latter represents the comparatively quiescent ocean interior. The boundary layer is distinguished as the region where the value of Ri<sup>T</sup> based on resolved shear only is less than a critical value. Different parameterizations of **e** are used in the two domains.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Implementation of the GISS model in HYCOM was straightforward. Although substantial reorganization of the code was necessary, it was only necessary to provide vertical profiles of model layer variables and to calculate the appropriate Richardson numbers on model interfaces.

## References


Canuto, V. M., A. Howard, Y. Cheng, and M. S. Dubovikov, 2001: Ocean turbulence. Part I: One-point closure model. Momentum and heat vertical diffusivities. _J. Phys. Oceanogr._, **31**, 1413-1426.

Canuto, V. M., A. Howard, Y. Cheng, and M. S. Dubovikov, 2002: Ocean turbulence. Part II: Vertical diffusivities of momentum, heat, salt, mass, and passive scalars. _J. Phys. Oceanogr._, **32**, 240-264.