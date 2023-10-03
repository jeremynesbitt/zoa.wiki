In this example, will create a multi wavelength system with a mirror and optimize it to eliminate spherical aberration.

This example is inspired by Handbook of Optical Systems, Volume 4, Section 38.6.  The entire example can be run by entering EX4 into the command line, or by going to Macro/Macro Operations in the Menu, clicking on EX4 and Run.

A Mangin mirror is a simple catadioptric system where spherical surfaces can be used to eliminate spherical.  We will set up a new lens system via the command line for the example, since there are only a few surfaces and it helps us to understand some of the available features.

```
 LENS                                                                                                                              
 WV,0.480,0.5461,0.6438                                                                                                                  
 WV2,0.0,0.0,0.0,0.0,0.0                                                                                                                   
 SPTWT,1.0,1.0,1.0,0.0,0.0                                                                                                                
 SPTWT2,0.0,0.0,0.0,0.0,0.0                                                                                                               
 UNITS MM                                                                                                                            
 SAY,20.0                                                                                                                             
 SCY FANG,2.0,0.0                                                                                                                      
 SCX FANG,0.0,0.0                                                                                                                     
 RD,0.0                                                                                                                                
 TH,0.10E+21                                                                                                                          
 AIR                                                                                                                                 
 RD,-100.0                                                                                                                            
 TH,2.0                                                                                                                               
 SCHOTT,BK7                                                                                                                            
 REFS
 ASTOP                                                                                                                               
 RD,-150.0                                                                                                                             
 TH,-2.0                                                                                                                              
 REFL                                                                                                                                
 RD,-100.0                                                                                                                             
 TH,-100.0                                                                                                                             
 AIR                                                                                                                                  
 CV,0.0                                                                                                                               
 TH,0.0                                                                                                                               
 AIR                                                                                                                                 
 EOS
```

Here we have set up 3 wavelengths of equal weight, and an approximately 100mm focal length with a 2 degree maximum input field.  The radius of the back surface of the mirror is set up as approximately n*f or 150.0mm.  

If the system was set up just like this you will see that it isn't quite focused.  Also the system as set up isn't quite right as the first and 3rd surface curvatures are linked.  

![image](https://github.com/jnez137/zoa/assets/19627888/5568dc5c-c2d4-488f-a7f8-4952c2ca1371)

This is fixed with the following section

```
 C,,,,,,Add pickup to link radius of first and third surface                                                                                
 U L                                                                                                                                  
 CHG,3.0                                                                                                                              
 PIKUP RD,1.0,1.0,0.0,,0.0                                                                                                                
 C,,,,,,Add solve to optimize thickness to image plane                                                                                      
 PY,0.0                                                                                                                                
 EOS
```
After entering into update lens mode (U L) we set a pikup for surface 3 by entering in CHG, 3.0.  The pikup links the radius to surface 1 with a scaling factor of 1. 
In addition, a thickness solve is added to this surface to minimize the paraxial ray height.  

To mimize the spherical, we will follow the same procedure we did in Example 1, except we modify the radius of surface 2 (the mirror surface) instead of a conic constant.

```
 MERIT                                                                                                                              
 SA3,0.0,1.0                                                                                                                            
 EOS                                                                                                                                  
 VARIABLE                                                                                                                             
 RD,2.0                                                                                                                                
 EOS                                                                                                                                  
 ITER                                                                                                                                 
 PFIND                                                                                                                                
 ITER        
```

After these changes, the actual system is slightly different, and the lens plot (VIECO) shows we are at the correct image plane.

```
RTG ALL                                                                                                                                     
BASIC LENS DATA (RADIUS MODE)                                                                                                               
SURF  RADIUS        THICKNESS          MATERIAL          INDEX        V-NUM                                                                 
  0    0.00000      0.100000E+21         AIR                                                                                                
  1   -100.000       2.00000     SCHOTT  BK7             1.52283       131.                                                                 
  2*  -149.488      -2.00000             REFL                                                                                               
  2*REFS,STOP                                                                                                                               
  3*  -100.000      -97.4489             AIR                                                                                                
  3*Pikup,Solve                                                                                                                             
  4    0.00000       0.00000             LAST SURFACE      
```

![image](https://github.com/jnez137/zoa/assets/19627888/f70ded05-f2e7-4031-aa2e-94b4b26c5191)

We can also see the low spherical from looking at the Seidel aberrations.  This can be done by either using the menu and going to Paraxial/Seidel Aberrations or entering in PLTSEI in the command entry at the bottom of the UI.

![image](https://github.com/jnez137/zoa/assets/19627888/a04abe67-1efe-4576-9b77-cbc4dfbb3e7f)

```
MAB3 ALL                                                                                                                                    
Y-Z Plane Seidel Aberrations                                                                                                                
ABERRATION CONTRIBUTIONS - (CFG # 1)                                                                                                        
TRANSVERSE - WITH FINAL SURFACE CONVERSION                                                                                                  
Surface     Spherical            Coma        Astigmatism     Distortion     Field Curvature     Axial Chromatic     Lateral Chromatic                 
000          0.00000          0.00000          0.00000          0.00000          0.00000          0.00000          0.00000                  
001           0.08906         -0.01575           0.00279         -0.00122           0.00413         -0.08945           0.01582              
002         -0.08897           0.03068         -0.01058          0.00000           0.01058          0.00000         -0.00000                
003         -0.00009           0.00063         -0.00431           0.00121           0.00413           0.00228         -0.01561              
004          0.00000          0.00000          0.00000          0.00000          0.00000         -0.00000          0.00000                  
Sum           0.00000           0.01556         -0.01210         -0.00002           0.01885         -0.08717           0.00021      
```

The radius of the second surface was adjusted to compensate for the first surface.  However the system has quite a bit of chromatic error but every system has its' good and bad....