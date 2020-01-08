<h1 align="center"> HYCOM Surface Fluxes </h1>
<p align="center"> <b>By George Halliwell, 25 August 2001</b> </p>

## General Remarks

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This note summarizes how surface fluxes are handled in HYCOM versions 1.0 and 2.0, focusing first on how the surface fluxes are input, then on the bulk formula parameterizations.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Surface fluxes of heat and mass, except for shortwave thermal radiation are absorbed in model layer 1, which is the full surface mixed layer when HYCOM is run in MICOM mode Shortwave radiation can penetrate to deeper layers, with the penetration depth depending on water clarity. The two-component (red and blue light) exponential decay model of Jerlov (1976) is used to calculate penetrating shortwave radiation in HYCOM. If HYCOM is run in MICOM mode, or if the simple Kraus-Turner mixed layer model 2 (see the HYCOM Kraus-Turner mixed layer model documentation) is used, all shortwave radiation is absorbed in the mixed layer. If the full Kraus-Turner mixed layer model 1 is used, penetrating shortwave radiation can be invoked as an option; otherwise, all shortwave radiation is absorbed in the mixed layer. Penetrating shortwave radiation is always used for KPP mixing and all non-slab mixed layer models that will be included in the future.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The depth of penetration is a function of water clarity, represented by the Jerlov water type. The water type is assigned integer values from 1 through 5, with 1 representing the clearest water. Given the incoming shortwave radiation flux S<sub>0</sub> at the surface, the flux passing through model interface _k_ located at pressure p<sub>k</sub> is

![$image 1$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/18_SF/SF_Eq1.png)

where _r_ is the fraction of light that is red, β<sub>R</sub> is the penetration depth scale of red light, and β<sub>B</sub> is the penetration depth scale of blue light. The parameters for all five Jerlov water types are summarized in the following table:

![$image table$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/18_SF/SF_table.png)

Presently, Jerlov water type is specified by the user for each grid point at the beginning of the model run. In the future, water type could be determined by biological or suspended sediment models.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;There are two choices for bulk parameterization of surface fluxes in HYCOM. The first is the standard constant bulk coefficients. The second is the sophisticated parameterization scheme of Kara _et al._ (2000) that has been extensively tested by researchers at the Naval Research Laboratory, and that was embedded in HYCOM by Alan Wallcraft of NRL. The user also has the option of relaxing nearsurface temperature or salinity to climatology.

### References

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Jerlov, N. G., 1976: _Marine Optics_. Elsevier, New York

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Kara, A. B., P A. Rochford, and H. E. Hurlburt, 2000: Efficient and accurate bulk parameterizations of air-sea fluxes for use in general circulation models. _J. Atmos. Ocean Tech._, **17**, 1421-1438.