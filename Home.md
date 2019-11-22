Welcome to the Mist vBLE iOS SDK wiki!        
 
### Overview
Mist SDK will provide you the indoor bluedot experience using Mist’s 16 vBLE antenna array Access point. Using this SDK you will know where the user is and can provide the proximity-related notification using Mist patented vBeacon technology.  

### System requirements
* Deployment Target : 10.0
* Xcode : 10.0+

### Permissions
* Location
* Internet
* Bluetooth

Include the following keys and values in your **Info.plist**.
```
 <key>NSAppTransportSecurity</key>
      <dict>
      <key>NSAllowsArbitraryLoads</key>
           <true/>
      </dict>
 <key>NSMotionUsageDescription</key>
 <string>(Insert description)</string>
 <key>NSLocationWhenInUseUsageDescription</key>
 <string>(Insert description)</string>
 <key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
 <string>(Insert description)</string>
 <key>NSLocationAlwaysUsageDescription</key>
 <string>(Insert description)</string>
 <key>NSBluetoothPeripheralUsageDescription</key>
 <string>(Insert description)</string>
 <key>NSBluetoothAlwaysUsageDescription</key>
 <string>(Insert description)</string>
```

### Integrate MistSDK
Add the following pod dependency in your podfile

### **Using CocoaPods** 
```bash
$ pod 'MistSDK'
```

_or_

## Mist SDK Without DR
### Manually Adding .framework

* Download 'MistSDK.framework' from [SDK Releases](https://github.com/mistsys/mist-vble-ios-sdk/tree/master/Frameworks)
* Add `MistSDK.framework` into the project and build & run for device only</b>.

For more details please refer to one of the [Sample Apps](https://github.com/mistsys/mist-vble-ios-sdk/tree/master/DemoApp).

## Mist core SDK with DR
### Manually Adding '.framework'
* Download 'MistSDK.framework' from SDK Releases folder with **'-dr'** in the name.
* Add 'MistSDK.framework' into the project and build & run for device only.

Note: DR is not compliant with bitcode.

### Initializing Mist SDK
To initialize Mist SDK you need Organization Secret and Organization ID. 
1. Obtain the invitation token from the Mist portal at the following path: Organization -> Mobile SDK. Use the token to obtain the org_id and secret via onReceivedSecret callback:

```objectivec
[MSTOrgCredentialsManager enrollDeviceWithToken:@"(Mist Portal Org Token)" onComplete:^(NSDictionary *response, NSError *error) {
        NSLog(@"name %@", [response objectForKey:@"name"]);
        NSLog(@"org_id %@", [response objectForKey:@"org_id"]);
        NSLog(@"secret %@", [response objectForKey:@"secret"]);
    }];
```

2. Use the response to initialize the MSTCentralManager. 

```objectivec
NSLog(@"name %@", [response objectForKey:@"name"]);
NSLog(@"org_id %@", [response objectForKey:@"org_id"]);
NSLog(@"secret %@", [response objectForKey:@"secret"]);
```

3. Initialize MSTCentralManager:

```objectivec
self.mstCentralManager = [[MSTCentralManager alloc] initWithOrgID:orgID AndOrgSecret:orgSecret];
self.mstCentralManager.delegate = self;
[self.mstCentralManager setAppState:[[UIApplication sharedApplication] applicationState]];
[self.mstCentralManager startLocationUpdates]; // Start Location Updates
```

4. To stop receiving callbacks from Mist SDK use:

```objectivec
[self.mstCentralManager stopLocationUpdates];
```

### Listening to Mist SDK callbacks

To get location information from Mist SDK you need to implement MSTCentralManagerDelegate callbacks in your application.


### Getting Location Info
Location response is used to know the position of the user in that particular floorplan. Following callback returns updated location of the device as a point (X,Y) measured in meters from the map origin:

```objectivec
-(void)mistManager: (MSTCentralManager *) manager didUpdateRelativeLocation: (MSTPoint *) relativeLocation inMaps: (NSArray *) maps at: (NSDate *) dateUpdated;
```

You can get the map detail of your current map from the MSTMap[0].

MSTPoint
- x, y: user location
- hasMotion: is the user in motion ,
- mstPointType: type MSTPointTypeLE, MSTPointTypeLast 
- latency: latency in the network,
- heading: compass heading,
- headingFlag: availability of compass heading

### Lat/Long coordinate
```objective-c
(void)mistManager: (MSTCentralManager *) manager didUpdateDRRelativeLocation: (NSDictionary *) drInfo inMaps: (NSArray *) maps at: (NSDate *) dateUpdated;
```
The latitude and longitude coordinate can be found inside NSDictionary. *Only available in Dead-Reckoning implementation.
```json
{
  "Raw": {
    "Lat": 36.562600,
    "Lon": -118.957490,
  },
  "Snapped": {
    "Lat": 36.562600,
    "Lon": -118.957490,
  }
}
```

For more detail, you can see the implementation in the sample app [here](https://github.com/mistsys/mist-vble-android-sdk/tree/master/DemoApp/mist-sample-indoor-location)