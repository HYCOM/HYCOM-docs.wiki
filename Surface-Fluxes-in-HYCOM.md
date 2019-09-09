<h1 align="center"> HYCOM Surface Fluxes </h1>
<p align="center"> <b>By George Halliwell, 25 August 2001</b> </p>

## General Remarks

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This note summarizes how surface fluxes are handled in HYCOM versions 1.0 and 2.0, focusing first on how the surface fluxes are input, then on the bulk formula parameterizations.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Surface fluxes of heat and mass, except for shortwave thermal radiation are absorbed in model layer 1, which is the full surface mixed layer when HYCOM is run in MICOM mode Shortwave radiation can penetrate to deeper layers, with the penetration depth depending on water clarity. The two-component (red and blue light) exponential decay model of Jerlov (1976) is used to calculate penetrating shortwave radiation in HYCOM. If HYCOM is run in MICOM mode, or if the simple Kraus-Turner mixed layer model 2 (see the HYCOM Kraus-Turner mixed layer model documentation) is used, all shortwave radiation is absorbed in the mixed layer. If the full Kraus-Turner mixed layer model 1 is used, penetrating shortwave radiation can be invoked as an option; otherwise, all shortwave radiation is absorbed in the mixed layer. Penetrating shortwave radiation is always used for KPP mixing and all non-slab mixed layer models that will be included in the future.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The depth of penetration is a function of water clarity, represented by the Jerlov water type. The water type is assigned integer values from 1 through 5, with 1 representing the clearest water. Given the incoming shortwave radiation flux S0 at the surface, the flux passing through model interface k located at pressure pk is

![$image 1$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/18_SF/SF_Eq1.png)