# Cloud Functions
## receiveRockBlockMessage Function

The `receiveRockBlockMessage` Cloud Function is an asynchronous function that handles incoming HTTP requests and responses. It processes the RockBlock message, converts the message data into a readable format, and pushes it to the Firebase Realtime Database.
```typescript
exports.receiveRockBlockMessage = functions.https.onRequest(async (req, res) => {
    // Function implementation
});
```
### How It Works
1. The function receives an HTTP request containing a RockBlock message.
2. It checks if the message data is valid and extracts telemetry data from it.
3. The telemetry data is converted into a readable format.
4. The data is pushed to the Firebase Realtime Database.

## proxyRock7API Function
The `proxyRock7API` function acts as a proxy for sending requests to the Rock7 API. It accepts incoming HTTP requests, forwards them to the Rock7 API, and returns the API response. It is required to avoid a CORS javascript error.

```typescript
exports.proxyRock7API = functions.https.onRequest(async (req, res) => {
    // Function implementation
});
```
### How It Works
1. The function receives an HTTP request containing the necessary query parameters, such as modemIMEI, hexString, usernameEncoded, usernameNonEncoded, and password.
2. It then checks if all required query parameters are present. If any are missing, it sends an error response with a status code of 400 and a message indicating the missing required query parameters.

3. If all required query parameters are present, the function sends an API request to the Rock 7 API and returns code 200.

# Mock Data Upload

This part of the project was designed to fetch and mock flight data from an external API. However, due to the cost of maintaining live data on the site, this approach was not ultimately used. Instead, this section provides an overview of the implementation details for reference.

### Overview

The implementation involves:
1. Fetching airplane data from an API.
2. Formatting and uploading the data to Firebase.
3. Managing request rate limits using Bottleneck.
4. Providing a CLI interface for manual operations.

### Key Components

#### Environment Configuration

Environment variables are loaded from a .env file to keep sensitive information secure.

```typescript
import { config } from "dotenv";
config();
```

#### Firebase Initialization

Firebase is initialized with configuration from environment variables.

```typescript
import { initializeApp } from "firebase/app";
import { getDatabase } from "firebase/database";

const firebaseConfig = process.env.FIREBASE_CONFIG ? JSON.parse(process.env.FIREBASE_CONFIG) : {};
const app = initializeApp(firebaseConfig);
const database = getDatabase(app);
```

#### Rate Limiting with Bottleneck

Bottleneck is used to manage API request limits and handle various events such as errors, retries, and reservoir depletion.

```typescript
import Bottleneck from "bottleneck";

const limiter = new Bottleneck({
  minTime: 1000,
  maxConcurrent: 1,
  reservoir: 28,
  reservoirRefreshAmount: 28,
  reservoirRefreshInterval: 60 * 60 * 24 * 1000,
});

// Event listeners for limiter
limiter.on("error", (error) => { console.error("Error occurred:", error); });
limiter.on("retry", (error, jobInfo) => { console.log("Job retry:", jobInfo); console.error("Retry error:", error); });
limiter.on("depleted", () => { console.warn("Reservoir depleted"); });
limiter.on("dropped", (droppedJob) => { console.error("Job dropped due to rate limiting:", droppedJob); });
```

#### CLI Interface

The CLI interface allows manual control and monitoring of the transmission process.

