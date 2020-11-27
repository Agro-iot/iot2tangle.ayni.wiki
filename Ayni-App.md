The [Ayni App](https://github.com/Agro-iot/iot2tangle.ayni/tree/main/ayni_ui) allows farmers to consolidate production data in the tangle and generate QR certificate labels that can be attached to the product package. 

First, the farmer has to select parameters of planting and harvesting dates, seed type, growth medium, and location. 

![image](https://user-images.githubusercontent.com/53459292/100395475-116e0e00-300f-11eb-8e61-b1424428940f.png)

Second, the system will calculate the average production values of **soil humidity**, **air humidity**, **temperature**, **and pressure**; allowing the farmer to generate a QR code. 

When the option **Generate QR** is selected, the [Ayni2Tangle API](https://github.com/Agro-iot/iot2tangle.ayni/tree/main/ayni-api) kicks in to sign the average of the listed parameters in the tangle. A unique Hash is created, and the sent to Ayni App; from this moment, the production data is immutable and verifiable. hash to a URL that will be part of the QoR certificate.

![image](https://user-images.githubusercontent.com/53459292/100395482-1a5edf80-300f-11eb-907f-90ce39b58281.png)

Then confirms the data to sign it in the tangle. The will send the message to the tangle and return a HASH.

Then, the QR Code feature will add the HASH from the tangle and the message sent to the tangle with the average values to create a QR Code that can be used for Package Lableing.

![image](https://user-images.githubusercontent.com/53459292/100395388-b9cfa280-300e-11eb-9b05-da163b236e72.png)

![image](https://user-images.githubusercontent.com/53459292/100395503-319dcd00-300f-11eb-94b4-cfeac529e0a3.png)

Finally the customer is able to verity the label information directly from the tangle.
![image](https://user-images.githubusercontent.com/53459292/100395562-70338780-300f-11eb-9219-ade9feb83271.png)

Feel free to stop by http://ayni.burgeons.ca:8000 and test out the User Interface. For the API you can check it at  http://ayni.burgeons.ca:4444
