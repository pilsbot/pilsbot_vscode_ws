# Pilsbot

Pilsbot is a hobby sidewalk robot on a hoverboard drivetrain with a passively steered front axle. This glossary covers the whole workspace, including the robot, its software lines, and its recorded data.

## Vehicle

**Front axle**:
The steerable axle that carries the two driven hoverboard wheels and pivots relative to the chassis.
_Avoid_: steering axle (when meaning the whole axle), drive axle

**Rear axle**:
The rigid, unpowered axle fixed to the chassis.

**Rear axle centre**:
The midpoint of the rear axle, which is the robot's reference point for pose, odometry, and planning.
_Avoid_: base (unqualified), robot origin

**Wheelbase**:
The distance from the front axle's pivot to the rear axle centre.

**Steering angle**:
The angle between the front axle and the chassis, measured at the pivot.
_Avoid_: steering position, pot value (for the calibrated angle)

**Steering rate**:
How fast the steering angle changes.
_Avoid_: steering angle velocity (ambiguous, see steering authority)

**Steering authority**:
How strongly the controller actively turns the front axle towards the commanded steering angle; zero means passive steering only. The gamepad mappings and Ackermann commands carry it in the field `steering_angle_velocity`.
_Avoid_: steering angle velocity (ambiguous, see steering rate)

**Passive steering**:
Turning the front axle by driving its two wheels at different speeds, since no motor acts on the pivot.

**Acker-diff steering**:
Pilsbot's drive scheme, which accepts Ackermann commands (speed and steering angle) and realises them through passive steering.
_Avoid_: diff drive, Ackermann drive (alone)

**Endstop**:
A switch marking the mechanical limit of the steering angle on either side.

**Hoverboard**:
The repurposed hoverboard controller board and its two hub-motor wheels, which together drive the front axle.

**Head MCU**:
The microcontroller on the front axle that reads the steering potentiometer and the endstops, and presses the hoverboard's power button.

**Power toggle**:
One simulated press of the hoverboard's power button, which switches the hoverboard on if it is off and off if it is on; nobody can tell which beforehand.
_Avoid_: power on, power off, switching on (for the press itself)

**Hardware activator**:
The node that brings the Pilsbot hardware and its controllers into operation whenever they are not, at startup and after every drop-out.
_Avoid_: watchdog, supervisor

**Enable button**:
The gamepad button that must be held for teleop to drive the robot; releasing it stops the robot (dead-man switch).
_Avoid_: deadman, safety button

**Turbo button**:
The gamepad button that drives with the faster turbo scaling while held, with or without the enable button; releasing it stops the robot like the enable button.
_Avoid_: snail button

**Robot profile**:
The single description of one physical Pilsbot: geometry, steering calibration, the ports of its devices, and its gamepad mapping. The GNSS receiver is not in it yet (ADR 0009).
_Avoid_: config, robot yaml

**GNSS receiver**:
The u-blox M8 USB receiver on the robot, which gives a metre-level position fix about once a second, without RTK.
_Avoid_: GPS (for the device), u-blox (alone)

**IMU**:
The BNO085 inertial sensor on the Nano's I²C bus near the rear axle; its yaw rate is what localisation uses.
_Avoid_: gyro (for the device), compass

**Game rotation vector**:
The IMU's orientation computed from gyroscope and accelerometer only, without the magnetometer, so its yaw is relative to where the IMU started and never jumps near the motors.
_Avoid_: rotation vector (the magnetometer-referenced one), absolute orientation, compass heading

**StVO lighting**:
Headlight, turn signal, brake, and hazard behaviour that follows German road traffic rules (StVO).
_Avoid_: indicators (for the whole set), LEDs

## Perception

**OAK**:
The OAK-D Lite camera, which provides colour, stereo depth, and on-camera neural inference.
_Avoid_: depthai (for the device), Luxonis camera

**CSI camera**:
The robot's second camera, on the Nano's CSI port, whose images are published as `front_camera`.
_Avoid_: raspicam, jetson camera (for the device), front camera (for the device)

**Point cloud pipeline**:
The chain that turns the OAK's images into the robot's point cloud, either from the OAK's own depth image (`depth`) or from its rectified mono pair matched on the host (`stereo`); both give the same output (ADR 0013).
_Avoid_: depth cloud (for either pipeline), Gazebo point cloud

**Frame test**:
The check that a point cloud, transformed into `base_footprint`, lies on the front face of a target at a known pose in front of the robot, neither rotated nor mirrored.
_Avoid_: calibration test, tf test

**Drivability map**:
A robot-local map that labels the ground ahead as drivable sidewalk, road, or not drivable.
_Avoid_: costmap (for the semantic layer), segmentation map

## Localisation

**Site**:
A place where the robot drives, identified by its site origin. Bremen Marktplatz is the default site and the site of every simulation world.
_Avoid_: location, area

