This section pertains to the electrical engineering aspects of our vehicle. Design choices such as computing platforms, power supplies, sensors and motor controllers are discussed. The majority of peripherals have been purchased as breakout boards, and a custom Raspberry-P "Hat" acts as a distribution box and motor controller. A general block diagram of the robot's electrical systems is provided below.

|![Drivetrain Diagram](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/diagram_wiring.svg)|
|:--:|
|*Figure 1: Diagram of the vehicle's electrical systems. Schematics regarding the custom Raspberry Pi Hat PCB and 5V converter for the servo are provided in the sections below.*|

## Computing Platform

The main controller for the robot is a Raspberry Pi 4B Single Board Computer (SBC). All processing is done on this platform, and no additional controllers have been used, except for an ATTINY45 that generates Pulse-Width Modulation (PWM) to control the speed on the driving motor. This ensures that the system remains simple and allows for a smaller vehicle, which implies better manoeuvrability. The Raspberry-Pi model 4B was specifically chosen as it has a good amount of processing capabilities for the computer-vision algorithms and does not excessively consume power like the newer model 5 (~2.5A@5V versus 5A@5V).

## Power Supply

The vehicle is powered by a 2Ah lithium-ion battery pack that feeds 7.4V nominal into a 3.4A fixed 5V buck regulator and a variable 2A buck-boost regulator set to approximately 9V. The 5V regulator supplies the Raspberry Pi, while the 9V regulator supplies the driving motor. As the steering servo requires 5V only, the 9V from the motor power supply is stepped down to 5V via a simple LM7805 linear regulator circuit (see Figure 2). Although the 5V could have been supplied from the main 5V regulator, this would have been undesirable as any electrical noise caused by the servomotor could permeate to the Raspberry Pi and cause instabilities. For supplying the sensors which work at 3.3V, the internal regulator on the Raspberry Pi is used.

|![Drivetrain Diagram](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/schematic_servo_regulator.png)|
|:--:|
|*Figure 2: Schematic of the LM7805 5V regulator for the steering servo.*|

## Sensor and Motor Management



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