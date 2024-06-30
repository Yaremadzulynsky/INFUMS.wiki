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

# Backend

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

