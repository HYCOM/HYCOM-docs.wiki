<h1 align="center"> Hybrid Coordinate Adjustment Algorithm </h1>

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Bleck (2002) describes the hybrid vertical coordinate grid generator along with its initial implementation in a global version of HYCOM. The following description also describes the substantial modification to this algorithm that has occurred since then.

### _1. Vertical Coordinate Adjustment in the Open Ocean_

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The algorithm controlling the transition between isopycnic and level (_p_) coordinates in the open ocean works as follows: Consider three consecutive isopycnic layers labeled 0, 1, and 2 in a stratified water column where the user has set the minimum thicknesses to d<sub>0</sub>, d<sub>1</sub>, and d<sub>2</sub>, respectively. Suppose that specific volume &alpha;<sub>1</sub> differs from its isopycnic reference value &alpha;&#770;<sub>1</sub> . To restore isopycnic conditions, it is necessary to re-discretize the water column in a manner that preserves the overall height of the column, represented by the integral &int;&alpha;_dp_, while changing &alpha;<sub>1</sub> to &alpha;&#770;<sub>1</sub>. Conservation of the integral requires that one or more layer interfaces must be relocated to different pressure levels. If layer 1 is too dense (&alpha;<sub>1</sub> < &alpha;&#770;<sub>1</sub>), the upper interface is moved upward to μ transfer less-dense water from layer 0 to layer 1. If layer 1 is too light (&alpha;<sub>1</sub> > &alpha;&#770;<sub>1</sub>), the lower interface is moved downward to transfer denser water from layer 2 to layer 1. This method does not work for the model layer in contact with the bottom if it is too light. A special algorithm described below is included to handle this case by extruding water into the layer above.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The two cases &alpha;<sub>1</sub> < &alpha;&#770;<sub>1</sub> and &alpha;<sub>1</sub> > &alpha;&#770;<sub>1</sub> are discussed separately. For the first case where the layer is too dense (&alpha;<sub>1</sub> < &alpha;&#770;<sub>1</sub>), the upper interface is moved upward and mass is exchanged between layers 0 and 1. Conservation of &int;&alpha;_dp_ requires that the upper interface be moved to the new pressure interface

![$image 1$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq1.png)

Since the weight assigned to p2 is negative, (1) will not necessarily yield a solution p&#770;1 > p0 for large differences between α1 and α&#770;1 . This is no problem because the minimum thickness constraint is applied to layer 0 by replacing p&#770;1 by

![$image 2$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq2.png)

where ∆<sub>0</sub> is a specified minimum layer thickness. Of course, moving the interface to &tilde;p instead of p&#770; no longer permits isopycnic conditions to be restored.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Following Bleck and Benjamin (1993), the user chooses the absolute minimum thickness δ<sub>0</sub>. The actual minimum thickness ∆<sub>0</sub> is then calculated in a manner that insures a smooth transition between the isopycnic and non-isopycnic domains. The function ∆<sub>0</sub> is determined by a μ continuously differentiable “cushion” function, which for large positive arguments ∆_p_ ≡ p&#770;<sub>1</sub> − p<sub>0</sub> returns the argument ∆_p_ (meaning that &tilde;p<sub>1</sub> = p&#770;<sub>1</sub>) and for large negative arguments returns δ<sub>0</sub>:

![$image 3$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq3.png)

where the constants are given by

![$image 4$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq4.png)

The limits q<sub>min</sub> and q<sub>max</sub> control the width of the transition zone between isopycnic and _z_ coordinates, and are set to default values of q<sub>min</sub> = -2 and q<sub>max</sub> = 4. When the upper interface must be raised, lighter water is entrained to increase α<sub>1</sub> to a value &tilde;α<sub>1</sub>:

![$image 5$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq5.png)

However, application of the minimum thickness requirement can make it necessary for the upper interface to be lowered (&tilde;p<sub>1</sub> > p<sub>1</sub>) and thus modify layer 0. Conservation of &int;α_dp_ then leads to

![$image 6$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq6.png)

