3. Summary report PODF_RC_CAR
3.1 Aim of the project

The idea:

RC-car that is controlled with android phone via bluetooth connection

Prospective features:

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

The first vehicle had some connectivity issues. Sometimes everything including the wheels and the bluetooth worked perfectly fine, and sometimes nothing worked at all. Vehicle was meant to be used with 9 volts and it worked with 7.2-8 volts and then suddenly it did not do anything when more voltage was applied. It was figured out that this would be caused by circuit boards wiring cause it had some wires going under h-bridges: later was acknowledged that h-bridge type that was used had a conducting heatsink at the bottom so that could explain the connectivity issues faced. It was thought that the best plan to produce a working vehicle was to start creating a new pcb from scratch. 

The second prototype:

New components used:

x3 1K OHM resistor

x2 PN2222ATFR NPN

x2 100V diodes

4.2K OHM resistor



We made car's hull with lasercutter and rest of needed components with 3dprinter.

3.3 Lessons learned

The following reflections by indvidual members and/or as entire team:

    What lessons (skills, knowledge, practices) have you learned?
    What recommendations would you give to others doing a similar project?
    What ideas you got for future work or study?

3.4 Feedback to course responsibles

 Any feedback you want to leave to course responsibles as individual members and/or as a team.