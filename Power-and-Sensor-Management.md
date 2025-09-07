|![Annotated Diagram](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/diagram_sensors.svg)|
|:--:|
|*Figure 1: Annotated diagram of the vehicle. Individual components are discussed in the subsequent sections.*|

This section pertains to the electrical engineering aspects of our vehicle. Design choices such as computing platforms, power supplies, sensors and motor controllers are discussed. The majority of peripherals have been purchased as breakout boards, and a custom Raspberry-P "Hat" acts as a distribution box and motor controller. A general block diagram of the robot's electrical systems is provided below.

|![Drivetrain Diagram](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/diagram_wiring.svg)|
|:--:|
|*Figure 2: Diagram of the vehicle's electrical systems. Schematics regarding the custom Raspberry Pi Hat PCB and 5V converter for the servo are provided in the sections below.*|

## Computing Platform

The main controller for the robot is a Raspberry Pi 4B Single Board Computer (SBC). All processing is done on this platform, and no additional controllers have been used, except for an ATTINY45 that generates Pulse-Width Modulation (PWM) to control the speed on the driving motor. This ensures that the system remains simple and allows for a smaller vehicle, which implies better manoeuvrability. The Raspberry-Pi model 4B was specifically chosen as it has a good amount of processing capabilities for the computer-vision algorithms and does not excessively consume power like the newer model 5 (~2.5A@5V versus 5A@5V).

## Power Supply

The vehicle is powered by a 2Ah lithium-ion battery pack that feeds 7.4V nominal into a 3.4A fixed 5V buck regulator and a variable 2A buck-boost regulator set to approximately 9V. The 5V regulator supplies the Raspberry Pi, while the 9V regulator supplies the driving motor. As the steering servo requires 5V only, the 9V from the motor power supply is stepped down to 5V via a simple LM7805 linear regulator circuit (see Figure 3). Although the 5V could have been supplied from the main 5V regulator, this would have been undesirable as any electrical noise caused by the servomotor could permeate to the Raspberry Pi and cause instabilities. For supplying the sensors which work at 3.3V, the internal regulator on the Raspberry Pi is used.

|![Servo Regulator Schematic](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/schematic_servo_regulator.png)|
|:--:|
|*Figure 3: Schematic of the LM7805 5V regulator for the steering servo. Production files for this board can be found in the [`pcb/servo_regulator`](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/tree/main/pcb/servo_regulator) directory.*|

|![Servo Regulator Top View](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/pcb_servo_regulator_top_view.png)|
|:--:|
|*Figure 4: Rendering of the servo regulator custom PCB in KiCAD.*|

## Sensor and Motor Management

In addition to the camera for obstacle detection, as many sensors as possible have been installed on the robot to simplify the control algorithms and to avoid estimating data. For example, all four sides of the robot have optical Time-of-Flight (ToF) distance sensors, allowing the vehicle not only to determine it's rectilinear position, but also to measure clearances precisely for manoeuvres such as parallel parking. In addition, a gyroscope has been installed which can measure absolute rotation angles of the robot. The gyro sensor is also used in a proportional controller to keep the robot driving straight when required.

All sensors, except for the camera which is connected via USB, are interfaced via a common I²C bus. To prevent conflicts in between sensors which have the same addresses (the 4 ToF sensors), an I²C-controlled multiplexer is used for connecting the main bus to only one sensor at a time.

Also on this main I²C bus is an ATTINY45 which is configured as a slave. It generates PWM signals that are then used to drive the DC driving motor via an H-bridge at varying speeds in forwards or reverse. The steering servomotor is separate and is controlled directly by the Raspberry Pi through PWM.

In order to reduce the number of external components and keep the wiring relatively manageable, a custom Raspberry Pi "Hat" has been designed. It includes connectors for all of the individual peripherals and integrates the driving motor controller as well as the I²C multiplexer. The circuit board was designed in KiCAD and all relevant files can be found in the `pcb/main` directory. See Figure 5 at the end of this page for the main board's schematic, and the green inset in Figure 2 for the main board's block diagram.