The preservation of minimum layer thickness by increasing the thickness of layer 0 always overrides attempts to restore isopycnic conditions.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;For the second case where layer 1 is too light (α<sub>1</sub> > α&#770;<sub>1</sub>), the lower interface is moved downward and mass from layer 2 is entrained into layer 1. Conservation of &int;α_dp_ yields the new pressure level to which the interface must be relocated:

![$image 7$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq7.png)

To maintain the minimum thickness of layer 2p&#770;<sub>2</sub> is replaced by

![$image 8$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq8.png)

where ∆<sub>2</sub> is determined from the cushion function

![$image 9$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq9.png)

with ∆p ≡ p<sub>3</sub> − p&770;<sub>2</sub>. The following additional limitations are imposed on &tilde;p<sub>2</sub>:

![$image 10$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq10.png)

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If layer 1 is the deepest layer with nonzero thickness and it is too light, interface 2 cannot move downward to restore isopycnic conditions and a special algorithm must be executed: Since only interface 1 can be moved, this interface is moved downward to restore isopycnic conditions in layer 1. An “unmixing” algorithm is employed to achieve this goal. The water in layer 1 must be restratified into two sublayers such that the density of the upper sublayer exactly equals the density of layer 0, the density of the lower sublayer is close to the desired reference density, and the density averaged over the two sublayers equals the original layer density. Given

![$image qAlpha$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_qalpha.png)

interface 1 is relocated using

![$image 11$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq11.png)

Thermodynamical variables in the lower sublayer are then calculated using

![$image 12$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq12.png)

for _T_, and the same equation for _S_ and _a_. (Actually, two of the thermodynamical variables are diagnosed using (12) with the third estimated from the equation of state). The closeness of lower sublayer density to the reference density is sacrificed if necessary to achieve two goals: (1) to prevent the thickness of layer 1 from decreasing by more than 50% using

![$image 13$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq13.png)

where ∆<sub>2</sub> = (p<sub>2</sub> − p<sub>1</sub>)/2, and (2) to prevent runaway changes in _T_ and _S_ using

![$image 14$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq14.png)

for _T_ and the analogous equation for _S_.

### _2. Effects of Cabbeling and the Nonlinear Equation of State_

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;In practice, if _T_ and _S_ are fluxed across the relocated interfaces, then perfect restoration of isopycnic conditions is not possible (&tilde;a<sub>1</sub> &ne; a&#770;<sub>1</sub>) due to the nonlinear equation of state. For this reason, HYCOM allows the user to choose which two of the three thermodynamical variables _T_, _S_, and _a_ are fluxed across the moving interface. In each case, the third variable is calculated using the equation of state. When _a_ is one of the fluxed variables, then cabbeling is not a problem. However, since either _T_ or _S_ are no longer conserved in this case, it is desirable to minimize the negative influence of cabbeling to allow _T_ and _S_ to be fluxed across relocated interfaces. To achieve this, the following iterative procedure is included to insure in most cases that |&tilde;α<sub>1</sub> − α&#770;<sub>1</sub>| is smaller than a prescribed tolerance after applying the grid generator. The new _T_ value that results from raising the interface is

![$image 15$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq15.png)

With _S_<sub>1</sub> estimated in the same manner, a new estimate of &tilde;α is made using the model equation of state. If |&tilde;α<sub>1</sub> − α&#770;<sub>1</sub>| exceeds the required tolerance, then a&#770;<sub>1</sub> is recalculated using

![$image 16$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq16.png)

In this step, p&#770;<sub>1</sub> is not permitted to exceed _p_<sub>1</sub>. The resulting specific volume &tilde;α<sub>1</sub> is then recalculated, and if the prescribed tolerance is not achieved, then p&#770;<sub>1</sub> is recalculated by the same procedure. The procedure is repeated up to five times if necessary.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Although uncommon, there is a more significant problem that can arise from the nonlinear equation of state when _T_ and _S_ are fluxed across relocated interfaces. During HYCOM development, cabbeling resulting from vertical coordinate adjustment (in conjunction with _T_ and _S_ horizontal advection and diffusion) caused excessive interface relocation in limited regions such as beneath the Mediterranean salt tongue. The nonlinear equation of state can, for certain _T_, _S_ profiles, produce either insignificant density changes or density changes of the wrong sign within a model layer when the grid generator relocates either the upper or lower interface. Repeated application of the grid generator then produces unacceptably large vertical coordinate migration. Code is therefore included in HYCOM to suppress the vertical coordinate adjustment when the change in α<sub>1</sub> does not have the expected sign or when excessive coordinate migration would be necessary to restore isopycnic conditions.

### _3. The Complete Adjustment Algorithm Governing the p-Isopycnic-Sigma Coordinate Transitions_

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The complete hybrid coordinate adjustment algorithm in HYCOM also includes the transition between the open-ocean _p_ and isopycnic coordinates to sigma coordinates in shallow water and back to _p_ coordinates in very shallow water. This is implemented in a very simple manner. First, the user specifies the number of model layers _N<sub>s</sub>_ that are to become sigma coordinates along with the absolute minimum thickness δ<sub>min</sub> that is permitted for the sigma coordinates. These are specified in addition to the user-specified open-ocean minimum thicknesses d<sub>k</sub> for layer _k_. The minimum thickness of the sigma coordinates is constant for all model layers and is given by

![$image 17$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq17.png)

where _D_ is the total water depth.

The full grid generator is then implemented by calculating the following minimum thickness value for each model layer:

![$image 18$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq18.png)

In a given model layer, the transition to sigma coordinates occurs where the water depth becomes sufficiently shallow to make δ<sub>s</sub> < δ<sub>k</sub>. The transition back to level coordinates occurs where the water depth becomes sufficiently shallow to make δ<sub>s</sub> < δ<sub>min</sub>. Thus, the proper coordinate s min transformation is assured if δ<sub>k</sub> is replaced by δ<sub>k</sub> before executing the vertical coordinate adjustment. Only the upper _N<sub>s</sub>_ layers will transition to sigma coordinates. Deeper layers will collapse to zero thickness at the bottom.

### _4. Implementation Issues_

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;When the hybrid grid generator is called, it is executed separately at each grid point. Thermodynamical variables are adjusted first at the pressure grid points. Before adjusting the vertical coordinates, the initial one-dimensional profiles of temperature, salinity, and density, plus the one-dimensional array of interface pressures, are saved. If the primary Kraus-Turner mixed layer model is selected, an unmixing algorithm must be performed so that the thermodynamical adjustments are consistent with this model. The model layer containing the mixed layer base is divided into two sublayers, and the mixed layer base is temporarily considered to be an additional vertical coordinate. Thermodynamical variables in the two sublayers are then estimated using the same “unmixing” algorithm that is used in the KTA model.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Once the profiles are saved, the vertical adjustment of vertical coordinates is performed at the pressure grid points using the previously outlined procedures. The subsequent adjustments of model thermodynamical variables and momentum must conserve their vertically averaged values and, for the thermodynamical variables, restore density as close to the isopycnic reference value as possible. The classic donor cell scheme satisfies these criteria, but has the undesirable property of being directionally dependent. For example, consider a sequence of model interfaces that have been moved downward to increase the density of intervening layers. If variables are mixed across the relocated interfaces from the top down, the mixing that previously occurred in layer _k_ - 1 does not influence the mixing in layer _k_. If variables are mixed from the bottom up, however, the mixing that previously occurred in layer _k_ + 1 does influence the mixing in layer
_k_.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The algorithm included in HYCOM remaps each variable from the old to the new vertical grid in a manner that satisfies the two conditions mentioned above, but that is not directionally dependent. Given interface pressures _p<sub>k</sub>_ on the old grid and _&tilde;p<sub>k</sub>_ on the adjusted grid, where _K_ is the number of model layers, the old temperature profile is mapped onto the new adjusted vertical coordinates using

![$image 19$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq19.png)

Note that _K_ must be increased by one when the KTA mixed layer model is used to account for the two sublayers within the layer containing the mixed layer base. In practice, the summation is performed between _k_ = _k_<sub>1</sub> to _k_ = _k_<sub>2</sub> in order to eliminate layers on the old vertical grid that do not overlap layers on the new grid. The downside to this procedure occurs in a model layer _k_ if the interface _k_ above is relocated upward and the interface _k_ + 1 below is relocated downward. In this case, the simultaneous mixing across both interfaces will prevent perfect restoration of the isopycnic reference density in layer _k_. However, repeated application of this procedure will tend to drive the density of layer _k_ toward its reference density. This fact coupled with the absence of directional dependence support our choice of (19) to remap variables on the adjusted grid in lieu of a one-way donor cell scheme.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Donor-cell vertical advection schemes are known to produce numerically induced diffusion. For this reason, the re-mapping scheme has been further modified at the Naval Research Laboratory by A. J. Wallcraft to use the higher-order PLM algorithm within the nearsurface non- isopycnic domain where the distances that interfaces are relocated are relatively large, and numerical diffusion is thus expected to be large. In the isopycnic interior where mixing is very weak, the original remapping algorithm is retained because the PLM algorithm has the undesirable effect of changing values of layer variables within a layer when fluid is only detrained from that layer. Tests have validated that this undesirable effect is outweighed by the positive effect of numerical diffusion reduction.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;After adjusting the thermodynamical variables at pressure grid points, the momentum components are then adjusted on the _u_, _v_ grid points in a manner that conserves vertically averaged momentum. The old and new vertical coordinates obtained at pressure grid points are first interpolated to the _u_ grid points. The adjustment of u is then performed using an equation of the form (19). The same procedure is used to update _v_ at the _v_ grid points.

## References

Bleck, R., 2002: An oceanic general circulation model framed in hybrid isopycnic-Cartesian coordinates. _Ocean Modelling_, 4, 55-88.

Bleck, R. and S. Benjamin, 1993: Regional weather prediction with a model combining terrain- following and isentropic coordinates, Part 1: Model description. Mon. Wea. Rev., 121, 1770-1785.