 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;When HYCOM is run with isopycnic vertical coordinates (MICOM mode), the model automatically uses the Kraus-Turner mixed layer model KTC, which is essentially the mixed layer model embedded in MICOM version 2.8. The calculation of entrainment and detrainment rates from the Kraus-Turner TKE balance is well documented in the MICOM literature and is not repeated here. However, it is of interest to document the detrainment algorithm in comparison to the models used with hybrid vertical coordinates (KTA and KTB). Detrainment is simple for hybrid vertical coordinates, but considerable difficulties arise because the mixed layer base is not a vertical coordinate surface. In contrast, the MICOM mixed layer base is a vertical coordinate, but detrainment is difficult because the density of detrained water must match the reference density of the layer into which it is detrained. Although the same TKE balance governs entrainment and detrainment, the performance of the K-T model can differ substantially between the hybrid and isopycnic versions.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The MICOM 2.8 mixed layer detrainment algorithm was significantly modified from the earlier version described in Appendix E of Bleck _et al_ (1992). The goal was to ease the numerical process of springtime mixed layer retreat at high latitudes where stabilizing buoyancy flux (TKE suppression) can result primarily from freshwater input, ice melt, and increased rainfall rather than sensible heat input. In the original detrainment algorithm, heat entering the ocean during a single model time step is distributed over a layer of depth _L_, the Monin-Obukhov length. The old mixed layer of depth _h<sub>1</sub>_ is thereby divided into a new mixed layer of depth _L_ and a slightly cooler fossil mixed layer (FML) of depth _h−L_ . The FML is divided again into two sublayers: the lower one cooled until its density matches that of the nearest (in density space) isopycnic layer, and the upper one heated to raise its temperature to that of the new mixed layer. The cooled sublayer is then detrained into the appropriate isopycnic layer while the heated sublayer is added to the new mixed layer, creating the final mixed layer. At this time, the FML ceases to exist as an identifiable layer.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Problems arise with this scheme in near-freezing water where heat redistribution within the FML has little effect on density and on the density of the lower sublayer in particular. Thus if no suitable isopycnic coordinate layer exists to receive the wintertime mixed layer water, the model mixed layer may not retreat at all. This problem prompted the refinement in the detrainment algorithm discussed here.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A seemingly appealing analog to the temperature treatment in the detrainment scheme would be to postulate that incoming fresh water gets distributed over the depth range _L_, followed by a redistribution of salinity in the FML with the goal of lowering S in the upper sublayer to the new mixed-layer value while using the extra salt to make the lower sublayer denser and thus more easily detrainable. Tests show that polar mixed layer detrainment indeed ceases to be a problem if salinity is treated this way; however, the price to be paid for this is the occasional creation of an artificial salinity maximum in the seasonal thermocline. The strategy adopted here is to allow downward transfer of _S_ in the FML provided the salinity in the upper and lower sublayer remains in the range defined by the old mixed layer and the model layer with which the particular sublayer eventually will merge.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; If we denote the three layers involved - the receiving isopycnic layer plus the old and new mixed layers by indices _k_, 1, and _L_, respectively, this strategy can be expressed in the form of two constraints on the resulting salinities _S<sub>lo</sub>_, _S<sub>up</sub>_ in the lower and upper sublayers of the FML:

![$image 1$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTC/KTC_Fig_1.png)

