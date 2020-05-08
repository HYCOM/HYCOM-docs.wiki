<h1 align="center"> Diagnosis of Kinematic Vertical Velocity in HYCOM </h1>
<p align="center"> <b>By George Halliwell, 28 November 2004</b> </p>

## Overview

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The vertical velocity _w_ in Cartesian coordinates is determined by vertically integrating the continuity equation

![$image 1$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_1.png)

downward from the surface, where subscripts denote the variable held constant during partial differentiation. Model variables in HYCOM are stored on a non-Cartesian _(x,y,s)_ coordinate system, where the generalized vertical coordinates are surfaces of constant _s_, typically density in the ocean interior and fixed pressure levels near the ocean surface and in shallow coastal regions. To use equation (1) to estimate _w_ profiles at HYCOM grid points, horizontal velocity components must be re-gridded to constant _z_ levels before integrating (1) downward from the surface. This re-gridding must be performed at high vertical resolution to provide accurate vertical profiles of _w_.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Since this high-resolution re-gridding is time consuming, a formula is derived here to estimate _w_ profiles directly from fields stored on the HYCOM generalized coordinate system. This formula is now included in the HYCOM post-processing program (hycomproc) to estimate _w_ profiles from fields stored on model archives. A different formula is then derived to calculate _w_ during HYCOM runs for the purpose of advecting three-dimensional Lagrangian floats. This is accomplished by integrating the HYCOM continuity (thickness tendency) equation downward from the surface and combining it with the previously-derived _w_ profile equation.  

## A Vertical Velocity Profile Equation Suitable for HYCOM Post-Processing

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Since HYCOM equations use pressure units for the vertical coordinate, HYCOM vertical velocity is defined as 

![$image 2$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_2.png)

By converting the vertical coordinate in (1) from _z_ to _p_ , we obtain

![$image 3$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_3.png)

Since the HYCOM generalized coordinate system is not Cartesian, integration of (3) downward from the surface introduces additional terms related to the sloping _s_ interfaces. The vertical discretization consists of layers _k = 1,2,...,N_, with each layer _k_ bounded by vertical coordinate surfaces located at pressure depths _p<sub>k</sub>(x,y,s)_ above and _p<sub>k+1</sub>(x,y,s)_ below. From this point forward, it is understood that _s_ is held constant in partial differentiation and the subscript _s_ is dropped.  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Assuming _w_ = 0 at the surface, vertical velocity at the base of model layer _k = 1_ is

![$image 4$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_4.png)

where the integration is carried out from the surface down to an infinitesimal distance above interface 2. To obtain the vertical velocity at the top of layer 2, the continuity equation is integrated across interface 2 from p<sub>2</sub><sup>-</sup> to p<sub>2</sub><sup>+</sup>:

![$image 5$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_5.png)

If interface 2 is not level, then a jump condition arises in the evaluation of the rightmost integral in (5). This jump condition is obtained by evaluating the rightmost integral as illustrated for the _x_ direction in Figure 1. The _x_ derivative of _u_ is given by

![$image 6$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_6.png)

The vertical velocity jump across the interface is numerically evaluated by

![$image 7$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_7.png)

where _δp = p<sub>2</sub><sup>+</sup> - p<sub>2</sub><sup>-</sup>_. In the limits as the box defined by _δx_ and _δp_ in Figure 1 shrinks to zero area, _δp/δx → ∂p/∂x_ and _δx /2 → 0_. Thus, _w(p<sub>2</sub><sup>+</sup>)_ from (5) becomes, after adding the jump condition in the _y_ direction

![$image 8$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_8.png)

Continuing the integration downward, the vertical velocity at a pressure level _P_ within model layer _n ≥ 2_, where

![$image 9$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_9.png)

is 

![$image 10$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_10.png)

It is easy to show that

![$image 11$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_11.png)

Thus, _w_ varies linearly in the vertical within each layer while discontinuities can exist at model interfaces. Equation (10) is used to evaluate _w_ in the HYCOM post processing program (hycomproc).

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Equation (10) is validated by showing that it gives the correct bottom vertical velocity when integrated from the surface to the bottom. If model layer _N_ is the layer intersecting the bottom (the deepest layer with nonzero thickness), then Equation (10) yields the following expression for vertical velocity at the bottom:

![$image 12$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_12.png)

where _p<sub>b</sub> = p<sub>N</sub> +1_ is the bottom pressure depth. For this bottom velocity to be correct, it must equal the bottom velocity derived from the continuity equation for the barotropic velocity. Defining barotropic velocity components _u,v_ as vertical averages from the surface to the bottom, and assuming that surface vertical velocity is zero, the following bottom vertical velocity is obtained from the barotropic continuity equation:

![$image 13$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_13.png)

The barotropic vertical velocity components are given by

![$image 14$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_14.png)

Equation (12) is obtained by substituting (14) into (13), which validates (10).

## A Vertical Velocity Equation for Use during HYCOM Runs

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; It is necessary to estimate _w_ during HYCOM runs for the purpose of vertically advecting synthetic floats. This calculation is made more efficient by taking advantage of calculations already made during model runs, specifically the time evolution of the thickness of model layer _k_ calculated by the HYCOM continuity (thickness tendency) equation. The thickness tendency equation is integrated downward from the surface and combined with equation (10) to derive the expression used to estimate w during HYCOM runs.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; If sub-grid scale processes (thickness diffusion) are neglected, the thickness tendency is given by (Bleck, 2002):

