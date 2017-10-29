This tutorial describes how to build a basic program to drive a robot, using the command-based approach from the FIRST FRC robotics library.  This tutorial is aimed at those new to Java programming for FIRST FRC robotics.

The robot is assumed to be built with either a basic 2-motor or 4-motor drive, and uses a single joystick for arcade-style driving.

### Table of Contents
1. [Prerequisites](#prerequisites)
1. [Create a project](#create-a-project)
1. [Review the project](#review-the-project)
1. [Create a drivetrain subsystem](#create-a-drivetrain-subsystem)
1. [Create a joystick drive command](#create-a-joystick-drive-command)
1. [Add a joystick to the operator interface](#add-a-joystick-to-the-operator-interface)
1. [Set the default command for the drivetrain subsystem](#set-the-default-command-for-the-drivetrain-subsystem)
1. Using the robot map
1. Logging information to the SmartDashboard
1. Adding an autonomous command
1. Using encoders to measure distance and speed
1. Detecting distance to objects with ultrasonic sensors
1. Using gyros for angular motion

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

### Review the project
Under the *src* folder in the project, you should see the following Java packages and classes.  Note that all the examples assume your team number is 3335.  The team package name will change according to your FRC team number.

* **org.usfirst.frc.team3335.robot**
  * **OI.java** - operator interface to bind joystick controls to commands that control the robot
  * **Robot.java** - main class for the robot; every robot has one of these
  * **RobotMap.java** - maps ports, sensors, and actuators to variables; provides a single place for magic numbers
* **org.usfirst.frc.team3335.robot.commands**
  * **ExampleCommand.java** - example command class; initial version does not do anything
* **org.usfirst.frc.team3335.robot.subsystems**
  * **ExampleSubsystem.java** - example subsystem class; initial version does not control any hardware

### Create a drivetrain subsystem
For the first step, we will create a subsystem for the drivetrain.

1. To start off, we will rename `ExampleSubsystem` to `Drivetrain`.
   1. Right-click on **ExampleSubsystem.java**, select *Refactor*, then *Rename...*.
   1. In the dialog, change `ExampleSubsystem` to `Drivetrain`.
   1. Click **Next>** to review the changes, then **Finish** to complete the refactoring.
1. Open up the `Drivetrain` class for editing.
1. First, create the constructor after the class declaration:
    ```java
    public class Drivetrain extends Subsystem {
        // Put methods for controlling this subsystem
        // here. Call these from Commands.

        public Drivetrain() {
            super();
        }
    ```
1. Define two or four motor controllers for the drivetrain, depending on your robot.  Here, we assume Talon
   motor controllers connected via PWM.  These are field variables that should be defined on the lines above
   the constructor.  If you see an error in the class after inserting these statements, click on the error
   symbol and choose to import the missing class, such as the `Talon` class.  Also, the port numbers used here
   (1, 2, 3, and 4) will need to be changed to match the port numbers for your robot.
   * For two motor controllers:
    ```java
    private final Talon leftController = new Talon(1);
    private final Talon rightController = new Talon(2);
    ```
   * For four motor controllers:
    ```java
    private final Talon frontLeftController = new Talon(1);
    private final Talon rearLeftController = new Talon(2);
    private final Talon frontRightController = new Talon(3);
    private final Talon rearRightController = new Talon(4);
    ```
   * If the Talon motor controllers are connected via the CAN bus instead of PWM, define each motor
      controller as:
    ```java
    private final CANTalon frontLeftController = new CANTalon(1);
    ```
1. Create the drivetrain:
   1. Declare a field variable `RobotDrive drivetrain;` before the constructor.
    ```java
    private final RobotDrive drivetrain;
    ```
   1. Inside the constructor, create a new `RobotDrive` object:
    ```java
    public Drivetrain() {
        super();
        drivetrain = new RobotDrive(frontLeftController, rearLeftController,
                frontRightController, rearRightController);
    }
    ```
1. Create the `drive` method for performing arcade-style driving with a joystick:
    ```java
    public void drive(Joystick stick) {
        drivetrain.arcadeDrive(stick, true); // Setting the second argument to true squares the input values,
                                             // which decreases sensitivity for small movements of the joystick
    }
    ```
1. Be sure to save the file before moving on to the next section.

### Create a joystick drive command
Now that we have a drivetrain subsystem, we will create a command to control the drivetrain with a joystick.

1. As for the subsystem, we will start off with refactoring.  This time, we will rename `ExampleCommand` to
   `DriveWithJoystick`.
   1. Right-click on **ExampleCommand.java**, select *Refactor*, then *Rename...*.
   1. In the dialog, change `ExampleCommand` to `DriveWithJoystick`.
   1. Click **Next>** to review the changes, then **Finish** to complete the refactoring.
1. Edit the `Robot` class to refactor `exampleSubsystem` to `drivetrain`:
   1. In the `Robot` class, find the `exampleSubsystem` variable:
    ```java
    public static final Drivetrain exampleSubsystem = new Drivetrain();
    ```
   1. Right-click on `exampleSubsystem, select *Refactor*, then *Rename...*.
   1. The message *Press enter to refactor* will appear.  Replace `exampleSubsystem` with `drivetrain` and
      hit the *Enter* key.  You should now have the following:
    ```java
    public static final Drivetrain drivetrain = new Drivetrain();
    ```
   1. Be sure to save the file before moving on to the next step.
1. Open up the `DriveWithJoystick` class for editing.
1. Check that the constructor has a line `requires(Robot.drivetrain);`, which declares that this command
   requires the use of the drivetrain subsystem.  If the line refers to `Robot.exampleSubsystem`, then
   change it to `Robot.drivetrain`.
    ```java
    public DriveWithJoystick() {
        // Use requires() here to declare subsystem dependencies
        requires(Robot.drivetrain);
    }
    ```
1. This command is quite simple, and we just need to call the drivetrain `drive` method in the `execute` method:
    ```java
    // Called repeatedly when this Command is scheduled to run
    @Override
    protected void execute() {
        Robot.drivetrain.drive(Robot.oi.getJoystick());
    }
    ```
    This will temporarily cause an error in the `DriveWithJoystick` class that we will fix in the next section.
1. Be sure to save the file before moving on to the next section.

### Add a joystick to the operator interface
In this section, we will add a joystick to the operator interface class and define a method for other classes to
access the joystick.  This will fix the error in the `DriveWithJoystick` class in the previous section.

1. Open up the `OI` class for editing.
1. Declare a joystick field variable.  The integer value provided to the Joystick constructor should be set to
   the USB port number that the joystick is plugged in to your computer.  The *DriverStation* program can show
   the USB ports on the USB screen.  For now, just set it to `0` if you do not know the value.  It can be changed
   later.
    ```java
    private Joystick joystick = new Joystick(0);
    ```
1. Next, create an accessor method for the joystick; otherwise known as a getter method:
    ```java
    public Joystick getJoystick() {
        return joystick;
    }
    ```
1. Be sure to save the file before moving on to the next section.

### Set the default command for the drivetrain subsystem
The final step to getting a basic working robot is to set the default command for the drivetrain subsystem.  Once
this is complete, the robot program will be ready to deploy to the RoboRio, save for any motor controller or joystick port number changes.

1. In the `Drivetrain` class, edit the `initDefaultCommand` method to set the default command to the
   `DriveWithJoystick` command.
    ```java
    public void initDefaultCommand() {
        // Set the default command for a subsystem here.
        setDefaultCommand(new DriveWithJoystick());
    }
    ```
1. Be sure to save the file before moving on to the next section or attempting to deploy the code to the RoboRio.
