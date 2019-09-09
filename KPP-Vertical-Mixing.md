
<h1 align="center"> KPP Vertical Mixing </h1>

### _1. Diapycnal Diffusivity in the Ocean Interior_

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The K-Profile Parameterization (KPP) model is described in detail in Large _et al._ (1994). To summarize the implementation of KPP mixing in HYCOM, model variables are first decomposed into mean (denoted by an overbar) and turbulent (denoted by a prime) components. Diapycnal diffusivities and viscosity parameterized in the ocean interior as follows:

![$image 1$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq1.png)

where ν<sub>θ</sub>, ν<sub>_S_</sub>, ν<sub>m</sub> are the interior diffusivities of potential temperature, salinity (which includes other scalars), and momentum (viscosity), respectively. Interior diffusivity/viscosity is assumed to consist of three components, which is illustrated here for potential temperature:

![$image 2$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq2.png)

where ν<sub>θ</sub><sup>_S_</sup> is the contribution of resolved shear instability, ν<sub>θ</sub><sup>w</sup> is the contribution of unresolved shear instability due to the background internal wave field, and ν<sub>θ</sub> <sup>d</sup> is the contribution of double diffusion. Only the first two processes contribute to viscosity.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The contribution of shear instability is parameterized in terms of the gradient Richardson number calculated at model interfaces:

![$image 3$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq3.png)

where mixing is triggered when _Ri_<sub>g</sub> = _Ri_<sub>0</sub> < 0.7. Vertical derivatives are estimated at model interfaces as follows: Given model layer k bounded by interfaces _k_ and _k_ + 1, the vertical derivative of _&macr;u_ at interface _k_ is estimated as

![$image 4$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq4.png)

where the denominator contains the thickness of layers _k_ and _k_ - 1. The contribution of shear instability is the same for θ diffusivity, S diffusivity, and viscosity (ν<sup>s</sup> = ν<sup>s</sup><sub>θ</sub> = ν<sup>s</sup><sub>S</sub> = ν<sup>s</sup><sub>m</sub>), and is given by

![$image 5$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq5.png)

where ν<sup>0</sup> = 50 × 10<sup>−4</sup>m<sup>2</sup>s<sup>-1</sup>, _Ri_<sub>0</sub> = 0.7, and _P_ = 3.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The diffusivity that results from unresolved background internal wave shear is given by

![$image 6$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq6.png)