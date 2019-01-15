### Background Mode
Mist SDK do have power optimised way of working in background for the use case of analytics.
You can specify Send-Time and Rest-Time for SDK to work in background.

Send-Time : sdk will work for the mentioned minutes and than will rest for the specified minutes
Rest-Time: sdk will stop collecting data and sending it to cloud for the specified number of minutes.

You also have option to set the the Beacon scanning mode as well.


We can set state and paraters with something like below:


Background :
with wakeup time and sleep time

```
[self.mstCentralManager wakeUpAppSetting:YES];
[self.mstCentralManager backgroundAppSetting:YES];
[self.mstCentralManager setSentTimeInBackgroundInMins:0.5 restTimeInBackgroundInMins:5];
```

without any rest time for SDK to be running long time

```
[self.mstCentralManager wakeUpAppSetting:YES];
[self.mstCentralManager backgroundAppSetting:YES];
[self.mstCentralManager sendWithoutRest];
```



### App Wake Up
App wakeup is like waking up the app from killed state when its get in range of register beacon.
This is more of app side feature and nothing to do with SDK.
You can however start the SDK in background when you receive the callback in killed state and use it for analytics purpose rather the navigation/location.

For wakeup we are using the [Apple CLBeaconRegion API using iBeacon](https://developer.apple.com/documentation/corelocation/determining_the_proximity_to_an_ibeacon)  