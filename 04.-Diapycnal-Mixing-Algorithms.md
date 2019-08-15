<h1 align="center"> Interior Diapycnal Mixing in HYCOM </h1>
<p align="center"> <b>By Rainer Bleck, Shan Sun, George Halliwell, 27 August 2001</b> </p>

## General Remarks

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;There are three diapycnal mixing algorithms included in HYCOM version 1.0/2.0. When HYCOM is run with hybrid vertical coordinates and the Kraus-Turner mixed layer model is used, one of two interior diapycnal mixing algorithms must be selected. The first choice is is essentially the implicit KPP mixing scheme with the surface boundary layer algorithm stripped out, and is presented as model 1 below. The second choice is the explicit MICOM algorithm modified to run with hybrid vertical coordinates, which is presented as model 2 below. When HYCOM is run with isopycnic vertical coordinates (MICOM mode), the explicit MICOM algorithm (the one embedded in MICOM 2.8) is used, which is presented as model 3 below. 

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Both versions of the explicit model mix only the thermodynamical variables and scalars carried at pressure grid points. The explicit KPP-like model also mixes momentum at _u_ and _v_ grid points.

## Model 1: Hybrid Coordinate Implicit Algorithm (Interior Mixing From KPP)

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This model consists of the interior ocean part of the KPP vertical mixing algorithm. Model variables are decomposed into mean (denoted by an overbar) and turbulent (denoted by a prime)
components. Diapycnal diffusivities and viscosity parameterized in the ocean interior as follows:

![$\overline{w^{\prime} \theta^{\prime}}=-K_{\theta} \frac{\partial \overline{\theta}}{\partial z}, \quad \overline{w^{\prime} S^{\prime}}=-K_{S} \frac{\partial \overline{S}}{\partial z}, \quad \overline{w^{\prime} \mathbf{v}^{\prime}}=-K_{m} \frac{\partial \overline{\mathbf{v}}}{\partial z}$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq1.png)

 where (K<sub>&theta;</sub>, K<sub>S</sub>, K<sub>m</sub>) are the interior diffusivities of potential temperature, salinity (plus other scalars), and momentum (viscosity), respectively. Interior diffusivity/viscosity is assumed to consist of three components, which is illustrated here for potential temperature:

![$K_{\theta}=K_{\theta}^{s}+K_{\theta}^{w}+K_{\theta}^{d}$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq2.png)

 where K<sup>S</sup><sub>&theta;</sub> is the contribution of resolved shear instability, K<sup>w</sup><sub>&theta;</sub> is the contribution of unresolved shear instability due to the background internal wave field, and K<sup>d</sup><sub>&theta;</sub> is the contribution of double diffusion. Only the first two processes contribute to viscosity.


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The contribution of shear instability is parameterized in terms of the gradient Richardson number calculated at model interfaces:

![$R i_{g}=\frac{N^{2}}{\left(\frac{\partial \overline{u}}{\partial z}\right)^{2}+\left(\frac{\partial \overline{v}}{\partial z}\right)^{2}}$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_RigN2uz2vz2.png)

 where mixing is triggered when _Ri<sub>g</sub>_ = _Ri<sub>0</sub>_ < 0.7. The contribution of shear instability is the same for _&theta;_ diffusivity, _S_ diffusivity, and viscosity (K<sup>s</sup> = K<sup>s</sup><sub>&theta;</sub> = K<sup>s</sup><sub>S</sub> = K<sup>s</sup><sub>m</sub>), and is given by

![$Equation 3$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq3.png)

 where _K_<sup>0</sup> = 50x10<sup>-4</sup>m<sup>2</sup>s<sup>-1</sup>, _Ri_<sub>0</sub> = 0.7, and _P_=3.


 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The diffusivity that results from unresolved background internal wave shear is given by

![$K_{\theta}^{w}=K_{S}^{w}=0.1 \times 10^{-4} \mathrm{m}^{2} \mathrm{s}^{-1}$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq4.png)

 Based on the analysis of Peters et al. (1988), Large et al. (1994) determined that viscosity due to
unresolved background internal waves should be an order of magnitude larger, and is thus
assumed to be

![$K_{m}^{w}=1.0 \times 10^{-4} \mathrm{m}^{2} \mathrm{s}^{-1}$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq5.png)


 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Regions where double diffusive processes are important are identified using the double diffusion density ratio:

