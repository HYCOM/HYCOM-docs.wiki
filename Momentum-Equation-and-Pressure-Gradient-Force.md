<h1 align="center"> The Momentum Balance in HYCOM </h1>
<p align="center"> <b>By Rainer Bleck, 27 February 2000</b> </p>
<p align="center"> <b>Updated for HYCOM 1.0/2.0 by George Halliwell, 27 August 2001</b> </p>

## General Remarks

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Except for the vertical diffusion term, the momentum equation in HYCOM is the same as in MICOM with a few exceptions. The momentum balance has, of course, been modified to handle horizontally varying density in all model layers. Surface momentum flux accelerates only the fluid in layer 1 except when the Kraus-Turner mixed layer model Is used, when the momentum change is distributed over the full mixed layer depth that was calculated during the previous time step.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The most significant modification of the momentum equation in hybrid vertical coordinates concerns the horizontal pressure gradient force (PGF), which is discussed in detail below.

## The Horizontal Pressure Gradient Force in Generalized Coordinates

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Inahydrostaticfluid(∂φ/∂s=−α∂p/∂s),whereφ isthegeopotential,αisthespecific volume, and s is the generalized vertical coordinate, the layer mass-weighted PGF satisfies

![$image 1$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/14_MB/MB_Eq1.png)

The three-dimensional gradient form on the right indicates that only boundary forces can cause net accelerations of the fluid system. This has well known implications for vortex spinup and spindown. Given that the curl of the right side of (1) reduces to

![$image part$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/14_MB/MB_partdiv.png)

the interface pressure torques governing vortex spinup and spindown in individual _s_ coordinate layers have the form (_∇<sub>s</sub> × p∇<sub>s</sub>φ_). It is important to preserve these properties when numerically solving the fluid dynamics equations.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;It is therefore necessary to find a finite-difference expression for the PGF term [_α∇<sub>s</sub>p + ∇<sub>s</sub>φ_] in the horizontal momentum equation that can, after multiplication by layer pressure thickness, be transformed by finite difference operations into an analog of the right side of (1). To illustrate this, the x component of the rightmost term of (1) is written in the simplest possible, and thus plausible, form _δs(p&#x305;<sup>x</sup>δ<sub>x</sub>φ)_. Finite difference product differentiation rules allow this to be expanded as follows:

![$image Sigma$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/14_MB/MB_Sigma.png)

A finite difference equation analogous to (1) is obtained by rearranging terms and adding the analogous equation for the y component:

![$image alphaSigma$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/14_MB/MB_alphaSigma.png)

To preserve the conservation properties expressed by (1), the finite-difference PGF term must be evaluated in the form

![$image alphaDelt$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/14_MB/MB_Eq2.png)

The salient result of this analysis is that writing the undifferentiated factor α in the PGF formula as simply _α&#x305;<sup>x</sup>_ or _α&#x305;<sup>y</sup>_ can lead to spurious momentum and vorticity generation. To avoid this pitfall, α must be weighted by layer thickness in the PGF formula.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;For use in isopycnic or quasi-isopycnic models, it is convenient to express the PGF in terms of the Montgomery potential _M = φ + pα_ . The proper finite difference analog of _M_ in a staggered vertical grid (_p_ and φ carried on layer interfaces and α carried within layers) is

![$image M=supS+alphapsups$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/14_MB/MB_M.png)

The identity <img src="https://github.com/HYCOM/HYCOM-docs/blob/master/Images/14_MB/MB_Img_1.png" width="200" /> enables the _s_ derivative of _M_ to be expanded into

![$image $](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/14_MB/MB_Sigmasubs.png)

from which the finite difference analogs of the two common forms of the hydrostatic equation can be extracted:

![$image $](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/14_MB/MB_partM.png)

The x component of (2) becomes

![$image $](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/14_MB/MB_Eq4.png)

Making use of the relation

![$image $](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/14_MB/MB_ABsupx.png)

where δ'<sub>x</sub> represents the difference between two neighboring grid points; i.e., δ'<sub>x</sub> = ∆xδ<sub>x</sub>, the term within square brackets in (3) can be expanded into

![$image $](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/14_MB/MB_Eq4.png)

The above expression involves a total of four _p_ points located one grid distance ∆x apart on two consecutive _s_ surfaces. Substantial simplification is possible by labeling the four grid points as

![$image $](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/14_MB/MB_Eq5.png)

With a modest amount of algebra, the term within square brackets in (3) reduces to

![$image $](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/14_MB/MB_Eq_6.png)

Substitution of this expression inside the brackets of (3) yields the sought-after expression for the _x_ component of the PGF force. An analogous can be derived for the _y_ component.