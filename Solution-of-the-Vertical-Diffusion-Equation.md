<h1 align="center"> Implicit Solution of the Vertical Diffusion Equation for the Reynolds Stress Mixing Models </h1>

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The solution procedure in HYCOM follows the procedure used by Large _et al._ (1994) and is used for all three Reynolds stress vertical mixing models (KPP, GISS, MY). Decomposing model variables into mean (denoted by an overbar) and turbulent (denoted by a prime) components, the vertical diffusion equations to be solved for potential temperature, salinity, and vector momentum are

![$image 1$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/19_ISVD/ISVD_Eq1.png)

Boundary layer diffusivities and viscosity parameterized as follows:

![$image 2$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/19_ISVD/ISVD_Eq2.png)

where the γ terms represent nonlocal fluxes. For example, the KPP model includes nonlocal terms for θ and _S_, but not for momentum. The following solution procedure is valid for any mixing model in HYCOM that calculates the diffusivity/viscosity profiles at model interfaces, whether or not nonlocal terms are parameterized.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The following ma trix problems are formulated and solved:

![$image 3$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/19_ISVD/ISVD_Eq3.png)

where superscripts _t_,_t_+1 denote model times, and **M** is the vector of a momentum component, either _u_ or _v_. The matrices **A** are tri-diagonal coefficient matrices, while the vectors **H**<sub>T</sub> and **H**<sub>S</sub> represent the nonlocal flux terms. Given Κ model layers with nonzero thickness, where an individual layer _k_ of thickness δp<sub>k</sub> is bounded above and below by interfaces located at pressures p<sub>k</sub> and p<sub>k+1</sub>, the matrix **A**<sub>S</sub> is determined as follows:

![$image 4$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/19_ISVD/ISVD_Eq4.png)

with

![$image 5$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/19_ISVD/ISVD_Eq5.png)

where p<sub>k+0.5</sub> represents the central pressure depth of model layer _k_. The nonlocal flux arrays are calculated using

![$image 6$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/19_ISVD/ISVD_Eq6.png)

The solution is then found by inverting the tri-diagonal matrix **A**. The matrix problems are formulated and solved in the same manner for potential temperature and momentum components.

### REFERENCE


 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Large, W. G., J. C. Mc Williams, and S. C. Doney, 1994: Oceanic vertical mixing: a review and a model with a nonlocal boundary layer parameterization. _Rev. Geophys._ **32**, 363-403.