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