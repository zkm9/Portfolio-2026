---
layout: project
title: Automobile Air-Conditioning System
description: R-134a Baseline and Conversion to R-1234yt
featured: true   # change to true to always show this project on your home page
image: /assets/images/profile-pic.jpg
imagealt: me
---
1. R-1234yf pressure and enthalpy calculations:

![table im taking from:](/assets/images/profile-pic.jpg)

From the table it can seen that:

At T=5C, P1=3.73 bar

At T=50C, P3=3.49 bar


State 1: Saturated vapor

   #image of the table

   At T=5C:
   
   h1=hg=366.52 kJ/kg
   
   s1=sg=1.5987 kJ/kgK
   
   v1=vg=0.0482 m^3/kg

State 3: Saturated Liquid

   At T=50C
   
   h3=hf=269.85 kJ/kg

State 4: Saturated mixture

   h3=h4=259.85 kJ/kg

   #table

   At T=5C and P1=P4=3.73 bar

   hf=206.51 kJ/kg

   hg=366.52 kJ/kg
   
   x4(quality)= (h4-hf)/(hg-hf)=(259.85-206.51)/(366.52-206.51)= 0.39585

State 2: Unknown State

   s1=s2s=1.5987 kJ/kgK

   P3=P2= 13.02 bar

   #tables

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

2: A complete R-1234yf state table showing pressure, temperature or phase description, enthalpy, and a few entropy and specific volume values:

R-1234yf	P (bar)	T (C)	h (KJ/kg)	s (KJ/kgK)	v (m^3/kg)	phase	x
1	3.73	5	366.52	1.5987	0.0482	sat. vapor	
2	13.02	50	395.94			sat. mixture	
3	3.73	50	269.85	269.85		sat. liquid	
4	13.02	5	269.85	269.85		sat. mix	0.39585

3. R-1234yf mass flow, compressor power, COP, condenser heat rejection, and compressor inlet volume flow calculations:

  i. Mass flow:

  Qe=6.5 kW (given), h1=366.52 kJ/kg, h4=269.85 kJ/kg

  qe=h1-h4= 366.52-269.85 = 96.67kJ/kg

  m=Qe/qe= 6.5/96.67 = 0.06724 kg

  ii. Compressor power:

  

  
  
