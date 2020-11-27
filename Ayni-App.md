The [Ayni App](https://github.com/Agro-iot/iot2tangle.ayni/tree/main/ayni_ui) allows farmers to **consolidate production data** in the **IOTA tangle** and generate **QR certificate labels** that can be attached to the product package. 

## 1. Selecting timeframe and characteristics.
the farmer has to select the parameters of planting and harvesting dates, seed type, growth medium, and location. 

![image](https://user-images.githubusercontent.com/53459292/100395475-116e0e00-300f-11eb-8e61-b1424428940f.png)

## 2. Generate QR Certificate.
The system will calculate the average production values of **soil humidity**, **air humidity**, **temperature**, **and pressure**; asking the farmer to generate a QR Certificate. 

![image](https://user-images.githubusercontent.com/53459292/100395482-1a5edf80-300f-11eb-907f-90ce39b58281.png)

When the option **Generate QR** is selected, the [Ayni2Tangle API](https://github.com/Agro-iot/iot2tangle.ayni/tree/main/ayni-api) kicks in to sign the average of the listed parameters in the tangle. A unique Hash is created, and the sent to Ayni App; from this moment, the production data is immutable and verifiable. Then, the hash is returned to Ayni App and added to a URL that will be part of the QR certificate.

![image](https://user-images.githubusercontent.com/53459292/100395388-b9cfa280-300e-11eb-9b05-da163b236e72.png)

## 3. Save QR Certificate
The image is downloaded automatically and the farmer can add it to the label.

![image](https://user-images.githubusercontent.com/53459292/100395503-319dcd00-300f-11eb-94b4-cfeac529e0a3.png)

## 4. Verify Certificate
Finally, the customer is able to verity the label information directly from the tangle.
![image](https://user-images.githubusercontent.com/53459292/100395562-70338780-300f-11eb-9219-ade9feb83271.png)

## 5. Next Steps
Feel free to stop by http://ayni.burgeons.ca:8000, and test out the User Interface. 
For the API you can check it at  http://ayni.burgeons.ca:4444
