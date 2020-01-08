<h1 align="center"> HYCOM Equation of State and Related Issues </h1>
<p align="center"> <b>By George Halliwell, 26 August 2001</b> </p>

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This note summarizes three aspects of HYCOM 1.0/2.0 thermodynamics: the equation of state, cabbeling, and thermobaric compressibility.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The equation of state embedded in HYCOM is the approximation to the UNESCO equation of state described by Brydon _et al._ (2001). At a given reference pressure level _p_, the density in sigma units is given by a seven term polynomial function cubic in potential temperature θ and linear in salinity _S_:

![$image 1$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/17_ESRI/ESRI_Eq1.png)

One advantage of this simple polynomial representation is that it can be inverted to calculate θ(σ,S,p) and _S_(σ,θ,p).

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Three sets of coefficients are provided in HYCOM for reference pressures of 0, 20, and 40 Mpa. The sigma values calculated with these sets of coefficients are referred to as σ<sub>0</sub>, σ<sub>2</sub>, and σ<sub>4</sub>, respectively. If the user selects σ<sub>0</sub> to represent model vertical coordinates, the density structure will be represented reasonably well in the upper ocean. In the deep ocean, however, regions will exist where σ<sub>0</sub> does not increase monotonically with depth, causing model vertical coordinate interfaces to fold over. The user must consider this problem in choosing the proper set of density coordinates for model simulations.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cabbeling is not an issue when HYCOM is run in MICOM mode since there is no penetrating shortwave radiation, and since salinity alone is advected and diffused within isopycnic layers. When HYCOM is run with hybrid vertical coordinates, however, cabbeling is an issue because temperature and salinity are always mixed in the vertical and shortwave radiation can penetrate into the isopycnic coordinate domain. Horizontal advection and diffusion of temperature and salinity, and fluxes of temperature and salinity across vertical coordinates relocated by the hybrid coordinate algorithm can also contribute to cabbeling. When HYCOM is run with hybrid vertical coordinates, reliance is placed on the hybrid vertical coordinate adjustment algorithm to restore and maintain isopycnic conditions.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;There are two ways by which the user can reduce the influence of cabbeling. HYCOM contains the option of horizontally advecting and diffusing salinity and density, or temperature and density, instead of temperature and salinity. HYCOM also has the option to flux salinity and density, or temperature and density, instead of temperature and salinity, across vertical coordinates relocated by the hybrid coordinate algorithm. For further information on the problems that can be caused by cabbeling, refer to the documentation of the HYCOM horizontal advection/diffusion algorithms and the HYCOM hybrid vertical.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;HYCOM 1.0/2.0 is equipped with the algorithm of Sun _et al._ (1999) to account for the dynamical influence of thermobaric compressibility, or thermobaricity.

### References

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Brydon, D., S. Sun, and R. Bleck, 2001: A new approximation of the equation of state for seawater, suitable for numerical models.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sun, S., R. Bleck, C. Rooth, J. Dukowicz, E. Chassignet, and P. Killworth, 1999: Inclusion of thermobaricity in isopycnic-coordinate ocean models, _J. Phys. Oceanogr._, **29**, 2719-2729.