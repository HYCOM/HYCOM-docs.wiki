<h1 align="center"> The Simplified Kraus-Turner Mixed Layer Model for Hybrid Coordinates (KTB) </h1>

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The simplified Kraus-Turner slab mixed layer model (KTB) does not carry the mixed layer thickness as a full prognostic variable, in contrast to model KTA. Bleck (2002) used the KTB model in his initial global simulation using HYCOM. The tradeoff between using KTA and KTB is between improved computational efficiency and reduced accuracy. Since the KTA model is far from perfect, this simplified model is adequate for many purposes. Kraus-Turner mixed layer models compute the change of mixed layer thickness over a small time interval _∆t_ . They require the old mixed layer information, which can be viewed as the cumulative result of past applications of the Kraus-Turner algorithm, as the initial condition. The KTB model contains a simple diagnostic procedure to find the new depth of the mixed layer base to avoid the necessity of unmixing, and to avoid the ambiguities of constructing a representative mixed layer velocity field to advect the mixed layer base (which as a material variable needs to follow the flow).

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Beginning at the top of the water column (layer 1), the algorithm searches for the first layer _k_ whose density exceeds the average density _ρ_ of the overlying layers combined (layers 1 through _k−1_). This layer is assumed to contain the mixed layer base. Layer _k_ is divided into sublayers with different densities. The density _ρ<sub>up</sub>_ of the upper sublayer is set equal to _ρ_ while the density _ρ<sub>lo</sub>_ of the lower sublayer is assigned a value within the range ( _ρ<sub>k</sub> + ρ<sub>k+1</sub>_ ) , for example _ρ<sub>lo</sub>_  = ( _ρ<sub>k</sub> + ρ<sub>k+1</sub>_ ) / 2 . Density conservation during sublayer formation yields the depth of the interface separating the sublayers, which is taken to be the mixed layer depth. This pressure interface is given by

![$image 1$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTB/KTB_Eq_1.png)

where _p<sub>k</sub>_, _p<sub>k+1</sub>_ are the upper and lower interface pressures of layer _k_, and

![$image 2$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTB/KTB_Eq_2.png)

Assignment of temperature/salinity values for the depth interval (0, _p<sub>k+1</sub>_) follows the above philosophy of assuming homogeneity between the surface and _p<sub>m</sub>_ . With the mixed layer depth already determined by (1), lower sublayer values of temperature and salinity follow from the requirement that their column integrals be invariant during the redistribution process. Specifically, we set _T<sub>up</sub> = T&#x305;_ and _S<sub>up</sub> = S&#x305;_ , where the overbar again indicates the average over layers _k_ through _k−1_. The lower sublayer values become

![$image 3$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTB/KTB_Eq_3.png)

with _q_ defined by (2).  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given the nonlinear nature of the equation of state, the upper and lower sublayer densities must be recomputed after temperature and salinity have been homogenized over layers 1 through _k−1_ and unmixed in layer _k_ . After this, the density profile, characterized by homogeneous conditions between the surface and pressure _p<sub>m</sub>_ and a density discontinuity at that pressure, is provided to the K-T TKE algorithm to calculate the new mixed layer depth. Temperature and salinity are homogenized over the new mixed layer depth, and the surface fluxes are distributed over the same depth range. The resulting temperature and salinity profiles are then projected back onto the original hybrid coordinate profile. The sublayer information is not saved.  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; It is important to note that the sublayer formation and deletion cycle by itself does not cause a drift in the _T / S_ profile provided that layers 1 through _k−1_ are fully homogenized to begin with. In other words, the original _T / S_ profile is recovered if _∆t → 0_ . Initial experiments with this scheme indicate that best results are obtained by assigning _ρ<sub>lo</sub>_ a value closer to _ρ<sub>k</sub>_ than to
_ρ<sub>k+1</sub>_ . To skip the necessity of forming sublayers, set _ρ<sub>lo</sub> = ρ<sub>k</sub>_ (i.e., _q = 0_ ). The _T / S_ profile transmitted to the K-T TKE algorithm in this case is obtained from the original profile by homogenizing temperature and salinity down to depth _p<sub>k</sub>_ and setting _p<sub>m</sub> = p<sub>k</sub>_.   

## Reference

Bleck, R., 2002: An oceanic general circulation model framed in hybrid isopycnic-Cartesian coordinates. Ocean Modelling, 4, 55-88.
