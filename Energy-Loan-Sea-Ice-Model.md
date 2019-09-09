<h1 align="center"> Energy Loan Sea Ice Model </h1>
<p align="center"> <b>By Rainer Bleck, 6 September 2000</b> </p>
<p align="center"> <b>Slightly Updated for HYCOM 1.0/2.0 by George Halliwell, 27 August 2001</b> </p>

## Overview

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;An energy loan sea ice model was developed to manage the energetics of water phase changes in a consistent yet simple manner. The model, which has much in common with the one developed by Semtner (1976, Appendix) focuses on two aspects of the influence of sea ice: (1) the stabilization of ocean temperature near the freezing point through ice formation and melting, and (2) the impact of the ice surface on ocean-atmosphere energy fluxes.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Concerning the stabilization of ocean temperature, the energy loan concept of the ice model ensures that the oceanic mixed layer temperature does not drop below the freezing point (-1.8&deg; C) when the surface heat flux removes heat from the ocean. At each model grid point, the ocean borrows energy from an “energy bank” to stabilize temperature at the freezing point. The energy required to maintain this temperature comes from freezing an appropriate amount of seawater. Conversely, if the surface heat flux adds heat to the ocean, the energy loan must be repaid before the ocean temperature in a grid box is permitted to rise above freezing.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The influence of ice on surface fluxes is large, both by virtue of its high albedo compared to water and because an ice surface can be much colder than open water. In the present ice model, surface temperature is calculated based on the assumption that the system is energetically in a steady state; i.e., the heat flux through the ice matches the atmospheric heat flux.

## Specifics

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To illustrate this approach, the atmospheric heat flux is written as _F_<sub>air</sub> = _a_(_T_<sub>i</sub> − _T_<sub>a</sub>) , and the air i a heat flux through the ice as _F_<sub>ice</sub> = _a_(_T_<sub>w</sub> − _T_<sub>i</sub>),where _T_<sub>i</sub>, _T_<sub>a</sub>,and _T_<sub>w</sub> represents ice, air, and water temperature while _a_ and _b_ are proportionality factors. Given _T_<sub>a</sub>, _T_<sub>w</sub>, and a first guess of _T_<sub>i</sub> (the unknown in this problem), _T_<sub>i</sub> is modified by an amount ∆_T_<sub>i</sub> to minimize the difference between _F_<sub>air</sub> and _F_<sub>ice</sub>:

![$image aT1$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/8_ELM/ELM_aT1.png)

which yields

![$image Eq1$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/8_ELM/ELM_Eq1.png)

To make this formula applicable in situations where _F_<sub>air</sub> is a mixture of sensible, latent, and radiative heat fluxes, the expressions _aT_<sub>i</sub> − _aT_<sub>i</sub> and _bT_<sub>i</sub> − _bT_<sub>i</sub> are added to the numerator of (1), then the original definitions of _F_<sub>air</sub> and _F_<sub>ice</sub> are substituted:

![$image Eq2$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/8_ELM/ELM_Eq2.png)

The new temperature obviously must not be allowed to exceed the freezing point until the ice has melted completely.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Practical application of (2) requires knowledge of the coefficients _a_ and _b_ which represent the derivatives _d_F<sub>air</sub> / _d_T<sub>i</sub> and _d_F<sub>ice</sub> / _d_T<sub>i</sub>, respectively. Guidance on the magnitude of _a_ can be obtained from the conventional heat flux bulk formula. It suggests that _a_ = _c_<sub>t</sub>ρ_c_<sub>p</sub>U where _c_<sub>t</sub> is a nondimensional transfer coefficient (similar to the drag coefficient), ρ is the air density, _c_<sub>p</sub> is the specific heat of air at constant pressure, and _U_ is the wind speed. The formula for radiative energy loss, σ_T_<sup>3</sup>, suggests that the previous estimate for a should be increased by an amount 4σ_T_<sup>3</sup>. A reasonable choice for _b_ is the ratio of ice thermal conductivity to ice thickness, _k_<sub>ice</sub> / _H_<sub>ice</sub>.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;In the interest of computational efficiency in coupled climate models, information exchange with the atmosphere should be minimized. The coefficient _a_ is therefore assumed to be independent of atmospheric state variables. To avoid oscillatory behavior in (2), _a_ should be chosen somewhat larger than “typical” values of _c_<sub>t</sub>ρ_c_<sub>p</sub>U + 4σ_T_<sup>3</sup>; in other words, a strategy of prudent under-relaxation of _T_<sub>i</sub> is adopted.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Finally, a statement is needed to relate the rate of energy borrowing or repaying to the “composite” atmospheric heat flux:

![$image Eq3$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/8_ELM/ELM_Eq3.png)

where _F_<sub>opw</sub> is the thermal energy flux over open water and _c_ is the fractional ice coverage. As opw defined in (3), _F_ is the energy flux felt by the ocean irrespective of the presence of ice. In other words, we assume that the energy flux between the atmosphere and ice, _F_<sub>ice</sub>, equals the energy ice flux between ice and ocean. This assumption is compatible with the steady state (zero heat flux divergence) made to derive (2).

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Concerning implementation of the ice model in HYCOM 1.0/2.0, the surface temperature is represented by the temperature of layer 1 regardless of whether the model is run with hybrid vertical coordinates or in MICOM mode. When the model is run with hybrid vertical coordinates and a non-slab mixed layer model, no attempt is made to reduce the thickness of layer 1 at a given grid point when ice forms.

## Reference

Semtner, A. J., Jr., 1976: A model for the thermodynamic growth of sea ice in numerical simulations of climate. _J. Phys. Oceanogr._, 6, 379-389.