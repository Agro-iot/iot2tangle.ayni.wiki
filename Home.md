![Ayni](https://user-images.githubusercontent.com/51343893/99910262-3dedf700-2caa-11eb-94fa-1eb8ecf8fe8b.png)

The environmental cost of our logistics, pesticides and plastic pollution, among others, are accelerating the shift of water cycles around the globe. As a result, rain patterns are changing at accelerated rates, leading us to unknown scenarios. This fact highlights the urgency of a new type of distributed agriculture with low environmental footprint and enhanced use of allocated resources, by new designs and ongoing analysis of production data.


## Subject
Ayni is a Secure Irrigation Control System for Famring which has been developed by setting up the following devices:
* [Raspberry Pi 3+B]()
* [ESP32-38PINOUT]()
* [SEN0193 Capacitive Soul Moisture Sensor]()
* [BME280 Water, Temperature and Pressure Sensor]()
* [Analog HOYA Water Sensor]()

## Standards
For this project we used [I2T Standard](https://github.com/Agro-iot/iot2tangle.oxinode/wiki/Architecture#esp32), [IOTA Streams Framework](https://www.iota.org/solutions/streams), and [ESP-IDF Standard](https://docs.espressif.com/projects/esp-idf/en/stable/get-started/).

## Overview and Background
The Oxinode sends Pulse and Oxygen data to the [tangle](https://blog.iota.org/the-tangle-an-illustrated-introduction-4d5eae6fe8d4!), through the IoTStack. The developed system can be used to alert, through telegram, to patient's relatives about the blood Oxygen and Pulse levels. It can also be used as a quick mechanism to detect possible symptoms of COVID19, and a potential tool for physicians to take Oxygen and Pulse measurements that they can relay on.

### Potential
The same principle could be applied with wearable technologies (i.e. Smartwatch) adding other sensors such GPS and temperature to have the full picture of the end user's physical activity. Thanks to IOTA Streams Framework the user is always in control of its own data, and can profit from it by deciding who and when others are accessing the produced data.

### Future Challenges
Reduce the size of the prototype to a wearable device, or reuse available hardware for smartwatches and develop the applications to read sensor data and send it to the tangle, through LTE.