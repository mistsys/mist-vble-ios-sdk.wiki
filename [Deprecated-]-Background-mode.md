Mist SDK do have power optimised way of working in background for the use case of analytics.
You can specify Send-Time and Rest-Time for SDK to work in background.

<em>Send-Time : sdk will work for the mentioned minutes and than will rest for the specified minutes</em>.   
<em>Rest-Time: sdk will stop collecting data and sending it to cloud for the specified number of minutes</em>.     


You also have option to set the the Beacon scanning mode as well.


#### To set wakeUpApp and background settings, refer the code below:

1. with wakeup time and sleep time

```objectivec
//Objective C
[self.mstCentralManager wakeUpAppSetting:YES];
[self.mstCentralManager backgroundAppSetting:YES];
[self.mstCentralManager setSentTimeInBackgroundInMins:0.5 restTimeInBackgroundInMins:5];

```

```swift
//Swift
 self.mstCentralManager?.wakeUpAppSetting(true)
 self.mstCentralManager?.backgroundAppSetting(true)
 self.mstCentralManager?.setSentTimeInBackgroundInMins(0.5, restTimeInBackgroundInMins: 5)

```

2. without any rest time for SDK to be running long time

```objectivec 
//ObjectiveC
[self.mstCentralManager wakeUpAppSetting:YES];
[self.mstCentralManager backgroundAppSetting:YES];
[self.mstCentralManager sendWithoutRest];

```

```swift
//Swift
 self.mstCentralManager?.wakeUpAppSetting(true)
 self.mstCentralManager?.backgroundAppSetting(true)
 self.mstCentralManager?.sendWithoutRest()

```
For more detail, you can see the implementation in the sample app [here](https://github.com/mistsys/mist-vble-ios-sdk/tree/master/DemoApp/Mist-sample-background)