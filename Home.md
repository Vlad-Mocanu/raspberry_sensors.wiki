Welcome to the raspberry_sensors wiki!

## Intent

The purpose is to record various types of data, from sensors connected to a Raspberry Pi. The sampled data will be analyzed and graphically represented.

## Hardware

* Raspberry Pi (v2 model B)
* Two Reed Switches - to be able to detect if 2 windows are opened or closed
* One temperature sensor (DS18B20) - to measure indoor temperature

## Software

* Raspbian as the Pi's OS
* Running MySQL server
* Python script which samples the data and stores it MySQL DB.

## Roadmap

* Add the graphical interpretation of Windows status and temperature
* Add a configuration file to define the Windows (connected Pin and Description)
* Add an outdoor weather unit with temperature and humidity sensor (compute comfort factor)
* Add barometric pressure sensor (try weather prediction)
* Add two more Reed Switches (differentiate between window fully opened and partially opened - flipped)

## Resources

* BME280 Home page - https://www.adafruit.com/product/2652
* BME280 Datasheet - https://cdn-shop.adafruit.com/datasheets/BST-BME280_DS001-10.pdf
* BME280 Adafruit Learn PDF - https://cdn-learn.adafruit.com/downloads/pdf/adafruit-bme280-humidity-barometric-pressure-temperature-sensor-breakout.pdf