![$R_{\rho}=\frac{\alpha \frac{\partial \overline{\theta}}{\partial z}}{\beta \frac{\partial \overline{S}}{\partial z}}$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq6.png)

 where &alpha; and &beta; are thermal expansion coefficients for temperature and salinity, respectively. For salt fingering (warm, salty water overlying cold, fresh water), salinity/scalar diffusivity is given by

![$\begin{array}{cc}{\frac{K_{S}^{d}}{K_{f}}=} & {\left[1-\left(\frac{R_{\rho}-1}{R_{\rho}^{0}-1}\right)^{2}\right]^{P}} & {1.0<R_{\rho}<R_{\rho}^{0}} \\ {} & {\frac{K_{S}^{d}}{K_{f}}=0} & {R_{\rho} \geq R_{\rho}^{0}}\end{array}$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq7.png)

and temperature diffusivity is given by

![$K_{\theta}^{d}=0.7 K_{S}^{d}$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq8.png)

where K<sub>&fnof;</sub> = 10x10<sup>-4</sup>m<sup>2</sup>s<sup>-1</sup>, R<sup>0</sup><sub>p</sub> = 1.9, and P=3. For diffusive convection, temperature diffusivity is given by

![$\frac{K_{\theta}^{d}}{v_{\theta}}=0.909 \exp \left\{4.6 \exp \left[-0.54\left(R_{\rho}^{-1}-1\right)\right]\right\}$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq9.png)

where v<sub>T</sub> is the molecular diffusivity of temperature, while salinity/scalar diffusivity is given by

![$\begin{array}{rlrl}{K_{S}^{d}=} & {K_{\theta}^{d}\left(1.85-0.85 R_{\rho}^{-1}\right) R_{\rho}} & {0.5 \leq R_{\rho} \leq 1} \\ {} & {K_{S}^{d}=K_{\theta}^{d}\left(0.15 R_{\rho}\right)} & {R_{\rho}<0.5}\end{array}$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq10.png)

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Given the resulting _K_ profiles, the vertical diffusion equation is solved using the same technique as the full KPP mixing scheme. Refer to the document “Solution of the HYCOM Vertical Diffusion Equation” for more information. Although the full KPP algorithm is a semi-implicit method, only one iteration is necessary for this interior diapycnal-mixing algorithm because the mixing is so weak. After mixing is performed at the pressure grid points, the viscosity coefficients are interpolated to _u_ and _v_ grid points, then the momentum components are mixed.

## Model 2: Hybrid Coordinate Explicit Algorithm
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The explicit diapycnal-mixing algorithm used in MICOM is based on the model of McDougall and Dewar (1998). The central problem in implementing diapycnal mixing in an isopycnic coordinate model is to exchange potential temperature (&theta;) , salinity (_S_), and mass (layer thickness, expressed as &part;p / &part;&rho;) between model layers while preserving the isopycnic reference density in each layer, at the same time satisfying the following conservation laws:

![$\begin{array}{l}{\left(\frac{\partial \theta}{\partial t}\right)_{\rho}+\left(\frac{\partial \rho}{\partial t} \frac{\partial p}{\partial \rho}\right) \frac{\partial \theta}{\partial p}=-\frac{\partial F_{\theta}}{\partial p}} \\ {\left(\frac{\partial S}{\partial t}\right)_{\rho}+\left(\frac{\partial \rho}{\partial t} \frac{\partial p}{\partial \rho}\right) \frac{\partial S}{\partial p}=-\frac{\partial F_{S}}{\partial p}} \\ {\frac{\partial}{\partial t}\left(\frac{\partial p}{\partial \rho}\right)_{\rho}+\frac{\partial}{\partial \rho}\left(\frac{\partial \rho}{\partial t} \frac{\partial p}{\partial \rho}\right)=0}\end{array}$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq11_12_13.png)

