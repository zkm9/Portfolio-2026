---
layout: project
title: Automobile Air-Conditioning System
description: Conversion from R-134a to R-1234yt
featured: true   # change to true to always show this project on your home page
image: /assets/images/mainimage.jpg
imagealt: from the work sheet
---
1. R-1234yf pressure and enthalpy calculations:

![chart]({{ "/assets/images/table1.jpg" | relative_url }})

At T=5C, P1=3.73 bar

At T=50C, P3=3.49 bar

-----

State 1: Saturated vapor

![chart]({{ "/assets/images/table1.jpg" | relative_url }})

   At T=5C:
   
   h1=hg=366.52 kJ/kg
   
   s1=sg=1.5987 kJ/kgK
   
   v1=vg=0.0482 m^3/kg

-----

State 3: Saturated Liquid

   At T=50C
   
   h3=hf=269.85 kJ/kg

-----

State 4: Saturated mixture

   h3=h4=259.85 kJ/kg

![chart]({{ "/assets/images/table1.jpg" | relative_url }})

   At T=5C and P1=P4=3.73 bar

   hf=206.51 kJ/kg

   hg=366.52 kJ/kg
   
   x4(quality)= (h4-hf)/(hg-hf)=(259.85-206.51)/(366.52-206.51)= 0.39585

-----

State 2: Unknown State

   s1=s2s=1.5987 kJ/kgK

   P3=P2= 13.02 bar

![chart]({{ "/assets/images/table1.jpg" | relative_url }})

   At P2=13.02, T2=50C

   sf=1.2312 kJ/kgK, sg=1.6092 kJ/kgK

   hf=269.85 kJ/kg, hg=391.98 kJ/kg

   sf=1.2312 kJ/kgK < s2s=1.5987 kJ/kgK < sg=1.6092 kJ/kgK

   Therefore, State 2s is a saturated mixture so the quality can be found to find h2s:

   x2s=(s2s-sf)/(sg-sf)=(1.5987-1.2312)/(1.6092-1.2312) = 0.9722

   h2s=hf+x2s(hg-hf)=269.85+0.9722(391.98-269.85)= 388.5875 kJ/kg

   To find h2, we need to use the fact that the compressor efficiency is 0.75:

   comp. eff. = (h2s-h1)/(h2-h1)=(388.587-366.52)/(h2-366.52)

   h2=395.943 kJ/kg

-----

-----

2: A complete R-1234yf state table showing pressure, temperature or phase description, enthalpy, and a few entropy and specific volume values:

![chart]({{ "/assets/images/chart.jpg" | relative_url }})

-----

-----

3. R-1234yf mass flow, compressor power, COP, condenser heat rejection, and compressor inlet volume flow calculations:

  i. Mass flow:

  Qe=6.5 kW (given), h1=366.52 kJ/kg, h4=269.85 kJ/kg

  qe=h1-h4= 366.52-269.85 = 96.67kJ/kg

  m=Qe/qe= 6.5/96.67 = 0.06724 kg

  -----

  ii. Compressor power:

  Wc=m(h2-h1)=0.06724(395.943-366.52)= 1.978 kW

  -----

  iii. Coefficient of performance (COP): 

  COPr=Qe/Wc=6.5/1.978= 3.286

  -----

  iv. Condenser heat rejection:

  Qc=Qe+W=6.5+1.978= 8.478 kW

  -----

  v. Compressor inlet volume flow:

  V1=mv1=(0.06724)(0.04282)= 0.003234m^3/s = 11.64 m^3/hr

-----

-----

4. Comparison table containing R-1234yf and R-134a performance qualities:

   ![chart]({{ "/assets/images/chart2.jpg" | relative_url }})

   The % change was calculated with: (R-1234yf value - R-134a value)/(R-134a value)

-----

-----

5. A brief discussion of the changes required to convert the system:

Both the Evaporator pressure and the Condenser pressure decreased by a small amount so to keep the same pressures the temperatures at the evaporator and condenser would have to be a bit higher.
The coefficient of performance is also smaller for R-1234yf so it would need more power input to get the same cooling capacity.
To get this higher power input the mass flow rate could be raised or the differences in the state 2 and state 1 enthalpies could be changed. 
A higher h2 and a higher power input could be achieved with a lower efficiency compressor.
