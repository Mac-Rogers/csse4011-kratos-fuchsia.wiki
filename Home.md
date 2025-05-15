CSSE4011: Advanced Embedded Systems 2025 Project by Alice Barnett, Aidan Liaw, & Mac Rogers

Topic E Accelerometer-based terrain mapping using an RC car and iBeacon localisation.

## Team Members
### Mac Rogers
My primary responsibility involves getting consistent data readings from the ultrasonic sensor attached to the RC car. This needs to be polled frequently to ensure that the alert tone can be immediately engaged once an obstacle comes within 100mm of the front of the vehicle. I will also be responsible for interfacing with the Thingy52's speaker to create a clear and audible alert tone for this scenario.

### Alice Barnett
My role is to manage the communication and data integration: serializing the sensor data,
transmitting and receiving it over the (Bluetooth) network
in a particular protocol, and processing it on the base node into a form amenable
to visualization. I will also handle reading from the accelerometer.

### Aidan Liaw
My primary responsibility involves receiving data from the base node and translating that into a visualisation (either a heat map or a 3D plot via a custom implementation) on tago.io. This involves my secondary responsibility of taking the IMU readings from Alice's code and converting them into changes in height. 