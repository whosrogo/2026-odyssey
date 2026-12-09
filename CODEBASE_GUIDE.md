# 2026 Odyssey Robot Code: A Guide for New Programmers

This guide explains the whole robot codebase in this repository: what each file does, how the pieces fit together, and the FRC-specific ideas you need to work on it. It assumes you already know Java (classes, inheritance, interfaces, static members, generics). It does **not** assume you have programmed a robot before.

Read it top to bottom once. After that, use it as a reference.

---

## Table of Contents

1. [The Big Picture](#1-the-big-picture)
2. [Tools You Need and How to Build, Deploy, and Simulate](#2-tools-you-need-and-how-to-build-deploy-and-simulate)
3. [FRC Hardware Basics for Programmers](#3-frc-hardware-basics-for-programmers)
4. [Java Features You'll See Everywhere](#4-java-features-youll-see-everywhere)
5. [The Command-Based Framework](#5-the-command-based-framework)
6. [Project Layout](#6-project-layout)
7. [File-by-File Walkthrough](#7-file-by-file-walkthrough)
8. [What Happens Every 20 Milliseconds](#8-what-happens-every-20-milliseconds)
9. [Driver Controls](#9-driver-controls)
10. [Core Concepts in Depth](#10-core-concepts-in-depth)
11. [The Tuning Workflows Built into the Code](#11-the-tuning-workflows-built-into-the-code)
12. [Known Issues and Gotchas](#12-known-issues-and-gotchas)
13. [How to Add or Change Things](#13-how-to-add-or-change-things)
14. [Team Workflow with Git](#14-team-workflow-with-git)
15. [Glossary](#15-glossary)
16. [Where to Learn More](#16-where-to-learn-more)

---

## 1. The Big Picture

This is the Java program that runs on our robot for the **2026 FRC season** (team number **41**, set in `.wpilib/wpilib_preferences.json`). In the 2026 game, robots pick up balls from the floor and shoot them into a goal called the **hub**. The code calls it the hub everywhere.

The robot has these mechanisms:

| Mechanism | What it does | Code |
|---|---|---|
| **Swerve drivetrain** | Four wheels that can each spin *and* turn, so the robot can drive in any direction while facing any direction | `CommandSwerveDrivetrain`, `TunerConstants` |
| **Intake** | Rollers that grab balls off the floor, on an arm that extends out and pulls back in | `IntakeSubsystem` |
| **Feeder** | Moves balls from the intake toward the shooter | `IntakeSubsystem` (the feeder motor lives there) |
| **Elevator** | Lifts balls from the feeder up into the flywheels | `ShooterSubsystem` (the elevator motor lives there) |
| **Shooter (flywheels)** | Two spinning wheels that launch balls at the hub | `ShooterSubsystem` |
| **Vision (Limelight camera)** | Sees AprilTags on the field and works out where the robot is | `VisionSubsystem`, `LimelightHelpers` |

The code is built on two libraries:

- **WPILib**: the official FRC library. It provides the robot program structure, the command framework, math (geometry, kinematics, filters), units, and dashboard communication.
- **CTRE Phoenix 6** (version 26.1.0): the library for our motor controllers (Talon FX / Kraken), our absolute encoders (CANcoder), and our gyro (Pigeon 2). It also provides a complete, ready-made **swerve drive implementation**, which our drivetrain uses.

The code is small: about 1,300 lines that we wrote or generated, plus about 780 lines of a vendor helper file for the Limelight camera.

---

## 2. Tools You Need and How to Build, Deploy, and Simulate

### Software to install

1. **WPILib 2026 installer** (from the WPILib docs site). It installs a special build of **VS Code**, the Java 17 JDK, and all the FRC tools. Always open this project with the *WPILib* VS Code, not a normal VS Code.
2. **FRC Game Tools** (Windows only). These include the **Driver Station**, the program that enables the robot and reads the Xbox controller.
3. **Phoenix Tuner X** (CTRE). Use it to see and configure every CTRE device on the robot, update firmware, plot motor data, and generate swerve code.
4. **Limelight tools** (optional). The Limelight camera has its own web interface for setting up pipelines.

### The build system: Gradle and GradleRIO

`build.gradle` defines the build. You almost never need to edit it. Key facts:

- It uses the **GradleRIO** plugin, version `2026.2.1`.
- Java 17 (`sourceCompatibility = JavaVersion.VERSION_17`).
- The program's entry point is `frc.robot.Main` (`ROBOT_MAIN_CLASS`).
- Everything gets packed into one "fat jar" and copied to the roboRIO.
- Anything in `src/main/deploy/` gets copied to `/home/lvuser/deploy` on the roboRIO. Use it for data files such as autonomous paths. It holds only an example file right now.
- `includeDesktopSupport = true` means you can run the code on your laptop in **simulation**.

**Vendor libraries** (third-party libraries such as Phoenix) are listed as JSON files in `vendordeps/`. GradleRIO reads these to know what to download. To add or update one, use the WPILib command palette ("Manage Vendor Libraries"). Don't hand-edit the JSON.

### Common commands

Run these from the WPILib VS Code command palette (Ctrl+Shift+P, type "WPILib") or from a terminal in the project folder:

| Task | Command palette | Terminal |
|---|---|---|
| Build (compile and check) | `WPILib: Build Robot Code` | `./gradlew build` |
| Deploy to the robot | `WPILib: Deploy Robot Code` | `./gradlew deploy` |
| Run in simulation | `WPILib: Simulate Robot Code` | `./gradlew simulateJava` |

To deploy, your laptop must be connected to the robot (USB, Ethernet, or the robot's Wi-Fi radio).

### Simulation

Simulation runs the robot program on your laptop with fake hardware. The Phoenix swerve code includes a physics model, so you can drive the simulated robot around:

- `CommandSwerveDrivetrain.startSimThread()` runs a fast 4 ms loop that updates the simulated motors.
- The Sim GUI opens automatically. `simgui-ds.json` holds its keyboard-to-joystick mapping, so you can drive with WASD if you don't have a controller.
- Simulation is a safe place to test controller bindings, command logic, and dashboards before you touch the real robot.

---

## 3. FRC Hardware Basics for Programmers

You don't need to be an electrician, but you need to know what the code is talking to.

### The roboRIO

The **roboRIO** is the robot's computer. It runs Linux and a Java virtual machine (JVM), and our jar runs on it. It connects to the Driver Station laptop over Wi-Fi and to the motor controllers over the CAN bus.

### The CAN bus

**CAN** is a two-wire network that daisy-chains through all the motor controllers and sensors. Every device on a CAN bus has a **CAN ID** (a number). Two devices of the same type on the same bus must not share an ID. When the code says `new TalonFX(62)`, it means "talk to the Talon FX with ID 62."

We have **two** CAN buses:

| Bus | Name in code | What's on it |
|---|---|---|
| **CANivore** (a USB-to-CAN adapter that supports the faster "CAN FD") | `"Ducky"` | All swerve devices: 8 drive and steer motors, 4 CANcoders, the Pigeon 2 gyro |
| **roboRIO built-in bus** | (default; no name given) | Intake, feeder, extension, elevator, and flywheel motors |

When you write `new TalonFX(id)` with no bus name, Phoenix uses the roboRIO's bus. The swerve code passes `"Ducky"` explicitly (see `TunerConstants.kCANBus`).

### Devices in this code

| Device | What it is | Used for |
|---|---|---|
| **Talon FX / Kraken X60** | A brushless motor with a motor controller built in. Phoenix calls it `TalonFX`. | Every motor on the robot |
| **CANcoder** | An absolute magnetic encoder. It knows the angle of a shaft even right after power-on. | Knowing which way each swerve wheel points |
| **Pigeon 2** | A gyro / IMU. It measures the robot's heading (which way it faces). | Field-centric driving and odometry |
| **Limelight** | A smart camera that processes images itself and publishes results over the network | Finding AprilTags and estimating robot position |

### CAN ID map

Swerve devices, all on the `"Ducky"` bus (from `TunerConstants.java`):

| Module | Drive motor | Steer motor | CANcoder |
|---|---|---|---|
| Front Left | 6 | 5 | 16 |
| Front Right | 12 | 11 | 17 |
| Back Left | 8 | 7 | 18 |
| Back Right | 1 | 9 | 15 |
| Pigeon 2 gyro | | | 0 |

Mechanism motors, on the roboRIO bus (from `Constants.java`):

| Motor | ID |
|---|---|
| Flywheel leader | 62 |
| Flywheel follower | 61 |
| Elevator | 32 |
| Intake rollers | 31 |
| Feeder | 60 |
| Extension leader | **0** (comment says "Replace with actual CAN ID") |
| Extension follower | 21 |

> If you change wiring or replace a motor, update these numbers **and** check that the device's ID in Phoenix Tuner X matches.

### Robot modes

The Driver Station puts the robot into one of these modes:

- **Disabled**: motors won't move. The robot is always disabled when it first turns on and between match periods.
- **Autonomous**: the first part of a match. The robot drives itself with no driver input.
- **Teleop**: drivers control the robot.
- **Test**: for testing. We don't use it.

WPILib calls different methods in `Robot.java` depending on the mode (Section 7).

---

## 4. Java Features You'll See Everywhere

Robot code uses a few Java features that are less common in beginner Java classes. Make sure you're comfortable with these.

### Lambdas and method references

A **lambda** is a short anonymous function: `() -> shooter.setShooterSpeed(0)` means "a function that takes no arguments and calls `setShooterSpeed(0)`."

A **method reference** is shorthand for a lambda that just calls one method: `intake::extendOut` is the same as `() -> intake.extendOut()`.

Both are used to hand *behavior* to the command framework, which decides *when* to run it.

### Functional interfaces: `Runnable` and `Supplier`

- `Runnable`: a function that takes nothing and returns nothing. `new RunCommand(Runnable, ...)` takes one.
- `Supplier<T>`: a function that takes nothing and returns a `T`. `drivetrain.applyRequest(Supplier<SwerveRequest>)` takes one, so it can ask for a **fresh** request with fresh joystick values every loop.

This distinction matters a lot. Compare:

```java
// Evaluated ONCE, when this line runs at startup. The value never changes.
shooter.shootCommand(drivetrain.getHubDistance());

// Evaluated EVERY TIME the command calls supplier.get(). Always current.
shooter.shootCommand(() -> drivetrain.getHubDistance());
```

If you want a live value (joystick position, robot position, sensor reading), pass a `Supplier` (or `DoubleSupplier`), not a plain value.

### Builder-style ("fluent") method chaining

Phoenix and WPILib objects are often configured like this:

```java
new SwerveRequest.FieldCentric()
    .withDeadband(MaxSpeed * 0.1)
    .withRotationalDeadband(MaxAngularRate * 0.1)
    .withDriveRequestType(DriveRequestType.OpenLoopVoltage);
```

Each `withX(...)` sets a field and returns the same object, so you can keep chaining.

### The units library

WPILib has a type-safe units system. `import static edu.wpi.first.units.Units.*;` lets you write:

```java
MetersPerSecond.of(11.52)                // create a measure
TunerConstants.kSpeedAt12Volts.in(MetersPerSecond)  // convert to a plain double
RotationsPerSecond.of(0.75).in(RadiansPerSecond)    // unit conversion
Inches.of(11.099)
```

This prevents bugs like mixing inches and meters. Prefer it for new constants.

### Nested static classes for constants

`Constants.java` uses `public static class ShooterConstants { ... }` purely as a namespace, so you write `Constants.ShooterConstants.FLYWHEEL_MOTOR_ID`.

---

## 5. The Command-Based Framework

This is the most important section. Our code uses WPILib's **command-based** design. If you understand these five ideas, the rest of the code will make sense.

### 5.1 Subsystems

A **subsystem** is a class that owns a piece of hardware. It extends `SubsystemBase` (or implements `Subsystem`). It exposes simple methods such as `setIntakeSpeed(double)`.

Rules of thumb:
- Only the subsystem touches its motors.
- A subsystem has a `periodic()` method that runs once every loop (every 20 ms), whether or not a command is using it. Use it for things like reading sensors or updating the dashboard.

Our subsystems: `CommandSwerveDrivetrain`, `IntakeSubsystem`, `ShooterSubsystem`, `VisionSubsystem`.

### 5.2 Commands

A **command** is an action the robot performs over time. A command has a life cycle:

```
initialize()  → runs once when the command starts
execute()     → runs every 20 ms while the command is active
isFinished()  → checked every loop; return true to end
end(interrupted) → runs once when the command stops
```

You rarely write full command classes. Instead, you build commands from small pieces:

| Building block | Meaning |
|---|---|
| `new RunCommand(() -> ..., subsystem)` | Run the lambda every loop, forever (until interrupted) |
| `new InstantCommand(() -> ...)` | Run the lambda once, then finish immediately |
| `new WaitCommand(1)` | Do nothing for 1 second, then finish |
| `subsystem.run(() -> ...)` | Same as `RunCommand` with that subsystem as a requirement |
| `subsystem.runOnce(() -> ...)` | Same as `InstantCommand` with that subsystem as a requirement |
| `Commands.sequence(a, b, c)` | Run a, then b, then c |

And you modify commands with **decorators**:

| Decorator | Meaning |
|---|---|
| `.andThen(other)` | When this finishes, start `other` |
| `.alongWith(other)` | Run both at the same time |
| `.withTimeout(5.0)` | Force-end after 5 seconds |
| `.finallyDo(() -> ...)` | Run this lambda when the command ends **for any reason**. We use it to stop motors. |
| `.ignoringDisable(true)` | Let this command keep running while the robot is disabled |

### 5.3 Requirements

When you create a command, you declare which subsystems it **requires** (the `subsystem` argument in `new RunCommand(..., subsystem)`). The scheduler guarantees that **only one command uses a subsystem at a time**. If a new command needs a subsystem that is busy, the old command is interrupted (its `end(true)` runs, so its `finallyDo` runs).

This is how two buttons can't fight over the same motor. **If you forget to declare a requirement, that protection is gone.** Several commands in `RobotContainer` don't declare requirements (Section 12).

### 5.4 Default commands

A subsystem can have a **default command** that runs whenever no other command needs it. The drivetrain's default command reads the joysticks and drives. If you press a button whose command requires the drivetrain, that command interrupts the default; when you let go, the default command starts again.

### 5.5 Triggers and button bindings

A **trigger** is a true/false condition, usually a button. You connect triggers to commands:

| Binding | Meaning |
|---|---|
| `trigger.whileTrue(cmd)` | Start `cmd` when pressed; cancel it when released. **We use this almost everywhere.** |
| `trigger.onTrue(cmd)` | Start `cmd` when pressed; let it finish on its own |
| `trigger.toggleOnTrue(cmd)` | Press once to start, press again to stop |
| `a.and(b)` | A new trigger that is true only while both are true |

`CommandXboxController` gives you triggers for every button: `joystick.a()`, `joystick.rightTrigger()`, `joystick.povUp()`, and so on. It also gives raw axis values: `joystick.getLeftY()`.

`RobotModeTriggers.disabled()` is a trigger that is true while the robot is disabled.

### 5.6 The scheduler

`CommandScheduler.getInstance().run()` is the engine. It is called once per loop in `Robot.robotPeriodic()`. Each time, it:

1. Calls every subsystem's `periodic()`.
2. Checks every trigger and starts or cancels commands.
3. Calls `execute()` on every running command, then `isFinished()`, and ends any that are done.
4. Starts default commands on any free subsystems.

**Nothing in command-based code should ever block or loop forever** (no `while` loops waiting for something, no `Thread.sleep`). Each method must return quickly, because everything shares one 20 ms loop. If you need to wait, use a `WaitCommand` or `isFinished()`.

### A pattern you'll see constantly

```java
joystick.leftTrigger().whileTrue(
    new RunCommand(() -> intake.setIntakeSpeed(1.0), intake)   // every loop: run intake at 100%
        .finallyDo(() -> intake.stopIntake()));                 // on release: stop it
```

Read it as: "While the left trigger is held, keep running the intake at full power and require the intake subsystem. When the trigger is released, stop the intake."

---

## 6. Project Layout

```
2026-odyssey/
├── build.gradle                 Build configuration (GradleRIO)
├── settings.gradle              Gradle settings (rarely touched)
├── gradlew, gradlew.bat         Gradle launcher scripts
├── vendordeps/                  Third-party library definitions
│   ├── Phoenix6-26.1.0.json     CTRE Phoenix 6
│   └── WPILibNewCommands.json   The command-based framework
├── tuner-project.json           Saved Phoenix Tuner X swerve project (source of TunerConstants)
├── simgui-ds.json               Simulator keyboard/joystick settings
├── .wpilib/wpilib_preferences.json   Team number (41) and project year
├── todo.md                      Team to-do notes (mostly empty)
├── 1000002524.jpeg              Photo of a belt and pulley on the robot
├── OIP.webp                     Unrelated image file
└── src/main/
    ├── deploy/                  Files copied to the roboRIO
    └── java/frc/robot/
        ├── Main.java            Program entry point
        ├── Robot.java           Mode-by-mode lifecycle hooks
        ├── RobotContainer.java  Creates subsystems; maps buttons to commands; autonomous
        ├── Constants.java       CAN IDs for mechanism motors
        ├── FieldConstants.java  Hub positions on the field
        ├── Telemetry.java       Publishes drivetrain data to dashboards and logs
        ├── Todo.md              More to-do notes
        ├── generated/
        │   └── TunerConstants.java   Swerve config generated by Phoenix Tuner X
        ├── Util/
        │   ├── InterpTables.java     Distance → flywheel speed lookup table
        │   └── RectanglePoseArea.java  "Is this point inside a rectangle?" helper
        └── subsystems/
            ├── CommandSwerveDrivetrain.java  The swerve drive subsystem
            ├── Intake/IntakeSubsystem.java   Intake rollers, extension arm, feeder
            ├── Shooter/ShooterSubsystem.java Flywheels and elevator
            └── Vision/
                ├── VisionSubsystem.java      Feeds Limelight pose into the drivetrain
                └── LimelightHelpers.java     Vendor helper for reading the Limelight
```

There is no `src/test/` folder yet, so there are no unit tests.

---

## 7. File-by-File Walkthrough

### 7.1 `Main.java`: the entry point

```java
public static void main(String... args) {
    RobotBase.startRobot(Robot::new);
}
```

This is standard WPILib boilerplate. It tells WPILib to create a `Robot` and start the main loop. **Never edit this file.**

### 7.2 `Robot.java`: the lifecycle

`Robot` extends `TimedRobot`, which calls its methods on a fixed 20 ms (50 Hz) schedule. The method names tell you when each runs:

| Method | When it runs | What ours does |
|---|---|---|
| `Robot()` (constructor) | Once at startup | Creates `RobotContainer`, which creates everything else |
| `robotPeriodic()` | Every 20 ms, in every mode | Updates the log-replay helper, then **runs the command scheduler** |
| `autonomousInit()` | Once when autonomous starts | Gets the auto command from `RobotContainer` and schedules it |
| `teleopInit()` | Once when teleop starts | Cancels the auto command if it's still running |
| `testInit()` | Once when test mode starts | Cancels all commands |
| everything else | | Empty |

`HootAutoReplay` is a Phoenix feature that records timestamps and joystick inputs into the log file so a match can be replayed later in simulation. You can ignore it for now.

**Key idea:** in command-based code, `Robot.java` stays nearly empty. Don't put robot logic here. Put it in subsystems and commands, and wire it up in `RobotContainer`.

### 7.3 `RobotContainer.java`: the wiring diagram

This is the file you'll edit most. It does three jobs.

#### Job 1: Create everything (lines 30–55)

```java
private double MaxSpeed = 1.0 * TunerConstants.kSpeedAt12Volts.in(MetersPerSecond);
private double MaxAngularRate = RotationsPerSecond.of(0.75).in(RadiansPerSecond);
```

- `MaxSpeed`: top drive speed in meters per second. Joystick values (−1 to 1) are multiplied by this.
- `MaxAngularRate`: top turning speed, 0.75 turns per second.

Then it creates **swerve requests**. A swerve request is a reusable object that describes *how* you want the drivetrain to move:

| Field | Request type | Meaning |
|---|---|---|
| `drive` | `FieldCentric` | Drive relative to the field: pushing "up" always moves away from your driver station, no matter which way the robot faces. Has a 10% deadband so tiny stick drift is ignored. |
| `brake` | `SwerveDriveBrake` | Points wheels in an X so the robot resists being pushed. Created but **not bound** to any button. |
| `point` | `PointWheelsAt` | Points all wheels in a direction without driving. Used for testing. |
| `aimbot` | `RobotCentricFacingAngle` | Drive while automatically holding a heading. Created but **unused**; its command is commented out. |

Then the controller and the subsystems:

```java
private final CommandXboxController joystick = new CommandXboxController(0);  // USB port 0 in the Driver Station

public final CommandSwerveDrivetrain drivetrain = TunerConstants.createDrivetrain();
public final VisionSubsystem vision = new VisionSubsystem(drivetrain);
private ShooterSubsystem shooter = new ShooterSubsystem(drivetrain);
private IntakeSubsystem intake = new IntakeSubsystem();
```

Notice that `VisionSubsystem` and `ShooterSubsystem` receive the drivetrain in their constructors. Vision needs it to update the robot's position; the shooter needs it to know the distance to the hub. Passing dependencies through constructors like this is called **dependency injection**. It's how subsystems talk to each other without global variables.

#### Job 2: Bind controls (`configureBindings()`, lines 67–172)

The default drive command:

```java
drivetrain.setDefaultCommand(
    drivetrain.applyRequest(() -> drive
        .withVelocityX(-joystick.getLeftY() * MaxSpeed)
        .withVelocityY(-joystick.getLeftX() * MaxSpeed)
        .withRotationalRate(-joystick.getRightX() * MaxAngularRate)));
```

Why the minus signs? Two different conventions meet here:
- **Xbox controllers**: pushing a stick *up* gives a *negative* Y. Pushing *right* gives a *positive* X.
- **WPILib field coordinates**: +X is forward, +Y is to the **left**, and positive rotation is **counterclockwise**.

So "stick up → drive forward" needs `-getLeftY()`, "stick left → drive left" needs `-getLeftX()`, and "stick left → turn counterclockwise" needs `-getRightX()`.

The lambda `() -> drive.with...` is a `Supplier<SwerveRequest>`. `applyRequest` calls it every loop, so it reads fresh joystick values each time.

While disabled, the drivetrain runs an `Idle` request (lines 91–93) so the motors are in their configured neutral mode.

The full button map is in [Section 9](#9-driver-controls).

At the end, `drivetrain.registerTelemetry(logger::telemeterize)` tells the drivetrain to call `Telemetry.telemeterize(...)` every time it updates odometry.

Lines 135–169 are a large block of commented-out code for **shooter tuning** (Section 11).

#### Job 3: Provide the autonomous command (`getAutonomousCommand()`, lines 174–188)

```java
return Commands.sequence(
    drivetrain.runOnce(() -> drivetrain.seedFieldCentric(Rotation2d.kZero)),   // "the way I face now is forward"
    drivetrain.applyRequest(() -> drive.withVelocityX(0.5)                     // drive forward at 0.5 m/s
                                       .withVelocityY(0)
                                       .withRotationalRate(0))
              .withTimeout(5.0),                                               // for 5 seconds
    drivetrain.applyRequest(() -> idle));                                      // then sit still
```

This is the current autonomous: drive straight forward about 2.5 m, then stop. It's the default "drive forward" auto from the Phoenix template. It doesn't shoot. There's no way to choose between different autos yet (a `SendableChooser` on the dashboard is the usual way to add that).

### 7.4 `Constants.java`: CAN IDs

```java
public static class ShooterConstants {
    FLYWHEEL_MOTOR_ID = 62; FLYWHEEL_FOLLOWER_MOTOR_ID = 61; ELEVATOR_MOTOR_ID = 32;
}
public static class IntakeConstants {
    INTAKE_MOTOR_ID = 31; EXTENSION_MOTOR_ID = 0; EXTENSION_FOLLOWER_MOTOR_ID = 21; FEEDER_MOTOR_ID = 60;
}
```

The point of a constants file: **no "magic numbers" buried in code**. If a value might change, give it a name here. Many values are still hard-coded in `RobotContainer` (such as `0.4375`, `-0.7`, `0.8`), and moving them into `Constants` would be a good first contribution.

### 7.5 `FieldConstants.java`: where the hubs are

```java
private static final double HEX_OFFSET_METERS = 60.0 * 0.0254;   // 60 inches in meters (1.524 m)
public static final Translation2d redAllianceHub  = new Translation2d(-HEX_OFFSET_METERS, 0.0);
public static final Translation2d blueAllianceHub = new Translation2d( HEX_OFFSET_METERS, 0.0);
```

A `Translation2d` is an (x, y) point in meters. These are used to compute the angle and distance from the robot to the hub. **These coordinates are probably wrong** for the coordinate system the robot actually uses; see [Section 12](#12-known-issues-and-gotchas).

### 7.6 `generated/TunerConstants.java`: the swerve configuration

This file was **generated by Phoenix Tuner X's Swerve Project Generator** from the settings saved in `tuner-project.json`. It describes the physical drivetrain:

| Constant | Value | Meaning |
|---|---|---|
| `steerGains` | kP=100, kD=0.5, kS=0.1, kV=2.33 | PID and feedforward gains for turning each wheel |
| `driveGains` | kP=0.1, kV=0.124 | PID and feedforward gains for wheel speed |
| `kCANBus` | `"Ducky"` | The CANivore bus name |
| `kSpeedAt12Volts` | 11.52 m/s | Theoretical top speed |
| `kDriveGearRatio` | 5.357 | Motor turns per wheel turn |
| `kSteerGearRatio` | 18.75 | Steer motor turns per module rotation |
| `kCoupleRatio` | 3.125 | How much turning a module also turns its wheel (a mechanical quirk of swerve) |
| `kWheelRadius` | 4 inches | Wheel radius (see Section 12: likely should be 2) |
| `kSlipCurrent` | 120 A | Current at which wheels start to slip |
| Module X/Y positions | ±11.099 in, ±10.327 in | Where each wheel is relative to the robot's center |
| Encoder offsets | per module | The CANcoder reading when that wheel points straight forward |

The gear ratios (5.357 drive, 18.75 steer, 3.125 couple) match SDS MK4n modules in the L3 gearing; confirm with the build team.

At the bottom, `TunerSwerveDrivetrain` extends Phoenix's `SwerveDrivetrain<TalonFX, TalonFX, CANcoder>`, telling it which device classes to use. `createDrivetrain()` builds our `CommandSwerveDrivetrain` from all these constants.

**Rule: regenerate this file with Tuner X rather than editing it by hand.** If you must change a value (for example, after tuning gains), also update it in Tuner X so the next regeneration doesn't undo your change.

### 7.7 `subsystems/CommandSwerveDrivetrain.java`: the drivetrain subsystem

This class also came from the Tuner X generator, and we added a few methods. It:

- **extends** `TunerSwerveDrivetrain`, so it inherits everything Phoenix's swerve code does: running the modules, odometry, and pose estimation.
- **implements** `Subsystem`, so the command scheduler can use it.

Phoenix's swerve code runs its own fast **odometry thread** (250 Hz on CAN FD), separate from our 50 Hz main loop. It continually reads wheel positions and the gyro, and updates the robot's estimated position. You read the result with `getState()`:

```java
getState().Pose        // Pose2d: x, y (meters) and rotation
getState().Speeds      // ChassisSpeeds: how fast it's moving
getState().ModuleStates
```

Key methods:

| Method | What it does |
|---|---|
| `applyRequest(Supplier<SwerveRequest>)` (line 197) | Returns a command that applies a swerve request every loop. This is how every drive command works. |
| `sysIdQuasistatic(...)`, `sysIdDynamic(...)` | Commands for SysId characterization (Section 10.7) |
| `periodic()` (line 224) | Sets "operator perspective" from the alliance color, so field-centric "forward" points away from **your** driver station whether you're red or blue. Also prints hub-aim debug text (lines 242–246). |
| `getHubAngle()` (line 263) | Angle of the vector from the hub to the robot |
| `getHubAngleError()` (line 267) | Difference between that angle and the robot's current heading. Meant for auto-aim. |
| `getHubDistance()` (line 270) | Straight-line distance from the robot to the red hub, in meters. Used by the shooter. |
| `addVisionMeasurement(...)` (lines 281, 299) | Lets vision correct the pose estimate. Converts the timestamp from the roboRIO's clock (FPGA time) to Phoenix's clock. |
| `samplePoseAt(...)` | Look up where the robot was at a past moment |

The three SysId routines (translation, steer, rotation) are defined as fields; `m_sysIdRoutineToApply` picks which one the buttons run. It's set to translation.

### 7.8 `Telemetry.java`: sending data to dashboards

`Telemetry` publishes drivetrain data so you can watch it live and review it after a match.

- **NetworkTables** is the network "key-value store" shared between the robot and dashboards (AdvantageScope, Elastic, Shuffleboard, Glass). `Telemetry` publishes the pose, speeds, and module states under the `DriveState` table, and the pose in `Field2d` format under `Pose`.
- **SignalLogger** is Phoenix's logger. It writes `.hoot` log files on the roboRIO. `SignalLogger.start()` is called in the constructor, so logging is always on. Open `.hoot` files with Phoenix Tuner X or AdvantageScope.
- **Mechanism2d** draws each swerve module as a little arrow on SmartDashboard ("Module 0" through "Module 3"), showing direction and speed.

`telemeterize(SwerveDriveState)` is called by the drivetrain's odometry thread, not the main loop.

### 7.9 `subsystems/Intake/IntakeSubsystem.java`

Owns four motors:

| Field | CAN ID | Job |
|---|---|---|
| `intakeMotor` | 31 | Rollers that grab balls |
| `feederMotor` | 60 | Moves balls toward the shooter |
| `extensionMotor` | 0 | Moves the intake arm out and in |
| `extensionMotorFollower` | 21 | Second arm motor; mirrors the leader |

The constructor tells the follower to copy the leader, spinning the opposite way:

```java
extensionMotorFollower.setControl(new Follower(IntakeConstants.EXTENSION_MOTOR_ID, MotorAlignmentValue.Opposed));
```

`Opposed` is needed because the two motors face each other: for the arm to move one way, they must spin in opposite directions.

All methods use **`DutyCycleOut`**: "apply this fraction of battery voltage." `1.0` = full forward, `-1.0` = full reverse, `0` = stop. There is no sensor feedback.

| Method | Action |
|---|---|
| `setIntakeSpeed(s)` / `stopIntake()` | Run or stop the rollers |
| `setFeederSpeed(s)` | Run the feeder |
| `setExtensionSpeed(s)` | Run the arm at any speed |
| `extendOut()` / `extendIn()` | Arm at +40% / −40% |
| `extendStop()` | Stop both arm motors |

The arm has **no position control**: it moves only while you hold a button, and nothing stops it at the end of its travel except the driver letting go (or a hard stop on the robot).

### 7.10 `subsystems/Shooter/ShooterSubsystem.java`

Owns three motors:

| Field | CAN ID | Job |
|---|---|---|
| `flywheelMotor` | 62 | Main flywheel (leader) |
| `flywheelFollowerMotor` | 61 | Second flywheel; follows the leader, opposed |
| `elevatorMotor` | 32 | Lifts balls into the flywheels |

It also holds:
- `drive`: a reference to the drivetrain, to get the hub distance.
- `tables`: an `InterpTables` (distance → speed lookup).
- `tuningVel`, `testVel`: public variables used during tuning.

**Configuration in the constructor:**

1. Current limits (60 A supply and stator) are applied to both flywheel motors. This protects the motors and helps prevent brownouts (battery voltage dropping so low the roboRIO resets).
2. A velocity-control config (`Slot0`) is applied to the leader:
   - `kS = 0.05`: static feedforward, the push needed to overcome friction.
   - `kV = 2.0`: velocity feedforward, output per unit of target speed.
   - `kP = kI = kD = 0`: no feedback correction yet.

**Methods:**

| Method | What it does |
|---|---|
| `setShooterSpeed(speed)` | Sends a `VelocityDutyCycle` request: "spin at `speed` rotations per second" using the gains above |
| `setElevatorSpeed(speed)` | Duty-cycle control of the elevator |
| `stopShooter()` | Flywheel to 0% duty cycle |
| `getOptimalFlywheelSpeed(distance)` | Looks up the speed for a distance in the interpolation table |
| `shootCommand(distance)` | A command that spins the flywheel at the table speed for that distance |
| `printTableEntry()` | Prints a ready-to-paste `flywheelSpeed.put(distance, velocity);` line (tuning helper) |
| `logTuning()` | Prints actual vs target velocity (tuning helper) |

**What `setShooterSpeed(0.4375)` actually does today:** because `kP` is 0, the motor output is pure feedforward: `kS + kV × target = 0.05 + 2.0 × 0.4375 = 0.925`, about 92.5% power. So `0.4375` is not really a speed; with these gains it's effectively a power setting. A Kraken's free speed is roughly 100 rotations per second, so a physically meaningful `kV` for `VelocityDutyCycle` would be about 0.01, not 2.0. Section 10.4 explains how this should be tuned.

### 7.11 `subsystems/Vision/VisionSubsystem.java`

This subsystem's job is to **correct the robot's position estimate using the Limelight camera**.

Background: odometry (counting wheel rotations) drifts over time because wheels slip. The Limelight sees **AprilTags** (square barcode-like markers at known positions on the field) and can compute where the robot is. Combining the two gives an accurate, smooth position.

What `periodic()` does (only when `enable` is true):

1. Measures how far away the target tag is, and computes a "confidence" from it: `1 - ((distance - 1) / 6)`.
2. Gets the latest Limelight results. If they're valid:
3. Gets the robot pose in **blue-origin field coordinates** (`getBotPose2d_wpiBlue`).
4. **Sanity check 1**: is that pose inside the field rectangle (0–16.54 m by 0–8.02 m)? If not, count a "Field Error" and ignore it.
5. **Sanity check 2**: accept the measurement only if it's within 0.5 m of where odometry thinks we are, **or** `trust` is on, **or** the camera sees more than one tag. Otherwise count a "Limelight Error."
6. Calls `drivetrain.addVisionMeasurement(pose, timestamp, stdDevs)`. The timestamp is "now minus camera latency," so the pose estimator knows *when* the picture was taken.

Public switches: `useLimelight(boolean)`, `trustLL(boolean)`, `setAlliance(Alliance)`.

> **Important:** nothing ever calls `useLimelight(true)`, so `enable` stays `false` and **vision is currently off**. The robot runs on wheel odometry alone.

### 7.12 `subsystems/Vision/LimelightHelpers.java`

A helper file published by Limelight (the camera company). It reads the values the Limelight publishes to NetworkTables and turns them into Java objects like `Pose2d`. **Don't edit it**; replace it with a newer version from Limelight if needed. You only need to know a few methods:

- `getBotPose2d_wpiBlue("limelight")`: the robot's pose according to the camera
- `getLatestResults("limelight")`: everything the camera sees (parsed from JSON)
- `getTV("limelight")`: is any target visible?
- `getTX` / `getTY`: horizontal / vertical angle to the target

`"limelight"` is the camera's network name. If we ever add a second camera, each will have its own name.

### 7.13 `Util/InterpTables.java`

```java
public InterpolatingTreeMap<Double, Double> flywheelSpeed = ...;
flywheelSpeed.put(1.0, 10.0);    // 1 m → 10 RPS
flywheelSpeed.put(2.0, 20.0);    // 2 m → 20 RPS
flywheelSpeed.put(10.0, 100.0);  // 10 m → 100 RPS
```

An **interpolating tree map** is a lookup table that fills in the gaps. Ask for 1.5 m and it returns 15 RPS, halfway between the two nearest entries. Ask for something outside the range and it returns the nearest end value.

These are **placeholder** numbers ("Example data points, replace with actual values"). Real values come from the tuning process in Section 11.

### 7.14 `Util/RectanglePoseArea.java`

A small helper: a rectangle defined by two corners, with `isPoseWithinArea(Pose2d)` to check whether a pose is inside. Vision uses it as the "is this on the field?" check.

### 7.15 Non-code files

- `tuner-project.json`: the saved Tuner X swerve project. Re-open it in Tuner X to regenerate `TunerConstants.java`.
- `Todo.md` and `todo.md`: two to-do lists. The meaningful one, `src/main/java/frc/robot/Todo.md`, says: "Make auto face work" (drivetrain) and "Auto speeds, use PIDs for shooter motor" (shooter).
- `1000002524.jpeg`: a photo of a belt and pulley on the robot, probably for a mechanical discussion.
- `OIP.webp`: an image unrelated to the robot. It can be removed.

---

## 8. What Happens Every 20 Milliseconds

```
                 ┌─────────────────────────────────────────────┐
   Driver ──USB──► Driver Station laptop ──Wi-Fi──► roboRIO    │
                 └─────────────────────────────────────────────┘

MAIN LOOP (50 Hz), started by TimedRobot
│
├─ Robot.robotPeriodic()
│   ├─ HootAutoReplay.update()
│   └─ CommandScheduler.run()
│        ├─ subsystem.periodic() for each subsystem
│        │    ├─ CommandSwerveDrivetrain: set alliance perspective; print debug lines
│        │    ├─ VisionSubsystem: (disabled) read Limelight → addVisionMeasurement
│        │    ├─ ShooterSubsystem: nothing (tuning code commented out)
│        │    └─ IntakeSubsystem: (no periodic)
│        ├─ poll buttons → start/cancel commands
│        └─ execute running commands
│             ├─ default drive cmd: read sticks → FieldCentric request → drivetrain.setControl
│             └─ button cmds: e.g. intake.setIntakeSpeed(1.0)
│
└─ (mode-specific methods: autonomousPeriodic, teleopPeriodic... all empty)

ODOMETRY THREAD (~250 Hz), run by Phoenix in the background
│
├─ read all wheel positions + Pigeon heading (CAN FD on "Ducky")
├─ update the pose estimator (a Kalman filter)
├─ blend in any vision measurements
├─ run the latest SwerveRequest → compute per-module targets → send to motors
└─ call Telemetry.telemeterize(state) → NetworkTables + .hoot log
```

The motor controllers themselves run their own control loops (PID for velocity or position) at about 1 kHz **inside the motor controller**. The roboRIO only sends a target ("spin at X") and the Talon FX does the rest.

---

## 9. Driver Controls

One Xbox controller on Driver Station port 0.

| Input | Action | Defined at |
|---|---|---|
| **Left stick** | Drive (field-centric) | `RobotContainer.java:70` |
| **Right stick X** | Turn | `RobotContainer.java:70` |
| **Right trigger** (hold) | Spin flywheel (`setShooterSpeed(0.4375)`, about 92.5% power) | `:94` |
| **Right bumper** (hold) | **Full shot sequence:** spin flywheel → wait 1 s → keep flywheel on, run elevator at −70% and feeder at 80%. Release to stop all three. | `:101` |
| **Left trigger** (hold) | Intake rollers at 100% | `:99` |
| **Y** (hold) | Elevator at −70% | `:97` |
| **A** (hold) | Feeder at 50% | `:120` |
| **X** (hold) | Extend intake arm out | `:126` |
| **B** (hold) | Retract intake arm **and** point wheels toward the left stick (two bindings; see Section 12) | `:122`, `:127` |
| **Back + Y** | SysId dynamic, forward | `:130` |
| **Back + X** | SysId dynamic, reverse | `:131` |
| **Start + Y** | SysId quasistatic, forward | `:132` |
| **Start + X** | SysId quasistatic, reverse | `:133` |
| (Robot disabled) | Drivetrain idles | `:92` |

The left bumper, D-pad, and stick clicks are free. A typical scoring flow: hold **left trigger** to intake, then hold **right bumper** to shoot.

---

## 10. Core Concepts in Depth

### 10.1 Swerve drive

Each of the four **modules** has two motors:
- a **drive motor** that spins the wheel, and
- a **steer motor** that rotates the whole wheel assembly to point it.

A **CANcoder** on each module measures the steer angle absolutely, so the robot knows wheel directions the instant it powers on. The **encoder offsets** in `TunerConstants` are the raw readings when each wheel points straight ahead.

Given a desired robot motion (forward speed, sideways speed, rotation speed), **inverse kinematics** computes the speed and angle each wheel needs. Phoenix does this for us. We just hand it a `SwerveRequest`.

**Field-centric vs robot-centric:**
- *Robot-centric*: "forward" means the way the robot's front faces.
- *Field-centric*: "forward" means away from your driver station, regardless of robot heading. It uses the gyro. Drivers almost always prefer this.

### 10.2 Coordinate system and poses

WPILib uses a standard field coordinate system:
- Origin (0, 0) is the **corner of the field on the blue alliance side** (the "blue origin" convention).
- **+X** points from the blue wall toward the red wall (about 16.5 m long).
- **+Y** points to the left when standing at the blue wall (about 8 m wide).
- Angles are counterclockwise-positive, and 0° faces +X.

Key geometry classes:
- `Translation2d`: a point or vector (x, y).
- `Rotation2d`: an angle.
- `Pose2d`: a position plus a heading (`Translation2d` + `Rotation2d`).

Useful operations: `a.minus(b)` (vector from b to a), `.getAngle()` (direction of a vector), `.getDistance(other)`.

### 10.3 Odometry and pose estimation

**Odometry** tracks position by integrating wheel movement and gyro heading. It's smooth and fast but drifts.

**Vision** gives an absolute position but is noisy and sometimes wrong.

A **pose estimator** (a Kalman filter, inside Phoenix's swerve code) blends both. Each vision measurement comes with **standard deviations** `[x, y, θ]` that say how much to trust it:
- **Small** standard deviation = "trust this a lot."
- **Large** standard deviation = "barely trust this."

The **timestamp** matters: the filter rewinds to the moment the photo was taken, applies the correction, and replays odometry forward.

### 10.4 Motor control: open loop vs closed loop

**Open loop** (`DutyCycleOut`, `VoltageOut`): "Apply this much power." Simple, but the result changes with battery voltage, friction, and load. Our intake, feeder, elevator, and extension use this.

**Closed loop** (`VelocityDutyCycle`, `VelocityVoltage`, `PositionVoltage`, `MotionMagic`...): "Reach this target; measure and correct." The motor controller uses its built-in encoder to compare actual vs target and adjusts many times a second.

The motor controller computes output from **feedforward** plus **feedback**:

```
output = kS·sign(target)  +  kV·target  +  kA·accel     ← feedforward (a prediction)
       + kP·error  +  kI·∫error  +  kD·d(error)/dt        ← feedback (PID: a correction)
```

- **kS**: the minimum push to overcome friction.
- **kV**: how much output per unit of speed. If tuned correctly, feedforward alone gets you close to the target speed.
- **kP**: push harder the further you are from the target.
- **kI**: push harder the longer you've been off target (use sparingly).
- **kD**: damp oscillation.

**How to tune a flywheel (the standard approach):**
1. Set kP, kI, kD to 0.
2. Increase **kS** until the wheel just barely starts to turn.
3. Set **kV** ≈ (1 − kS) / (free speed in RPS). For a `VelocityDutyCycle` request, output is a fraction of full power, so for a Kraken (about 100 RPS free speed) that's roughly 0.01. Then command several speeds and adjust kV until the measured speed matches the target.
4. Add a small **kP** so the wheel recovers quickly after a ball takes energy out of it.
5. Plot target vs actual in Tuner X while you tune.

Once tuned, `setShooterSpeed(60)` really means 60 rotations per second, and the interpolation table can use real RPS values.

> **Gains are units-dependent.** Gains for `VelocityDutyCycle` (output in fraction of full power) are different from gains for `VelocityVoltage` (output in volts, about 12× larger). If you switch request type, re-tune.

### 10.5 Leader / follower motors

When two motors drive the same mechanism, configure one as a **follower** of the other with `new Follower(leaderId, MotorAlignmentValue.Aligned or .Opposed)`. Then you only command the leader. The flywheels (62 → 61) and extension (0 → 21) use this.

**Caution:** sending any other control request to a follower (such as `DutyCycleOut(0)`) **replaces** the follow instruction. It stops following until you send `Follower` again.

### 10.6 Phoenix 6 configuration objects

Phoenix devices are configured by building a `TalonFXConfiguration` and calling `motor.getConfigurator().apply(config)`.

**Gotcha:** applying a *whole* `TalonFXConfiguration` sets **every** setting on the device. Anything you didn't set goes back to factory default. So applying one config and then a second full config wipes out the first. Either put everything in one config object, or apply only the sub-part you want, such as `getConfigurator().apply(config.Slot0)` or `apply(config.CurrentLimits)`.

### 10.7 SysId (system identification)

SysId is a WPILib tool that runs a mechanism through standard tests and measures its response, then calculates good feedforward and PID gains for you.

- **Quasistatic** test: slowly ramp the voltage up. This measures kS and kV.
- **Dynamic** test: apply a sudden step voltage. This measures kA.

Run all four tests (quasistatic and dynamic, each forward and reverse) once each in a single log, then load the `.hoot` log into the SysId tool. The drivetrain's tests are on Back/Start + X/Y. **Give the robot lots of open space**; it will drive on its own.

### 10.8 Interpolation tables for shooting

The farther the robot is from the hub, the faster the flywheel must spin. Instead of deriving physics equations, teams **measure**: stand at several distances, find the speed that scores, and record it. The `InterpolatingTreeMap` estimates speeds between measured points. This is the standard "shooting from anywhere" approach in FRC.

---

## 11. The Tuning Workflows Built into the Code

The latest commits set up step-by-step tuning procedures, written mostly as comments and `System.out.println` instructions. Here's the intended order.

### Step 1: Hub aiming (drivetrain)

`CommandSwerveDrivetrain.periodic()` prints `getHubAngleError()` every loop with instructions:

1. Point the robot at the hub. The printed number should get smaller as you get closer to facing it.
2. If it doesn't, switch `getHubAngle()` (and `getHubDistance()`) to use `blueAllianceHub`.
3. Once working, uncomment `aimbotCommand()` in `RobotContainer` and its right-trigger binding to enable auto-aim. (The right trigger is now used for the flywheel, so pick another button.)
4. Delete the print lines.

> The printed instructions reference old line numbers that no longer match the files. Search for the code instead of trusting the numbers.

Also note that `RobotCentricFacingAngle` needs a **target direction** (`.withTargetDirection(...)`) and its **heading PID** configured (`aimbot.HeadingController.setPID(...)`) to aim. The commented-out version sets neither, so it would hold 0°. A working version would look roughly like:

```java
private final SwerveRequest.FieldCentricFacingAngle aimbot = new SwerveRequest.FieldCentricFacingAngle()
        .withDeadband(MaxSpeed * 0.1)
        .withDriveRequestType(DriveRequestType.OpenLoopVoltage);
// in the constructor or configureBindings():
aimbot.HeadingController.setPID(5.0, 0, 0);          // tune these
aimbot.HeadingController.enableContinuousInput(-Math.PI, Math.PI);

private Command aimbotCommand() {
    return drivetrain.applyRequest(() -> aimbot
            .withVelocityX(-joystick.getLeftY() * MaxSpeed)
            .withVelocityY(-joystick.getLeftX() * MaxSpeed)
            .withTargetDirection(/* angle from robot to hub, recomputed every loop */));
}
```

### Step 2: Flywheel velocity tuning (shooter)

Per the comments in `ShooterSubsystem`:

1. Uncomment `logTuning()` and the `flywheelMotor.setControl(new VelocityDutyCycle(tuningVel))` line in `periodic()`.
2. Tune kS, then kV, then kP as in Section 10.4, watching the printed actual vs target velocity.
3. Test several `tuningVel` values to make sure the flywheel tracks.

### Step 3: Building the interpolation table (shooter)

Uncomment the tuning bindings in `RobotContainer` (lines 145–167). Then:

1. Place the robot close to the hub.
2. Use **D-pad down/up** to change `testVel` by ±5 and hold **right trigger** to shoot at `testVel`. Adjust until shots score reliably.
3. Press **D-pad left** to print a `flywheelSpeed.put(distance, velocity);` line to the console.
4. Paste that line into the `InterpTables` constructor.
5. Repeat farther away, then at in-between distances. Use **D-pad right** to see what the table currently predicts, and correct any distances it gets wrong.
6. Delete the placeholder entries.
7. Enable the auto-shoot binding (the commented `shootCommand` block). Change `shootCommand` to take a `DoubleSupplier` first (Section 12, issue 7), or it will use the distance from startup forever.

**Prerequisite:** `getHubDistance()` must be correct, which means the robot's pose must be correct (vision on, hub coordinates right).

---

## 12. Known Issues and Gotchas

The robot works well enough to compete, but a careful read turns up the following. Fixing these is a great way to learn the code. **Test every fix on the robot before a match.**

| # | Issue | Where | Effect | Suggested fix |
|---|---|---|---|---|
| 1 | **B is bound twice**: point wheels *and* retract intake | `RobotContainer.java:122`, `:127` | Pressing B does both at once, and the point-wheels command takes the drivetrain away from the driver | Remove the `point` binding, or move it to a free button |
| 2 | **Y and X overlap with SysId**: Back+Y also triggers Y (elevator); Back+X also triggers X (intake extend) | `:97`, `:126`, `:130–133` | Running SysId also runs mechanisms | Move SysId to unused combos, or only bind them in test mode |
| 3 | **Commands without requirements**: A button feeder command and the right-bumper shot sequence don't declare their subsystems | `:101`, `:120` | Two buttons can command the same motor at once; nothing interrupts cleanly | Pass the subsystems as requirements, such as `Commands.run(..., shooter, intake)` |
| 4 | **Vision is never turned on**: `useLimelight(true)` is never called | `VisionSubsystem.java:22` | The robot runs on wheel odometry only; hub distance drifts | Call `vision.useLimelight(true)` in `RobotContainer` once vision is tested |
| 5 | **Hub coordinates likely wrong**: hubs at (±1.524, 0) assume the origin is at the field center, but our poses use the blue-corner origin. (−1.524, 0) is off the field. | `FieldConstants.java:11–12` | `getHubDistance()` and `getHubAngle()` are wrong | Use real hub-center coordinates from the official 2026 field drawings or the WPILib AprilTag field layout, and pick the hub by alliance color |
| 6 | **Hub angle may be backwards**: `robot.minus(hub)` points *from the hub to the robot* | `CommandSwerveDrivetrain.java:265` | Aiming would face 180° away, unless the shooter faces the back of the robot | Use `hub.minus(robot).getAngle()` if the shooter is on the front |
| 7 | **`shootCommand(double)` takes a value, not a supplier** | `ShooterSubsystem.java:72` | Distance is captured once when the binding is created and never updates | Change to `shootCommand(DoubleSupplier distance)` and call `distance.getAsDouble()` inside |
| 8 | **Second config apply wipes current limits on the leader flywheel** | `ShooterSubsystem.java:44–56` | The leader runs without the 60 A limits | Put Slot0 gains into the same `config` object, or apply `pidConfig.Slot0` only |
| 9 | **Flywheel gains aren't real velocity gains** (kV = 2.0, kP = 0) | `ShooterSubsystem.java:49–54` | `setShooterSpeed(0.4375)` really means about 92.5% power; the table's 10–100 values would saturate at 100% | Retune per Section 10.4; then replace `0.4375` with a real RPS |
| 10 | **`extendStop()` breaks the follower** by sending `DutyCycleOut(0)` to it | `IntakeSubsystem.java:50` | After the first stop, the follower stops following, so the second arm motor stops helping | Only command the leader; or re-send `Follower` after stopping |
| 11 | **Extension leader CAN ID is 0** ("Replace with actual CAN ID") | `Constants.java:11` | If no Talon has ID 0 on the roboRIO bus, the arm leader doesn't exist | Confirm the real ID in Tuner X |
| 12 | **Console spam**: 5 `println`s every 20 ms | `CommandSwerveDrivetrain.java:242–246` | Floods the console and can cause loop-overrun warnings | Delete, or publish to `SmartDashboard` instead |
| 13 | **Wheel radius is 4 inches**: SDS modules use 4-inch *diameter* wheels (2-inch radius) | `TunerConstants.java:85`, `tuner-project.json` | If wrong, odometry reports twice the real distance, and `kSpeedAt12Volts` (11.52 m/s) is double the real top speed, so the drive stick feels like it hits max at half travel | Measure the wheel; if diameter is 4 in, fix in Tuner X and regenerate |
| 14 | **Vision standard deviations**: "confidence" gets *bigger* when the tag is close, but a bigger std dev means *less* trust; θ std dev of 0.01 means "trust the camera's heading over the gyro" | `VisionSubsystem.java:41`, `:55` | Close, good readings are trusted less than far ones; heading can jump | Make std dev grow with distance (e.g. `0.1 * distance²`) and use a huge θ value (e.g. `9999999`) so the Pigeon controls heading |
| 15 | **Old LimelightHelpers version**; it parses JSON every loop and lacks the MegaTag2 API | `LimelightHelpers.java` | Slower and less accurate than current options | Update to the current LimelightHelpers and consider MegaTag2 (`getBotPoseEstimate_wpiBlue_MegaTag2`) |
| 16 | **Field size** in vision's sanity check is 16.54 × 8.02 m, an older field's size | `VisionSubsystem.java:28` | Slightly wrong bounds | Use the 2026 field dimensions |
| 17 | **Autonomous** only drives forward for 5 seconds; there's no auto chooser | `RobotContainer.java:174` | No scoring in auto | Add a `SendableChooser<Command>` and real autos (consider PathPlanner or Choreo) |
| 18 | **Unused code**: `brake` and `aimbot` requests, `alliance` field, `stopShooter()`, two to-do files, `OIP.webp` | various | Clutter | Remove or use |

Code style notes (not bugs):
- Indentation is inconsistent (some files use 8 spaces, some 4). Use VS Code's "Format Document" (Shift+Alt+F) on files you touch.
- `Boolean` (the wrapper class) is used where `boolean` (the primitive) is better.
- Magic numbers (speeds like `0.4375`, `-0.7`, `0.8`) belong in `Constants`.
- Large commented-out blocks make code hard to read. Git remembers old code; it's safe to delete.

---

## 13. How to Add or Change Things

### Changing a motor speed

Find the binding in `RobotContainer.configureBindings()` and change the number. Better: add a named constant in `Constants.java` and reference it.

### Adding a button binding

```java
joystick.leftBumper().whileTrue(
    intake.run(() -> intake.setIntakeSpeed(-1.0))   // run() automatically requires intake
          .finallyDo(intake::stopIntake));
```

Check Section 9 first so you don't reuse a button.

### Adding a new motor to an existing subsystem

1. Add its CAN ID to `Constants.java`.
2. Add a `TalonFX` field to the subsystem and create it in the constructor.
3. Configure it (inversion, neutral mode, current limits) with one `TalonFXConfiguration`.
4. Add a method like `setXSpeed(double)`.
5. Bind it in `RobotContainer`.

### Adding a new subsystem

Template:

```java
package frc.robot.subsystems.Climber;

import com.ctre.phoenix6.configs.TalonFXConfiguration;
import com.ctre.phoenix6.controls.DutyCycleOut;
import com.ctre.phoenix6.hardware.TalonFX;
import com.ctre.phoenix6.signals.NeutralModeValue;
import edu.wpi.first.wpilibj2.command.Command;
import edu.wpi.first.wpilibj2.command.SubsystemBase;
import frc.robot.Constants.ClimberConstants;

public class ClimberSubsystem extends SubsystemBase {
    private final TalonFX motor = new TalonFX(ClimberConstants.MOTOR_ID);
    private final DutyCycleOut dutyRequest = new DutyCycleOut(0);  // reuse request objects

    public ClimberSubsystem() {
        TalonFXConfiguration config = new TalonFXConfiguration();
        config.MotorOutput.NeutralMode = NeutralModeValue.Brake;
        config.CurrentLimits.StatorCurrentLimit = 60;
        config.CurrentLimits.StatorCurrentLimitEnable = true;
        motor.getConfigurator().apply(config);   // apply ONE complete config
    }

    public void setSpeed(double speed) {
        motor.setControl(dutyRequest.withOutput(speed));
    }

    /** A command that runs the climber while active and stops it when done. */
    public Command runAt(double speed) {
        return run(() -> setSpeed(speed)).finallyDo(() -> setSpeed(0));
    }

    @Override
    public void periodic() {
        // e.g. SmartDashboard.putNumber("Climber Position", motor.getPosition().getValueAsDouble());
    }
}
```

Then in `RobotContainer`:

```java
private final ClimberSubsystem climber = new ClimberSubsystem();
...
joystick.povUp().whileTrue(climber.runAt(0.5));
```

Note the pattern: the **subsystem provides command factories** (`runAt`) that already include requirements and cleanup, so `RobotContainer` stays short. This is the WPILib-recommended style and would be good to move the existing intake and shooter code toward.

> **Tip:** our existing code creates a `new DutyCycleOut(...)` every call. It works, but reusing one request object (as above) avoids creating garbage 50 times a second.

### Displaying a value on the dashboard

```java
SmartDashboard.putNumber("Hub Distance", drivetrain.getHubDistance());
```

Put it in a subsystem's `periodic()`. View it in Elastic, Shuffleboard, Glass, or AdvantageScope (connect to the robot or the simulator).

### Reading a motor's sensor

```java
double rps = flywheelMotor.getVelocity().getValueAsDouble();   // rotations per second
double rotations = motor.getPosition().getValueAsDouble();      // rotations since boot/zero
```

### Before you deploy

1. **Build** locally; fix all errors.
2. **Simulate** if your change involves controls or commands.
3. Put the robot **on blocks** (wheels off the ground) the first time you test drive changes.
4. Keep a hand near the Driver Station **disable** button (Enter = disable, Space = emergency stop).

---

## 14. Team Workflow with Git

- `main` is the code that goes on the robot at competition. Keep it working.
- Create a **branch** for each change: `git checkout -b intake-position-control`.
- **Commit** small, focused changes with clear messages ("Fix B button double binding", not "stuff").
- **Pull** before you start working: `git pull`.
- Open a **pull request** so someone else can review before merging into `main`.
- Never commit build output (`build/`, `bin/`); `.gitignore` already handles this.
- At competition, commit what's on the robot at the end of each day so you can always get back to a known-good version.

---

## 15. Glossary

| Term | Meaning |
|---|---|
| **AprilTag** | A square black-and-white marker at a known position on the field, used by cameras for localization |
| **Brownout** | Battery voltage drops so low that the roboRIO disables motors to protect itself |
| **CAN / CAN FD** | The network connecting motor controllers and sensors. CAN FD is a faster version (needs a CANivore) |
| **CANcoder** | CTRE absolute magnetic encoder |
| **CANivore** | CTRE USB device adding a CAN FD bus; ours is named "Ducky" |
| **Command** | An action with a lifecycle (initialize/execute/isFinished/end) |
| **Deadband** | Ignore inputs smaller than a threshold, so stick drift doesn't move the robot |
| **Default command** | Runs on a subsystem when nothing else needs it |
| **Duty cycle** | Fraction of battery voltage applied to a motor, −1.0 to 1.0 |
| **Feedforward** | Predicted output for a target (kS, kV, kA) |
| **Field-centric** | Driving relative to the field, not the robot's front |
| **Follower** | A motor that mirrors a leader motor |
| **FPGA timestamp** | The roboRIO's high-precision clock |
| **Hoot log** | Phoenix 6 log file (`.hoot`) |
| **Interpolation** | Estimating values between known data points |
| **Kalman filter** | Algorithm that blends noisy measurements into a best estimate |
| **Kraken X60** | Brushless motor with built-in Talon FX controller |
| **Limelight** | Smart camera for vision processing |
| **NetworkTables** | Key-value data shared between robot and dashboards |
| **Odometry** | Tracking position from wheel motion and gyro heading |
| **Operator perspective** | Which way is "forward" for field-centric driving, set by alliance color |
| **Pigeon 2** | CTRE gyro/IMU |
| **PID** | Feedback controller: proportional, integral, derivative |
| **Pose / Pose2d** | Position (x, y) and heading on the field |
| **Requirement** | A subsystem a command reserves exclusively |
| **roboRIO** | The robot's main computer |
| **RPS** | Rotations per second (Phoenix's unit for velocity) |
| **Scheduler** | Runs commands and subsystem periodics each loop |
| **Slot0** | The first set of PID/feedforward gains stored on a Talon FX |
| **Std dev (standard deviation)** | How uncertain a measurement is; larger = trust less |
| **Subsystem** | A class owning a group of hardware |
| **Swerve** | Drivetrain where each wheel can steer independently |
| **SwerveRequest** | Phoenix object describing how the drivetrain should move |
| **SysId** | WPILib tool for measuring a mechanism and calculating gains |
| **Talon FX** | CTRE motor controller (inside Kraken motors) |
| **Telemetry** | Data sent from the robot for monitoring |
| **Trigger** | A boolean condition (often a button) that starts/stops commands |
| **Tuner X** | CTRE's configuration and diagnostics app |

---

## 16. Where to Learn More

- **WPILib documentation** (docs.wpilib.org): start with "Zero to Robot," then "Command-Based Programming." This is the single most useful resource.
- **CTRE Phoenix 6 documentation** (v6.docs.ctr-electronics.com): Talon FX control requests, configuration, the swerve API, and Tuner X.
- **Limelight documentation** (docs.limelightvision.io): AprilTag localization and MegaTag2.
- **AdvantageScope**: the best tool for viewing logs and live data, including `.hoot` files. Bundled with the WPILib installer.
- **Chief Delphi** (chiefdelphi.com): the FRC forum. Search before asking; almost every question has been answered.
- **Other teams' code on GitHub**: search for "frc 2026" to see how others structured similar mechanisms.

Welcome to the team. Start by building the project and running it in simulation, then pick an item from Section 12 to fix with a mentor or experienced teammate.
