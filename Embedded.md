# Project Structure
```css
src/
│
├── AsyncScheduler/
│   ├── AsyncScheduler.cpp
│   ├── AsyncTimeScheduler.h
│
├── ConfigResponsePacket/
│   ├── ConfigResponsePacket.cpp
│   ├── ConfigResponsePacket.h
│
├── DiagnosticTools/
│   ├── GlobalDiagnosticLED.h
│   ├── LED.cpp
│   ├── LED.h
│   ├── RGBLED.cpp
│   ├── RGBLED.h
│
├── Iridium9602N/
│   ├── Iridium9602N.cpp
│   ├── Iridium9602N.h
│   ├── Iridium9602NMock.cpp
│   ├── Iridium9602NMock.h
│
├── MavlinkInterpreter/
│   ├── MavlinkInterpreter.cpp
│   ├── MavlinkInterpreter.h
│
├── main.cpp
└── main.h

```

# Modules/Classes
## AsyncScheduler
This module is responsible for scheduling and managing asynchronous tasks. It contains the following files:

* AsyncScheduler.cpp: The implementation of the asynchronous scheduler.
* AsyncTimeScheduler.h: The header file containing the declarations for the asynchronous scheduler.

### Usage
To use the AsyncTimeScheduler class, include the header file and create an instance with the desired interval and function to execute. Then, call the run() method regularly in your main loop or other suitable location.

#### Example
```c++
#include "AsyncTimeScheduler.h"
    AsyncTimeScheduler *scheduler;

void myFunction() {
    // Your code here
    Serial.println("Scheduler Triggered...");
}

void setup() {
    // Initialize your code
    scheduler = new AsyncTimeScheduler(1000, myFunction);// Create a scheduler to run myFunction every 1000 ms
}

void loop() {
    scheduler.run(); // Execute the scheduler's run method
}

```

## ConfigResponsePacket
This class is responsible for creating a response string with a specific format. The `createResponse()` method generates a response string that begins with "config,". The method can be extended to include more information in the response if needed. It consists of the following files:

* ConfigResponsePacket.cpp: The implementation of the configuration response packet.
* ConfigResponsePacket.h: The header file containing the declarations for the configuration response packet.

### Usage
To use the `ConfigResponsePacket` class, include the header file and create an instance. Call the `createResponse()` method with the necessary parameters to generate the formatted response string.

#### Example
```c++
#include "ConfigResponsePacket.h"

void setup() {
    // Initialize your code
}

void loop() {
    ConfigResponsePacket packet;
    bool gpsFix = true; // Replace with actual GPS fix status
    String response = packet.createResponse(gpsFix);
    Serial.println(response); // Print the formatted response string
}

```
## DiagnosticTools

This class is responsible for controlling an RGB LED with multiple colors and states. The class provides methods for turning individual colors on or off, toggling colors, and setting the LED state. The LED can be in one of several states, each associated with a specific blinking pattern. The `asyncRun()` method is responsible for executing the blinking pattern based on the current state. Additionally, the class provides an asynchronous delay method to run the LED pattern for a specified duration. It includes the following files:

* GlobalDiagnosticLED.h: The header file containing declarations for the global diagnostic LED.
* LED.cpp: The implementation of the basic LED functionality.
* LED.h: The header file containing declarations for the basic LED functionality.
* RGBLED.cpp: The implementation of the RGB LED functionality.
* RGBLED.h: The header file containing declarations for the RGB LED functionality.

### Usage

To use the `RGBLED` class, include the header file and create an instance with the desired pins for red, green, and blue colors, as well as the starting state. Call the color-specific methods to turn colors on or off, and use the `setState()` method to change the LED state. Execute the `asyncRun()` method in your main loop to update the LED pattern based on the current state.

#### Example

```cpp
#include "RGBLED.h"

void setup() {
    // Initialize your code
    RGBLED led(RED_PIN, GREEN_PIN, BLUE_PIN, RGBLED::States::START_DELAY); // Replace with actual pin numbers
}

void loop() {
    // Update the LED state if needed, e.g., based on an event or condition
    led.setState(RGBLED::States::IN_FLIGHT);

    // Execute the LED pattern based on the current state
    led.asyncRun();
}
```

### Blinking Patterns

Blinking patterns are contained within the RGBLED.h file. 

