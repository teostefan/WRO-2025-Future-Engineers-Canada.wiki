For autonomous obstacle avoidance capabilities, the vehicle uses Computer Vision (CV). All software in the vehicle has been written in C, and no premade CV library is used by our code (such as OpenCV). Everything has been written from scratch as a learning experience and to reduce bloat. More details regarding the robot's algorithms is provided below.

## General Algorithm

The following flowchart showcases the robot's behaviour:

|![Algorithm Flowchart](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/diagram_algorithm.jpg)|
|:--:|
|*Figure 1: Flowchart of the robot's software.*|

The open challenge uses the lateral ToF sensors to detect when one of the track sides gives way, indicating the direction in which it should turn. For the obstacle challenge, the computer vision algorithm determines the position of the obstacles for the first round, and then stores all positions into an "evidence map". For the next three rounds, the robot can proceed faster as it uses the stored obstacle position instead of recomputing it from camera data every time.

## Computer Vision

In order to detect and avoid obstacles, the robot centres itself at the beginning of each straight section on the mat to determine the obstacles in it's path. It grabs a frame from the camera, and processes it to figure out the positioning and colour of the obstacles/signs.

|![Computer Vision Diagram](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/diagram_computer_vision.svg)|
|:--:|
|*Figure 2: Algorithm for the robot's Computer Vision. Relevant code can be found in [```software/cv```](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/tree/main/software/cv). Obstacle image credit: [WRO Association](https://world-robot-olympiad-association.github.io/future-engineers-gs/p04-cv/).*|

FFMpeg is used as a wrapper for the V4L linux webcam driver to interface with the USB camera and to perform the Gaussian blurring of the image for removing optical noise. The result's pixel data is then piped and stored in a C static array for further processing. Contrast is increased by multiplying each RGB value by 1.5 and then brightness is decreased by subtracting 0.2 from all pixels. This allows bright colours to stand out more and mute fainter colours. Afterwards, the image data is converted from reed-green-blue (RGB) to hue-saturation-luminosity (HSL). A [recursive flood-fill algorithm](https://en.wikipedia.org/wiki/Flood_fill) then subdivides the image into coloured regions by hue, whilst rejecting low saturation and high luminosity regions. While the flood fill algorithm is performed, an accumulator stores the minimum and maximum x and y values for each coloured region to form bounding boxes. Bounding boxes with a minimum dimension less than a threshold are rejected, and the centroids of the remaining bounding boxes are computed. Due to perspective, the y-position of these bounding boxes are used to determine which coloured obstacle is nearer to the robot.

|![Flood Fill Demonstration Animation](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/animation_recursive_flood_fill.gif)|
|:--:|
|*Figure 3: A simple animation of the flood fill algorithm. Like coloured connected pixels are traversed to find the minimum and maximum values in x and y of the region. Animation credit: [Wikimedia Commons](https://en.wikipedia.org/wiki/File:Recursive_Flood_Fill_4_(aka).gif)*|

## Obstacle Avoidance

Based on the above Computer Vision algorithm, there are four possible cases returned:

|Case|Obstacle Positioning|
|:--:|:--:|
| 1  | Single RED obstacle |
| 2  | Single GREEN obstacle |
| 3  | RED closer, GREEN further |
| 4  | GREEN closer, RED further |

The exact x positioning of these obstacles is not considered, as the possible x-variation is very small (20cm). Based on these four cases, the robot then chooses one of four paths:

|Case|Diagram of the path taken for the detected obstacle configuration|
|:--:|:--:|
| 1  | ![Case 1](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/diagram_trajectory_case_1.svg) |
| 2  | ![Case 2](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/diagram_trajectory_case_2.svg) |
| 3  | ![Case 3](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/diagram_trajectory_case_3.svg) |
| 4  | ![Case 4](https://github.com/teostefan/WRO-2025-Future-Engineers-Canada/blob/main/media/diagram_trajectory_case_4.svg) |