**Site origin**:
The fixed latitude and longitude at which a site's `map` has its origin, chosen once per site so that map coordinates mean the same in every run (ADR 0014).
_Avoid_: datum (robot_localization's parameter for it), home, first fix (unless the origin is deliberately taken from it), GPS origin (rtabmap's own, see `rtabmap_map`)

**Localisation backend**:
The estimator that places the robot in `map` and alone connects `map` to `odom`: `rtabmap` (the visual map with GNSS positions as priors, the default) or `ekf` (a filter on odometry, the IMU's yaw rate and GNSS, without cameras).
_Avoid_: localiser, SLAM mode, localisation mode

**Heading initialiser**:
The step of the `ekf` backend that finds the robot's unknown start heading by fitting the odometry path onto the GNSS track after 20 m of driving; a start heading given at launch replaces it. The `rtabmap` backend has none and ignores a start heading.
_Avoid_: compass, heading calibration

**GNSS relay**:
The simulation-only node that turns Gazebo's error-free GNSS and IMU readings into the robot's own fix and IMU topics, with the errors and covariances of the GNSS receiver and the IMU.
_Avoid_: fake GPS, GPS noise node

**Replay**:
Running localisation on a recorded Kohlfahrt log instead of on the robot or in the simulation, with the current URDF's frames. A legacy log goes through the legacy-log converter first.
_Avoid_: playback (for the whole setup), re-run

## Software lines

**Humble line**:
The primary development line of all Pilsbot repositories, targeting ROS 2 Humble.

**Foxy line**:
The maintained legacy line targeting ROS 2 Foxy, which receives backports of substantial distro-independent improvements.
_Avoid_: old branch, foxy-devel

**Camera container**:
The Nano container with Jetson L4T libraries that owns both cameras: the OAK with its hardware-accelerated decoding, and the CSI camera.

**Stack container**:
The Nano container that runs everything else from Humble binary packages.

**Hardware mode**:
What sits behind the robot's `ros2_control` interfaces, chosen with the `hardware` argument of the URDF and the launch files: `real` (the Pilsbot driver on the robot's devices) or `gazebo` (Gazebo's `gz_ros2_control` plugin). It has no default in the URDF (ADR 0012).
_Avoid_: fake hardware, mock hardware, use_fake_hardware, sim mode

**Simulation**:
Pilsbot in Gazebo Fortress, started by `pilsbot_simulation`'s `sim.launch.py`, which runs the robot's own launch path and controller config in hardware mode `gazebo` (ADR 0012).
_Avoid_: fake hardware, Gazebo (for the whole setup)

**citysim**:
The package with the simulation's city worlds: streets, buildings, traffic lights, moving cars and walking people, ported from Gazebo Classic. It comes as the full city and the city block (ADR 0013).
_Avoid_: simple_city, city world (for the package)

**City block**:
The part of citysim around the robot's spawn point, cut out so that the simulation runs faster with all cameras; the world for perception and mapping.
_Avoid_: block world, cropped city

## Frames

**`map`**:
The georeferenced world frame of a site: x true east and y true north at the site origin, with the UTM zone 32N scale (distances 0.04 % short), the same under both localisation backends. It is not the UTM grid moved to the origin: EPSG:25832 coordinates also need the meridian-convergence rotation (ADR 0014).
_Avoid_: world, utm, local ENU

**`rtabmap_map`**:
rtabmap's own map frame under the `rtabmap` backend, east-north from the first GNSS fix stored in its database and a fixed offset from `map`.
_Avoid_: map (for this frame)

**`gps`**:
The GNSS antenna's frame, in which every fix is stamped.
_Avoid_: gnss_link, antenna

**`imu_link`**:
The IMU's frame near the rear axle, in which its readings are stamped.
_Avoid_: bno085, imu

**`odom`**:
The world-fixed odometry frame, whose origin is where the front axle stood when odometry was last reset.
_Avoid_: odom_raw

**`base_footprint`**:
The rear axle centre on the ground, which is the frame odometry tracks in `odom`.
_Avoid_: base_link (for the tracked frame)

**`base_link`**:
The rear axle centre at wheel-axle height, one wheel radius above `base_footprint`.

**Optical frame**:
A camera's frame with z forward, x right and y down (REP 103), the frame its images and point clouds are stamped with; each camera's link frame is x-forward instead.
_Avoid_: camera frame (unqualified)

## Data

**Kohlfahrt**:
A real outing with the robot, usually in public.
_Avoid_: test drive (for an outing)

**Kohl mode**:
The robot's configuration for a Kohlfahrt: the stack with gamepad teleop and recording, and the cameras at a reduced data rate (OAK at 480p and 10 fps on the Foxy line).

**Kohlfahrt log**:
A bag recorded during a Kohlfahrt, used as raw material for datasets.

**Legacy log**:
A Kohlfahrt log recorded before the robot reference point moved to the rear axle centre, which must go through the legacy-log converter before it is used with current frames.

**Legacy-log converter**:
The tool that turns a legacy log into a Kohlfahrt log with current frames and topics.
_Avoid_: bag migration, re-rooting (for the whole tool)
