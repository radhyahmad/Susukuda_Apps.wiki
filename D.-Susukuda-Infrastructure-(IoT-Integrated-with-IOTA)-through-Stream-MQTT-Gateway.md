The Tech:
Susukuda_apps infrastructure is a network sensor system consisting of the ESP32 microcontroller (MCU) built-in/integrated with WiFi module as internet connectivity and raspberry as IoT edge device (MQTT-Streams) programmed in the Linux Operating System on computers, which is used to measure CO2, air temperature, humidity, pressure, and liquid temperature on the production process of dairy farm supply chain. The standard communication protocol (Machine to Machine) used is MQTT to send all of the data from sensors to the local server (MQTT-streams). Communication between edge-device raspberry, IOTA tangle network, and web-dashboard could be made remotely. 

![DD](https://github.com/radhyahmad/Susukuda_Apps/blob/main/Images/kkk.jpg)

By using IOTA, the monitoring and control system is also directly connected and recorded in the cloud database. All data from the sensors connected to cloud computing is visualized in time-series data. The application process is used to manage all of the data in the database in order to access device id, location, production activity details, and local time. Real-time data of all processes can be visualized using either a mobile application or web dashboards. Streams-mqtt-gateway-master is source code for data streams to the tangle, you can download on https://github.com/iot2tangle/Streams-mqtt-gateway.

The pool server is a worker getting data from IOT2Tangle every 1 hour where the main node always performs to process the data from IoT2Tangle.

![Running Rust](https://github.com/radhyahmad/Susukuda_Apps/blob/main/Images/IMG_20201121_184229.jpg)

![A](https://github.com/radhyahmad/Susukuda_Apps/blob/main/Images/Screenshot%20from%202020-11-23%2004-11-26.png)

![C](https://github.com/radhyahmad/Susukuda_Apps/blob/main/Images/IMG_20201121_184301.jpg)