```typescript
import readline from "readline";

// Create readline interface for CLI input
const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout,
});

rl.setPrompt("Enter command: ");
rl.prompt();

// Event listener for CLI input lines
rl.on("line", async (line) => {
  const [command, ...args] = line.trim().split(" ");
  switch (command) {
    case "update":
      await updateTransmission();
      console.log("Transmission updated");
      break;
    case "exit":
      console.log("Exiting...");
      rl.close();
      process.exit(0);
    case "status":
      console.log("CLI is running");
      break;
    case "next":
      showNextTransmissionTime();
      break;
    case "setHex":
      if (args.length === 1) {
        airplaneHex = args[0];
        console.log(\`Airplane hex set to \${airplaneHex}\`);
      } else {
        console.log("Usage: setHex <hex_code>");
      }
      break;
    case "set":
      if (args.length === 1) {
        const newInterval = parseInt(args[0], 10);
        if (!isNaN(newInterval) && newInterval >= 1) {
          setTransmissionInterval(newInterval);
          console.log(\`Transmission interval set to \${newInterval} minutes\`);
        } else {
          console.log("Invalid interval. Please enter a number greater than or equal to 1.");
        }
      } else {
        console.log("Usage: set <interval_in_minutes>");
      }
      break;
    default:
      console.log(\`Unknown command: \${line.trim()}\`);
      break;
  }
  rl.prompt();
});
```

#### Transmission Management

Functions to manage and schedule transmissions.

```typescript
let prevLanded = false;
let landed = false;
const maxTransmissions = 1000;
let transmissionCount = 0;
let transmissionInterval = 20 * 60 * 1000; // Default interval (20 minutes)
let nextTransmissionTime = 0;
let airplaneHex = "4b187a";
let intervalHandle;
const transmissionTimestamps = [];

// Function to update transmission with latest airplane data
async function updateTransmission() {
  const now = Date.now();
  const fifteenMinutes = 5 * 60 * 1000;
  const recentTransmissions = transmissionTimestamps.filter(
    (timestamp) => now - timestamp < fifteenMinutes
  );

  if (recentTransmissions.length > 10) {
    console.log("More than 10 transmissions detected in the past 5 minutes. Exiting...");
    process.exit(0);
    return;
  }

  transmissionTimestamps.push(now);
  while (transmissionTimestamps.length > maxTransmissions) {
    transmissionTimestamps.shift();
  }

  if (transmissionCount >= maxTransmissions) {
    console.log("Max transmissions reached! Exiting...");
    process.exit(0);
    return;
  }
  transmissionCount++;
  prevLanded = landed;

  const response = await limitGetAirplaneData(airplaneHex);
  let data;
  if (response.data.ac === undefined) {
    data = response.data;
  } else if (response.data.ac[0] !== undefined) {
    data = response.data.ac[0];
  }
  console.log("data: ", response.data);

  if (data === undefined || data.alt_baro === "ground") {
    console.log("Plane not flying");
    landed = true;
    if (prevLanded !== landed) {
      console.log("Landed status changed to: ", landed);
      updateTransmission();
    }
  } else {
    if (data !== "error") {
      landed = false;
      const formattedData = formatData(data);
      uploadToFirebase(formattedData, ref(database, \`Live/\${formattedData.droneID}\`));
    }
  }
}

// Function to schedule the next transmission
function scheduleNextTransmission() {
  if (intervalHandle) {
    clearTimeout(intervalHandle);
  }
  nextTransmissionTime = Date.now() + transmissionInterval;
  intervalHandle = setTimeout(async () => {
    await updateTransmission();
    console.log("Scheduled transmission updated");
    scheduleNextTransmission();
  }, transmissionInterval);
}

// Function to set the transmission interval
function setTransmissionInterval(minutes) {
  transmissionInterval = minutes * 60 * 1000;
  scheduleNextTransmission();
}

// Function to show the time remaining until the next transmission
function showNextTransmissionTime() {
  const now = Date.now();
  const remainingTime = nextTransmissionTime - now;
  const minutes = Math.floor(remainingTime / 60000);
  const seconds = Math.floor((remainingTime % 60000) / 1000);
  console.log(\`Time until next transmission: \${minutes} minutes and \${seconds} seconds\`);
}
```

#### API Interaction

Functions to interact with the airplane data API.

