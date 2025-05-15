## Project Description
A mobile node will be attached to an RC car which will be driven through a field of iBeacon transmitters at known locations. An on-board accelerometer will read changes in z axis acceleration and use this to interpret changes in height across the terrain. (small ramps will be placed by the team to simulate this). The mobile node then relays this information back to the base node over a BLE communication network and subsequently updates a 2D map of terrain height on a [tago.io](http://tago.io/) web dashboard. The RC car is also equipped with an ultrasonic sensor which will play a tone when the sensor detects an obstacle within 100mm of the front of the car, preventing reckless driving.

## System Overview
### Hardware Diagram
![image](https://github.com/user-attachments/assets/07b91809-5fd2-4254-a474-08a4efade3c4)

### Software Flows Charts
#### Base node

#### Mobile node

## DIKW Pyramid Abstraction
### Data
The source of data within the system, is the IMU (inertial measurement unit) of the mobile node. The data it provides are binary values. In particular, binary values of focus are its accelerometer readings along three axes.

### Information
By reading its datasheet, it can be determined that the IMU's accelerometer readings are information in the x, y, and z axes, are measured in metres per second squared, and can range from plus-minus 2g, to plus-minus 4g, to plus-minus 8g, to plus-minus 16g, depending on its configuration.

### Knowledge
Through further readings and education, the knowledge of the the mobile node's orientation angles from the acceleration values can be derived. More detail on this can be found at AD's AN-1057.

### Wisdom
Finally, through wisdom, it can be determined whether the angle is appropriate, whether the mobile node is moving upwards or downwards, whether the mobile node can keep moving in that direction based on specific criterion that determines whether the acceleration of the device is enough to overcome the steepness of the path it is travelling.

### Diagram
![CSSE4011 Milestone DIKW Pyramid drawio](https://github.com/user-attachments/assets/46e45768-2cde-4038-a27a-595e369397d4)

## System Integration
The only sensor within the system (unless BLE is included) is the IMU. This sensor measures inertia, specifically degrees per second from the gyrometer, meters per second squared from the accelerometer, and micro teslas from the magnetometer, which measure angular velocity, acceleration, and magnetic flux density respectively.

From the IMU, the acceleration data is required, as it can be used to determine the orientation angles (pitch, yaw, and roll) of the system. By reading over I2C, three 2's complement 16-bit acceleration values can be obtained, each corresponding to a different axis. The scale of these values depends on how the IMU is set, but can range from plus-minus 2g, to plus-minus 4g, to plus-minus 8g, to plus-minus 16g, depending on its configuration. g means the gravity of Earth, or 9.81 metres per second squared.

The IMU sensor is integrated into the mobile node, the Nordic Thingy:52. The accelerometer sensor data of the IMU is processed to get the orientation angles, which is sent to the base node (the Nordic nRF52840 DK) alongside coordinate information, which is then passed onto tago.io via HTTPS to plot.

## Wireless Network Communication

The elements and interconnections in the wireless communication architecture
are shown in the below diagram.

![wireless](https://github.com/user-attachments/assets/67f2afca-4603-43b4-b030-9a334ef75812)

- The iBeacons periodically emit BLE advertisements. The mobile node periodically
  reads them. The only relevant information: beacon identity and RSSI. As soon
  as the mobile node reads this, it is communicated to the base node (see protocol).
  The positions of the iBeacons (including height) are hardcoded.
- The ultrasonic sensor periodically emits pulses of ultrasonic sound and measures
  the volume of its reflection. This information (preprocessed into a distance value)
  is immediately communicated to the base node.
- *Upon receipt* of a command from the base node to the mobile node, an audible
  alert tone is played. The frequency is specified by the protocol.
- All wireless communications are described above: communication between the
  base node and PC is via UART.

An illustration of the message protocol is shown in the below diagram.

![protocol](https://github.com/user-attachments/assets/d9df70d3-65d3-4ac5-9452-5eadc716fe5a)

- The mobile node will send all relevant data to the base node, regardless
  of filtering or threshold settings.
  A message from a beacon will trigger a "(beacon) [X] [n]" message, where
  X is the identity of the beacon, and n is the negative of the RSSI value.
  A reading from the ultrasonic sensor will trigger a "(obstacle) [n]" message,
  where n is the estimated distance of the reflecting obstacle in meters.
- If the base node receives "(beacon)" message, AND if the associated letter is in
  its list of active beacons, it will compute an estimation for the coordinates
  of the mobile node, and send an associated "(coords) [x] [y] [z]" message
  to the PC.
- If the base node receives an "(obstacle)" message, such that the associated
  distance is less than or equal to its distance threshold, it will automatically send a
  "(beep) [f]" message to the mobile node, with associated frequency.
  Of course, the mobile node will react by emitting such a tone.
  The obstacle message will be passed unaltered to the PC, for visualization purposes.
- The set of beacons, the distance threshold, and the beeper tone, can all
  be configured by the PC (via UART, possibly from a shell command) via the
  "(add) [X]", "(remove) [X]", "(list)", "(threshold) [n]", and "(tone) [n]" commands.

## Deliverables and Key Performance Indicators
In order to accurately gauge the progress made towards the project and evaluate its overall success the following deliverables and KPIs have been developed. Each objective encompasses a unique domain of the project and has been determined vital to the overall functionality of the project.

### Ultrasonic sensor & speaker
The system must reliably initiate a clearly audible alert tone through the on-board speaker whenever the ultrasonic sensor detects an obstacle within 100mm directly in front of the RC car.

### IMU reading
The Thingy52’s IMU must poll and print z-axis accelerometer readings to the terminal at regular, frequent intervals, ensuring both timely and accurate capture of vertical acceleration data.

### Wireless Communication
The mobile node must maintain BLE connectivity with the base node, successfully transmitting RSSI data received from each iBeacon encountered as the RC car moves through the field.

### Relative height mapping
The system must process and calculate changes in height by analyzing variations in z-axis acceleration data from the IMU, enabling determination of relative elevation as the car traverses the terrain.

### Visualisation
The tago.io web dashboard must display a visual representation of the mapped relative height data, covering the full area defined by the iBeacon grid, to provide a clear overview of terrain elevation changes.