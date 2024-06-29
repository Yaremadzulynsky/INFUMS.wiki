# 1. Overview
* Routes telemetry messages to Firebase
* The website uses Rock 7 API for configuration on Blackbox startup
* Provides satellite message credits
* Provides Iridium line rental
* Can manage multiple modems at a time
 
# 2. Delivery Groups
<img width="1188" alt="Screenshot 2023-04-30 at 5 49 42 PM" src="https://user-images.githubusercontent.com/60479922/235377722-43e7f849-e7c9-452f-8768-a90d8ac919e6.png">
Using the Rock 7 website you can create delivery groups which route messages from your modems to any HTTP endpoint. Currently, Rock 7 routes the incoming modem messages to https://us-central1-aerodronerealtimedb.cloudfunctions.net/receiveRockBlockMessage.

# 3. Credentials
```typescript
export const rock7Credentials: Rock7Credentials = {
        usernameEncoded: "EMAIL%40EMAILPROVIDER.SUFFIX",
        usernameNonEncoded: "EMAIL@EMAILPROVIDER.SUFFIX",
        password: "PASSWORD"
}```