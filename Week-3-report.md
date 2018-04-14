# 9.04

We start focusing on creating the shield, and decide to start by adding the h-bridge to eagle. We follow autodesk blog tutorial for creating our own part.

* Creating the shield
  * [H-bridge datasheet](http://www.allegromicro.com/~/media/Files/Datasheets/A4952-3-Datasheet.ashx)
* Planning the shield:
  * We realised that we cannot use the premade instructions we found online, because we have a different h-bridge. We need to design the shield from ground up, and we know nothing… We decide to go home and do some research and continue tomorrow

Part information found:
* DC-motor:
  * 6-12 V
  * Max 90 rpm

# 10.04

We continue doing the circuit board, but have to stop when starting to design track positions.

# 13.04

### Bill of materials
* 2 x H-bridge: model 620-1428-1-ND
* 2 x dc-motor: model 1568-1161-ND
* 2 x capacitor: model 0.22UF-0603-25V-10% (0.22UF) = 490-4935-2-ND (check)
* 2 x capacitor: model 100UF-POLAR-10X10.5-63V-20% (100UF-POLAR) = 732-8522-2-ND (This one is only for 16V or below.)
* 2 x resistor: from 0,25 Ω - 1 Ω.
* Battery holder: BH26AASF-ND
* Battery cable: BS6I-MC-ND 
* BLUETOOTH HC-05

### We finished arduino shield prototype, after finding an autoroute option from eagle
![Arduino shield circuit board](https://github.com/hullu198/PODF_rc_car/blob/master/docs/Images/Photos/Ciruitboard.JPG)