This example will exercise some of the functionality to create a simple lens system and do some analysis.  This section is inspired by Handbook of Optical Systems, Volume 3, Section 34.1.4. (https://www.wiley.com/en-gb/Handbook+of+Optical+Systems,+Volume+3:+Aberration+Theory+and+Correction+of+Optical+Systems-p-9783527699254)

To run this example, type res macro:EX1 in the command line at the bottom of the Zoa window, or select EX1 from Macro/Macro Operations using the Run command.  We go through all the commands used in the macro in this example as an introduction to some of the features that are available.

![image](https://github.com/jnez137/zoa/assets/19627888/e90109ac-2a7d-4919-9af2-327ea69a368e)

For a collimated source, it is possible to construct a single aspherical lens that has zero spherical aberration on axis.  For a Plano-convex lens, the asphere conic constant should be equal to -n^2, where n is the index of refraction of the material. 

To evaluate this, let's first construct the lens system with the approximate radius needed for BK7 glass.

 ```
LEN NEW
EPD 20.0
THI S1 6.0
GLA S1 BK7
STO S1
INS S2
RDY S2 -10.0
K S2 -2.295
PIM
SI 0.0 0.0  
 ```               

Let's walk through this in a bit more detail.  LEN NEW calls a script called newlens.zoa that sets up a new lens system with some defaults, such as units (mm), wavelength (587.562 nm), etc. 


Then the customization begins.  
EPD 20.0 sets the entrance pupil diameter to 20 in lens units (mm).
The remaining commands up to K are likely fairly self explanatory to set the thickness, glass type, radius of curvature of surfaces.  
The K term sets the conic constant of S2 to -2.295, which is 1.5^2.  We could exactly compute the desired curvatue, but that is not the point here; we want to use the optimizaiton tools to find the approximate value.
PIM term is a solve to set the marginal ray height at the image surface to be 0.

Let's pause here and see how the system looks in the lens editor.  If you type EDIT in the CLI at the bottom, or click the spreadsheet icon at the top of the window, you will see this (after some resizing).

![Lens Editor Interface](images/EX1_LensEditor1.png)

You could have done everything here that was done with the command line interface (CLI), but under the hood they are using the commands listed above.

A few highlights:
The stop surface is controlled by the Ref column and the radio box.  
Currently aspheres are the only objects that contain conic constants.  If you were to select that row, then Par 1 would be renamed to Conic (K) 

![Lens Editor Interface](images/EX1_LensEditor2.png)

The S on L2 is the PIM solve, and the result is the thickness you see for Surface 2.

Okay before we optimize let's look at the lens drawing and spot diagram.  For the lens drawing VIE;GO will open it up, or in Lens/Draw Lens from the menubar:

![Lens Editor Interface](images/EX1_VIE1.png)

For the Spot Diagram, I plotted it with the rings tracing method using the UI (Image Evaluation / Spot Diagram):

![Lens Editor Interface](images/EX1_SPO1.png)

Okay now let's do the optimization.  


```
KC S2 0
AUT
SAS = 0
GO         
```

KC S2 0 tells Zoa that the Conic constant of surface 2 should be a variable, with code 0 meaning it is free to change.  Or in the UI you could click on the box to the right of the conic constant and set it to variable.
SAS = 0 tells the optimizer (AUT) to minimize the third order spherical aberration.  GO means optimize!  Here is the raw output:

```
AUT: no operand defined; minimizing spot size (SPO)
                                                          l
CYCLE NUMBER 0
   ERROR FUNCTION = 0.00024
          RDY          THI     RMD          GLA          CCY     THC     GLC
OBJ:    INFINITY    INFINITY                              100     100     100
STO:    INFINITY    6.00000               N-BK7_SCH2000  100     100     100
002:    -10.000    19.34984                              100     100     100
IMG:    INFINITY    0.00000                              100     100     100
___
ASPHERES
# 2 K -2.29510
                                                          l
Name  Role        Typ  Target              Value               diff
SAS   Constraint  =    0.0000000000000000  -0.0284117247435784  -0.0284117247435784
SPO   Operand          0.0000000000000000   0.0152142128584846   0.0152142128584846
                                                          l
CYCLE NUMBER 1
   ERROR FUNCTION = 0.00006
          RDY          THI     RMD          GLA          CCY     THC     GLC
OBJ:    INFINITY    INFINITY                              100     100     100
STO:    INFINITY    6.00000               N-BK7_SCH2000  100     100     100
002:    -10.000    19.34984                              100     100     100
IMG:    INFINITY    0.00000                              100     100     100
___
ASPHERES
# 2 K -2.29794
                                                          l
Name  Role        Typ  Target              Value               diff
SAS   Constraint  =    0.0000000000000000  -0.0142058623717617  -0.0142058623717617
SPO   Operand          0.0000000000000000   0.0074612190356860   0.0074612190356860
                                                          l
CYCLE NUMBER 2
   ERROR FUNCTION = 0.00001
          RDY          THI     RMD          GLA          CCY     THC     GLC
OBJ:    INFINITY    INFINITY                              100     100     100
STO:    INFINITY    6.00000               N-BK7_SCH2000  100     100     100
002:    -10.000    19.34984                              100     100     100
IMG:    INFINITY    0.00000                              100     100     100
___
ASPHERES
# 2 K -2.29936
                                                          l
Name  Role        Typ  Target              Value               diff
SAS   Constraint  =    0.0000000000000000  -0.0071029311859152  -0.0071029311859152
SPO   Operand          0.0000000000000000   0.0035922030330801   0.0035922030330801
                                                          l
CYCLE NUMBER 3
   ERROR FUNCTION = 0.00001
          RDY          THI     RMD          GLA          CCY     THC     GLC
OBJ:    INFINITY    INFINITY                              100     100     100
STO:    INFINITY    6.00000               N-BK7_SCH2000  100     100     100
002:    -10.000    19.34984                              100     100     100
IMG:    INFINITY    0.00000                              100     100     100
___
ASPHERES
# 2 K -2.29936
                                                          l
Name  Role        Typ  Target              Value               diff
SAS   Constraint  =    0.0000000000000000  -0.0071029311859152  -0.0071029311859152
SPO   Operand          0.0000000000000000   0.0035922030330801   0.0035922030330801
AUT: done after 3 iterations, status: Required accuracy for solution obtained
```

So bottom line the conic constant got tweaked to -2.29936.

The spot diagram looks better but you can really only tell with the scale difference.

![Lens Editor Interface](images/EX1_SPO2.png)

We can double check the prediction that Coma should get worse at finite fields by adding some field angles to this design.

'''
YAN 0 1 2
'''

The Spot diagram shows the coma, but the plot dimensions look bad.  Something to fix...

![Lens Editor Interface](images/EX1_SPO3.png)


This is the end of this example.  Hope it gives you a taste of what is possible with the software.  
