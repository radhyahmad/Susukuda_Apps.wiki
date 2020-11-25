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

**Liquid Temperature Sensor**
> DS18B20 Temperature Sensor

> ESP32 Lolin Wemos
***

![Lolin32 ESP32](https://github.com/radhyahmad/Susukuda_Apps/blob/main/Images/WeMos-LOLIN-ESP-32.jpg)
![Liquid Temperature Sensor](https://github.com/radhyahmad/Susukuda_Apps/blob/main/Images/39151954_4c59d7bd-3501-40ab-afa3-199bb43c627a_800_800.jpg)

You can connect one wire sensor of DS18B20 liquid temperature sensor to Pin.4 esp32
![one wire](https://github.com/radhyahmad/Susukuda_Apps/blob/main/Images/liquid%20Temperature%20Sensor.jpg)

**CO2 Sensor**
> CO2 DFRobot MG811 Sensor
***

![CO2](https://github.com/radhyahmad/Susukuda_Apps/blob/main/Images/_DSC0423_768x512.jpg)
![Schematic CO2](https://github.com/radhyahmad/Susukuda_Apps/blob/main/Images/CO2%20sensor.jpg)

CO2 MG811 sensor has analog output voltage, that could be connected to the ADC Pin (36) of Wemos32.

**Air Temperature, Humidity, and Pressure Sensor**
> SHT20 Sensor
***

![SHT20](https://github.com/radhyahmad/Susukuda_Apps/blob/main/Images/281740397_1aa8d9d5-40bd-4b53-a8a6-13eaef24be59_2048_2048.jpg)
![schematic SHT20](https://github.com/radhyahmad/Susukuda_Apps/blob/main/Images/sht20.jpg)

By using SHT20 sensors, you have to do wiring on the I2C protocol between the sensor and wemos32 (22:SCL, 21:SDA).

**Step Down Power**
> LM296
***

by following the schematic below, you can do step-down the voltage from 24V to the 5V, connecting to wemos32.

![step down](https://github.com/radhyahmad/Susukuda_Apps/blob/main/Images/step%20down.jpg)


**IoT precise Sensing Device**
> All System
***

![A](https://github.com/radhyahmad/Susukuda_Apps/blob/main/Images/IMG_20201125_052149.jpg)

![B](https://github.com/radhyahmad/Susukuda_Apps/blob/main/Images/IMG_20201125_052215.jpg)
![demo](https://github.com/radhyahmad/Susukuda_Apps/blob/main/Images/IMG-20201125-WA0022.jpeg)