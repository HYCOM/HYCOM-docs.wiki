<h1> Energy Loan Sea Ice Model </h1>
By Rainer Bleck, 6 September 2000
Slightly Updated for HYCOM 1.0/2.0 by George Halliwell, 27 August 2001

## Overview

An energy loan sea ice model was developed to manage the energetics of water phase changes in a consistent yet simple manner. The model, which has much in common with the one developed by Semtner (1976, Appendix) focuses on two aspects of the influence of sea ice: (1) the stabilization of ocean temperature near the freezing point through ice formation and melting, and (2) the impact of the ice surface on ocean-atmosphere energy fluxes.

Concerning the stabilization of ocean temperature, the energy loan concept of the ice model ensures that the oceanic mixed layer temperature does not drop below the freezing point (-1.8 o C) when the surface heat flux removes heat from the ocean. At each model grid point, the ocean borrows energy from an “energy bank” to stabilize temperature at the freezing point. The energy required to maintain this temperature comes from freezing an appropriate amount of seawater. Conversely, if the surface heat flux adds heat to the ocean, the energy loan must be repaid before the ocean temperature in a grid box is permitted to rise above freezing.

The influence of ice on surface fluxes is large, both by virtue of its high albedo compared to water and because an ice surface can be much colder than open water. In the present ice model, surface temperature is calculated based on the assumption that the system is energetically in a steady state; i.e., the heat flux through the ice matches the atmospheric heat flux.

## Specifics

To illustrate this approach, the atmospheric heat flux is written as F = a(T − T ) , and the air i a
heatfluxthroughtheiceas F =a(T −T),where T , T ,and T representsice,air,andwater icewi iaw
temperature while a and b are proportionality factors. Given Ta , Tw , and a first guess of Ti (the unknown in this problem), Ti is modified by an amount ∆Ti to minimize the difference between
F and F : air ice