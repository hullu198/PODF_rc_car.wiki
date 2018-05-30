3. Summary report PODF_RC_CAR

3.1 Aim of the project

The idea:

RC-car that is controlled with android phone via bluetooth connection

Prospective features:

![](https://github.com/hullu198/PODF_rc_car/blob/master/docs/Images/Photos/proto%204.jpg)

Movement could be made with two separate motors
This would also provide a solution to the vehicle’s turning related problems because in this case it would turn when motors ran in different speeds

After we started working we discovered that our initial project were too complex, so we decided to drop sensor after consulting from Iván. Final models design's idea was to make it as simple as we can.  Our idea of making the cars cabin was to sculpture a mold, but it was too much work for this course by Iván's opinion. 


In the end, we made two different solutions for the prototype, the first one had 2 h-bridges so its wheels could be fully controlled with Arduino. Problems were encountered with that prototype, specified further down the report. The first prototype was abandoned. The second prototype was meant to be simpler due the lack of time and to avoid problems that might be caused by the complexity. Its main idea was to control wheels with NPN-transistors and diodes.

The fist prototype had:

Arduino uno microcontroller

Shield for arduino and to solder the components required (Designed with eagle, produced with SRM-20)

2 x tires (Modeled with Fusion and printed with Sindoh)

1 x caster tire, bought from K-rauta

1 x base structure (Designed with Inkscape)

2 x frames, to be put on the base structure (they function as walls)

2 x 3d-printed dc-motor holders

2 x H-bridge: model 620-1428-1-ND

2 x dc-motor: model 1568-1161-ND

2 x capacitor: model 0.22UF-0603-25V-10% (0.22UF) = 490-4935-2-ND (check)

2 x capacitor: model 100UF-POLAR-10X10.5-63V-20% (100UF-POLAR) = 732-8522-2-ND (This one is only for 16V or below.)

4 x resistor: from 1 Ω

Battery cable: BS6I-MC-ND

BLUETOOTH HC-05

![](https://github.com/hullu198/PODF_rc_car/blob/master/docs/Images/Photos/PDF_Wheel_3.jpeg)
![](https://github.com/hullu198/PODF_rc_car/blob/master/docs/Images/Photos/PDF_Project_Car.jpeg)

The first vehicle had some connectivity issues. Sometimes everything including the wheels and the bluetooth worked perfectly fine, and sometimes nothing worked at all. Vehicle was meant to be used with 9 volts and it worked with 7.2-8 volts and then suddenly it did not do anything when more voltage was applied. It was figured out that this would be caused by circuit boards wiring cause it had some wires going under h-bridges: later was acknowledged that h-bridge type that was used had a conducting heatsink at the bottom so that could explain the connectivity issues faced. It was thought that the best plan to produce a working vehicle was to start creating a new pcb from scratch. 

The second prototype:

New components used:

x3 1K OHM resistor

x2 PN2222ATFR NPN

x2 100V diodes

4.2K OHM resistor

![](https://github.com/hullu198/PODF_rc_car/blob/master/docs/Images/Photos/Boardversion17.jpg)

[Wheels working mp4](https://github.com/hullu198/PODF_rc_car/blob/master/docs/Motorsmove.mp4)

Second version of the circuit board had still some issues to cope with. It was told to use NPN PN2222ATFR transistors as our controlling transistors. When everything was soldered and circuit board was tested, transistor burned. When asked, Antti told us that that kind of transistors would need ~4k ohm resistors in front of them, so those were added. For some reason with the second circuit bluetooth seemed not to work at all. This was unexpected because the bluetooth circuit is identical with earlier prototype(and with the previous board it worked out) and kind of separate from the other components. Bluetooth was tested and the chip was not broken. Wheels turned properly though so bluetooth was the thing not working now.

!!NOTE!!
Antti checked the board and noted that the second pcb was carved on 2-sided FR4 panel. The other side of the board, the one empty with normal FR1 panel(it was out of stock) was causing short circuit. This most likely caused the largest problems, because soldering seemed to be fine otherwise and we replaced burned ones with brand new transistors and added the 4,2k ohm resistors before them.


We made car's trunk and frames with lasercutter and wheels and motor holders with 3dprinter.

3.3 Lessons learned

Our group had no previous experience with designing circuit boards, 3d-modeling or laser cutting and minimal background with soldering. So needless to say that basically everything was new and needed a huge learning process and countless of work hours. 

During the course we learned
* How to create a circuit board with eagle and how to manufacture it using a carving machine
* How to design a 3d-model with Autodesk Fusion and how to 3d-print/lasercut those models
* A lot more of electric components and of their usage
* To document things when they go right or wrong: we did not take video material of the first prototype version working


What recommendations would you give to others doing a similar project?
* Keep things simple and only make things fancier if got extra time
* Make sure that you are allowed to make circuit lines go under certain components
* Always ask teachers about possible imperfections or things that would need to be added: it's a lot easier to make adjustments in time

What ideas you got for future work or study?

This course gave us a lot of courage to work around own projects. Hopefully we will create many projects on our spare time in the future

3.4 Feedback to course responsibles

In overall course was really wonderful and educational. During the course we used many new programs, for example Fusion and Eagle. When Fusion was introduced we created an example 3d-model during the lesson, if we had done something similar with Eagle it might have been a bit deeper introduction to the quite complex program. On a second note the eagle tutorials linked were really helpful and fulfilled their purpose.

[PowerPoint presentation(Prototype1)](https://github.com/hullu198/PODF_rc_car/blob/master/docs/Bluetooth%20controllable%20rc-vehicle.pptx)

This wikipage(Final presentation) is a short summary of the documentation, for deeper information check the weekly reports of the project and the files found in repositories.