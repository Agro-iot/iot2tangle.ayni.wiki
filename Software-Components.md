As shown in the [Architecture Diagram](https://github.com/Agro-iot/iot2tangle.ayni/wiki/Architecture-Diagram), here the detailed list of software components to replicate our Ayni Solution:

## Ayni App
The [Ayni App](https://github.com/Agro-iot/iot2tangle.ayni/wiki/Ayni-App) allows farmers to **consolidate production data** in the **IOTA tangle** to generate **QR certificate labels** that can be attached to the product package. 

## Ayni2Tangle API
When the option **Generate QR** is selected, the [Ayni2Tangle API](https://github.com/Agro-iot/iot2tangle.ayni/tree/main/ayni-api) kicks in to sign the average of the listed parameters in the tangle. A unique Hash is created, and the sent to Ayni App; from this moment, the production data is immutable and verifiable. Then, the hash is returned to Ayni App and added to a URL that will be part of the QR certificate.

## Ayni ESP32 http sender
[Ayni ESP32](https://github.com/Agro-iot/iot2tangle.ayni/tree/main/esp32-http-sender) is our own version of I2T Stack ESP32 [http-sender](https://github.com/iot2tangle/ESP32/tree/main/http-sender) compatible with the sensors we developed.

## Keepy
[Keepy](https://github.com/iot2tangle/Keepy) is a small Nodejs application that sits in front of the Streams Gateway to receive sensors' data and return it on demand. It basically mounts an endpoint you can POST data to. The data is stored on Streams and a local Database that keeps an association between each data set and the Streams channel id containing it. You can query Keepy for a certain number of datasets (i.e. the last one) on a given channel and get an immediate response from the local database, including the datasets requested and their channel ids. This way you get fast read times and the ability to validate the data integrity against the Tangle.

## IOTA Hornet
IOTA networks consist of interconnected nodes that run the same node software. This software gives nodes read/write access to the Tangle, allows them to validate transactions, and allows them to store transactions in their local ledgers.

[Hornet](https://docs.iota.org/docs/hornet/1.1/overview) is a lightweight alternative to the IRI node software. The main advantage of Hornet is that it compiles to native code and does not need a Java Virtual Machine. These features significantly increase performance, and make it easier to install and run on small devices.

## Grafana
This is the system that createsHere the [queries to create the dashboards](https://github.com/Agro-iot/iot2tangle.ayni/blob/main/Dashboards/README.md) using SQLJSON.

## IOT2Tangle Stream HTTP Gateway
[Streams HTTP Gateway](https://github.com/iot2tangle/Streams-http-gateway) is responsible of signing and routing the data to the tangle.

## IOT2Tangle Streams Subscriber
The [Streams Subscriber](https://github.com/iot2tangle/Example-streams-subscriber) allows third parties to subscribe to sensor streams by given Channel IDs.

## Git
Install the [Git Client](https://git-scm.com/downloads) to download the code repositories.

## ESP-IDF Tools 
Install [ESP-IDF Tools](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html#get-started-get-prerequisites) to build and flash the ESP32. Python will be within this installer. We recommend to follow the [Installing ESP-IDF video](https://drive.google.com/file/d/1slxFbef8wtGM_nq2mrVCpwE_VNmmqReG/view?usp=sharing)
### Installing ESP-IDF Video Tips:
1. Create a folder "esp" in C:/
2. Create a subfolder "esp-idf" and "tools" within the folder esp
2. Select the latest available ESP-IDF version