```typescript
import axios, { AxiosRequestConfig, AxiosResponse } from "axios";

// Function to get airplane data from the API
async function getAirplaneData(hex) {
  let options;
  if (landed) {
    options = {
      method: "GET",
      url: \`https://adsbexchange-com1.p.rapidapi.com/v2/hex/\${hex}/\`,
      headers: {
        "x-rapidapi-key": process.env.API_KEY,
        "x-rapidapi-host": "adsbexchange-com1.p.rapidapi.com",
      },
    };
  } else {
    options = {
      method: "GET",
      url: \`https://adsbexchange-com1.p.rapidapi.com/v2/icao/\${hex}/\`,
      headers: {
        "x-rapidapi-key": process.env.API_KEY,
        "x-rapidapi-host": "adsbexchange-com1.p.rapidapi.com",
      },
    };
  }

  try {
    const response = await axios.request(options);
    return response;
  } catch (error) {
    console.error(error);
    return "error";
  }
}

const limitGetAirplaneData = limiter.wrap(getAirplaneData);
```

#### Data Formatting and Upload

Functions to format the data and upload it to Firebase.

```typescript
import { ref, set } from "firebase/database";

// Function to convert knots to kilometers per hour
function knotsToKph(knots) {
  return knots * 1.852;
}

// Function to convert feet to meters
function ftToM(ft) {
  return ft * 0.3048;
}

// Function to format data for Firebase upload
function formatData(data) {
  let inFlight;
  let groundSpeed;

  if (data.lat === undefined || data.lon === undefined) {
    data.lat = data.lastPosition.lat;
    data.lon = data.lastPosition.lon;
  }

  if (data.alt_baro === "ground" || data === undefined) {
    data.alt_baro = 0;
    inFlight = false;
    groundSpeed = 0;
  } else {
    inFlight = true;
    groundSpeed = knotsToKph(data.gs);
  }

  if (prevLanded !== landed) {
    console.log("Landed status changed to: ", landed);
    limitGetAirplaneData(airplaneHex);
  }

  return {
    altitude: inFlight ? ftToM(data.alt_baro).toFixed(2) || 7377 : 0,
    droneID: airplaneHex || "UnknownFlight",
    flight: data.flight || "",
    groundSpeed: groundSpeed.toFixed(2) || 0,
    heading: inFlight ? data.track || 220.9 : 0,
    inFlight: inFlight,
    latitude: data.lat,
    longitude: data.lon,
    squawk: data.squawk || "",
    relativeAltitude: inFlight ? ftToM(data.alt_geom) || 7013 : 0,
    uploadTime: data.seen ? (Date.now() - data.seen * 1000) / 1000 : Date.now() / 1000,
    pitch: inFlight ? data.pitch || -1.03 : 0,
    pitchSpeed: inFlight ? data.pitchSpeed || -0.12 : 0,
    roll: inFlight ? data.roll || -1 : 0,
    rollSpeed: inFlight ? data.rollSpeed || 0.07 : 0,
    vx: inFlight ? data.vx || -0.04 : 0,
    vy: inFlight ? data.vy || 0.01 : 0,
    vz: inFlight ? data.vz || 0 : 0,
    yaw: inFlight ? data.yaw || -159.1 : 0,
    yawSpeed: inFlight ? data.yawSpeed || 0 : 0,
  };
}

// Function to upload formatted data to Firebase
function uploadToFirebase(data, ref) {
  set(ref, data)
    .then(() => {
      console.log("Data uploaded successfully:", data);
    })
    .catch((error) => {
      console.error("Error uploading data:", error);
    });
}
```

#### Dockerfile

The Dockerfile sets up the environment to run the application in a Docker container, ensuring it can be deployed and run anywhere.

```dockerfile
# Use the official Node.js 16 image
FROM node:16

# Create and change to the app directory
WORKDIR /usr/src/app

# Copy the package.json and package-lock.json files
COPY package*.json ./

# Install dependencies
RUN npm install

# Install TypeScript globally
RUN npm install -g typescript

# Copy the rest of the application code
COPY . .

# Compile TypeScript to JavaScript
RUN tsc

# Command to run the application
CMD ["node", "bin/index.js"]
```