### I²C Peripheral Mapping

**Note:** All I²C peripherals are on I²C channel 1 (GPIO2/SDA & GPIO3/SCL).

| Peripheral | Description | I²C Address | Related Drivers |
| ---------- | ----------- | ----------- | --------------- |
| ESC        | Electronic speed controller for main motor. It is just an ATTNY25/45 programmed with the firmware contained in the `software/esc/esc.ino` C++ file. GPIO23 is also used by the driver to put this peripheral to sleep. | `0x08` | `software/esc` |
| BNO055     | Gyroscope/IMU. By default, the address of this sensor will be `0x29`, but this will interfere with the ToF sensors. To select the alternate address `0x28`, pull the `ADC` pin on the breakout board low. | `0x28` | `software/gyro` |
| VL53L0X    | One of four laser ToF sensors. As all sensors have the same address, they must be selected via the I²C switch (see next row). | `0x29` | `software/tof` |
| TCA9544    | 4 Channel I²C switch / multiplexer for selecting 1 of 4 VL53L0X sensors. | `0x70` | `software/i2cmux` |

### Non-I²C Peripheral Mapping

|   Peripheral   | Description | Pin number & GPIO | Related Drivers |
| -------------- | ----------- | ----------- | --------------- |
| SG-5010        | Standard RC PWM-controlled servo for steering. | `GPIO13/PIN33/PWM1` | `software/esc` |
| KANO Webcam    | Gooseneck USB Camera for computer vision.   | `USB` | `software/cv` |

|![Main Board Schematic](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/schematic_main.png)|
|:--:|
|*Figure 5: Schematic of the main board. Production files for this board can be found in the [`pcb/main`](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/tree/main/pcb/main) directory.*|

|![Main Board Top View](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/pcb_top_view.png)|
|:--:|
|*Figure 6: Rendering of the main board custom PCB in KiCAD.*|

## Bills of Materials

A general Bill of Materials that includes the hardware components as well as the off-the shelf parts can be found on the [Mobility Management](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/wiki/Mobility-Management) page. If one desires to fabricate the main board and the servo regulator board, the component-level BOMs can be found in [`pcb/main/main.csv`](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/tree/main/pcb/main/main.csv) and [`pcb/servo_regulator/servo_regulator.csv`](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/tree/main/pcb/servo_regulator/servo_regulator.csv).

## Issues faced regarding the sensors

A recurring issue faced during the development of the robot was the instability of the VL53L0X laser time-of-flight sensors (ToF sensors). Despite the [datasheet](https://www.st.com/resource/en/datasheet/vl53l0x.pdf) stating that the performance of the sensor was independent from surface properties, we noticed a very large change in behaviour from when the robot was tested on a black mat versus a glossy white mat like the one used in during the competition. When the ground was highly reflective, the robot would randomly detect walls and behave erratically (see videos below). This occurred whether or not the lights were turned on, suggesting an issue with the sensor's own laser rather than with the ambient light. The effect was also partially corroborated by a [forum post](https://community.st.com/t5/imaging-sensors/vl53l0x-distance-reading-varies-with-reflectivity/td-p/226904) on the manufacturer's website.


https://github.com/user-attachments/assets/d4aabfce-8ad7-4a68-8b8d-6be23073b4cf


https://github.com/user-attachments/assets/641f2a84-3ea8-4779-814c-0cd47e98a4df


The solution to this issue was to simply have the ToF sensors tilted upwards by 10 degrees with some special 3D printed washers:

|![Tilt Washers](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/image_tilt_washer_1.jpg)|![Tilt Washers](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/image_tilt_washer_2.jpg)|
|:--:|:--:|
|*Figure 7A: Tilt washers for the front ToF sensor.*|*Figure 7B: Tilt washers for the lateral ToF sensors.*|

This most likely reduced any reflections of the floor coased by the ToF laser's scattering.