If the receiving layer is as fresh as, or fresher than, the old mixed layer(_S<sub>k</sub> ≤ S<sub>1</sub>_), constraint 1 prohibits downward salinity transfer in the FML, and detrainment must take place exactly as described in Appendix E of Bleck _et al._ (1992). The same is true if the new mixed layer is saltier than the old one ( _S<sub>L</sub> ≤ S<sub>1</sub>_ ). The subsequent discussion is therefore limited to the case _S<sub>L</sub> < S<sub>1</sub> < S<sub>k</sub>_.

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Setting _S<sub>lo</sub> = S<sub>k</sub>_ and _S<sub>up</sub> = S<sub>L</sub>_ maximizes salinity flux from the perspective of constraints 1 and 2, respectively. The option that yields the smallest salinity flux will be the one that satisfies both constraints. An important side effect of the first option _S<sub>lo</sub> = S<sub>k</sub>_ is that the _T,S_ properties of the lower sublayer exactly match those of the receiving layer. Since detrainment under these circumstances is computationally simple, the detrainment algorithm explores this possibility first. The condition _S<sub>lo</sub> = S<sub>k</sub>_, together with the requirement _T<sub>up</sub> = T<sub>L</sub>_, uniquely determines _S<sub>up</sub>_. If the latter value satisfies constraint 2, detrainment is allowed to proceed.  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Consider now the case where setting _S<sub>lo</sub> = S<sub>k</sub>_ violates constraint 2. Downward transfer of _S_ in the FML is then controlled by setting _S<sub>up</sub> = S<sub>L</sub>_. The reduced salt flux in this case is unable to make the lower sublayer as saline as the receiving layer. This mismatch again requires use of the detrainment algorithm described in Appendix E of Bleck _et al._ (1992).  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Details of the detrainment algorithm are now presented for the case _S<sub>L</sub> < S<sub>1</sub> < S<sub>k</sub>_. Let _T<sub>L</sub>,S<sub>L</sub>_ be the _T, S_ values obtained by distributing thermal energy and freshwater input during the preceding time step over depth _L_; i.e., over the new mixed layer. Using the nomenclature of Appendix E, the procedure starts with an initially homogenous FML of thickness _h−L_
characterized by old mixed layer values _T, S_ . (Caution: Appendix E uses subscript 1 to denote 11 values already modified by surface fluxes.) Downward transfer of heat and salt across an imaginary interface creates an upper sublayer characterized by _T<sub>up</sub>, S<sub>up</sub>_ and a lower sublayer characterized by _T<sub>dn</sub>, S<sub>dn</sub>_. These four values are related to _T, S_ through

![$image 2$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTC/KTC_Eq_1-2.png)

where _h_ denotes the thickness of the lower sublayer; i.e., the part of the FML to be detrained into receiving layer _k_.  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; If the process is governed by constraint 1, we set _T<sub>lo</sub> = T<sub>k</sub>_ and _S<sub>lo</sub> = S<sub>k</sub>_. In addition, we have _T<sub>up</sub> = T<sub>L</sub>_ regardless of which constraint limits salinity transfer in the FML. It then follows from (1) that

![$image 3$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTC/KTC_Eq_3.png)

which, if substituted in (2), yields

![$image 4$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTC/KTC_Eq_4.png)

If this value violates constraint 2, a modified version of the detrainment scheme described in Appendix E of Bleck _et al._ (1992) must be invoked. In this case, salinity transfer is maximized by setting _S<sub>up</sub> = min(S<sub>1</sub>, S<sub>L</sub>)_ which, by virtue of (2), leads to

![$image 5$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTC/KTC_Eq_5.png)

The analogous formula for _T<sub>lo</sub>_, based on (1) and the requirement _T<sub>up</sub> = T<sub>L</sub>_, is

![$image 6$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTC/KTC_Eq_6.png)

Note that the value of h appearing in (5) and (6) differs from the value in (3), and moreover is unknown at this point. Mixing the lower part of the FML with layer _k_ produces water of salinity

![$image 7$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTC/KTC_Eq_7.png)

and temperature

![$image 8$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTC/KTC_Eq_8.png)

In agreement with Appendix E of BRHS, (7) and (8) are of the form

![$image 9$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTC/KTC_Eq_9.png)

and

![$image 10$](https://raw.githubusercontent.com/HYCOM/HYCOM-docs/master/Images/KTC/KTC_Eq_10.png)

The problem is to find _h_ such that _ρ(T<sub>new</sub>, S<sub>new</sub>) = ρ<sub>k</sub>_ . Except for the change in the definition of _e_ and _f_ , the procedure outlined in BRHS for finding _h_ remains unchanged.

## References

Bleck, R., C. Rooth, D. Hu, and L. T. Smith, 1992: Ventilation patterns and mode water formation in a wind- and thermodynamically driven isopycnic coordinate model of the North Atlantic. J. Phys. Oceanogr., 22, 1486-1505.