# Backend

## Docker
The backend runs in a Docker container, allowing it to be dockerized and run anywhere. The Dockerfile provided ensures all dependencies are installed, and the application can be executed in any environment that supports Docker.

## Entrypoint file
This TypeScript file contains a function to update drones' flight data and another function to monitor changes in the database. It works with the `Drone`, `Database`, and `FlightData` classes.

### Functions

#### updateDrones(flightData: FlightData)

This function is called to update the drone's flight data. If the drone is not in the array, it is added to the array.

```typescript
function updateDrones(flightData: FlightData): void;
```

#### Parameters:

* `flightData: FlightData`: The flight data to update the drone with.

#### Database.monitorChanges(path: string, callback: Function)

This function is called to react to database changes. The database changes when new flight information becomes available. The path is /Live because that is where the flight data is stored.

```typescript
Database.monitorChanges("/Live", function(data): void);
```

#### Parameters:

* `path: string`: The path to the data that is being monitored.
* `callback: Function`: The function that is called when the data is changed.

### Usage
This TypeScript file is used to manage updates to drones' flight data and react to database changes. It monitors changes in the database at the path /Live and updates the drones' flight data or creates a new drone if it does not exist in the drones array.

```typescript
function updateDrones(flightData: FlightData) {
    // update the drone's flight data. If the drone is not in the array, it is added to the array.
}
let drones: Array<Drone> = [];

Database.monitorChanges("/Live", function(data) {
    // Update drones' flight data or create new drones based on the received data
});

```

## Drone Class
The Drone class is used to represent a drone, containing all the information about a drone. It provides methods to update the drone's flight data, render the drone on the map, and test whether the drone is flying. It also handles the touchdown and takeoff procedures.

### Class Definition

```typescript
import FlightData from "./FlightData";
import {Mission} from "./Mission";

export class Drone {

    mission: Mission = null;
    flightData: FlightData;
    inFlight: boolean = false;
    droneID: string;
    takeoffSpeed: number = 1;

    constructor(flightData: FlightData, droneID: string);
    update(flightData: FlightData): void;
    async testTakeoffTrigger(): Promise<boolean>;
    async testTouchdownTrigger(): Promise<boolean>;
    takeoff(): void;
    touchdown(): void;

}
```

### Properties
* `mission`: An instance of the `Mission` class. It represents the current mission for the drone.
* `flightData`: An instance of the `FlightData` class, containing the current flight data for the drone.
* `inFlight`: A boolean representing whether the drone is currently in flight.
* `droneID`: A string representing the drone's unique identifier.
* `takeoffSpeed`: A number representing the takeoff speed of the drone.

## Methods
* `constructor(flightData: FlightData, droneID: string)`: Constructs a new Drone object with the given initial flight data and drone ID.
* `update(flightData: FlightData)`: Updates the drone's flight data with the given new flight data.
* `testTakeoffTrigger()`: An asynchronous function that returns a Promise resolving to a boolean indicating whether the drone has taken off.
* `testTouchdownTrigger()`: An asynchronous function that returns a Promise resolving to a boolean indicating whether the drone has landed.
* `takeoff()`: Called when the drone takes off. It creates a new mission object and sets the drone's inFlight property to true.
* `touchdown()`: Called when the drone lands. It sets the drone's inFlight property to false and uploads the mission to the server.
### Usage
The Drone class is used to manage individual drone instances, including their flight data, mission status, and flight status (whether the drone is flying or not). It is responsible for handling the drone's takeoff and touchdown procedures and updating the flight data accordingly.

# FlightData Class
The FlightData class is used to store the flight data of a drone. It contains information about the drone's latitude, longitude, altitude, ground speed, heading, and a timestamp.

### Class Definition

