For this example, type in EX2 in the command line at the bottom of the UI, or go to Macro Operations EX2 

![image](https://github.com/jnez137/zoa/assets/19627888/e48fc80f-39b3-4720-a3f7-e26febc99c8c)

This exercise is inspired by Handbook of Optical Systems, Volume 4, Section 44.5.3.

To start with, a lens system is imported by converting a Code V prescription.  This is a convenient way to import systems into Zoa for analysis.  

```
 CV2PRG LithoKotaro.seq                                                                                                                
 C Undefined clear aperture messes with                                                                                                
 C plotting so calculate it for every surface                                                                                          
 SETCLAP
```

LithoKotaro.seq is a lens prescription based on Japan Patent 11006957 (1998).

As the comments say in the macro (comments are lines that start with C), the SETCLAP command will calculate clear apertures for this lens system.  If this is not done, plotting of the lens system will lead to some abnormalities (Note:  this is due to a bug in the automatic clear aperture calculation that will be fixed eventually).

Now we open up the lens editor (can also be done in the UI in the Lens Menu)

```
EDIT
```

The lens editor looks like this.  

![image](https://github.com/jnez137/zoa/assets/19627888/16906e9b-85b9-4cfb-95fe-84ac70ad829b)

Here you can see the radii/thickness/materials of each surface loaded in.  Among the interesting things from this design, there is only one material (fused silica) and two surfaces have complicated aspheres (39 and 41).  You can see the asphere coefficients by clicking on the Asphere tab and scrolling down.

![image](https://github.com/jnez137/zoa/assets/19627888/f6e47ee7-73d0-4dad-a495-e019cfb96cfd)

Now we will draw the lens system, plot the spot size, and compute the RMS wavefront error vs field position.

```
 VIECO                                                                                                                                
 SPD                                                                                                                                  
 PLTSPD                                                                                                                              
 RMSFIELD                                                                                                                             
 EOM
```
 
![image](https://github.com/jnez137/zoa/assets/19627888/b38e191e-ff5c-4584-b297-24fb814ea562)

Note that you can play around with the default settings if you scroll to the type of the window and adjust the parameters.  You can look at different planes, manually scale (required for XY at present), among other things.  For example here is the same system with a 3D projection:

![image](https://github.com/jnez137/zoa/assets/19627888/0b8ae169-a1d2-4c22-949a-bb2d159eb548)

For the spot diagram, I have adjusted the settings to plot more points and look at the edge of the field.  

![image](https://github.com/jnez137/zoa/assets/19627888/3dd88cd3-69a6-4895-b47c-bfb4dad50a83)

As you can see from the RMS Wavefront error vs Field, the system is well below the diffraction limit.  

![image](https://github.com/jnez137/zoa/assets/19627888/c1e3964c-ab70-4027-b2d6-3ecb37a288e4)
    

