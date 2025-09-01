This section pertains to the electrical engineering aspects of our vehicle. Design choices such as power supplies, sensors, motor controllers and computing platforms are discussed. A general block diagram of the robot's electrical systems is provided below.

|![Drivetrain Diagram](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/diagram_wiring.svg)|
|:--:|
|*Figure 1: Diagram of the vehicle's electrical systems. Schematics regarding the custom Raspberry Pi Hat PCB and 5V converter for the servo are provided in the sections below.*|

## Power Supply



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