#### Example
```c++
/**
     * The LED pattern that is run when the Blackbox is sending a bootup message.
     * \Pattern The LED blinks red at 1Hz.
     */
    struct SendingBootupMessage : LEDPattern {
        void run(RGBLED rgbLED) override {
            switch (blinkIndex % 2) {
                case 0:
                    if (millis() - lastBlink > 500) {
                        rgbLED.redOff();
                        lastBlink = millis();
                        blinkIndex++;
                    }

                    break;
                case 1:
                    if (millis() - lastBlink > 500) {
                        rgbLED.redOn();
                        lastBlink = millis();
                        blinkIndex++;
                    }
                    break;
            }
        }
    };


```

## Iridium9602N
This class provides functionality for handling communication with the Iridium satellite modem. The class allows you to insert MAVLink messages into a satellite queue, verify and push the messages out of the queue to the satellite, and receive and parse configuration messages from the server. It also provides functionality for sending a bootup message to the server, setting up the modem, and checking the signal quality of the modem. It includes the following files:

* Iridium9602N.cpp: The implementation of the Iridium 9602N satellite transceiver.
* Iridium9602N.h: The header file containing declarations for the Iridium 9602N satellite transceiver.
* Iridium9602NMock.cpp: The mock implementation of the Iridium 9602N satellite transceiver for testing purposes.
* Iridium9602NMock.h: The header file containing declarations for the mock Iridium 9602N satellite transceiver.

### Usage

To use the `Iridium9602N` class, include the header file and create an instance with the desired UART, sleep pin, and ring pin. Then, call the methods as needed in your main code.

#### Example

```cpp
#include "Iridium9602N.h"

// Create an instance of the Iridium9602N class
Iridium9602N iridium(uart, sleepPin, ringPin);

void setup() {
    // Initialize the Iridium9602N module
    iridium.setup();
}

void loop() {

    // Define a mavlink_message_t
    mavlink_message_t msg(...);

    // Insert MAVLink messages into the satellite queue
    iridium.insertIntoSatQueue(msg);

    // Verify and push out satellite queue
    iridium.verifyAndPushOutSatQueue();
}
```

### Methods
* `void setup()`: Sets up the Iridium9602N module.
* `void insertIntoSatQueue(mavlink_message_t msg)`: Inserts a MAVLink message (Position or Attitude) into the satellite queue.
* `bool verifyAndPushOutSatQueue()`: Verifies if there are both attitude and position messages in the satellite queue and if so, pushes them out to the server. Returns true if the messages were sent, false otherwise.
* `int pushViaSatellite(uint8_t *buffer, uint16_t bufferLength)`: Pushes a buffer of data to the server via satellite and is sent as a binary packet. Returns the number of bytes sent, -1 if the message is too long.
* `bool receiveConfigurationMode(ConfigResponsePacket &response, bool &uploadData, long &uploadIntervalMillis)`: Receives a settings configuration mode packet from the server. This packet is then parsed and the response is sent back to the server. Returns true if the packet was received/sent successfully, false otherwise.
* `bool sendBootUpMessage()`: Sends a boot-up message to the server to indicate that the device has started. Returns true if the message was sent successfully, false otherwise.

## MavlinkInterpreter
This class simplifies the process of requesting, receiving, and decoding MAVLink messages from a Pixhawk flight controller via an Arduino. The class establishes a serial connection with the Pixhawk, sends requests for specific MAVLink messages, receives the messages, and decodes them into human-readable formats. It supports MAVLink messages with IDs 30 (ATTITUDE) and 33 (GLOBAL_POSITION_INT), converting their data into JSON-like strings. It includes the following files:

* MavlinkInterpreter.cpp: The implementation of the Mavlink interpreter.
* MavlinkInterpreter.h: The header file containing declarations for the Mavlink interpreter.

### Usage

To use the `MavlinkInterpreter` class, include the header file and create an instance with the desired baud rate for the serial connection. Request the MAVLink messages you want to receive by calling the `requestMavlinkMessages()` or `requestMavlinkMessage()` methods. In your main loop, call the `receiveMavlinkMessages()` method to receive the requested messages, and use the `toANSI()` method to convert them into human-readable JSON-like strings.

#### Example

