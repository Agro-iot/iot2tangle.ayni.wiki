![Circuit Diagram](https://user-images.githubusercontent.com/51343893/100414927-2ad78000-3038-11eb-923e-26333d42a1fa.png)

# ESP32
* ESP32 GPIO33 to SDA on BME280
* ESP32 GPIO32 to SCL on BME280
* ESP32 3.3V to VIN on BME280
* ESP32 GND to GND on BME280
* ESP32 GPIO35 to Signal on SEN0193
* ESP32 GND to GNO on SEN0193
* ESP32 3.3v to VIN on SEN0193
* ESP32 GND to GND on Relay
* ESP32 5.0V to VIN on Relay
* ESP32 GPIO4 to Signal on Relay
* ESP32 GND to Switch

# Relay
* Relay Screw2 to Pin 3 on PT4056
* Relay Screw1 to VIN Water Pump

# PT4056 Right Side of Diagram
* PT4056 Pin 4 to VIN of Power Source
* PT4056 Pin 5 to GND of Power Source
* PT4056 Pin 6 to GND of Water Pump

# PT4056 Left Side of Diagram
* PT4056 Pin 3 to ESP32 5.0V
* PT4056 Pin 4 to VIN of Power Source
* PT4056 Pin 5 to GND of Power Source
* PT4056 Pin 6 to Switch