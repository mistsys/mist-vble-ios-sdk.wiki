### Welcome to the Mist vBLE iOS SDK wiki!      

Table Contents:    
[Overview](https://github.com/mistsys/mist-vble-ios-sdk/wiki#overview)   
[System requirements](https://github.com/mistsys/mist-vble-ios-sdk/wiki#system-requirements)   
[App Permissions](https://github.com/mistsys/mist-vble-ios-sdk/wiki#app-permissions)   
[Installation using Cocoa-pods](https://github.com/mistsys/mist-vble-ios-sdk/wiki#installation-using-cocoa-pods)  
[Installation - Manually using framework](https://github.com/mistsys/mist-vble-ios-sdk/wiki#installation---manually-using-framework)   
[Integrate Mist SDK [Swift/Objective c]](https://github.com/mistsys/mist-vble-ios-sdk/wiki#integrate-mist-sdk-swiftobjective-c)    
[Sample app Reference](https://github.com/mistsys/mist-vble-ios-sdk/wiki#sample-app-reference)   
[Documentation for MistSDK callbacks](https://github.com/mistsys/mist-vble-ios-sdk/wiki#documentation-for-mistsdk-callbacks)   
[Release Notes](https://github.com/mistsys/mist-vble-ios-sdk/wiki#released-notes)   
   
## Overview
Mist SDK will provide you the indoor blue dot experience using Mist’s 16 vBLE antenna array Access point. Using this SDK you will know where the user is and can provide the proximity-related notification using Mist patented vBeacon technology.            

MistSDK DR uses a dead reckoning approach to calculate the user’s current position by using a previous position and advancing that position based on known and estimated speeds over elapsed time. Meaning DR is designed to take all location information available that a user had when connected and work the same as though the client is connected, even when experiencing a disconnect or blimp in the connection.

Mist SDK(iOS) supports DR and Non-DR versions. It is compatible with Objective C and Swift 4.2 or later.

 
Mist ios vBLE SDK supports following features:     
     1. [Zones and vBLE events callbacks](https://github.com/mistsys/mist-vble-ios-sdk/wiki/Zones-and-vBLE-push-notification) .    
     2. [App Wake Up](https://github.com/mistsys/mist-vble-ios-sdk/wiki/App-Wake-Up) .   
     3. [Maps Supported](https://github.com/mistsys/mist-vble-ios-sdk/wiki/Maps-supported) .  

![](https://cdn.mist.com/wp-content/uploads/How-vBLE-works-1024x505.png)

## System requirements  
  
 1. Deployment Target : 10.1 or later .  
 2. Xcode : 10.1 or later .  
 3. Mist AP wireless network infrastructure .  
 4. BLE enabled iOS device .  
 5. Access to [Mist Account](https://manage.mist.com/signin.html#!signIn)

## App Permissions

MistSDK will require your ios App to access location, bluetooth, accelerometer and internet permissions on device. You need to add the following keys to Info.plist file in your project:
1. *Location*: NSLocationWhenInUseUsageDescription and NSLocationAlwaysAndWhenInUseUsageDescription</em> key is required to access location.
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
 <key>NSBluetoothPeripheralUsageDescription</key>
 <string>(Insert description)</string>
 <key>NSBluetoothAlwaysUsageDescription</key>
 <string>(Insert description)</string>
```
## Installation using Cocoa-pods         
Follow the steps to integrate Cocoa-Pod in Xcode project or [[Refer CocoaPods Getting Started guide]](https://cocoapods.org/):         
1. Open terminal and change directory to your project folder, create and initialize Podfile using commands below.  

```bash
$ cd ./project_folder_path
```

```bash
$ sudo gem install cocoapods
```

```bash
$pod init
```
 
2. Open the Podfile with a text editor and add the component to the pod file.

For Mist SDK using Non-DR, use the following:
```textedit
target 'MyApp' do
   #Pods for MyApp
    pod 'MistSDK'
end
```
For Mist SDK using DR, use the following:
```textedit
target 'MyApp' do
   #Pods for MyApp
    pod 'MistSDKDR'
end
```

3. Go back to terminal and Run <$pod install> in your project directory
```bash
$pod install
```
4. Open <em>MyApp.xcworkspace</em> and build.         
5. Add `import MistSDK` in swift OR `#import <MistSDK/MistSDK.h>` in Objective c to get started.

>>Note: Mist SDK DR version is not compliant with bitcode. You need to set BitCode -> Enable = No in the build setting of your XCode Project.  

##  Installation - Manually using framework
* To get 'MistSDK - Non-DR' version:              
     a. Download zip  [SDK Releases](https://github.com/mistsys/mist-vble-ios-sdk/tree/master/Frameworks/1.5.58) OR git clone from the terminal.
* To get 'MistSDK - DR' version:              
     a. Download zip [SDK Releases](https://github.com/mistsys/mist-vble-ios-sdk/tree/dr2/Frameworks/1.5.272-dr).
* For latest Non-DR version, go to folder mist-vble-ios-sdk > Frameworks > 1.5.58 to get MistSDK.framework.        
     `(folderPath mist-vble-ios-sdk/Frameworks/1.5.58/MistSDK.framework)`
* Similarly, for latest DR version, go to mist-vble-ios-sdk-dr2 > Frameworks > 1.5.272-dr to get MistSDK.framework.            
     `(folderPath mist-vble-ios-sdk/Frameworks/1.5.272-dr/MistSDK.framework)`
* Drag and drop the MistSDK.framework in the project file.(enable the checkbox in Options > Copy files if needed).  
* In your Xcode project file add MistSDK.framework to Targets > General > Framework, Libraries and Embeded contents > select Embed and Sign.          
* Add `import MistSDK` in swift OR `#import <MistSDK/MistSDK.h>` in Objective c . 

## Integrate Mist SDK [Swift/Objective c]
 1. **Get Mobile SDK secret from Mist Portal:**       
   Get the Mobile SDK Secret from the following path: Mist Login -> 
   Organization -> Mobile SDK -> secret. [[Refer FAQs - where can I find my secret key?]](https://www.mist.com/documentation/mist-sdk-faq/)

 2. **Enroll your device with Mobile SDK secret:**                    
   a. Use the MobileSDK secret to enroll your device to the Organization using MSTOrgCredentialsManager. (Refer Objective C/Swift Code below).           
   b. Once enrolled, you will receive org_id and secret (secretToken) from response which is required to initialize MSTCentralManager.           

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

4. **Start and Stop MSTCentralManager:**                 
* **startLocationUpdates:** To start receiving location update use the code below. 

```objectivec
//Objective c 
[self.mstCentralManager startLocationUpdates];

```

```swift
//Swift
self.mstCentralManager?.startLocationUpdates()
``` 
* **stopLocationUpdates:** To stop receiving location update use the code below. This method is called whenever your code no longer needs to receive location events.        
      
```objectivec
//Objective c 
[self.mstCentralManager stopLocationUpdates];   

```

```swift
//Swift
self.mstCentralManager?stopLocationUpdates()
```        

5. **MSTCentralManagerDelegate protocol:** MSTCentralManager adopts MSTCentralManagerDelegate protocol and provides you the indoor location events. Implement this protocol in your class.         

6. **Get Map information:**        
You can get the map detail of your current map from the object MSTMap. MSTMap provides you the mapId, mapName and mapURL to render the map on the device. ‘didUpdateMap’ method is used to get the map detail whenever a new map is available.            

**MSTMap** object contains the following variable:    
* mapName
* mapId
* ppm: Pixel per meter 
* mapType: MapTypeIMAGE (.IMAGE)
* mapURL
* mapWidth, mapHeight
* siteId: Site id for that map
* orientation          
> Important Note:        
> We have removed the auto download image feature from the MSTMap Object. You will not see the mstMap.Image  property anymore. Please use mapURL to download the image on App side.      


```objectivec
//objective-c
-(void)mistManager:(MSTCentralManager *)manager didUpdateMap:(MSTMap *)map at:(NSDate *)dateUpdated{
    if(map != nil)
    {
        self.ppm = map.ppm;
        if (self.currentMap.mapId != map.mapId) {
            self.currentMap = map;
            [self addFloorMap:self.currentMap.mapURL];
        }
        else{
            [self addFloorMap:self.currentMap.mapURL];
        }
    }
}
```

```swift
//Swift
func mistManager(_ manager: MSTCentralManager!, didUpdate map: MSTMap!, at dateUpdated: Date!){
DispatchQueue.main.async {
            guard let newMap = map, let mapURL = map.mapURL, newMap.mapType == .IMAGE else {
                return
            }
            self.ppm = newMap.ppm
            if let previousMap = self.currentMap {
                if previousMap.mapId != newMap.mapId {
                    self.currentMap = newMap
                    self.addIndoorMapView(url: mapURL)
                }
            } else {
                self.addIndoorMapView(url: mapURL)
            }
        }
}
```
**Please check the method to download the image using mapUrl:**         

```swift
   func addIndoorMapView(url : String){
        self.progressView.isHidden = true
        
        DispatchQueue.global(qos: DispatchQoS.QoSClass.default).async {
            guard let data = try? Data.init(contentsOf: URL(string: url)!) else { return }
            DispatchQueue.main.async {
                let image = UIImage.init(data: data)
                self.mapImageView.image = image;
            }
        }
    }
```

7. **Get Location Info:**        
Following callback returns location updates of the user device in (X, Y) measured in meters from the map origin: 
```objectivec
//Objective c
-(void)mistManager: (MSTCentralManager *)manager didUpdateRelativeLocation: (MSTPoint *)relativeLocation inMaps: (NSArray *)maps at: (NSDate *)dateUpdated

```   

```swift
//Swift
func mistManager(_ manager: MSTCentralManager!, didUpdateRelativeLocation relativeLocation: MSTPoint!, inMaps maps: [Any]!, at dateUpdated: Date!) 
```          
**MSTPoint** object contains the following variable:
* x, y: user location,
* hasMotion: is the user in motion,
* mstPointType: type MSTPointTypeLE,
* MSTPointTypeLast,
* latency: latency in the network,
* heading: compass heading,
* headingFlag: availability of compass heading.       

8. **X and Y, Lat and Long coordinates:(Recommended: Use DR Snapped Estimate)**      
The latitude and longitude coordinates and DR estimates (X, Y) can be found inside drInfo NSDictionary from the following method. *Only available in Dead-Reckoning implementation.    

```objectivec

//Objective C
 -(void)mistManager:(MSTCentralManager *)manager didUpdateDRRelativeLocation:(NSDictionary *)drInfo inMaps:(NSArray *)maps at:(NSDate *)dateUpdated {
        //location update in X,Y using DR Snapped
        double sX = [[[drInfo objectForKey:@"Snapped"] objectForKey:@"X"] doubleValue];
        double sY = [[[drInfo objectForKey:@"Snapped"] objectForKey:@"Y"] doubleValue];
        double sLat = [[[drInfo objectForKey:@"Snapped"] objectForKey:@"Lat"] doubleValue];
        double sLon = [[[drInfo objectForKey:@"Snapped"] objectForKey:@"Lon"] doubleValue];
        double speed = [[[drInfo objectForKey:@"Snapped"] objectForKey:@"Speed"] doubleValue];
        // using the MSTPoint
        MSTPoint *sPoint = [[MSTPoint alloc] initWithX:sX andY:sY];
  } 
```

```swift
   //Swift
   func mistManager(_ manager: MSTCentralManager!, didUpdateDRRelativeLocation drInfo: [AnyHashable : Any]!, inMaps maps: [Any]!, at dateUpdated: Date!) {
        print(drInfo!)
        guard let drInfo = drInfo,
            let snapped = drInfo["Snapped"] as? [String : Any],
            let sX = snapped["X"] as? Double,
            let sY = snapped["Y"] as? Double,
            let sLon = snapped["Lon"] as? NSNumber,
            let sLat = snapped["Lat"] as? NSNumber,
            let speed = snapped["Speed"] as? NSNumber else {
                print("Error: drInfo empty")
                return
        }
        
        DispatchQueue.main.async {
            let sPoint = MSTPoint.init(x: sX, andY: sY) // location update in X,Y using DR Snapped
            sPoint?.sLon = sLon
            sPoint?.sLat = sLat
            sPoint?.sSpeed = speed
            if sPoint != nil{
                self.updatePoint(point:sPoint!)
            }
        }
    }
```

drInfo Json Response :   

```java
{
  "Snapped": {
    "Lat": 37.2950, 
    "Lon": -122.0325,
    "MapId": "2e8b48e5-2b94-422f-84c3-1722bf9baad4",
    "Speed": 0.7509392410618689,
    "X": 16.49580083355138,
    "Y": 22.88201353189894
  },
  "Raw": {
    "Lat": 37.2950, 
    "Lon": -122.0325,
    "MapId": "2e8b48e5-2b94-422f-84c3-1722bf9baad4",
    "Speed": 0.7509392410618689,
    "X": 16.47526853250014,
    "Y": 22.88232462736942
  }
}
```
9. **DR heading in degrees**    
Following callback provide the blue-dot direction.

```objectivec
//Objective C
 -(void)mistManager:(MSTCentralManager *)manager didUpdateDRHeading:(NSDictionary *)drInfo {
        double snappedHeading = [[[drInfo objectForKey:@"Snapped"] objectForKey:@"Heading"] doubleValue];
        NSLog(@"Degree: %@", snappedHeading);
 }
```

```swift
//Swift
func mistManager(_ manager: MSTCentralManager!, didUpdateDRHeading drInfo: [AnyHashable : Any]!) {
        guard let drInfo = drInfo,
            let snapped = drInfo["Snapped"] as? [String : Any],
            let sHeading = snapped["Heading"] as? Double else {
                print("Error: drInfo empty")
                return
        }
        print("Snapped Heading: \(sHeading)")
} 
```

## Sample app Reference   
For more detail, you can see the implementation in the Demo app .      
[Download the sample app](https://github.com/mistsys/mist-vble-ios-sdk/tree/master/DemoApp) zip file for Non-DR SDK integration (FolderPath ``` mist-vble-ios-sdk-1.5.58/DemoApp ```) .     
[Download the sample app](https://github.com/mistsys/mist-vble-ios-sdk/tree/dr2/DemoApp) zip file for DR SDK integration(FolderPath ```mist-vble-ios-sdk-dr2/DemoApp```) .  



## Documentation for MistSDK callbacks   
For more callback related information refer [Mist SDK callbacks page](https://github.com/mistsys/mist-vble-ios-sdk/wiki/Other-callbacks).   

## Released Notes  
  Check what's new in the [release notes](https://github.com/mistsys/mist-vble-ios-sdk/wiki/Release-notes)

  

 