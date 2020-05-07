
<h1 align="center"> KPP Vertical Mixing </h1>

### _1. Diapycnal Diffusivity in the Ocean Interior_

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The K-Profile Parameterization (KPP) model is described in detail in Large _et al._ (1994). To summarize the implementation of KPP mixing in HYCOM, model variables are first decomposed into mean (denoted by an overbar) and turbulent (denoted by a prime) components. Diapycnal diffusivities and viscosity parameterized in the ocean interior as follows:

![$image 1$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq1.png)

where ν<sub>θ</sub>, ν<sub>_S_</sub>, ν<sub>m</sub> are the interior diffusivities of potential temperature, salinity (which includes other scalars), and momentum (viscosity), respectively. Interior diffusivity/viscosity is assumed to consist of three components, which is illustrated here for potential temperature:

![$image 2$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq2.png)

where ν<sub>θ</sub><sup>_S_</sup> is the contribution of resolved shear instability, ν<sub>θ</sub><sup>w</sup> is the contribution of unresolved shear instability due to the background internal wave field, and ν<sub>θ</sub> <sup>d</sup> is the contribution of double diffusion. Only the first two processes contribute to viscosity.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The contribution of shear instability is parameterized in terms of the gradient Richardson number calculated at model interfaces:

![$image 3$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq3.png)

where mixing is triggered when _Ri_<sub>g</sub> = _Ri_<sub>0</sub> < 0.7. Vertical derivatives are estimated at model interfaces as follows: Given model layer k bounded by interfaces _k_ and _k_ + 1, the vertical derivative of _u&#773;_ at interface _k_ is estimated as

![$image 4$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq4.png)

where the denominator contains the thickness of layers _k_ and _k_ - 1. The contribution of shear instability is the same for θ diffusivity, S diffusivity, and viscosity (ν<sup>s</sup> = ν<sup>s</sup><sub>θ</sub> = ν<sup>s</sup><sub>S</sub> = ν<sup>s</sup><sub>m</sub>), and is given by

![$image 5$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq5.png)

where ν<sup>0</sup> = 50 × 10<sup>−4</sup>m<sup>2</sup>s<sup>-1</sup>, _Ri_<sub>0</sub> = 0.7, and _P_ = 3.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The diffusivity that results from unresolved background internal wave shear is given by

![$image 6$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq_6.png)

Based on the analysis of Peters _et al._ (1988), Large _et al._ (1994) determined that viscosity should be an order of magnitude larger:

![$image 7$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq_7.png)

Regions where double diffusive processes are important are identified using the double diffusion density ratio calculated at model interfaces:

![$image 8$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq_8.png)

where α and β are the thermodynamic expansion coefficients for temperature and salinity, respectively. For salt fingering (warm, salty water overlying cold, fresh water), salinity/scalar diffusivity is given by

![$image 9$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq_9.png)

and temperature diffusivity is given by

![$image 10$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq_10.png)

where _ν<sub>f</sub>_ = 10×10<sup>−4</sup>m<sup>2</sup>s<sup>-1</sup>, _R<sub>0</sub>_ = 1.9,and _P_= 3. Fordiffusiveconvection,temperature diffusivity is given by

![$image 11$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq_11.png)

where ν is the molecular viscosity for temperature, while salinity/scalar diffusivity is given by

![$image 12$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq_12.png)

### _2. Diagnosis of the Surface Boundary Layer Thickness_

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The diagnosis of _h<sub>b</sub>_ is based on the bulk Richardson number

![$image 13$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq_13.png)

where _B_ is buoyancy, _d_ is depth, the subscript _r_ denotes reference values, and where the two terms in the denominator represent the influence of resolved vertical shear and unresolved turbulent velocity shear, respectively. Reference values are averaged over the depth range _εd_, where ε = 0.1. At depth _d_ = _h<sub>b</sub>_ , the reference depth _h<sub>b</sub>_ represents the thickness of the surface layer where Monin-Obukhov similarity theory applies. In practice, if model layer 1 is more than 7.5m thick, reference values in (13) are set to those of layer one. Otherwise, averaging is performed over the depth range _εd_.  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The surface boundary layer thickness (which is distinct from mixed layer thickness) is the depth range over which turbulent boundary layer eddies can penetrate before becoming stable relative to the local buoyancy and velocity. It is estimated as the minimum depth at which _Ri<sub>b</sub>_ exceeds the critical value _Ri<sub>c</sub>_ = 0.3. The Richardson number _Ri<sub>b</sub>_ is estimated in (13) as a layer variable, and thus assumed to represent the Richardson number at the middle depth of each layer. Moving downward from the surface, _Ri<sub>b</sub>_ is calculated for each layer. When the first layer is reached where _Ri<sub>b</sub>_ > 0.3 , _h<sub>b</sub>_  is estimated by linear interpolation between the central depths of that layer and the layer above.  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The unresolved turbulent velocity shear in the denominator of (13) is estimated from

![$image 14$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq_14.png)

where _C<sub>s</sub>_ is a constant between 1 and 2, _β<sub>T</sub>_ is the ratio of entrainment buoyancy flux to surface buoyancy flux, _κ_ = 0.4 is the von Karman constant, and _w<sub>s</sub>_ is the salinity/scalar turbulent velocity scale. The latter scale is estimated using

