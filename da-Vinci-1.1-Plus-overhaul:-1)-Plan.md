# Goals

* Replace proprietary aspects:
** software (firmware in the printer)
** controller CPU
** filament spool
** hotend
** thermistors
* Improve quality & reliability
* Improve usability & maintainability
* Add second extruder
* Add an Octopi

# Plan Overview

1 - Remove CPU from rear section of printer. Replace connectors on stepper cables. Adapt wiring connections for power, bed heater, hotend, and others where possible. Mount CPU and Octopi in place of original CPU. Ideally mount the Pi so that it places its ethernet port in the original port's location.

For the CPU I was going to stick with Arduino 2650 Mega either in a RAMPS board or the MKS L Gen board. I will be running Marlin on it. Then there's the choice of stepper driver ... which?

Is going to a M3 or faster processor better?

2 - Leave the drive mechanism for the extruder unchanged. There is a sensor board that might be interesting to re-use and there is almost everything for a second extruder already in place. 

It may be wise for the dual extruder to use two new identical steppers and drive mechanisms.

Is going direct drive a remote possibility here? Is it worth it? Anyone do it? Can we do dual direct drive?

3 - The entire hotend would be replaced with a newly printed part for one or two extruders. I expect one radial (blower) fan and one axial (case fan) will be required. We should be able to reuse the existing wiring harness for the dual setup.

4 - End stops will be replaced with mechanical. I see many modders doing this but it may be optional. I do not have any practical experience with the optical endstops currently in the printer.

5 - Replace the LCD with something Marlin friendly, not too expensive and as fun and sexy as possible. There's the option of using the OctoPI interface but I don't think its anywhere near as reliable or usable.

6 - Print bed - I understand the thermistor needs to be replaced with a normal one and it would be nice to upgrade the glass.

7 - Accessories - Do we care about the door switches? I don't think so. An OctoCam is highly desirable. LED lighting inside and maybe even outside (i.e. done printing indicator).

There should be minimal/no changes to the enclosure. Wriring is reused. The power supply is reused. 