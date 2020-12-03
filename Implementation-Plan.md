# A. Hardware Purchase list:
1. [ESP32-38PINOUT](https://www.amazon.com/HiLetgo-ESP-WROOM-32-Development-Microcontroller-Integrated/dp/B0718T232Z/ref=sr_1_1_sspa?dchild=1&keywords=esp32&qid=1605923183&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEzUjlBUEtGNlNaWVBCJmVuY3J5cHRlZElkPUExMDMxMjIwMzc3WjZOTE1OV1pISCZlbmNyeXB0ZWRBZElkPUEwMjA4NDMxMk8zUVNWVlRSVEExTiZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU=)
2. [SEN0193 Capacitive Soil Humidity Sensor](https://www.amazon.com/Capacitive-Moisture-Corrosion-Resistant-Detection/dp/B07SYBSHGX/ref=sr_1_4?dchild=1&keywords=Capacitive+Soil+Humidity+Sensor&qid=1606110361&sr=8-4)
3. [BME280](https://www.amazon.com/KeeYees-Temperature-Humidity-Atmospheric-Barometric/dp/B07KYJNFMD/ref=sr_1_3?dchild=1&keywords=BME280&qid=1606110296&sr=8-3)
4. [Water Pump](https://www.amazon.ca/Gikfun-Submersible-Fountain-Aquarium-EK1893C/dp/B07BKXJXK1/ref=sr_1_1?crid=9O4JP47N345X&dchild=1&keywords=water+pump+raspberry+pi&qid=1606491320&sprefix=Water+Pump+Raspberry%2Caps%2C222&sr=8-1)
5. [Relay](https://www.amazon.ca/SainSmart-2-Channel-Arduino-Raspberry-Electronic/dp/B0057OC6D8/ref=sr_1_7?dchild=1&keywords=Relay+electronic&qid=1606491350&sr=8-7)
6. [PT4056](https://www.amazon.ca/Charging-Overcharge-Over-Discharge-Over-Current-Protection/dp/B08DTGN2RT/ref=sr_1_14?dchild=1&keywords=PT4056+battery+arduino&qid=1606491423&sr=8-14)
7. [Battery 1000mAh 3.7](https://www.amazon.ca/10000mAh-8565113-Lithium-Rechargeable-Equipment/dp/B08P2PBCZX/ref=sr_1_5?dchild=1&keywords=battery+10000mah+3.7v&qid=1606491469&sr=8-5)
8. [Solderless Breadboard](https://www.amazon.com/Pcs-MCIGICM-Points-Solderless-Breadboard/dp/B07PCJP9DY/ref=sxin_9_ac_d_rm?ac_md=1-1-aGFsZiBicmVhZGJvYXJk-ac_d_rm&cv_ct_cx=Small+breadboard&dchild=1&keywords=Small+breadboard&pd_rd_i=B07PCJP9DY&pd_rd_r=3c536728-b2bb-44ae-a202-803342e4addc&pd_rd_w=SsgY3&pd_rd_wg=RF3Ra&pf_rd_p=116299aa-c459-4c5d-b931-45bc7a073c63&pf_rd_r=DJFHVDEDD0EVXNTYQY91&psc=1&qid=1606110412&sr=1-1-12d4272d-8adb-4121-8624-135149aa9081)

# B. Printout 3D components:
* [Soil Moisture Case](https://www.thingiverse.com/thing:3625073)
# C. Review Architecture Diagram
* [Architecture Diagram](https://github.com/Agro-iot/iot2tangle.ayni/wiki/Architecture-Diagram)
# D. Connect the Circuits
* [Oxinode Circuit Diagram](https://github.com/Agro-iot/iot2tangle.ayni/wiki/Circuit-Diagram)
# E. Set up development environment
1. [Download Ubuntu Server 20.04 LTS](https://ubuntu.com/download/server)
2. [Set up Virtual Machine for Ayni Server](https://www.howtogeek.com/196060/beginner-geek-how-to-create-and-use-virtual-machines/)
3. [Install IOTA Hornet](https://docs.iota.org/docs/hornet/1.1/tutorials/install-hornet/)
4. [Install Keepy with Timestamps](https://github.com/Agro-iot/iot2tangle.ayni/tree/main/keepy-main)
5. [Install Stream-Gateway-HTTP](https://github.com/iot2tangle/Streams-http-gateway)
6. [Install Ayni version I2TSensor Stack](https://github.com/Agro-iot/iot2tangle.ayni/tree/main/esp32-http-sender)
7. Setup the Ayni Client (Streams-Subscriber) for remote reading from the tangle.
8. [Install Ayni App](https://github.com/Agro-iot/iot2tangle.ayni/tree/main/ayni_ui)
9. [Install Ayni2Tangle API](https://github.com/Agro-iot/iot2tangle.ayni/tree/main/ayni_api)

# F. Turn on the components
1. [Start Stream-Gateway](https://github.com/Agro-iot/iot2tangle.ayni/tree/main/esp32-http-sender#start-the-streams-server)
2. [Start Keepy](https://github.com/iot2tangle/Keepy#keepy-installation)
3. [Start Ayni IoT Stack](https://github.com/Agro-iot/iot2tangle.ayni/tree/main/esp32-http-sender#4-compile-and-download-the-firmware)
4. [Start Ayni App](https://github.com/Agro-iot/iot2tangle.ayni/tree/main/ayni_ui)