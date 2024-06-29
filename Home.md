# Blackbox System

The goal of the R&D project was to design a physical black box system which could be mounted on a drone and relay live flight data, such as altitude, pitch, velocity, etc, from an airborne drone to a database via a satellite connection. In addition, a website was created to centralize all the data in one place for mission playback, general analysis, and live flight monitoring. 

## 1. Product Overview

<img width="1032" alt="Screenshot 2023-04-30 at 4 00 19 PM" src="https://user-images.githubusercontent.com/60479922/235373774-931c5e4f-babc-4ec3-9313-546d6e9a727d.png">

**The diagram above shows an in-depth view of what each major component of the system does**

**The Backbox utilizes 3 mediums of communication: serial, satellite (Short Burst Data) and HTTP/API requests.**

1. Serial communication is utilized by the Arduino MKR WiFi 1010, Pixhawk 6C and Iridium 9602N in order to communicate onboard the Backbox.

2. Satellite communication is used to connect the Blackbox to the website. It allows for bidirectional communication which includes configuring the Blackbox, sending the bootup message and uploading telemetry data.

3. HTTP/API requests are utilized to connect Rock 7, Firebase and the website in order to share data.

### 1.1 Key Features

- Global connectivity
- Flight logging and playback
- Live flight tracking
- Modular design

### 1.2 Components

#### 1.2.1 Iridium 9602N

The Iridium 9602N is a compact, versatile satellite modem for global communication. It operates on the Iridium satellite network, providing reliable, low-latency data transmission in remote areas.

#### 1.2.2 Arduino MKR WiFi 1010

The Arduino MKR WiFi 1010 is a compact, versatile development board that combines the functionality of the Arduino Zero with WiFi and Bluetooth connectivity.

#### 1.2.3 Housing

The housing consists of 3D printed casings for the Iridium 9602N modem, Arduino MKR WiFi 1010, Pixhawk 6C, and an overall enclosure.

#### 1.2.4 Pixhawk 6C

The Pixhawk 6C is an advanced, open-source autopilot system designed for drones and other unmanned aerial vehicles (UAVs).

### 1.5 Improvements

* A more cost-effective method of collecting data would be using a generic sensor array with a microcontroller.
* Design and order a PCB to simplify production.
* Use Chartly.js to create graphs on mission playback.