![$image 15$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq_15.png)

where _a<sub>x</sub>_ and _c<sub>x</sub>_ are constants, _w<sup>*</sup> = ( −B<sub>f</sub> / h )<sup>1/3</sup>_ is the convective velocity scale with _B<sub>f</sub>_ being the surface buoyancy flux, and _σ = d / h<sub>b</sub>_ . Expressions to the right of the arrows represent the convective limit. In HYCOM, _w<sub>s</sub>_ values are stored in a two-dimensional lookup table as functions of _u<sup>*3</sup>_ and _σ w<sup>*3</sup>_ to reduce calculations. If the surface forcing is stabilizing, the diagnosed value of _h<sub>b</sub>_ is required to be smaller than both the Ekman length scale _h<sub>E</sub> = 0.7 u<sup>*</sup> / f_ and the Monin-Obukhov length _L_.

### _3. Surface Boundary Layer Diffusivity_

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Surface boundary layer diffusivity/viscosity profiles are calculated at model interfaces and smoothly matched to the interior diffusivities and viscosity. Boundary layer diffusivities and viscosity are parameterized as follows:

![$image 16$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq_16.png)

where _γ<sub>θ</sub>_ ,_γ<sub>S</sub>_ are nonlocal transport terms. The diffusivity/viscosity profiles are parameterized as

![$image 17$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq_17.png)

where _G_ is a smooth shape function represented by a third-order polynomial function

![$image 18$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq_18.png)

That is determined separately for each model variable. The salinity/scalar velocity scale _w<sub>S</sub>_ is estimated using (15). The potential temperature and momentum velocity scales _w<sub>θ</sub>_, _w<sub>m</sub>_ are also estimated from equations analogous to (15), but with the two constants replaced by _a<sub>θ</sub>_, _c<sub>θ</sub>_ and _a<sub>m</sub>_, _c<sub>m</sub>_, respectively. Since turbulent eddies do not cross ocean surface, all _K_ coefficients are zero there, which requires that _a<sub>0</sub>_ = 0.The remaining coefficients of the shape function for a given variable are chosen to satisfy requirements of Monin-Obukhov similarity theory, and also to insure that the resulting value and first vertical derivative of the boundary layer _K_ -profile match the value and first derivative of the interior ν profile for the same variable calculated using (2) through (7) and (8) through (12).  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Application of this procedure is illustrated here for potential temperature only. The matching yields

![$image 19$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq_19.png)

After determining the coefficients in (18), the _K_ profile is calculated using

![$image 20$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq_20.png)

where

![$image 21$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq_21.png)

At model interfaces within the surface boundary layer, the _K_ profile for potential temperature is
provided by (20). At model interfaces below the boundary layer, the _K_ profile equals the interior diffusivity ( _K<sub>θ</sub> = ν<sub>θ</sub>_ ).  
The nonlocal flux terms in (16) kick in when the surface forcing is destabilizing. The KPP model parameterizes nonlocal flux only for scalar variables. Although nonlocal fluxes may also be significant for momentum, the form that these fluxes take is presently not known. (Large _et al._, 1994). The nonlocal fluxes for scalar variables are parameterized as

![$image 22$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/KPP_Eq_22.png)

where ζ is a stability parameter equal to _d / L_ and _L_ is the Monin-Obukhov length. The terms <img src="https://github.com/HYCOM/HYCOM-docs/blob/master/Images/9_KPP/avg_1.png" width="60" />  and <img src="https://github.com/HYCOM/HYCOM-docs/blob/master/Images/9_KPP/avg_2.png" width="60" /> are surface fluxes while the term <img src="https://github.com/HYCOM/HYCOM-docs/blob/master/Images/9_KPP/avg_3.png" width="60" /> is the contribution of penetrating shortwave radiation.

### 4. Implementation

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given the _K_ profiles for _T, S_, and momentum at the pressure grid points, the one-dimensional vertical diffusion equation is solved at each grid point by formulating a matrix equation and inverting a tri-diagonal matrix (Appendix C). After solving the equation for all variables at the pressure grid points (including velocity components interpolated from the momentum grid points), the KPP procedure is repeated beginning with equation (1) using the new profiles of all variables. The user can choose how many of these iterations are performed. In practice, two iterations are generally found to be adequate. Mixed layer thickness is diagnosed at the pressure grid points based through vertical interpolation to the depth where density exceeds the surface layer density by a prescribed amount.  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; After completing the mixing at pressure grid points, mixing is performed at the momentum grid points. Instead of repeating the entire KPP procedure, the Km profiles estima ted at the pressure grid points during the final iteration is horizontally interpolated to the u and v grid points, then the vertical diffusion equation is solved.

## References

Large, W. G., J. C. McWilliams, and S. C. Doney, 1994: Oceanic vertical mixing: a review and a model with a nonlocal boundary layer parameterization. Rev. Geophys., 32, 363-403.

Peters, H., M. C. Gregg, and J. M. Toole, 1988: On the parameterization of equatorial turbulence. J. Geophys. Res., 93, 1199-1218.

