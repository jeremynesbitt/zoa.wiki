For this example, we will use some commands to do some analysis of an existing lens design. 

This example is inspired by Handbook of Optical Systems, Volume 4, Section 44.5.3.

To start with, a lens system is imported by converting a Code V prescription.  This is a convenient way to import systems into Zoa for analysis.  

```
 CV2PRG LithoKotaro.seq 
```

LithoKotaro.seq is a lens prescription based on Japan Patent 11006957 (1998).

You can choose to view the prescription in the lens Editor, and look at the first order properties.
```
EDIT;

FIR

```

Now we will draw the lens system, plot the spot size, and compute the RMS wavefront error vs field position.

![Lens Drawing](images/EX2_VIE.png)

```

 VIE; GO

 SPO;TRAC RING ;
 NUMRINGS 7 ;
 SETFLD ALL ;
 AIRY ON ;
 GO

```
 

![Spot Diagram](images/EX2_SPO.png)

You can see the spot diagrams with these settings fall within the Airy diameter.  But if you up the density you will start to see the edge of the pupil will place some rays outside this diameter.  But perhaps that will be a example for another time.  

Note that you can play around with these settings if you scroll to the type of the window and adjust the parameters.  


Now let's look at the RMS Wavefront across the field.
    
```
PLTRMS ;
NUMPTS 21 ;
SETDENS 32 ;
RSPH NOTILT;
GO

```

![Spot Diagram](images/EX2_RMSvsField.png)

As you can see, this lens is very well corrected across the field.  You can also see by playing around with the settings that the ray density and reference method can influence these results a bit.  

As a final analysis example, let's plot some of the low order Zernike Coefficients across the field.

```
ZRNFLD;
SETZERNC 4..12;
GO
```

![Zernikes vs Field](images/EX2_ZernVsField.png)

That is all for this example; this was just to give a taste of the types of plots that are available to the Zoa user.



