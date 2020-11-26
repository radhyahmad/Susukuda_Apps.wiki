Setup:

Fisrt, you have to download the folder 

> git clone https://github.com/radhyahmad/Susukuda_Apps.git

***


IoT2Tangle file https://github.com/radhyahmad/Susukuda_Apps/tree/main/IoT2Tangle is node-sensor source code built with C++ in platformIO. Precise sensing is an IoT monitoring system to collect and measure CO2, air temperature, humidity, pressure, and liquid temperature, integrated with IOTA Tangle.

This project is to aim at how to use ESP32 built-in WiFi as internet connectivity with IoT MQTT protocol standard. I wrote code in Arduino IDE and use **Pubsubclient** to send the data to the MQTT broker, using JSON packet data at ArduinoJson library. It has been successfully sent to raspberry Pi 3+ as an MQTT broker every 15 seconds.

Setting up folder on the platformIO, please watch this video: [https://www.youtube.com/watch?v=3oK5caRKEcQ](https://www.youtube.com/watch?v=3oK5caRKEcQ)

All libraries of sensors could be used **"uFire_SHT20.h" for SHT20, "OneWire.h", and "DallasTemperature.h"** for DS18B20 liquid temperature sensor.

The struct of sensing is 

***
struct dataSense
{

  float co2 = 0.0f;

  float air_temp = 0.0f;

  float air_hum = 0.0f;

  float air_press = 0.0f;

  float liq_temp = 0.0f;

};

***

DAQ sensors are computed by ESP32:


***

sht20.measure_all();

  sensors.requestTemperaturesByIndex(0);

  float air_temp = sht20.temperature();

  float air_hum = sht20.humidity();

  float air_press = sht20.vpd_kPa; 

  float co2 = 0.0F;

  float liq_temp = sensors.getTempCByIndex(0);


  int16_t co2_count = 0;

  while (co2_count < 100)

  {

    co2 += analogRead(36)/4096.0*3.30;

    co2_count++;

    delay(10);

  }

  data.air_temp = air_temp;

  data.air_hum = air_hum;

  data.air_press = air_press;

  data.co2 = co2 / 100;

  data.liq_temp = liq_temp;


***

And sending the data to the MQTT broker with publishTopic[] = "iot2tangle/sensor/susukuda" every 15 seconds is:


***

long now = millis();

  if (now - lastData > 15000)

  {

    lastData = now;

    client.publish(publishTopic, payload);

  }


***
