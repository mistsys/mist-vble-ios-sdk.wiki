### Welcome to the Mist vBLE iOS SDK wiki!      

Table Contents:    
[Overview](https://github.com/mistsys/mist-vble-ios-sdk/wiki/Home/#overview)   
[System requirements](https://github.com/mistsys/mist-vble-ios-sdk/wiki/Home/#system-requirements)   
[App Permissions](https://github.com/mistsys/mist-vble-ios-sdk/wiki/Home/#app-permissions)   
[Installation using Cocoa-pods (for Non-DR)](https://github.com/mistsys/mist-vble-ios-sdk/wiki/Home/#installation-using-cocoa-pods-for-non-dr-)  
[Installation - Manually using framework (for DR and non-DR)](https://github.com/mistsys/mist-vble-ios-sdk/wiki/Home/#installation---manually-using-framework-for-dr-and-non-dr-)   
[Integrate Mist SDK [Swift/Objective c]](https://github.com/mistsys/mist-vble-ios-sdk/wiki/Home/#integrate-mist-sdk-swiftobjective-c)    
[Sample app Reference](https://github.com/mistsys/mist-vble-ios-sdk/wiki/Home/#sample-app-reference)   
[Documentation for MistSDK callbacks](https://github.com/mistsys/mist-vble-ios-sdk/wiki/Home/#documentation-for-mistsdk-callbacks-)   
[Release Notes](https://github.com/mistsys/mist-vble-ios-sdk/wiki/Home/#released-notes-)   
   
## Overview
 Mist SDK will provide you the indoor bluedot experience using Mist’s 16 vBLE antenna array Access point. Using this SDK you will know where the user is and can provide the proximity-related notification using Mist patented vBeacon technology .        
 MistSDK DR uses dead reckoning approach to calculate user’s current position by using a previous position and advancing that position based on known and estimated speeds over elapsed time. Meaning DR is designed to take all location information available that a user had when connected and work the same as though the client is connected, even when experiencing a disconnect or blimp in the connection.

Mist SDK(iOS) supports DR and Non-DR version. It is compatible with Objective C and Swift 4.2 or later.  

 
 Mist ios vBLE SDK supports following features:     
     1. [Zones and vBLE events callbacks](https://github.com/mistsys/mist-vble-ios-sdk/wiki/Zones-and-vBLE-push-notification) .    
     2. [Background Mode](https://github.com/mistsys/mist-vble-ios-sdk/wiki/Background-mode) .   
     3. [App Wake Up](https://github.com/mistsys/mist-vble-ios-sdk/wiki/App-Wake-Up) .   
     4. [Maps Supported](https://github.com/mistsys/mist-vble-ios-sdk/wiki/Maps-supported) .  

## System requirements  
  
 1. Deployment Target : 10.1 or later .  
 2. Xcode : 10.1 or later .  
 3. Mist AP wireless network infrastructure .  
 4. BLE enabled iOS device .  
 5. Access to [Mist Account](https://manage.mist.com/signin.html#!signIn)
## App Permissions

MistSDK will require your ios App to access location, bluetooth, accelerometer and internet permissions on device. You need to add the following keys to Info.plist file in your project:
1. *Location*: <em>NSLocationAlwaysUsageDescription(deprecated from ios 10.1 or later), NSLocationWhenInUseUsageDescription and NSLocationAlwaysAndWhenInUseUsageDescription</em> key is required to access location.
2. *Internet*: <em>NSAppTransportSecurity\<dictionary>, NSAllowsArbitraryLoads</em> key enabled to <em>true</em>, to allow internet access in your ios app.
3. *Bluetooth*:<em> NSBluetoothPeripheralUsageDescription(deprecated from ios 13.1 or later) and NSBluetoothAlwaysUsageDescription</em> are required to allow the ability to connect to bluetooth peripherals.
4. *Accelerometer*: <em>NSMotionUsageDescription</em> key is required in your app to access device accelerometer. 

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
## Installation using Cocoa-pods (for Non-DR) .         
Follow the steps to integrate Cocoa-Pod in Xcode project or [[refer here]](https://cocoapods.org/):         
1. Open terminal and change directory to your project folder, create and initialize Podfile using commands below  .  

```bash
$ cd ./project_folder_path
```

```bash
$ sudo gem install cocoapods
```

```bash
$pod init
```
 
2. Open the Podfile with a text editor and add < pod ‘MistSDK’> component to the pod file.
For instance: 
```textedit
target 'MyApp' do
   #Pods for MyApp
    pod ‘MistSDK’
end
```

3. Go back to terminal and Run <$pod install> in your project directory
```bash
$pod install
```
4. Open <em>MyApp.xcworkspace</em> and build.         
5. Add <em>import MistSDK</em> in swift OR <em>#import <MistSDK/MistSDK.h></em> in Objective c to get started.

>>Note: Mist SDK DR version is not compliant with bitcode.

##  Installation - Manually using framework (for DR and Non-DR) .    

1. To get 'MistSDK - Non-DR' version:         
       a. Download zip 'MistSDK - mist-vble-ios-sdk’ from [SDK Releases](https://github.com/mistsys/mist-vble-ios-sdk) OR .  
       b. Run ```git clone https://github.com/mistsys/mist-vble-ios-sdk.git``` from your terminal.
2. To get 'MistSDK - DR' version:        
       a. Download zip 'MistSDK - mist-vble-ios-sdk-dr2’ from [SDK Releases](https://github.com/mistsys/mist-vble-ios-sdk/tree/dr2) .  
3. For latest Non-DR version, go to folder mist-vble-ios-sdk-1.5.58 > Frameworks > 1.5.58 to get MistSDK.framework .  
       <em>(folderPath ```mist-vble-ios-sdk-1.5.58/Frameworks/1.5.58/MistSDK.framework```)</em> . 
4. Similarly, for latest DR version, go to mist-vble-ios-sdk-dr2 > Frameworks > 1.5.218-dr to get MistSDK.framework .  
       <em>(folderPath ```mist-vble-ios-sdk-1.5.58/Frameworks/1.5.218-dr/MistSDK.framework```)</em> . 
5. Drag and drop the MistSDK.framework in the project file.(enable the checkbox in Options > Copy files if needed)     
6. In your Xcode project file add MistSDK.framework to Targets > Build Phases > Embed Frameworks OR Link Binary with libraries .  
7. Add <em>import MistSDK</em> in swift OR <em>#import <MistSDK/MistSDK.h></em> in Objective c . 

## Integrate Mist SDK [Swift/Objective c]
1. **Listen to Mist SDK callbacks**:  To Listen to Mist SDK callbacks and to  get location information from Mist SDK you need to implement <em>MSTCentralManagerDelegate</em> .  

2. **Obtain MistSDK secretToken and Organization ID**:        
 a. To initialize Mist SDK you need secretToken and Organization ID. Login to Mist Account and select your Organization .  
 b. Get the SDK_Secret from following path: <em>Mist Login -> Organization -> Mobile SDK -> secret</em> .  
 c. Use the SDK_secret to enroll your device to that Organisation.<em>(Refer Objective C/Swift Code below)</em> .  
 d. Once enrolled, you will receive org_id and secret (secretToken) from response which is required to initialize MSTCentralManager .  

```objectivec
//Objective c
[MSTOrgCredentialsManager enrollDeviceWithToken:@"(Mist Portal SDK secret)" onComplete:^(NSDictionary *response, NSError *error) {
        NSLog(@"name %@", [response objectForKey:@"name"]);
        NSLog(@"org_id %@", [response objectForKey:@"org_id"]);
        NSLog(@"secret %@", [response objectForKey:@"secret"]);
	}];
```
```swift
//Swift
MSTOrgCredentialsManager.enrollDevice(withToken: "(Mist Portal SDK secret)", onComplete: { response, error in  
        	guard error == nil, response != nil, let env = secret.first else {
            	print("Error: Cannot enroll devices to organization. \n\(String(describing: error))")
            	return
        	}      
                guard let response = response,
            		let name = response["name"] as? String,
            		let org_id = response["org_id"] as? String,
            		let secret = response["secret"] as? String else {
                	print("Error: Cannot retrieve org or secret from org enrollment")
            	return
        	}
})

```  

3. **Initialize MSTCentralManager:**      
MSTCentralManager object is used to start and stop the delivery of location-related events to your app.

```objectivec
//Objective c
self.mstCentralManager = [[MSTCentralManager alloc] initWithOrgID:orgID AndOrgSecret:orgSecret];
self.mstCentralManager.delegate = self;
[self.mstCentralManager setAppState:[[UIApplication sharedApplication] applicationState]];
```
```swift
//Swift
self.mstCentralManager = MSTCentralManager(orgID: org_id, andOrgSecret: secret)
self.mstCentralManager?.delegate = self
self.mstCentralManager?.setAppState(UIApplication.shared.applicationState)

```

4. **Location Information:** .    
   a. To start receiving location information :         

```objectivec
//Objective c 
[self.mstCentralManager startLocationUpdates];

```


```swift
//Swift
self.mstCentralManager?.startLocationUpdates()
```       

   b. To stop receiving location information:     
      
```objectivec
//Objective c 
[self.mstCentralManager stopLocationUpdates];   

```

```swift
//Swift
self.mstCentralManager?stopLocationUpdates()
```        

 c. Getting Location Info:    
    Location response is used to know the position of the user in that particular floorplan . 
    Following callback returns updated location of the device as a point (X,Y) measured in meters from the map origin:          


```objectivec

//Objective c
-(void)mistManager: (MSTCentralManager *)manager didUpdateRelativeLocation: (MSTPoint *)relativeLocation inMaps: (NSArray *)maps at: (NSDate *)dateUpdated

````


```swift
//Swift
func mistManager(_ manager: MSTCentralManager!, didUpdateRelativeLocation relativeLocation: MSTPoint!, inMaps maps: [Any]!, at dateUpdated: Date!) 

```

You can get the map detail of your current map from the MSTMap[0] .  
MSTPoint:        
x, y: user location ,  
hasMotion: is the user in motion ,  
mstPointType: type MSTPointTypeLE,       
MSTPointTypeLast,        
latency: latency in the network,         
heading: compass heading,        
headingFlag: availability of compass heading .  


 d. **Lat/Long coordinate:(for DR)**        

The latitude and longitude coordinates can be found inside NSDictionary. *<em>Only available in Dead-Reckoning implementation</em> . 


```objectivec
//Objective c
-(void)mistManager: (MSTCentralManager *) manager didUpdateDRRelativeLocation: (NSDictionary *) drInfo inMaps: (NSArray *) maps at: (NSDate *) dateUpdated;

```

``` swift

//Swift
func mistManager(_ manager: MSTCentralManager!, didUpdateDRRelativeLocation relativeLocation:[AnyHashable : Any]!, inMaps maps: [Any]!, at dateUpdated: Date!) 


```

  

```json
Response Json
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

### DR Callbacks and Usage

#### Raw and Snapped DR Locations 
```objectivec
//Objective C
 -(void)mistManager:(MSTCentralManager *)manager didUpdateDRRelativeLocation:(NSDictionary *)drInfo inMaps:(NSArray *)maps at:(NSDate *)dateUpdated {
    
    [Default performBlockOnMainThread:^{
        double sX = [[[drInfo objectForKey:@"Snapped"] objectForKey:@"X"] doubleValue];
        double sY = [[[drInfo objectForKey:@"Snapped"] objectForKey:@"Y"] doubleValue];

        // using the dot
        MSTPoint *sPoint = [[MSTPoint alloc] initWithX:sX andY:sY];
        
    }];
  }
```      

```swift
      func mistManager(_ manager: MSTCentralManager!, didUpdateDRRelativeLocation drInfo: [AnyHashable : Any]!, inMaps maps: [Any]!, at dateUpdated: Date!) {
        print(drInfo!)
        guard let drInfo = drInfo,
            let snapped = drInfo["Snapped"] as? [String : Any],
            let x = snapped["X"] as? Double,
            let y = snapped["Y"] as? Double,
            let sLon = snapped["Lon"] as? NSNumber,
            let sLat = snapped["Lat"] as? NSNumber,
            let speed = snapped["Speed"] as? NSNumber else {
                print("Error: drInfo empty")
                return
        }
        
        DispatchQueue.main.async {
           let blueDotPoint = MSTPoint.init(x: x, andY: y)
            blueDotPoint?.sLon = sLon
            blueDotPoint?.sLat = sLat
            blueDotPoint?.sSpeed = speed
            
            if blueDotPoint != nil{
                self.updatePoint(point:blueDotPoint!)
            }
        }
    }
```    

### DR heading in degrees

```objectivec
//Objective C
 -(void)mistManager:(MSTCentralManager *)manager didUpdateDRHeading:(NSDictionary *)drInfo {
    
    if (!self.isNavigating) {
        return;
    }
    
    [Default performBlockOnMainThread:^{
        NSNumber *mapCorrection = 0;
        double snappedHeading = [[[drInfo objectForKey:@"Snapped"] objectForKey:@"Heading"] doubleValue];
        double angle = -[mapCorrection floatValue]; // start off with a mapCorrect (fuzz factor);
        angle = angle + snappedHeading;
        
        // using the heading
    }];
 }
```

## Sample app Reference:   
For more detail, you can see the implementation in the Demo app .      
[Download the sample app](https://github.com/mistsys/mist-vble-ios-sdk) zip file for Non-DR SDK integration (FolderPath ``` mist-vble-ios-sdk-1.5.58/DemoApp ```) .     
[Download the sample app](https://github.com/mistsys/mist-vble-ios-sdk/tree/dr2) zip file for DR SDK integration(FolderPath ```mist-vble-ios-sdk-dr2/DemoApp```) .  



## Documentation for MistSDK callbacks .  
For more callback related information refer [Mist SDK callbacks page](https://github.com/mistsys/mist-vble-ios-sdk/wiki/Other-callbacks) .   

## Released Notes . 
  Check what's new in the [release notes](https://github.com/mistsys/mist-vble-ios-sdk/wiki/Release-notes)

  

 