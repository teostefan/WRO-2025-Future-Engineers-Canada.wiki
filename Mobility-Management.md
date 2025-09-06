|![Annotated Diagram](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/diagram_sensors.svg)|
|:--:|
|*Figure 1: Annotated diagram of the vehicle. Individual components are discussed in the subsequent sections.*|

The robot and it's linkages/driveshafts are almost fully 3D printed, with only the differential gear being bought off the shelf. All of it's mechanical components were fully designed in IronCAD. This section provides an overview on the decisions regarding the robot's mobility and construction. To see a more in depth overview of the assembly, skip to the [Assembly Instructions](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/wiki/Mobility-Management#assembly-instructions-and-boms) section on this page.

## Mechanical Design

For mobility, our vehicle uses a rear wheel drive along with front wheel steering. Keeping the steering wheelset separate from the driving wheelset reduces mechanical complexities and removes the need for universal joints in the drive shafts. The powered rear-wheels are connected to the motor via a ring and pinion differential that allows the individual wheel speeds to vary so long as their average is equal to the speed provided by the driving motor. This allows the vehicle to steer efficiently with minimum wheel slippage on the ground. All rotating shafts are connected to the frame through ball-bearings to minimise friction and wear.

|![Drivetrain Diagram](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/diagram_drivetrain.svg)|
|:--:|
|*Figure 2: Diagram of the vehicle's drivetrain, as seen from the bottom. For an exploded view of all the components, see the vehicle construction section below.*|

## Motors

A brushed Mabuchi RK-370CA-15370 direct-current (DC) motor was chosen for the driving motor as it is easier to control than a brushless motor, requiring only a simple H-bridge circuit instead of a three-phase inverter. The motor's power is regulated through pulse-width modulation.

## Vehicle Construction

The chassis is fully 3D-printed, with files available in the [`hardware` directory](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/tree/main/hardware) at the root of this repository. The front steering and rear driving are implemented as two separate assemblies which are built individually and then attached together via two beams, forming the structure. The Raspberry-Pi 4 is then screwed into the back and the custom PCB is attached on the 40-pin header. A plate supporting all of the regulators is screwed into the back, while breakout boards for the ToF sensors are attached into the side of the chassis through 20 mm M3 brass standoffs. The front ToF sensor is attached with a special 3D printed bracket that also holds the IMU/Gyroscope breakout. A rack in-between the Raspberry-Pi and the steering motor holds the 2 Ah lithium-ion batteries.

|![Front View](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/robot_front.jpg)|![Side View](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/robot_side.jpg)|![Rear View](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/robot_rear.jpg)|
|:--:|:--:|:--:|
|*Figure 3A: Front view of the vehicle.*|*Figure 3B: Side view of the vehicle.*|*Figure 3C: Rear view of the vehicle.*|

## Assembly Instructions and BOMs

A detailed PDF assembly manual has been provided for reference alongside with a BOM for all of the hardware components. Some parts in the BOM must be purchased, while others are to be 3D printed. All 3D printed parts have been made in black Bambu Lab PLA. A seperate BOM for the two custom PCBs are provided in [`pcb/main/main.csv`](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/tree/main/pcb/main/main.csv) and [`pcb/servo_regulator/servo_regulator.csv`](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/tree/main/pcb/servo_regulator/servo_regulator.csv). 

A preview of the BOM and assembly manual is provided below. For better viewing and to zoom-in, please download the [pdf](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/hardware/Assembly_Manual_and_BOM.pdf).

![Assembly Manual and BOM Page 1](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/Assembly_Manual_and_BOM_page_previews/Assembly_Manual_and_BOM-1.jpg)

![Assembly Manual and BOM Page 2](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/Assembly_Manual_and_BOM_page_previews/Assembly_Manual_and_BOM-2.jpg)

![Assembly Manual and BOM Page 3](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/Assembly_Manual_and_BOM_page_previews/Assembly_Manual_and_BOM-3.jpg)

![Assembly Manual and BOM Page 4](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/Assembly_Manual_and_BOM_page_previews/Assembly_Manual_and_BOM-4.jpg)

![Assembly Manual and BOM Page 5](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/Assembly_Manual_and_BOM_page_previews/Assembly_Manual_and_BOM-5.jpg)

![Assembly Manual and BOM Page 6](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/Assembly_Manual_and_BOM_page_previews/Assembly_Manual_and_BOM-6.jpg)

![Assembly Manual and BOM Page 7](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/Assembly_Manual_and_BOM_page_previews/Assembly_Manual_and_BOM-7.jpg)

![Assembly Manual and BOM Page 8](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/Assembly_Manual_and_BOM_page_previews/Assembly_Manual_and_BOM-8.jpg)