![$image 15$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_15.png)

where <img src="https://github.com/HYCOM/HYCOM-docs/blob/master/Images/KVV/KVV_Img_1.png" width="80" /> is the entrainment velocity in pressure per unit time across interface _k_ and the subscripts _s_ indicate that the generalized vertical coordinate is held constant during partial differentiation. Equation (15) is summed downward from the surface assuming that the surface interface is stationary. The vertical motion of interface 2, with the subscript _s_ again dropped, is

![$image 16$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_16.png)

Continuing to interface 3, 

![$image 17$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_17.png)

which results in

![$image 18$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_18.png)

Rearranging terms yields

![$image 19$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_19.png)

More generally, the vertical motion of interface _n + 1_ at the base of layer _n ≥ 2_ is

![$image 20$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_20.png)

The interface vertical velocity at pressure depth _P_ within model layer _n_, with _P_ given by (9), is

![$image 21$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_21.png)

From (10), the third and fourth lines of (21) are identified as the fluid vertical velocity _w_ at pressure depth _P_. As a result, (21) becomes

![$image 22$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_22.png)

The vertical velocity of model pressure interfaces can be separated as follows:

![$image 23$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_23.png)

If the entrainment velocity is zero, the interface vertical velocity equals <img src="https://github.com/HYCOM/HYCOM-docs/blob/master/Images/KVV/KVV_Img_2.png" width="80" />, which can therefore be interpreted as the local vertical velocity of a material surface. Since _p<sub>k</sub>_ and _p&#x302;<sub>k</sub>_ surfaces are co-located at the time vertical velocity is evaluated, equation (22) can be written as

![$image 24$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_24.png)

The first term on the right side of (24) is the vertically interpolated material surface vertical velocity (the vertical velocity of _s_ surfaces in the absence of diapycnal mass fluxes). The other two terms on the right side represent the vertical component of layer _k_ flow when the layer is not flat. It is a function of momentum components within layer _n_ and the slope of the interfaces at the top and bottom of layer _n_, the latter vertically interpolated to pressure depth _P_. The vertical velocities at the top and bottom of layer _n_ are obtained by setting _q = 0_ and _q = 1_, respectively:

![$image 25$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_25.png)

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Vertical velocity at the central depth of layer _n_ is obtained by setting _q = 1 / 2_:

![$image 26$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_26.png)

From Equation (24), the vertical velocity at the ocean bottom reduces to

![$image 27$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_27.png)

where _p<sub>b</sub>_ is bottom pressure and _u<sub>b</sub>,v<sub>b</sub>_ are momentum components in the deepest model layer with nonzero thickness.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; To estimate vertical velocities from Equations (24) through (26), it is necessary to estimate <img src="https://github.com/HYCOM/HYCOM-docs/blob/master/Images/KVV/KVV_Img_2.png" width="80" /> at all model interfaces _k_ . It can be obtained by solving the HYCOM thickness diffusion equation (15) with entrainment velocity set to zero:

![$image 28$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_28.png)

The advantage to estimating _w_ during model runs is that <img src="https://github.com/HYCOM/HYCOM-docs/blob/master/Images/KVV/KVV_Img_2.png" width="80" /> is already calculated by HYCOM in subroutine cnuity.f. It is only necessary to calculate the interface slope terms and add them to the interface vertical velocity calculated in cnuity.f.

## Validation

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The two equations for estimating _w_ as a function of pressure _P_ [equations (10) and (24)] are now demonstrated to be equivalent to each other and to _w_ estimated by first re-gridding velocity components onto level pressure coordinates and vertically integrating (3) downward from the surface. Calculations were made within a low-resolution Atlantic simulation. Before integrating (3), horizontal velocity components are re-gridded using

![$image 29$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Eq_29.png)

where _k<sub>l</sub>_ is the number of the model layer within which pressure depth _p_ is located. The re-gridded velocity components _u&#x302;, v&#x302;_ are then substituted into (3). The vertical integration is performed at high vertical resolution (0.1 m, or 0.001 MPa in pressure units) to reduce truncation errors and resolve the velocity jumps that exist across model interfaces. The velocity components are re-gridded onto pressure depths _p = 0, 0.001, 0.002, ... MPa_ and the numerical integration is performed downward from the surface using the trapezoidal rule.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The _w_ profile resulting from the vertical integration of (3) assuming zero vertical velocity at the surface is illustrated in Figure 2 at the model grid point located on the Equator near 28W. The profiles obtained from equations (10) and (24), varying _P_ in increments of 0.1 m, are also presented in Figure 2. The profiles are identical within numerical truncation errors, validating the derivation of these two equations. Vertical velocity varies linearly within each layer, and jumps can exist across model interfaces. These jumps are most clearly evident in the upper 300 m. The primary difference among the profiles is that the jumps in _w_ occur over a finite depth range in the profiles calculated from (3) because of the horizontal grid spacing (Figure 1). This depth range will decrease toward zero as horizontal grid spacing decreases.

## Reference

Bleck, R., 2002: An oceanic general circulation model framed in hybrid isopycnic-Cartesian coordinates. Ocean Modelling, 4, 55-88.

![$image 30$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Fig_1.png)

![$image 31$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Fig_2a.png)  
![$image 32$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KVV/KVV_Fig_2b.png)


