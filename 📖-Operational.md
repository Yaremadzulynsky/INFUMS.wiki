# INFUMS Project Operational Manual

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. Installation and Setup](#2-installation-and-setup)
- [3. Operating Instructions](#3-operating-instructions)
- [4. Maintenance and Troubleshooting](#4-maintenance)
- [5. Operating Expenditures](#5-operating-expenditures)

## 1. Introduction

The Aeroradar project is designed to relay live flight data, such as altitude, pitch, velocity, etc., from an airborne drone to a database via a satellite connection. A website was also created to centralize all the data in one place for mission playback, general analysis, aircraft recovery, and live flight monitoring.

## 2. Installation and Setup

### 2.1 Installation

- Arrows should face toward the front of the plane. 
- The Blackbox should be placed in a location in which the GPS can lock onto its location. Ie. Put in the back of the plane where the structure is wood not metal as metal interferes with the GPS.
- The antenna should be placed on the outside of the airplane unless testing shows it can be mounted inside and communicate with the satellites successfully. The bottom of the antenna has a strong magnet and therefore is best mounted on the metal part of the airplane, however, testing needs to be conducted to properly secure it. 

## 3. Operating Instructions

### 3.1 Startup

1. Provide 12V to the red(+) and black(-) wires on the back of the Blackbox. 

2. Confirm that all colors are alternating at a high frequency on the diagnostic LED. This indicates the startup delay. If no lights flash, confirm that the power supply is providing 12 volts. If the power supply is providing 12 volts open the Blackbox and look to see if any lights are on or flashing on the Arduino MKR WiFi 1010. If not this indicates a power supply issue or wiring issue, confirm that all wiring is correct and the 5V line on the step-down converter is providing 5V. If so, confirm that the Arduino MKR WiFi 1010 wiring to the diagnostic LED is correct and that the LED has not been fried.

3. Following the startup delay, if the GPS did not achieve a fix before the startup delay was completed, then the diagnostic LED will blink blue @1hz for 5 minutes or until a GPS fix is achieved. This stage is skipped if a fix is acquired before it begins. If it continues to blink for a while this indicates that there is either strong magnetic interference caused by large metal structures or the Pixhawk 6C has failed to turn on. Open the Blackbox and look to see if there is a light flashing on the GPS. If not, the Pixhawk 6C failed to turn on and you must disconnect and connect the power wires at the Power 1 port on the Pixhawk 6C. Continue trying the above until the GPS lights turn on. If the GPS lights are on and a GPS fix cannot be acquired, this indicates interference and you must use your judgement to avoid large metal structures. Note: a green light on the GPS indicates that a GPS fix has been achieved.

4. Following the GPS fix confirmation, the diagnostic LED will blink red @1hz indicating that the Blackbox is attempting to send a bootup message via satellite. This will continue indefinitely until the transmission succeeds. When the transmission succeeds the diagnostic LED will blink green @10hz for 5 seconds. If the diagnostic LED is stuck blinking red @1hz this indicates a satellite transmission issue. This could be caused by an improper connection between the MMCX connector on the modem (ANT port) and the adapter inside the Blackbox or the SMA connector and the antenna on the outside of the Blackbox. Another reason a transmission could have failed is simply poor satellite signal or something blocking the antenna when it's transmitting. 

5. Once the bootup message is successfully transmitted the grey button that says timeout on the drone's data page will turn red and say send. From here you must select your chosen configuration (online/offline & upload interval) and click send. Note: You can configure the Blackbox at any time after the bootup message is received, however, the Blackbox will wait for 2 minutes for a configuration message following its transmission of the bootup message.

6. Following the bootup message transmission, the LED will blink yellow at a frequency of 1hz this indicates that the Blackbox is waiting to receive a configuration message. If the Blackbox receives a configuration message while it is waiting in this state it will begin a SBD session and try to download the message. When the transmission succeeds the diagnostic LED will blink green @10hz for 5 seconds. This state has a time limit of 2 minutes and therefore the diagnostic LED should not get stuck in this state. If the diagnostic LED is stuck in this state please refer to the "No Blinking" section below.

### 3.2 In Flight

There are 3 in-flight operating modes: blue (850ms) then white or red or purple (for 150ms). blue-white indicates that the Blackbox is functional and is adhering to the configured telemetry upload time interval. blue-purple indicates that the Blackbox is functional, but has not received a configuration message and therefore will upload at the default telemetry upload time interval. blue-red indicates that the Blackbox is functional, but has been configured not to upload data.

In-flight, when the Blackbox is uploading telemetry data, the diagnostic LED blinks purple @1hz until a successful transmission occurs, or 7 consecutive attempts have been made. If an attempt succeeds the diagnostic LED will blink green @10hz for 5 seconds and blink red @10hz for 5 seconds if it fails.

Note: The Blackbox is configurable during flight, however, if configured not to upload data, can miss future in-flight configuration updates due to poor satellite signal. Therefore, be careful when configuring not to upload data. 

### 3.3 Shutdown

The shutdown procedure is simple. Once the voltage or amperage drops too low the Blackbox will shutoff and will be ready for the next flight. 

### 3.4 Diagnostic LED

**No Blinking**

If the LED is stuck on a solid color or is stuck off that indicates that the microcontroller has crashed. Most likely a memory leak of sorts. To solve this issue, first, try opening the Blackbox and checking if the Arduino MKR WiFi 1010 onboard LED is blinking. If it is blinking, check the connections with the diagnostic LED. If all the connections are proper you likely need to replace the RGB LED. If it is not blinking, try clicking the reset button on the Arduino MKR WiFi 1010 or disconnecting its VIN line for a moment. If that doesn't work you will need to factory reset the board by double-clicking the reset button and then reflashing its firmware. If this issue persists, someone needs to look into the firmware to identify the issue and fix it.

**Blinking All Colors (Fast)**
```c++
// Initialize pins
setupPins();

// Setup serial communication
setupSerial();


// **Setup objects before async processes**
setupObjects();


//Set the rgbLED state to indicate that the program is currently within the start delay.
rgbLED.setState(RGBLED::START_DELAY);
while (millis() < startDelayMillis) {
    rgbLED.asyncRun();
    delay(100);
}
```
When all colors are alternating at a high frequency this indicates that the Blackbox is within the setup delay. During the setup delay the Blackbox is establishing a serial connection between the Arduino MKR WiFi 1010 and both the Pixhawk 6C and Iridium 9602N modem. If the diagnostic light is stuck in this state a problem occurred while establishing serial connections or while initializing the Iridium 9602N modem or Pixhawk 6c. Therefore, make sure the Pixhawk 6C is on by checking if the GPS light is on and also confirm that all wiring is correct.

**Blinking Blue (1hz)**

```c++
//Set the rgbLED state to indicate that the program is currently waiting for a GPS lock.
rgbLED.setState(RGBLED::WAITING_FOR_GPS_LOCK);
mavlink_message_t message;
do {
     mavlinkInterpreter.requestMavlinkMessage(MAVLINK_MSG_ID_GLOBAL_POSITION_INT);
     message = mavlinkInterpreter.receiveMavlinkMessage(MAVLINK_MSG_ID_GLOBAL_POSITION_INT);
     rgbLED.asyncLEDDelay(100);

     if (message.len != 0) {
        gpsLock = true;

     }
     if (millis() > startDelayMillis + gpsLockTimeoutMillis) {
         break;
     }
} while (message.len == 0);
```
When the LED is blinking blue at a frequency of 1hz this indicates that the Blackbox is waiting for the Pixhawk 6C to establish a GPS fix. If the diagnostic LED is stuck in this state make sure that the GPS wire is plugged into the Pixhawk and that the GPS light is on. If the GPS light does not turn solid green or blink green, the GPS is having trouble acquiring a fix. This could be caused by magnetic interference and the Blackbox should be moved to a new location preferably away from a large metal structure. 

**Blinking Red (1hz)**

```c++
 //Set the rgbLED state to indicate that the program is currently attempting to send a boot up message.
    rgbLED.setState(RGBLED::SENDING_BOOTUP_MESSAGE);
    // Try to send boot up message until it is successfully sent
    while (!iridium9602N.sendBootUpMessage()) {
        rgbLED.asyncRun();
        delay(100);
    }
```

When the LED is blinking red at a frequency of 1hz this indicates that the Blackbox is trying to send a bootup message via the Iridium 9602N modem. This state will continue indefinitely until a transmission succeeds. If the diagnostic LED is stuck in this state this indicates a satellite transmission issue. This could be caused by an improper connection between the MMCX connector on the modem (ANT port) and the adapter inside the Blackbox or the SMA connector and the antenna on the outside of the Blackbox. Another reason a transmission could have failed is simply poor satellite signal or something blocking the antenna when its transmitting. 

**Blinking Yellow (1hz)**

```c++
//Set the rgbLED state to indicate that the program is currently attempting to receive a configuration message.
rgbLED.setState(RGBLED::SEND_RECEIVE_CONFIG);

//create a response packet
ConfigResponsePacket responsePacket;
responsePacket.GPSFix = gpsLock;
while (!iridium9602N.receiveConfigurationMode(responsePacket, uploadData, uploadIntervalMillis)) {
    rgbLED.asyncRun();

    //break out of the loop if the configTimoutMillis has been reached
    if (millis() > startDelayMillis + gpsLockTimeoutMillis + configTimoutMillis) {
        break;
    }
    delay(100);
}

```

When the LED is blinking yellow at a frequency of 1hz this indicates that the Blackbox is waiting to receive a configuration message. This state has a time limit of 2 minutes and therefore should not get stuck in this state. If the diagnostic LED is stuck in this state please refer to the "No Blinking" section.

**Blinking Purple (1hz)**
```c++
rgbLED.setState(RGBLED::SENDING_TELEMETRY);
// Get the length of each message and create a buffer for each
uint16_t attitudeLen = mavlink_msg_get_send_buffer_length(&attitudeMsg);
uint16_t globalPositionIntLen = mavlink_msg_get_send_buffer_length(&globalPositionIntMsg);
uint8_t attitudeBuffer[attitudeLen];
uint8_t globalPositionIntBuffer[globalPositionIntLen];


// Insert each message into the buffer created above
mavlink_msg_to_send_buffer(attitudeBuffer, &attitudeMsg);
mavlink_msg_to_send_buffer(globalPositionIntBuffer, &globalPositionIntMsg);

// Calculate the total length and create a combined buffer
uint16_t combinedLen = attitudeLen + globalPositionIntLen;
uint8_t combinedBuffer[combinedLen];

// Copy the contents of both buffers into the combined buffer
memcpy(combinedBuffer, attitudeBuffer, attitudeLen);
memcpy(combinedBuffer + attitudeLen, globalPositionIntBuffer, globalPositionIntLen);

// Reset the flags
attitudeInQueue = false;
globalPositionIntInQueue = false;

// Push the combined buffer to the satellite
pushViaSatellite(combinedBuffer, combinedLen);
```

When the LED is blinking purple at a frequency of 1hz this indicates that the Blackbox is trying to send a telemetry message via satellite. This state is limited to 7 satellite transmition attempts.

**Blinking Red (10hz)**
```c++
    //Parse the message from the Iridium 9602N and determine the appropriate action/state. Then reset the previous state.
if (message.startsWith("Waiting for SBDIX retry...")) {
    rgbLED.setState(RGBLED::IN_FLIGHT_SBD_FAILED);
    rgbLED.asyncLEDDelay(5000);
    rgbLED.setState(prevState);
} 
```
When the LED is blinking red at a frequency of 10hz this indicates that the Blackbox has failed to transmit a satellite message. This could be caused by an improper connection between the MMCX connector on the modem (ANT port) and the adapter inside the Blackbox or the SMA connector and the antenna on the outside of the Blackbox. Another reason a transmission could have failed is simply poor satellite signal or something blocking the antenna when it's transmitting. If the transmission attempts have not exceeded 7, the Blackbox will attempt to retransmit the message. This state should stay on for no longer than 10 seconds.


**Blinking Green (10hz)**
```c++
    //Parse the message from the Iridium 9602N and determine the appropriate action/state. Then reset the previous state.
if (message.startsWith("SBDIX success")) {
    rgbLED.setState(RGBLED::IN_FLIGHT_SBD_SUCCESS);
    rgbLED.asyncLEDDelay(5000);
    rgbLED.setState(prevState);
}
```

When the LED is blinking green at a frequency of 10hz this indicates that the Blackbox has succeeded in transmitting a satellite message. This state should stay on for no longer than 10 seconds.

**Blinking Blue (850ms) then White (150ms)**

```c++
if (iridium9602N.configReceived && uploadData) {
        rgbLED.setState(RGBLED::IN_FLIGHT);
}
```

When the LED is alternating between blue for 850ms and then white for 150ms this indicates that the Blackbox has received a configuration message setting an upload interval and is ready for flight or is flying.

**Blinking Blue (850ms) then Red (150ms)**

```c++
if (iridium9602N.configReceived && !uploadData) {
        rgbLED.setState(RGBLED::IN_FLIGHT_NO_UPLOAD);
}
```

When the LED is alternating between blue for 850ms and then purple for 150ms this indicates that the Blackbox did not receive a configuration message before the configuration timeout and is running on the default configuration uploading at an interval of 2 minutes. In this case, the Blackbox is still ready for flight as it can continue receiving configuration messages in the air or continue on the default upload interval. 

**Blinking Blue (850ms) then Purple (150ms)**

```c++
if (!iridium9602N.configReceived) {
    rgbLED.setState(RGBLED::IN_FLIGHT_DEFAULT);
}
```

When the LED is alternating between blue for 850ms and then red for 150ms this indicates that the Blackbox received a configuration message to off its telemetry uploads.

(Add more steps as needed)

## 4. Maintenance

This section provides guidance on routine maintenance and troubleshooting common issues that may arise during operation.

### 4.1 Routine Maintenance

- Purchase Iridium line rental (Rock 7) every month.
- Purchase Rock 7 satellite credits when required.

## 5. Operating Expenditures
### 5.1 Rock7
1. Monthly Iridium line rental cost
2. [Message credit cost (pay-as-you-go plan)](https://docs.rockblock.rock7.com/docs/iridium-contract-costs)
### 5.2 Firebase
1. [Blaze Payment Plan](https://firebase.google.com/pricing)