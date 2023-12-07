
The strip feeder is the easiest, cheapest and most versatile option and a must for every machine. It holds different sizes of component strips by applying clamping force.
I have designed the strip feeder **completely parametric**, so it can be altered and changed as you like. The strip feeder can either be screwed to the machine bed or as i usually do **glued to the machine bed with adhesive tape**.

![enter image description here](https://github.com/PixiePlacer/PixiePlacer/blob/main/Hardware/6.%20Parametric%20Strip%20Feeder/Parametric_Strip_Feeder_Overview.png)

Download eather the print ready files [here](https://github.com/PixiePlacer/PixiePlacer/tree/main/Hardware/6.%20Parametric%20Strip%20Feeder/CAD%20Files) or change the parameters in [Fusion360](https://www.autodesk.com/products/fusion-360).

I first wanted to use magnets for holding down the strip feeder, but quickly had to scrap this idea because the small components kept jumping or moving out of the strip, due to the magnetic field.

![enter image description here](https://github.com/PixiePlacer/PixiePlacer/blob/main/Hardware/6.%20Parametric%20Strip%20Feeder/Parametric_Strip_Feeder_1.png)

![enter image description here](https://github.com/PixiePlacer/PixiePlacer/blob/main/Hardware/6.%20Parametric%20Strip%20Feeder/Parametric_Strip_Feeder_2.png)
## OpenPnP Feeder Setup

The Article by OpenPnP on how to set up the feeder can be found [here](https://github.com/openpnp/openpnp/wiki/ReferenceStripFeeder) and the corresponding [video](https://www.youtube.com/watch?v=Fs-SwSq5AZw).


## 3D Printing

Print Orientation:

![](https://github.com/PixiePlacer/PixiePlacer/blob/main/Hardware/6.%20Parametric%20Strip%20Feeder/Parametric_Strip_Feeder_Print-Orientation.png)

## Parameter Table
| Parameter | Value | Description |
|--|--|--|
| Strip_width | 8; 12; 16; 24 mm | Strip width |
| Strip_hight| Default: 0,7mm (Paper Strip 0,9 ; Plastic Strip 0,3) | Strip hight |
| Tape_Clearence| Default: 0,05mm | Clearance  for  the Tape |
| Number_Feeders| Default: 4 |Number  of Feeders  |
| Length_Strips| Default: 100mm |  Strip Length|
| Reference_hight_machine| Default: 18mm | Pickup-height  machine from table |

The Parameter values can be changed in Fusion360.
![enter image description here](https://github.com/PixiePlacer/PixiePlacer/blob/main/Hardware/6.%20Parametric%20Strip%20Feeder/Change_Parameter_Table.png)