The expression (&part;&rho; / &part;_t_)(&part;_p_ / &part;&rho;) is the generalized vertical velocity in isopycnic coordinates while _F<sub>&theta;</sub>, F<sub>S</sub>_ are the diapycnal heat and salt fluxes. Although this model was derived for isopycnic layer models, its use is valid for hybrid layer models with the actual layer densities, not their isopycnic reference densities, preserved during the mixing process.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Mutually consistent forms of the turbulent heat, salt, and mass fluxes are derived by integrating (11) through (13) across individual layers and layer interfaces. In a discrete layer model, whether or not it is isopycnic, layer variables such as _&theta;_, _S_, and momentum are assumed to be constant within layers and to have discontinuities at interfaces. Model layers will be denoted by index k increasing downward. Interfaces will also be denoted by index _k_, with interfaces _k_ and _k_+1 being located at the top and bottom of layer _k_, respectively.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Integration of (11) and (12) across the interior of layer _k_ yields

![$\begin{array}{l}{\delta p^{k}\left(\frac{\partial \theta^{k}}{\partial t}\right)=F_{\theta}^{k, u}-F_{\theta}^{k, l}} \\ {\delta p^{k}\left(\frac{\partial S^{k}}{\partial t}\right)=F_{S}^{k, u}-F_{S}^{k, l}}\end{array}$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq14_15.png)

where &delta;_p_<sup>k</sup> = _p_<sup>k+1</sup> - _p_<sup>k</sup> is the thickness of layer _k_ and the fluxes represent values infinitely close to the interfaces. The fluxes are assumed to have discontinuities at interfaces, but in contrast to the layer variables, they vary linearly with _p_ in each coordinate layer consistent with the fact that &part;&theta; / &part;_t_ and &part;_S_ / &part;_t_ are _p_ -independent. Equations (14) and (15) must satisfy the constraint that &rho; remains constant while _&theta;_ and _S_ change. The required condition is

![$\frac{1}{\rho} \frac{d \rho}{d t}=\beta \frac{\partial S}{\partial t}-\alpha \frac{\partial \theta}{\partial t}=0$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq16.png)

where

![$\alpha=-\frac{1}{\rho}\left(\frac{\partial \rho}{\partial \theta}\right)_{S, p} \quad \beta=\frac{1}{\rho}\left(\frac{\partial \rho}{\partial S}\right)_{\theta, p}$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_a1rho.png)

are the thermodynamic expansion coefficients for potential temperature and salinity, respectively. Combining (14) through (16), the constraint becomes

![$\beta^{k}\left(F_{S}^{k, l}-F_{S}^{k, u}\right)-\alpha^{k}\left(F_{\theta}^{k, l}-F_{\theta}^{u}\right)=0$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq17.png)

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Physical intuition suggests that the turbulent fluxes immediately above and below an interface, while usually different, should depend linearly on the magnitude of the discontinuity of the fluxed variable at the interface. It is also reasonable to postulate that the proportionality factor is independent of the fluxed variable. These assumptions are expressed analytically as

![$\frac{F_{\theta}^{k+1, u}}{\theta^{k+1}-\theta^{k}}=\frac{F_{S}^{k+1, u}}{S^{k+1}-S^{k}}=m^{k+1, u} \quad \frac{F_{\theta}^{k, l}}{\theta^{k+1}-\theta^{k}}=\frac{F_{S}^{k, l}}{S^{k+1}-S^{k}}=m^{k, l}$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq18.png)

Combining (17) and (18) yields

![$m^{k, u}\left[\beta^{k}\left(S^{k}-S^{k-1}\right)-\alpha^{k}\left(\theta^{k}-\theta^{k-1}\right)\right]=m^{k \prime}\left[\beta^{k}\left(S^{k+1}-S^{k}\right)-\alpha^{k}\left(\theta^{k+1}-\theta^{k}\right)\right]$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_msupku.png)

To satisfy this relation in general, m<sup>k, u</sup> and m<sup>k, l</sup> must be of the form

![$m^{k, l}=\frac{c^{k}}{\beta^{k}\left(S^{k}-S^{k-1}\right)-\alpha^{k}\left(\theta^{k}-\theta^{k-1}\right)} \quad m^{k, u}=\frac{c^{k}}{\beta^{k}\left(S^{k+1}-S^{k}\right)-\alpha^{k}\left(\theta^{k+1}-\theta^{k}\right)}$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_msupkl.png)

Substitution of these expressions into (18) yields

![$F_{\theta}^{k, u}=c^{k} \frac{\theta^{k}-\theta^{k-1}}{\beta^{k}\left(S^{k}-S^{k-1}\right)-\alpha^{k}\left(\theta^{k}-\theta^{k-1}\right)} \quad F_{\theta}^{k, l}=c^{k} \frac{\theta^{k+1}-\theta^{k}}{\beta^{k}\left(S^{k+1}-S^{k}\right)-\alpha^{k}\left(\theta^{k+1}-\theta^{k}\right)}$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq19.png)

