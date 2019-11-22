### App Wake Up
App wakeup is like waking up the app from killed state when its get in range of register beacon.
This is more of app side feature and nothing to do with SDK.    
You can however start the SDK in background when you receive the callback in killed state and use it for analytics purpose rather the navigation/location.    

For wakeup we are using the [Apple CLBeaconRegion API using iBeacon](https://developer.apple.com/documentation/corelocation/determining_the_proximity_to_an_ibeacon)  