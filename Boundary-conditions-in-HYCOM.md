## Overview
HYCOM versions 1.0 and 2.0 are equipped with two types of boundary conditions: Newtonian relaxation in sponge layers, and full open-ocean boundary conditions. Both of these types are summarized in this document. The full open-ocean boundary conditions were not implemented as if the initial release of HYCOM 2.0, but since have been activated and tested.
## Relaxation Boundary Conditions
HYCOM 1.0/2.0 contains a simple Newtonian relaxation scheme that can be used for sponge boundary zones, or more generally for relaxation to climatology within any model subdomain specified by the user. Within relaxation boundary zones, temperature, salinity, and vertical coordinate pressure levels are updated as follows for each time step:

![Equation 1](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/BC-Eq1.JPG)

where the hat denotes Levitus climatology, k is the layer or interface number, and 1μ− is the relaxation time scale. The user specifies the values of 1μ− at each grid point, setting it to nonzero values where relaxation is to be performed. This results in a two-dimensional mask that defines the relaxation zones. Software is provided with HYCOM 1.0/2.0 that first horizontally interpolated Levitus climatology to model grid points at the original z levels, then transforms these vertical profiles to isopycnic coordinates at each model grid point. Thus, the profiles of μT, $S, and μp used in (1) are isopycnic beneath the surface mixed layer.When HYCOM is run with isopycnic vertical coordinates (MICOM mode), temperature and salinity are both relaxed in the non-isopycnic mixed layer (layer 1) while salinity only is relaxed in deeper layers with temperature diagnosed from the equation of state to preserve the isopycnic reference density. 

When HYCOM is run with isopycnic vertical coordinates (MICOM mode), temperature and salinity are both relaxed in the non-isopycnic mixed layer (layer 1) while salinity only is relaxed in deeper layers with temperature diagnosed from the equation of state to preserve the isopycnic reference density. When HYCOM is run with hybrid vertical coordinates, both temperature and salinity are relaxed in the upper n<sub>hyb</sub> layers, where n<sub>hyb</sub> is the user-specified number of hybrid layers, and salinity alone is relaxed in deeper layers with temperature diagnosed from the equation of state. When HYCOM is run with hybrid coordinates, all pressure interfaces are relaxed to climatology. When the model is run with isopycnic coordinates, all interfaces except 2 are relaxed to avoid adjusting the mixed layer base. Of course, all interfaces greater than 2 are prevented from becoming shallower than interface 2.
## Open Boundary Conditions
Due to the fundamental ill posedness of the open boundary value problem in hydrostatic models (e.g. Oliger and Sundstrom, 1978), limited-area modeling with the primitive equations is more an art than a science. Open boundary conditions that have worked reasonably well in MICOM, and that have been adapted for HYCOM, are discussed here.

The main features of the open boundary scheme are as follows:
1. No distinction is made between inflow and outflow boundaries.
1. Boundary conditions for the barotropic and baroclinic mode are formulated separately.
1. The well-posed boundary conditions developed by Browning and Kreiss (1982, 1986), which work well in single-layer, shallow-water models, are applied to the barotropic mode, specifically the pressure field and normal velocity component.
1. Barotropic tangential velocity components are prescribed.
1. Baroclinic velocities normal to the boundary, as well as total (barotropic plus baroclinic) mass fluxes, are prescribed.
1. Baroclinic tangential velocity components are nudged toward prescribed values.
1. Other boundary conditions for the baroclinic mode are applied not only at points directly on the boundary, but in a finite-width “sponge” zone. They include interface pressure nudging, damping of the tendency term in the continuity equation, and enhanced viscosity in the momentum equations.

## Details
The approach in item 1 above is taken in recognition of the fact that, regardless of the direction of the physical flow, information generally passes through the boundary in both directions. Making a distinction between inflow and outflow boundaries is therefore justified only with regard to advection of material properties, such as temperature, salinity, and potential vorticity.

Concerning item 3, Browning and Kreiss (1982, 1986) suggest that well-posed boundary conditions for modeling fluid flow in open domains can be derived from the theory of characteristics. In the case of two independent variables _x,t_ characteristics are curves _x(t)_, which, if used as coordinate axes, reduce a set of coupled p.d.e.’s to a set of uncoupled o.d.e.’s.They arise during attempts to construct, through Taylor series expansion, the solution of a system of p.d.e.’s in the vicinity of a boundary curve in _x,t_ space along which the dependent variables and their normal derivatives are prescribed. Specifically, characteristics are curves that are unsuitable as boundary curves because the Taylor series coefficients cannot be uniquely determined from conditions prescribed along these curves.

Consider a simple hyperbolic system describing gravity wave propagation in a shallow fluid layer moving at speed _U_:

