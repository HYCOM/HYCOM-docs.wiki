<h1 align="center"> Hybrid Coordinate Adjustment Algorithm </h1>

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Bleck (2002) describes the hybrid vertical coordinate grid generator along with its initial implementation in a global version of HYCOM. The following description also describes the substantial modification to this algorithm that has occurred since then.

## _1. Vertical Coordinate Adjustment in the Open Ocean_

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