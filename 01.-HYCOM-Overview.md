## General Remarks
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The HYbrid Coordinate Ocean Model (HYCOM; (Halliwell et al., 1998; 2000; Bleck, 2001) is a primitive equation ocean general circulation model that evolved from the Miami Isopycnic-Coordinate Ocean Model (MICOM) developed by Rainer Bleck and colleagues. MICOM has become one of the premier ocean circulation models, having been subjected to validation studies (e.g. Chassignet et al., 1996; Roberts et al., 1996; Marsh et al., 1996) and used in numerous ocean climate studies (e.g., New and Bleck, 1995; New et al., 1995; Hu, 1996, 1997; Halliwell, 1997, 1998; Bleck 1998 and references therein). HYCOM was developed to address known shortcomings of the MICOM vertical coordinate scheme. MICOM vertical coordinates are isopycnic except for model layer 1, which is a non-isopycnic slab mixed layer. This leads to two significant problems: First, slab models must be used to govern mixed layer entrainment and detrainment. MICOM was equipped with a Kraus-Turner type model as described in Niiler and Kraus (1977), but using the modified turbulent kinetic energy balance parameterization of Gaspar (1988). Second, vertical coordinates are “wasted” because all model layers less dense than the mixed layer (layer 1) exist as zero-thickness layers at the mixed layer base. Although MICOM has produced good scientific results, improvements in the representation of vertical mixing, and the representation of oceanic flow in shallow-water and weakly stratified regions are constrained by these vertical coordinate limitations.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Vertical coordinates in HYCOM remain isopycnic in the open, stratified ocean. However, they smoothly transition to z coordinates in the weakly-stratified upper-ocean mixed layer, to terrain-following sigma coordinate in shallow water regions, and back to level coordinates in very shallow water. The latter transition prevents layers from becoming too thin where the water is very shallow. The vertical coordinates that were “wasted” in MICOM are used to provide vertical resolution within the surface mixed layer. This enables the use of more sophisticated non-slab closure schemes. One important goal for HYCOM is to provide the capability of selecting among several different vertical mixing schemes for both the surface mixed layer and the comparatively weak interior diapycnal mixing. No vertical mixing algorithm can provide a perfect representation of ocean mixing and its influence on ocean circulation and climate. When using an ocean model to study processes sensitive to vertical mixing, it is a good idea to run simulations with different mixing algorithms to quantify the sensitivity of scientific results to the mixing parameterizations. One specific example is the use of coupled ocean-atmosphere models to quantify global warming rates expected from greenhouse gas increases. This warming is likely to be sensitive to the parameterization of vertical mixing in the ocean model. HYCOM is designed to easily test these sensitivities whether used alone or in a coupled system. Sensitivity of ocean mixing to other factors such as the vertical structure and resolution of the vertical grid can also be readily tested.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The the K-Profile Parameterization (KPP, Large et al., 1994; 1997) algorithm was included as the first non-slab mixed layer model for several reasons. It provides mixing throughout the 
water column with an abrupt but smooth transition between the vigorous mixing in the surface boundary layer and the relatively weak diapycnal mixing in the ocean interior. It works on a relatively coarse and unevenly spaced vertical grid. It parameterizes the influence of a larger suite of physical processes than other commonly used mixing schemes. In the ocean interior, the contribution of background internal wave breaking, shear instability mixing, and double diffusion (both salt fingering and diffusive instability) are parameterized. In the surface boundary layer, the influences of wind-driven mixing, surface buoyancy fluxes, and convective instability are parameterized. The KPP algorithm also parameterizes the influence of nonlocal mixing of T and S, which permits the development of countergradient fluxes. The Kraus-Turner slab model has also been included in HYCOM. With the release of HYCOM version 2.1, two additional mixed layer models have been included: the dynamical instability model of Price et al. (1986), and the Mellor-Yamada level 2.5 turbulence closure used in the Princeton Ocean Model (Mellor and Yamada, 1982; Mellor, 1998). Other mixed layer models will be included in the near future, such as the model developed recently by Canuto (2000).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;HYCOM versions 1.0 and 2.0 have already been released, with development the result of collaborative efforts between the University of Miami, the Los Alamos National Laboratory, and the Naval Research Laboratory. The present set of documents describes algorithms contained in HYCOM version 2.1. The user has control over setting up the model domain, generating the forcing fields, and generating either climatology fields or output fields from other model simulations to use for boundary and interior relaxation. The model is fully parallellized, and it is designed to be portable among all UNIX-based systems. It is equipped with inert tracer code, which has been significantly improved from the inert tracer code originally included in HYCOM.  The tracer is now a full-fledged prognostic scalar that is carried at both leapfrog time steps. As in MICOM, surface values of the tracer are maintained at a value of 1.0.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ongoing HYCOM research has been funded under the National Oceanographic Partnership Program (NOPP) and the Office of Naval Research (ONR) to develop it for use in a global ocean data assimilation system and as the ocean component of a coupled ocean-atmosphere model.

## HYCOM Documentation
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The HYCOM documentation listed here describes algorithms contained in version 2.1. Detailed descriptions of HYCOM algorithms are provided in the following summaries:

* advdiff.pdf (horizontal advection/diffusion)
* boundary.pdf (boundary conditions)
* diapycnal.pdf (three interior diapycnal mixing algorithms)
* float.pdf (synthetic floats/drifters/moorings)
* hybrid.pdf (hybrid vertical coordinate adjustment)
* ice.pdf (energy loan ice model)
* KPP.pdf (K-Profile Parameterization vertical mixing)
* KT.pdf (three Kraus-Turner mixed layer models)
* mesh.pdf (horizontal mesh)
* momentum.pdf (momentum equation, including pressure gradient force)
* MY.pdf (Mellor-Yamada level 2.5 turbulence closure vertical mixing)
* PWP.pdf (Price-Weller-Pinkel dynamical instability vertical mixing)
* state.pdf (equation of state, including cabbeling and thermobaricity)
* surface.pdf (surface fluxes, including penetrating shortwave radiation)
* vdiff.pdf (solution of vertical diffusion equation)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;These documents focus on algorithms that are unique to HYCOM or that have been significantly modified from MICOM. The user should consult MICOM documentation for information on other algorithms such as the continuity equation, barotropic momentum equation, advection algorithm, and vertical mode splitting. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;These documents do not provide information on how to set up and run the model, and do not provide information on computer issues such as parallelization and file formats. This information is provided on README files provided with the model code.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Initial results from HYCOM simulations emphasizing model development and validation are presented in three complementary papers. Rainer Bleck conducts basic tests of HYCOM performance, in particular the vertical coordinate adjustment algorithm (Bleck, 2001). George Halliwell evaluates the performance of different vertical mixing algorithms in conjunction with the vertical coordinate adjustment algorithm in a low-resolution simulation of the Atlantic Ocean (Halliwell, 2001). Finally, Chassignet et al. (2001) evaluate the vertical coordinate algorithm in conjunction with model resolution, reference density, and thermobaricity.

## References

Bleck, R., 1998: Ocean modeling in isopycnic coordinates. Chapter 18 in Ocean Modeling and Parameterization, E. P. Chassignet and J. Verron, Eds., NATO Science Series C: Mathematical and Physical Sciences, Vol. 516, Kluwer Academic Publishers, 4223-448.

Bleck, R., 2002: An oceanic general circulation model framed in hybrid isopycnic-Cartesian coordinates. _Ocean Modeling_, 4, 55-88.

Bleck, R., C. Rooth, D. Hu, and L. T. Smith, 1992: Ventilation patterns and mode water formation in a wind- and thermodynamically driven isopycnic coordinate model of the North Atlantic. _J. Phys. Oceanogr._, 22, 1486-1505.

Canuto, V. M., 2000: Ocean turbulence: A model with shear, stratification, and salinity. NASA Goddard Institute for Space Studies, Unpublished manuscript.

Chassignet, E. P., L. T. Smith, R. Bleck, and F. O. Bryan, 1996: A model comparison: numerical simulations of the North and Equatorial Atlantic oceanic circulation in depth and isopycnic coordinates. _J. Phys. Oceanogr._, 26, 1849-1867.

Chassignet, E. P., L. Smith, G. R. Halliwell, and R. Bleck, 2001: North Atlantic simulations with the hybrid coordinate ocean model (HYCOM): Impact of the vertical coordinate choice and resolution, reference density, and thermobaricity. To be submitted to (currently undecided).

Gaspar, Ph., 1988: Modeling the seasonal cycle of the upper ocean. _J. Phys. Oceanogr._, 18, 161-180.

Halliwell, G. R., Jr., 1997: Simulation of decadal/interdecadal variability the North Atlantic driven by the anomalous wind field. Proceedings, Seventh Conference on Climate Variations, Long Beach, CA, 97-102.

Halliwell, G. R., Jr., 1998: Simulation of North Atlantic decadal/multi-decadal winter SST anomalies driven by basin-scale atmospheric circulation anomalies. _J. Phys. Oceanogr._, 28, 5-21.

Halliwell, Jr., G. R., 2001: Evaluation of vertical coordinate and vertical mixing algorithms in the hybrid-coordinate ocean model (HYCOM). To be submitted to _Ocean Modeling_.

Halliwell, G. R., Jr., R. Bleck, and E. Chassignet, 1998: Atlantic Ocean simulations performed using a new hybrid-coordinate ocean model. EOS, Fall 1998 AGU Meeting.

Halliwell, G .R, R. Bleck,  E. P. Chassignet, and L.T. Smith, 2000: mixed layer model validation in Atlantic Ocean simulations using the Hybrid Coordinate Ocean Model (HYCOM). EOS, 80, OS304.

Hu, D., 1996: On the sensitivity of thermocline depth and meridional heat transport to vertical diffusivity in OGCMs. _J. Phys. Oceanogr._, 26, 1480-1494.

Hu, D., 1997: Global-scale water masses, meridional circulation, and heat transport simulated with a global isopycnic ocean model. _J. Phys. Oceanogr._, 27, 96-120.

Large, W. G., J. C. Mc Williams, and S. C. Doney, 1994: Oceanic vertical mixing: a review and a model with a nonlocal boundary layer parameterization. _Rev. Geophys_. 32, 363-403.

Large, W. G., G. Danabasoglu, S. C. Doney, and J. C. McWilliams, 1997: Sensitivity to surface forcing and boundary layer mixing in a global ocean model: annual-mean climatology. _J. Phys. Oceanogr._, 27, 2418-2447. 

Marsh, R., M. J. Roberts, R. A. Wood, and A. L. New, 1996: An intercomparison of a Bryan-Cox-type ocean model and an isopycnic ocean model, part II: the subtropical gyre and meridional heat transport. _J. Phys. Oceanogr._, 26, 1528-1551.

Mellor, G. L., 1998: Users Guide for a Three-Dimensional, Primitive Equation Numerical Ocean Model. Available on the Princeton Ocean Model web site.

Mellor, G. L. and Yamada, T., 1982: Development of a turbulence closure model for geophysical fluid problems. Rev. Geophys. _Space Phys._, 20, 851-875.

New, A. and R. Bleck, 1995: An isopycnic model of the North Atlantic, Part II: interdecadal variability of the subtropical gyre. _J. Phys. Oceanogr._, 25, 2700-2714.

New, A., R. Bleck, Y. Jia, R. Marsh, M. Huddleston, and S. Barnard, 1995: An isopycnic model of the North Atlantic, Part I: model experiments. _J. Phys. Oceanogr._, 25, 2667-2699.

Niiler, P.P. and E. B. Kraus, 1977: One-dimensional models. In Modeling and Prediction of the Upper Layers of the Ocean, E. B. Kraus, Editor. Pergamon, New York, 143-172

Price, J. F., R. A. Weller, and R. Pinkel, 1986: Diurnal cycling: Observations and models of the upper ocean response to diurnal heating, cooling, and wind mixing. _J. Geophys. Res._, 91, 8411-8427. 

Roberts, M. J., R. Marsh, A. L. New, and R. A. Wood, 1996: An intercomparison of a Bryan-Cox-type ocean model and an isopycnic ocean model, part I: the subpolar gyre and high-latitude processes. _J. Phys. Oceanogr._, 26, 1495-1527.

Smith, L.T., E.P. Chassignet, R. Bleck, and G.R. Halliwell, 2000: A hybrid-coordinate open-boundary-condition regional model for the Inter-American Seas. _EOS_, 80, OS71.