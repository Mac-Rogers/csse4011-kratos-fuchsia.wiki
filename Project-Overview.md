## Project Description
A mobile node will be attached to an RC car which will be driven through a field of iBeacon transmitters at known locations. An on-board accelerometer will read changes in z axis acceleration and use this to interpret changes in height across the terrain. (small ramps will be placed by the team to simulate this). The mobile node then relays this information back to the base node over a BLE communication network and subsequently updates a 2D map of terrain height on a [tago.io](http://tago.io/) web dashboard. The RC car is also equipped with an ultrasonic sensor which will play a tone when the sensor detects an obstacle within 100mm of the front of the car, preventing reckless driving.

## System Overview
### Hardware Diagram
![image](https://github.com/user-attachments/assets/9ce5b87c-7584-498b-83e8-4894ce676de0)

### Software Flows Charts

## DIKW Pyramid Abstraction
### Data
The source of data within the system, is the IMU (inertial measurement unit) of the mobile node. The data it provides are binary values. In particular, binary values of focus are its accelerometer readings along three axes.

### Information
By reading its datasheet, it can be determined that the IMU's accelerometer readings are information in the x, y, and z axes, are measured in metres per second squared, and can range from plus-minus 2, to plus-minus 4, to plus-minus 8, to plus-minus 16, depending on its configuration.

### Knowledge
Through further readings and education, the knowledge of the the mobile node's orientation angles from the acceleration values can be derived. More detail on this can be found at AD's AN-1057.

### Wisdom
Finally, through wisdom, it can be determined whether the angle is appropriate, whether the mobile node is moving upwards or downwards, whether the mobile node can keep moving in that direction based on specific criterion that determines whether the acceleration of the device is enough to overcome the steepness of the path it is travelling.

### Diagram
![CSSE4011 Milestone DIKW Pyramid drawio](https://github.com/user-attachments/assets/46e45768-2cde-4038-a27a-595e369397d4)

## System Integration

## Wireless Network Communications

## Deliverables and Key Performance Indicators
### 1. Ultrasonic sensor & speaker
Initiation of a clearly audible alert tone when the ultrasonic sensor detects an obstacle to the car's path within 100mm

### 2. IMU reading
Frequent and accurate polling of the Thingy52's IMU accelerometer z-axis printed to the terminal

### 3. Wireless Communication
BLE communication between mobile and base nodes allowing RSSI data from each iBeacon

### 4. Relative height mapping
Calculation of height differences based on acceleration changes on the z-axis

### 5. Visualisation
Visualisation of relative height across the entire iBeacon grid within in the tago.io web dashboard