<h1 align="center"> The Momentum Balance in HYCOM </h1>
<p align="center"> <b>By Rainer Bleck, 27 February 2000</b> </p>
<p align="center"> <b>Updated for HYCOM 1.0/2.0 by George Halliwell, 27 August 2001</b> </p>

## General Remarks

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Except for the vertical diffusion term, the momentum equation in HYCOM is the same as in MICOM with a few exceptions. The momentum balance has, of course, been modified to handle horizontally varying density in all model layers. Surface momentum flux accelerates only the fluid in layer 1 except when the Kraus-Turner mixed layer model Is used, when the momentum change is distributed over the full mixed layer depth that was calculated during the previous time step.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The most significant modification of the momentum equation in hybrid vertical coordinates concerns the horizontal pressure gradient force (PGF), which is discussed in detail below.

## The Horizontal Pressure Gradient Force in Generalized Coordinates

Inahydrostaticfluid(∂φ/∂s=−α∂p/∂s),whereφ isthegeopotential,αisthespecific volume, and s is the generalized vertical coordinate, the layer mass-weighted PGF satisfies

![$image 1$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/14_ME/ME_Eq1.png)