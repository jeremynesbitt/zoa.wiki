This example will exercise some of the functionality to create a simple lens system and do some analysis.  This section is inspired by Handbook of Optical Systems, Volume 3, Section 32.1.4. (https://www.wiley.com/en-gb/Handbook+of+Optical+Systems,+Volume+3:+Aberration+Theory+and+Correction+of+Optical+Systems-p-9783527699254)

To run this example, type EX1 in the command line at the bottom of the Zoa window, or select EX1 from Macro/Macro Operations using the Run command.

![image](https://github.com/jnez137/zoa/assets/19627888/e90109ac-2a7d-4919-9af2-327ea69a368e)

For a collimated source, it is possible to construct a single aspherical lens that has zero spherical aberration on axis.  For a Plano-convex lens, the asphere conic constant should be equal to -n^2, where n is the index of refraction of the material. 

To evaluate this in Zoa, first construct the lens system with the approximate radius needed for BK7 glass.

 ```
 LENS                                                                                                                                
 WV,0.6350,0.4861,0.6563                                                                                                                 
 WV2,0.0,0.0,0.0,0.0,0.0
 SPTWT,1.0,0.0,0.0,0.0,0.0                                                                                                                 
 SPTWT2,0.0,0.0,0.0,0.0,0.0                                                                                                                   
 UNITS MM                                                                                                                             
 SAY,10.0                                                                                                                              
 CV,0.0                                                                                                                                
 TH,0.10E+21                                                                                                                           
 AIR                                                                                                                                 
 CV,0.0                                                                                                                                
 TH,6.0                                                                                                                                
 REFS                                                                                                                                 
 ASTOP                                                                                                                                
 SCHOTT,BK7                                                                                                                            
 CV,-0.10                                                                                                                              
 CC,-2.295                                                                                                                             
 TH,19.42                                                                                                                              
 AIR                                                                                                                                  
 CV,0.0                                                                                                                                
 TH,0.0                                                                                                                                
 AIR                                                                                                                                  
 EOS  
 ```               

Let's walk through this in a bit more detail.   
The first four lines set the wavelength of the system.  In this example, we are only using a single wavelength (.635um), so the other values don't matter as the spectral weight is set to zero for the other wavelengths.    
The third line (UNITS MM) tell Zoa that the units of the following surface radii / thickness are in mm.

SAY defines the size of the input beam (10mm)
The next lines define the first surface.   
```
 CV,0.0                                                                                                                                
 TH,0.10E+21                                                                                                                           
 AIR  
```
This tells Zoa the first surface is of zero radius (CV is curvature); the large thickness (1E20) tells Zoa the source is at infinity.  AIR is the material.   

Now define the second surface.    
```
 CV,0.0                                                                                                                                
 TH,6.0                                                                                                                                
 REFS                                                                                                                                 
 ASTOP                                                                                                                                
 SCHOTT,BK7      
```

This is a planar surface with a thickness of 6mm, with a material that is Schott BK7.  It is also set as the aperture stop of the system (more on this in a future example).   

The next surface finally has a nonzero curvature. 
```
 CV,-0.10                                                                                                                              
 CC,-2.295                                                                                                                             
 TH,19.42                                                                                                                              
 AIR     
```

 This sets a curvature of -0.10 (or radius of 10mm) with a conic constant of -2.295 (approximately n^2 for BK7 for .635um).  We will tune this   later.  
 The thickness is set to focus the beam given the radius of curvature.

The image plane is defined last.

```
 CV,0.0                                                                                                                                
 TH,0.0                                                                                                                                
 AIR                                                                                                                                  
 EOS 
```
 EOS tells Zoa that this is the end of the surface inputs.

 The last lines turn on real ray aiming (more on this in a future example) and specify that the system is focal. 
  
 ```
 AIMRAY ON                                                                                                                           
 AIMRAY OFFSET,0.0,0.0,0.0                                                                                                               
 MODE FOCAL                                                                                                                           
       
 ```
 


 In the next part of this example, we will optimize the conic constant to minimize spherical aberration.  Even though we could analytically calculate this, for the sake of introducing the optimization features it is included here.

```
 U L
 CHG,2.0                                                                                                                                                                                                       
 PY,0.0                                                                                                                               
 EOS         
```
U L tells Zoa this is the start of the lens system update.  CHG 2 tells Zoa that surface 2 is to change
