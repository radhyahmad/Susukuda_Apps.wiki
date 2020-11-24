**BOM**

1. ESP32 Lolin32 
2. Extension Board
3. Industrial SHT20 (Air Temperature and Humidity Sensor)
4. Raspberry Pi 3 Model+
5. Power Supply 24V 1A for Node Sensor
6. Power Supply 5V 3A for Raspberry
7. Step Down Module for Node Sensor
8. MG-811 CO2 Sensor
9. Temperature sensor ds18b20
10. Peltier Module 12706

The Tech:
Susukuda_apps infrastructure is a network sensor system consisting of the ESP32 microcontroller (MCU) built-in/integrated with WiFi module as internet connectivity and raspberry as IoT edge device (MQTT-Streams) programmed in the Linux Operating System on computers, which is used to measure CO2, air temperature, humidity, pressure, and liquid temperature on the production process of dairy farm supply chain. The standard communication protocol (Machine to Machine) used is MQTT to send all of the data from sensors to the local server (MQTT-streams). Communication between edge-device raspberry, IOTA tangle network, and web-dashboard could be made remotely. By using IOTA, the monitoring and control system is also directly connected and recorded in the cloud database. All data from the sensors connected to cloud computing is visualized in time-series data. The application process is used to manage all of the data in the database in order to access device id, location, production activity details, and local time. Real-time data of all processes can be visualized using either a mobile application or web dashboards.