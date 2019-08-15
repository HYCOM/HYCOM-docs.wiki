<h1 align="center"> KPP Vertical Mixing </h1>

## 1. Diapycnal Diffusivity in the Ocean Interior

The K-Profile Parameterization (KPP) model is described in detail in Large et al. (1994). To summarize the implementation of KPP mixing in HYCOM, model variables are first decomposed into mean (denoted by an overbar) and turbulent (denoted by a prime) components. Diapycnal diffusivities and viscosity parameterized in the ocean interior as follows:

![$image 1$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/a.png)

where ν ,ν ,ν are the interior diffusivities of potential temperature, salinity (which includes (θSm)
other scalars), and momentum (viscosity), respectively. Interior diffusivity/viscosity is assumed to consist of three components, which is illustrated here for potential temperature:

![$image 1$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/9_KPP/a.png)