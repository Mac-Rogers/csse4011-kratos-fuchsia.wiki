## Project Description
A mobile node will be attached to an RC car which will be driven through a field of iBeacon transmitters at known locations. An on-board accelerometer will read changes in z axis acceleration and use this to interpret changes in height across the terrain. (small ramps will be placed by the team to simulate this). The mobile node then relays this information back to the base node over a BLE communication network and subsequently updates a 2D map of terrain height on a [tago.io](http://tago.io/) web dashboard. The RC car is also equipped with an ultrasonic sensor which will play a tone when the sensor detects an obstacle within 100mm of the front of the car, preventing reckless driving.

## System Overview
### Hardware Diagram
![image](https://github.com/user-attachments/assets/9ce5b87c-7584-498b-83e8-4894ce676de0)

### Software Flows Charts

## DIKW Pyramid Abstraction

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