plus analogous expressions for _F_<sub>_S_</sub><sup>k, u</sup> and _F_<sub>_S_</sub><sup>k, l</sup> involving the same constant _c_<sup>k</sup>.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To determine the proportionality factor _c_<sup>k</sup> in (19), first note that the denominators in (19) represent a relative jump &part;&rho; / &rho;, the fluxes in (19) are finite-difference analogs of expressions of the general form _F_<sub>Q</sub> = c&rho;&part;Q / &part;&rho; for variable Q. If the turbulent fluxes of Q are also represented in the context of K theory, F<sub>Q</sub> = -K&part;Q / &part;p. Equating these two expressions for F<sub>Q</sub> results in

![$image csupk$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_csupk.png)

The fluxes then become

![$image 20$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq20.png)

where

![$image 21$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq21.png)

Due to the physical uncertainties surrounding the magnitude of the exchange coefficient K, considerable freedom exists in evaluating the term ∂ρ / ∂z in N<sup>2</sup>. One obvious choice was selected for use:

![$image deltarho_deltap$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_deltarho_deltap.png)

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Having derived expressions for the vertical fluxes, the expressions used to advance layer thickness (mass flux), θ , and S in time will now be derived. Considering the mass flux first, the expression (d/ dt)(∂p / ∂ρ) is evaluated by converting (11) and (12) to flux form and integrating them across interfaces. This step is taken to remove the ambiguity that ∂θ / ∂t and ∂S / ∂t are indeterminate at interfaces. The flux equations for heat and salt, obtained in the usual manner by combining the advective forms of the equations with (13), are

![$image 22$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq22.png)

and

![$image 23$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq23.png)

Integrating these equations over an infinitesimally thin slab straddling layer interface _k_ + 1 at the base of layer _k_ (which will be denoted by _k_ + 1 / 2 to avoid confusion with the layer index), the time tendency terms drop out because of the smallness of ∂p / ∂ρ, producing

![$image 24$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq24.png)

and

![$image 25$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq25.png)

By virtue of (20) and (21), the two previous expressions reduce to

![$image 26$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq26.png)

This expression gives the mass flux at interface _k_ + 1 / 2 which, in conjunction with the heat and salt fluxes given by (20), form a consistent set that can be used to solve the conservation equations for layer thickness, potential temperature, and salinity.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Inserting (26) into (13) and integration over layer _k_ yields

![$image 27$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq27.png)

The G terms have been grouped in a manner that mimics the second derivative of G with respect to _k_ , which illustrates that diapycnal mixing tends to transfer mass from thick layers (N<sup>2</sup> small) to thin layers (N<sup>2</sup> large). The prognostic equations for heat and salt are obtained from the flux form of the conservation equations (22) and (23), which are integrated over the interior portion of layer _k_ to produce

![$image 28$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq28.png)

and

![$image 29$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_Eq29.png)

The G terms have again been arranged to highlight the diffusive nature of the equations. Equations (27) through (29) are integrated subject to the boundary conditions

![$image drho_dt$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/4_DIA/DIA_drho_dt.png)

## Model 3: Isopycnic Coordinate Explicit Algorithm

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;When HYCOM is run with isopycnic coordinates (MICOM mode), the diapycnal mixing model from MICOM 2.8 is used. In MICOM 2.8, advection and diffusion in interior isopycnic layers are performed for salinity only, with layer temperature being diagnosed from the equation of state. The MICOM 2.8 interior diapycnal mixing algorithm is essentially model 2 above, but with only salinity and layer thickness being advanced in time and temperature diagnosed from the equation of state.

## References

Large, W. G., J. C. McWilliams, and S. C. Doney, 1994: Oceanic vertical mixing: a review and a model with a nonlocal boundary layer &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;parameterization. Rev. Geophys., 32, 363-403.

McDougall, T. J. and W. K. Dewar, 1998: Vertical mixing and cabbeling in layered models. J. Phys. Oceanogr., 28, 1458-1480.

Peters, H., M. C. Gregg, and J. M. Toole, 1988: On the parameterization of equatorial turbulence. J. Geophys. Res., 93, 1199-1218.