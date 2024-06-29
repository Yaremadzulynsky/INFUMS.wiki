
## Parts List:
* [Pixhawk 6C](https://www.amazon.ca/dp/B0BH4SNNR5?psc=1&ref=ppx_yo2ov_dt_b_product_details)
* [SMA to MMCX Extension Cable](https://www.amazon.ca/dp/B091TGHQ3Q?psc=1&ref=ppx_yo2ov_dt_b_product_details)
* [12V to 5V 3A 15W Waterproof Micro Buck Volt Converter DC-DC](https://www.amazon.ca/gp/product/B00C63TLCC/ref=ppx_yo_dt_b_asin_title_o06_s00?ie=UTF8&psc=1)
* [Molex PicoBlade 1.25mm Pitch to Dupont 2.54mm Pitch](https://www.amazon.ca/gp/product/B0BMDNQWF7/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)
* [Iridium 9602N Transceiver](https://www.groundcontrol.com/us/product/iridium-9602n-transceiver/)
* [External Iridium Helical Antenna (1.5m)](https://www.groundcontrol.com/us/product/external-iridium-helical-antenna-1-5m/)
* [Arduino MKR WiFi 1010](https://store-usa.arduino.cc/products/arduino-mkr-wifi-1010?selectedStore=us)
* [RGB LED (Common Cathode)](https://www.digikey.ca/en/products/detail/kingbright/WP154A4SUREQBFZGC/3084119?utm_adgroup=Optoelectronics&utm_source=google&utm_medium=cpc&utm_campaign=Shopping_Supplier_Kingbright_0754_Co-op&utm_term=&productid=3084119&gclid=CjwKCAjw9J2iBhBPEiwAErwpeZ-GPdu-S4YJ8obVcyRAxEqf7SlSAqQ3SE5w1e5b1C7-ko_CZTIK_hoCL4AQAvD_BwE)


## 1. Enclosure and Components
<img width="1475" alt="Screenshot 2023-04-18 at 11 13 38 AM" src="https://user-images.githubusercontent.com/60479922/232826255-5f359694-77ee-4f6f-8ec0-1bcfd552fe30.png">

**The above CAD screenshot does not include the MMCX to SMA adapter, the antenna and the 12v-5v converter**

### 1.1 Enclosure
<img width="579" alt="Screenshot 2023-04-18 at 11 26 36 AM" src="https://user-images.githubusercontent.com/60479922/232826032-08c92777-2696-412f-b28b-30791788e167.png">

<img width="1011" alt="Screenshot 2023-04-18 at 11 25 44 AM" src="https://user-images.githubusercontent.com/60479922/232825807-d979b545-705b-4223-81d6-cd188538c9cf.png">

The enclosure was created to house the black box components. It was designed to be as modular as possible. All mounting holes are snap-fit with M4 hex bolts or 3D-printed M4 standoffs. The enclosure was printed on an Ender 3 Pro using PLA and all STEP files are included within the repository.


### 1.2 Hex Standoffs
<img width="762" alt="Screenshot 2023-04-20 at 12 05 31 PM" src="https://user-images.githubusercontent.com/60479922/233423796-36e104f2-7fac-48cb-b45f-8ae5994566b6.png">


The 3D-printed M4 hex standoffs were created to raise the components above the platform. It should be noted that considerable force is required to fit the standoffs into the mounting holes.

### 1.3 Stepdown Converter
![51SsbqSlsQL](https://user-images.githubusercontent.com/60479922/233424615-08901958-a380-42bb-b9e5-d812d6856aa7.jpg)
S]

The step-down converter is required to convert the aircraft 12V into 5V. It should be noted that the converter's maximum current output is 3 amps to protect the Iridium 9602N from a power surge as recommended in the datasheet.

### 1.4 Pixhawk 6C & Casing/Vibration Mount & GPS Mount

<img width="915" alt="Screenshot 2023-04-18 at 11 20 35 AM" src="https://user-images.githubusercontent.com/60479922/232824255-dbe5ae84-7307-4f62-aa2b-23e2bd868467.png">

<img width="1006" alt="Screenshot 2023-04-18 at 11 22 51 AM" src="https://user-images.githubusercontent.com/60479922/232824962-ee74fc79-0e2e-4f8e-b98c-646f2a3fa4f3.png">

<img width="905" alt="Screenshot 2023-04-20 at 12 36 44 PM" src="https://user-images.githubusercontent.com/60479922/233431437-b97a4fe5-fd5f-4608-9bc9-0e8574ebcd17.png">
<img width="1509" alt="Screenshot 2023-03-04 at 5 03 55 PM" src="https://user-images.githubusercontent.com/60479922/233431865-bfaed593-3089-4b25-9a23-457870f30311.png">
<img width="1506" alt="Screenshot 2023-03-04 at 5 04 02 PM" src="https://user-images.githubusercontent.com/60479922/233431868-a03d3c93-13ab-4b2e-b9ef-e1b33dbd54ab.png">



The Pixhawk 6C provides all telemetry data. The Pixhawk is suspended via elastics to dampen high-frequency vibrations which distort IMU measurements. The GPS is held in its casing via press-fit.

### 2.5 Iridium 9602N & Casing & Antenna

<img width="1005" alt="Screenshot 2023-04-18 at 11 24 17 AM" src="https://user-images.githubusercontent.com/60479922/232825531-bf72cabd-83f1-4a25-85db-3fd12ffc4cdc.png">


The Iridium 9602N communicates with the Iridium constellation of satellites to stream telemetry data anywhere on the planet continuously. It does so using a specific antenna found in the parts list. Note that the Iridium 9602N has 2 MMCX ports. One is for GPS and one is for the antenna (Ant). MMCX ports are not rated for the voltage needed for the antenna port to function properly. Therefore, the antenna requires an adapter MMCX-SMA. The GPS port is currently not in use but should be used to provide another data source as every Iridium SBD transmission includes the transmission coordinates. Without an external GPS antenna, these coordinates cannot provide accurate location data.

### 2.6 Arduino MKR WiFi 1010 & Casing

<img width="1000" alt="Screenshot 2023-04-18 at 11 21 41 AM" src="https://user-images.githubusercontent.com/60479922/232824555-bf71601a-1af0-4152-8666-bcac8980a467.png">
<img width="1512" alt="Screenshot 2023-03-04 at 5 03 47 PM" src="https://user-images.githubusercontent.com/60479922/233431918-91c57663-90d6-44ea-884d-0c3df76bc2a6.png">


The Arduino MKR WiFi 1010 processes the telemetry data and manages communication with the Iridium 9602N modem. It also provides a flexible platform for implementing additional features and capabilities, such as remote control or data processing.

