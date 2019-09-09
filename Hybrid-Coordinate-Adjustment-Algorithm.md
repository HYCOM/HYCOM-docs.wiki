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

![$image 10$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq10.png)

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If layer 1 is the deepest layer with nonzero thickness and it is too light, interface 2 cannot move downward to restore isopycnic conditions and a special algorithm must be executed: Since only interface 1 can be moved, this interface is moved downward to restore isopycnic conditions in layer 1. An “unmixing” algorithm is employed to achieve this goal. The water in layer 1 must be restratified into two sublayers such that the density of the upper sublayer exactly equals the density of layer 0, the density of the lower sublayer is close to the desired reference density, and the density averaged over the two sublayers equals the original layer density. Given

![$image qAlpha$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_qaplha.png)

interface 1 is relocated using

![$image 11$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq11.png)

Thermodynamical variables in the lower sublayer are then calculated using

![$image 12$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq12.png)

for _T_, and the same equation for _S_ and _a_. (Actually, two of the thermodynamical variables are diagnosed using (12) with the third estimated from the equation of state). The closeness of lower sublayer density to the reference density is sacrificed if necessary to achieve two goals: (1) to prevent the thickness of layer 1 from decreasing by more than 50% using

![$image 13$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq13.png)

where ∆<sub>2</sub> = (p<sub>2</sub> − p<sub>1</sub>)/2, and (2) to prevent runaway changes in _T_ and _S_ using

![$image 14$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/7_HCAA/HCAA_Eq14.png)

for _T_ and the analogous equation for _S_.

## _2. Effects of Cabbeling and the Nonlinear Equation of State_

In practice, if _T_ and _S_ are fluxed across the relocated interfaces, then perfect restoration of isopycnic conditions is not possible (a&tilde;<sub>1</sub> &ne; a&#770;<sub>1</sub>) due to the nonlinear equation of state. For this °μ p1 = min(p1, p2 − ∆2), (13) where ∆ =(p − p )/2, and (2) to prevent runaway changes in T and S using 221 11 reason, HYCOM allows the user to choose which two of the three thermodynamical variables T , S , and a are fluxed across the moving interface. In each case, the third variable is calculated using the equation of state. When a is one of the fluxed variables, then cabbeling is not a problem. However, since either T or S are no longer conserved in this case, it is desirable to minimize the negative influence of cabbeling to allow T and S to be fluxed across relocated interfaces. To achieve this, the following iterative procedure is included to insure in most cases °μ that α1 − α1   is smaller than a prescribed tolerance after applying the grid generator. The new T value that results from raising the interface is