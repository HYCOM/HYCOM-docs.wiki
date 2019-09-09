<h1 align="center"> Diagnosis of Kinematic Vertical Velocity in HYCOM </h1>
<p align="center"> <b>By George Halliwell, 28 November 2004</b> </p>

## Overview

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The vertical velocity _w_ in Cartesian coordinates is determined by vertically integrating the continuity equation

![$image 1$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/20_DKVV/DKVV_Eq1.png)

downward from the surface, where subscripts denote the variable held constant during partial differentiation. Model variables in HYCOM are stored on a non-Cartesian (x,y,s ) coordinate system, where the generalized vertical coordinates are surfaces of constant s , typically density in the ocean interior and fixed pressure levels near the ocean surface and in shallow coastal regions. To use equation (1) to estimate w profiles at HYCOM grid points, horizontal velocity components must be re-gridded to constant z levels before integrating (1) downward from the surface. This re-gridding must be performed at high vertical resolution to provide accurate vertical profiles of _w_.