```cpp
#include "MavlinkInterpreter.h"

MavlinkInterpreter mavlinkInterpreter(57600);

void setup() {
  std::vector<uint8_t> messageIDs = {MAVLINK_MSG_ID_ATTITUDE, MAVLINK_MSG_ID_GLOBAL_POSITION_INT};
  mavlinkInterpreter.requestMavlinkMessages(messageIDs);
}

void loop() {
  std::vector<mavlink_message_t> messages = mavlinkInterpreter.receiveMavlinkMessages();
  for (mavlink_message_t msg : messages) {
    Serial.println(mavlinkInterpreter.toANSI(msg));
  }
}
```

### Methods

- `MavlinkInterpreter(long baudRate)`: Initializes the serial connection between the Arduino and Pixhawk with the specified baud rate.
- `void requestMavlinkMessages(std::vector<uint8_t> messageIDs)`: Requests multiple MAVLink messages by their IDs.
- `void requestMavlinkMessage(uint8_t messageID)`: Requests a single MAVLink message by its ID.
- `String toANSI(mavlink_message_t msg)`: Converts a MAVLink message into a human-readable JSON-like string.
- `std::vector<mavlink_message_t> receiveMavlinkMessages()`: Receives the requested MAVLink messages and returns them in a vector.
- `mavlink_message_t receiveMavlinkMessage(uint32_t messageID)`: Receives a single MAVLink message by its ID.


## Main Files
* main.cpp: The main entry point of the application.
* main.h: The header file containing declarations for the main entry point.

This Arduino code is designed for a Blackbox module that communicates with the Iridium satellite network and a Pixhawk flight controller. It collects flight data such as attitude and global position from the Pixhawk, processes it, and periodically sends it via the Iridium network. The code also handles communication with the Iridium 9602N satellite modem, processing of incoming configuration messages, and control of the onboard RGB LED for status indication.

### Usage

To use this code, you should include the main header file and upload the sketch to your Arduino MKR. Make sure to connect the Iridium 9602N satellite modem and Pixhawk flight controller to the appropriate pins on the Arduino MKR board.

### Functions

- `setupPins()`\
  Initializes pins on the Arduino MKR that correspond to the Iridium 9602N and Pixhawk 6C.

- `setupSerial()`\
  Sets up serial communication between the Arduino MKR and the Iridium 9602N, and between the Arduino MKR and the Pixhawk flight controller.

- `setupObjects()`\
  Sets up objects that are used in the program such as the MavlinkInterpreter and the Iridium9602N.

- `setupAsyncProcesses()`\
  Sets up async processes, including:
  - Parsing and queuing Mavlink messages
  - Requesting Mavlink messages
  - Blinking the MKR LED
  - Receiving configuration messages from the Iridium 9602N

- `interpretIridiumMessage(String &message)`\
  Interprets Iridium error and success messages and sets the appropriate diagnostic LED states.

- `ISBDCallback()`\
  Callback function for the Iridium modem. This function is used in the IridiumSBD library NOT the Iridum9602N file. 

### Setup

In the `void setup()` function, the following tasks are performed to initialize the Blackbox module:

1. Initialize the pins on the Arduino MKR using `setupPins()`.
2. Set up serial communication between the Arduino MKR and the Iridium 9602N, and between the Arduino MKR and the Pixhawk flight controller using `setupSerial()`.
3. Set up objects that are used in the program with `setupObjects()`.
4. Set up async processes, including:
   - Parsing and queuing Mavlink messages
   - Requesting Mavlink messages
   - Blinking the MKR LED
   - Receiving configuration messages from the Iridium 9602N
   using `setupAsyncProcesses()`.
5. Requesting Mavlink messages.

### Main Loop

The main loop of the program handles the following tasks:
- Blinking the MKR LED every 1000 ms
- Requesting Mavlink messages every 10000 ms
- Parsing and queuing Mavlink messages into the Iridium9602N object
- Attempting to send telemetry messages via the Iridium 9602N based on the specified interval
- Receiving configuration messages from the Iridium 9602N when availiable
- Updating the RGB LED based on the current operational state of the Blackbox module

### Dependencies

This code depends on the following other files:
- Iridium9602N
- MavlinkInterpreter
- AsyncTimeScheduler
- RGBLED
- GlobalDiagnosticLED

