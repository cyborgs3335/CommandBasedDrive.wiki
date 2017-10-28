This tutorial describes how to build a basic program to drive a robot, using the command-based approach from the FIRST FRC robotics library.  This tutorial is aimed at those new to Java programming for FIRST FRC robotics.

The robot is assumed to be built with either a basic 2-motor or 4-motor drive, and uses a single joystick for arcade-style driving.

### Prerequisites
To work through this tutorial, you must have set up your environment for developing
FIRST FRC robotics programs.  See
[2017 FRC Control System](https://wpilib.screenstepslive.com/s/currentCS/) for
detailed instructions.  At a minimum, you will need to install a Java JDK, Eclipse, and the WPILIB plugins for Eclipse.  The Cy-Borgs 3335 team uses Talon motor controllers connected via the CAN bus, so installing the plugins from [Cross the Road Electronics](http://www.ctr-electronics.com/talon-srx.html) will be helpful as well.  And finally, the National Instruments Labview Update Suite will need to be installed if you intend to deploy the code to a RoboRio.

### Create a project
Following the steps in this section will result in a basic command-based robot project.  The command-based approach provides a good structure for building more complex robot programs, by separating commands for performing actions from the robot subsystems.  Also, separate Java classes are used for each command and each subsystem using an object-oriented style.

 1. Start up the *eclipse* application.
 1. In the *Package Explorer* area, right-click to bring up the context-sensitive menu, select *New*, then
    *Project...*.
 1. On the *Select a Wizard* dialog, choose *WPILib Robot Java Development*, then *Robot Java Project*, and
    click **Next>**.
 1. For the *Create New Robot Java Project* dialog, fill in the *Project Name* as desired (e.g., CommandBasedDrive),
    and click **Finish**.

Once complete, the new project will be created and available in the Package Explorer with the project name specified in the last step. 
