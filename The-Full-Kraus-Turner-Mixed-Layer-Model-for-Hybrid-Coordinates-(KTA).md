<h1 align="center"> The Full Kraus-Turner Mixed Layer Model for Hybrid Coordinates (KTA) </h1>

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The full Kraus-Turner slab mixed layer model (KTA) carries the mixed layer thickness as a full prognostic variable. Since the mixed layer base (MLB) does not coincide with a model interface as it does in MICOM, extra bookkeeping is required to keep track of the MLB. A key step in the implementation of KT mixing in a hybrid coordinate model is unmixing the water column within model layer _k_ that contains the MLB. The first step is to make a first guess of the value of each model variable in the upper sublayer between the MLB and the model interface _k_ above (Fig. 1). Between individual implementations of KT mixing, water properties in layer _k_ change due to processes such as horizontal advection, diffusion, and penetrating shortwave radiation. Since inaccurate estimates of upper sublayer values can lead to erroneous property fluxes across the MLB, information from the previous call to the KT mixing algorithm is saved to help make these estimates.   
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The KTA model is implemented as follows: Thermodynamical variables are mixed first at the pressure grid points. A search is conducted to determine the model layer _k_ that contains the mixed layer base, the depth of which was saved from the second previous time step due to the leapfrog time integration scheme. The KTA mixed layer thickness is carried at both leap frog time steps and is temporally averaged in exactly the same manner as model interface pressure. Temperature and salinity are then averaged over layers 1 through _k−1_. Before proceeding further, convection is performed if necessary. The density associated with the averaged values of temperature and salinity over the upper _k-1_ layers is calculated, and if it is greater than the density of layer _k_, the MLB is moved to the base of layer _k_ (interface _k+1_). Temperature and salinity are then averaged from the surface through layer _k_, and if the resulting density is greater than the density of layer _k+1_ , the MLB is moved down to interface _k+2_. This process is repeated until a layer with greater density than the mixed layer is encountered.     
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; If convection occurs, the MLB will reside on a model interface, so no unmixing is required. In practice, whenever the MLB is located within one centimeter of a model interface, it is moved there and no unmixing is required. If the MLB is located within a model layer, the following unmixing algorithm is performed. If _k_ ≠ _k&#770;_ , where k is the model layer that contained the MLB during the previous time step, then the following first guesses are made for upper sublayer temperature and salinity:

![$image 1$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTA/KTA_Eq_1.png)

If _k_ = _k&#770;_ , the following first guesses are made:

![$image 2$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTA/KTA_Eq_2.png)

where the hats denote values saved during the second previous call to the KT mixing subroutine due to the leap frog time step. The upper sublayer variables are therefore assumed to have changed by an amount equal to the change that occurred in the full layer _k_ variables. Lower sublayer variables are then estimated using

![$image 3$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTA/KTA_Eq_3.png)

and

![$image 4$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTA/KTA_Eq_4.png)

where _p<sub>m</sub>_ is the pressure level of the MLB. Spurious extrema of _T_ and _S_ are prevented by requiring that _T<sub>dn</sub>_ be within the envelope of values defined by (_T<sub>up</sub>,T<sub>k</sub>,T<sub>k+1</sub>_ ) and _S_ be within the envelope of values defined by (_S<sub>up</sub>, S<sub>k</sub>, S<sub>k+1</sub>_ ) . If _T<sub>dn</sub>_ has to be adjusted, then _T<sub>up</sub>_ is recomputed using

![$image 5$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTA/KTA_Eq_5.png)

If _S<sub>dn</sub>_ has to be adjusted, then _S<sub>up</sub>_ is recomputed using

![$image 6$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTA/KTA_Eq_6.png)

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; After the unmixing is completed, the density profile is provided to the TKE algorithm to calculate the new mixed layer depth. There are two possibilities here: First, density could be averaged over the mixed layer to provide a homogeneous slab mixed layer profile with a discontinuity at the mixed layer base. Second, the unmixed density profile above the mixed layer base (including the upper sublayer) could be provided to the TKE algorithm. This turns out to be a significant consideration. Since the previous time step, differential advection and diffusion within the mixed layer results in an inhomogeneous vertical profile in the mixed layer. Homogenizing the mixed layer prior to calling the TKE algorithm then alters the energetics of the mixed layer, and generally leads to a different MLB depth being calculated by the KTA algorithm. Tests conducted in the Atlantic Ocean revealed that providing the inhomogeneous profile to the KTA algorithm improved the realism of the simulated fields, in particular at high latitudes.  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Temperature and salinity are homogenized over the maximum of the old and new mixed layer depths, and the surface fluxes are distributed over the new depth. The final step is to store the layer number _k_ containing the mixed layer base, the upper sublayer temperature and salinity, and the layer _k_ average temperature and salinity to be used as the old values the next time the KTA algorithm is executed. Mixing is then performed for momentum components on the u and v grid points. Momentum is mixed from the surface to the maximum of the old and new mixed layer thickness, denoted by _p<sub>m</sub>_, that is horizontally interpolated from pressure grid points. If _p<sub>m</sub>_ is within one centimeter of a model interface _k+1_ at a u-grid point, then _u_ is homogenized from the surface through layer _k_ . If the MLB is located within layer _k_ , unmixing is performed as described previously. It was found that model simulations are not sensitive to the accuracy of the estimates of _u_ and _v_ in the two sublayers. For both _u_ and _v_ , the first guess used for the upper sublayer value is the value in layer _k−1_.  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Another important consideration is that the mixed layer base is a material surface that can be advected by the flow field. This advection is partly accounted for by an algorithm added to the model continuity equation. If the MLB is contained within layer _k_ , and model interfaces _k_ and _k+1_ are adjusted vertically during solution of the continuity equation by _δp<sub>k</sub>_ and _δp<sub>k+1</sub>_, respectively, the Kraus-Turner prognostic mixed layer base located at _p<sub>m</sub>_ is adjusted vertically.

![$image 7$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTA/KTA_Eq_7.png)

The vertical motion at the MLB is assumed to be the linearly interpolated value between model interfaces _k_ and _k+1_.

![$image 8$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTA/KTA_Fig_1.png)

Figure 1. Vertical distribution of a model layer variable (represented by _T_) in the hybrid KTA slab mixed layer model. The mixed layer base is located at pressure depth h within model layer _k_. The vertical distribution of _T_ in the HYCOM vertical coordinate system is shown on the left. In the vertical coordinate system used by the KTA model (right) model layer _k_ has been divided into two sublayers above and below the mixed layer base with thicknesses _dp<sub>1</sub>_ and _dp<sub>2</sub>_ to enable the jumps in model variables across the base to be estimated. The value of _T_ in the upper sublayer equals the homogenized mixed layer value. The unmixing algorithm is used to determine the value of _T_ in the lower sublayer (_T<sub>2</sub>_) such that the thickness-weighted vertical average of the sublayer values equals the value of _T_ within HYCOM layer _k_. 