```typescript
class FlightData {

    constructor(droneID: string, latitude: number, longitude: number, altitude: number, groundSpeed: number, heading: number);
    droneID: string;
    latitude: number;
    longitude: number;
    altitude: number;
    groundSpeed: number;
    heading: number;
    timeStamp: Date;

}
```
### Properties
* `droneID`: A string representing the drone's unique identifier.
* `latitude`: A number representing the drone's latitude.
* `longitude`: A number representing the drone's longitude.
* `altitude`: A number representing the drone's altitude in meters.
* `groundSpeed`: A number representing the drone's ground speed in kilometers per hour.
* `heading`: A number representing the drone's heading in degrees.
* `timeStamp`: A Date object representing the time when the flight data was created.
### Constructor
* `constructor(droneID: string, latitude: number, longitude: number, altitude: number, groundSpeed: number, heading: number)`: Constructs a new `FlightData` object with the given drone ID, latitude, longitude, altitude, ground speed, and heading.
## Usage
The FlightData class is used to manage individual flight data instances, containing all relevant information about a drone's flight at a specific point in time. This class can be used in conjunction with other classes, such as the Drone class, to manage and update the flight data during a drone's flight.

## Mission Class
The Mission class is used to store mission data, which includes information about the drone, a flight log of the mission, and methods to update the mission data and upload the mission to the database.

### Class Definition

```typescript
export class Mission {

    ID: string;
    droneID: string;
    drone: Drone;
    flightLog: Array<FlightData>;

    constructor(missionID: string, drone: Drone);

    update(flightData: FlightData): void;

    upload(): void;

}
```

### Properties
* `ID`: A string representing the mission's unique identifier.
* `droneID`: A string representing the drone's unique identifier associated with the mission.
* `drone`: A Drone object associated with the mission.
* `flightLog`: An array of FlightData objects representing the flight log of the mission.
### Constructor
* `constructor(missionID: string, drone: Drone)`: Constructs a new Mission object with the given mission ID and associated drone.
### Methods
* `update(flightData: FlightData): void`: Updates the mission's flight log by adding a new FlightData object. Also sets the droneID property if it is not already set.
* `upload(): void`: Uploads the mission data to the database. Sets the drone property to null before uploading to avoid circular dependencies.
### Usage
The Mission class is used to manage and store information about a drone's mission, including the flight log. Instances of this class can be used in conjunction with the `Drone` and `FlightData` classes to manage, update, and store information about a drone's flight during a mission.

## Database Class

The Database class is used to interact with the database, which includes methods to upload a mission profile and monitor changes in the database.

### Class Definition

```typescript
export class Database {

    static uploadMission(mission: Mission, droneID: string): void;

    static monitorChanges(path: string, callback: Function): void;

}
```
### Methods
* `uploadMission(mission: Mission, droneID: string): void`: Uploads a mission profile to the database, including the drone ID and the flight log.
* `monitorChanges(path: string, callback: Function): void`: Monitors the database for any changes at the specified path and calls the provided callback function when the data changes.

### Interface Definition

```typescript
interface MissionData {
    droneID: string;
    flightLog: Array<FlightData>;
}
```
### Properties
* `droneID`: A string representing the drone's unique identifier.
* `flightLog`: An array of FlightData objects representing the flight log of the mission.

### Usage
The `Database` class is used to manage interactions with the database, including uploading mission profiles and monitoring changes in the database. Instances of this class can be used in conjunction with the `Mission` and `FlightData` classes to store mission data and keep track of database updates.

## APIKey.ts
This file exports a `FirebaseApp` object to access the firebase realtime database and Firestore. 

### Example

```typescript
export const firebaseApp: FirebaseApp = initializeApp({
    apiKey: "**************************************",
    authDomain: "**********************************",
    databaseURL: "*********************************",
    projectId: "***********************************",
    storageBucket: "*******************************",
    messagingSenderId: "***************************",
    appId: "***************************************"
});
```

