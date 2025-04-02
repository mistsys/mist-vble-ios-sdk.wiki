
<h1> Welcome to the Mist iOS Location SDK Integration Guide! </h1>

## Table of Contents:     
1. [Introduction](#Introduction)   
2. [System requirements](#system-requirements)   
3. [Installation](#installation)
    - [Installation using Cocoa-pods](#installation-using-cocoa-pods)  
    - [Installation using Swift Package Manager](#installation-using-swift-package-manager)
    - [Installation - Manually using framework](#installation---manually-using-the-framework)
4. [Concepts](#concepts)
    1. [App Permissions](#app-permissions)
    2. [Mobile SDK Token](#mobile-sdk-token)
    3. [Org Id](#org-id)
    4. [Floor Plan](#floor-plan---mistmap)
    5. [Position Access Points](#positioning-access-points)
    6. [WayFinding Paths](#wayfinding-paths)
    1. [Virtual Beacon](#virtual-beacons)
    1. [Zones](#zones)
    1. [App Wakeup](#app-wakeup)                 
5. [Integration steps](#integration-steps)    
6. [Methods Available in IndoorLocationManager](#methods-available-in-indoorlocationmanager)
7. [FAQs](./FAQs)    
      
   

# Introduction

The Indoor Location Service and Outdoor Location Service differ significantly. This is because most Outdoor Location Services rely on GPS and other Global Navigation Satellite Systems (GNSS), which are obstructed by buildings' roofs and walls. Consequently, GPS is not a suitable solution for our case study in terms of accuracy.
To attain indoor location services, we utilize MistSDK, which employs BLE technology for indoor positioning, wayfinding systems, proximity notification, and other features.

<u><b>MistSDKDR - Mist Software Development Kit Dead Reckoning.</u></b>
> By leveraging Mist's 16 vBLE antenna array Access point, Mist SDK facilitates an indoor blue dot experience. With this SDK, you will have the ability to determine the user's location and deliver proximity-based notifications utilizing Mist's patented vBeacon technology.<br><br>__Why the word Dead Reckoning?__ <br>
MistSDK employs a dead reckoning technique to compute the user's current location. It does so by using their previous location and extrapolating it based on known and estimated speeds over elapsed time. This implies that DR is devised to make use of all available location data that a user had when connected and continues to function as though the client is connected, even when facing disconnections or interruptions in the connection.

<br>
<u>Important features offered by our Mist SDK: </u>

- Indoor Location,
    - Providing the coordinates in the map for your app to draw the blue dot location of the device.
- Virtual Beacon Notification.
    - A beacon, which is not physically present, but a virtual one. A virtual beacon that is added on the web portal and known by your app through the SDK. It provides notifications when the device is near the location of the virtual beacon.
- Virtual Zone notification.
    - Zones are defined on the Mist portal as areas within a map. The SDK provides notifications on going into a zone. 
- Wayfinding Path Information
    - Wayfinding paths are defined on the Mist portal. The SDK provides the coordinate information from the current blue dot to the nearest point in the paths, through the shortest path to a given coordinate in the same map. This information can be used by the app to draw the shortest route a user can take to a destination.


## System requirements  

1. Hardware Requirements:
    <ol type="a">
    <li> <a href=https://www.juniper.net/us/en/products/access-points.html?filters=ble-antenna:vble-array>Mist Access Point with vBLE support (AP)</a> - very important</li>
    - Mist uses an AP with 16 vBLE Antennas to get the position of device in the floor.
    <li><b>iOS Mobile Device</b>: Since the iOS Simulator doesn’t have Bluetooth support, it will not work properly. We need a physical device with BLE support for application testing and development with the SDK.</li>
    </ol>
 
2. Software Requirements:
    <ol type="a">
    <li> Xcode: 12 or later. </li>
    <li> iOS deployment Target: 14.0 or later. </li>
    <li> Access to <a href="https://manage.mist.com/signin.html#!signIn">Mist Account </a>
    <li> Mobile SDK secret</li>
    <li> Org ID</li>
    </ol>


# Installation 
## Installation using Cocoa-pods         
Follow the steps to integrate Cocoa-Pod in the Xcode project or [[Refer CocoaPods Getting Started guide]](https://cocoapods.org/):         
1. Open the terminal and change directory to your project folder, and create and initialize Podfile using the commands below.  

    ```bash
    $ cd ./project_folder_path
    ```
    - If pod not installed, run the below command
        ```bash
        $ sudo gem install cocoapods
        ```
2. Initilize project 
    ```bash
    $pod init
    ```
    - this will create a folder and required files in the project directory

2. Open the Podfile created and add the package to the target section in the pod file.

    ```pod
    source 'https://github.com/CocoaPods/Specs.git'
    source 'https://github.com/mistsys/mist-vble-ios-sdk.git'

    platform :ios, '14.0'

    target 'MyApp' do
    #Pods for MyApp
        pod 'MistSDK', '4.0.0'
    end
    ```

3. Go back to the terminal and Run the command in your project directory to complete the SDK installation with Cocoapods.
    ```bash
    $pod install
    ```
4. Open <<<em><b>projectname</b></em>>>.___xcworkspace___ and build. This way, you can get the benefit of the pod and its installed packages.        

5. Add __import MistSDK__ in swift OR __#import <MistSDK/MistSDK.h>__ in Objective c to get started.


> Note: Incase Mist SDK DR version is not compliant with bitcode. You need to set BitCode -> Enable = No in the build setting of your XCode Project.  

##  Installation using Swift Package Manager

Once you have your Swift package set up, adding MistSDK as a dependency is as easy as adding it to the dependencies value of your Package.swift.

dependencies: [ .package(url: "https://github.com/mistsys/mist-vble-ios-sdk.git", from: "4.0.0") ]

##  Installation - Manually using the framework

* For the latest SDK version, download the [MistSDK.framework](https://github.com/mistsys/mist-vble-ios-sdk/releases)           
* Drag and drop the MistSDK.framework in the project file. 
* In your Xcode project file add MistSDK.framework to Targets > General > Framework, Libraries and Embedded contents > select Embed and Sign.          
* Add `__import MistSDK__ in swift OR __#import <MistSDK/MistSDK.h>__ in Objective c . 


# Concepts 
#### Things needed to make SDK ready to work.
There are some of the important steps to be configured initially to get started with an SDK
1. App Permissions.    
2. Mobile SDK token.
3. Org ID 
4. Floor Plan - (MistMap)
5. Position Access Points (APs) in the floor plan

And the following are necessary on the need basis,
1. Way-finding Paths
2. Virtual Beacons
3. Zones
4. App Wakeup
## App Permissions
To proceed, our SDK gathers certain sensitive information, which is deemed necessary. For instance, the SDK leverages Bluetooth to scan for BLE devices and use motion sensor data. Therefore, it is crucial to provide sufficient permissions to begin. These permissions include:

1. Bluetooth Permission:
    1. Privacy - Bluetooth Always Usage Description.
        - Bluetooth access required to scan Mist AP Beacon.
2. Motion Sensor Permission:
    1. Privacy - Motion Usage Description
        - Motion sensor data is used to provide a more accurate indoor location estimate.

To provide those permissions open ___info.plist___ in a source code mode and add the following snippet.
```
<key>NSBluetoothAlwaysUsageDescription</key>
<string> Bluetooth access required to scan Mist AP Beacon. </string>

<key>NSMotionUsageDescription</key>
<string> Motion sensor data is used to provide a more accurate indoor location estimate. </string>
```

Now we are done with adding permissions. The next step is to create a Mobile SDK token to enroll the device in the Mist Cloud.


## How to run 'MistSDK' in Background

In-order to run the MistSDK in background, you have to enable below capabilities in the project under 'Signing & Capabilities'

1. Background Modes

   1. Uses Bluetooth LE accessory
   2. Background processing

<img width="1140" alt="Screenshot 2024-06-04 at 5 24 30 PM" src="https://github.com/mistsys/mist-vble-ios-sdk/assets/117802355/9db025a9-0273-42ee-a985-4e6832394540">



## Mobile SDK Token

Mobile SDK token is the secret key which can be created from the [Mist portal](https://manage.mist.com/signin.html#!signIn). This key authenticates an SDK instance and identifies that it belongs to a specific organization in the Mist cloud.

<u>Why is this Mobile SDK token for?</u>: <br>
    Mist provides the solution for indoor location services. With the Mobile SDK token we ensure that SDK instances are only used for specific organizations in the Mist cloud.
    <br>
    <u> Token Creation Steps:</u>
- To create a Mobile SDK token, you should have registered with the [Mist portal](https://manage.mist.com/signin.html#!signIn) 
- Go to Organization --> Mobile SDK as,        

<img width="646" alt="Screenshot 2023-04-15 at 8 26 15 PM" src="https://user-images.githubusercontent.com/122332297/232232499-aaa34657-c2e0-4a86-ba3c-75faa2b15c40.png">

- Create a new invitation. It will ask for the organization name and once you give the name and hit save, you will get your token, Refer the image for better understanding.
        
<img width="668" alt="sdk-token-create" src="https://github.com/user-attachments/assets/1fcae8f2-4e20-4d7e-80ba-210be945d9ae" />
<img width="1477" alt="sdktoken" src="https://github.com/user-attachments/assets/dd1db8ce-cb6d-49c1-9706-5f58b7bb80b9" />

## Org ID  
The **Org ID** is a unique identifier that links an SDK instance to a specific organization in the Mist cloud. It ensures that all operations and data are associated with the correct organization.

<u>Steps to Find Your Org ID  </u>:
1. Open the [Mist Portal](https://manage.mist.com/signin.html#!signIn).  
2. Navigate to **Organization > Admin > Settings** from the left menu.  
   <img width="922" alt="OrgIdMenu" src="https://github.com/user-attachments/assets/97cf2f1e-738b-4756-8b8f-ed96bf61a301" />

3. Locate the **Organization ID** displayed near the top of the page.  
4. Click the copy button to copy the Org ID.  
   <img width="600" alt="orgId" src="https://www.juniper.net/documentation/us/en/software/mist/mist-management/images/s053928.png" />

> **Note:** The Org ID is generated by Juniper Mist and cannot be modified.

## Floor plan - (MistMap)

- Our goal is to provide indoor location services. This requires a map, specifically a floor plan.
- In the Mist portal, we can upload the floor plans. We call these the MistMaps.

<u>Maps Supported</u>
- Mist Map: Map Type (jpeg, png, gif)
- Micello
- Jibestream

Conversion from Mist Coordinates to other maps __Jibestream__:<br>
jibestreamX = (mistX*1000)/mmpp
jibestreamY = (mistY*1000)/mmpp

Where mmpp is MilliMeterPerPixel which is specific to map and will be provided by jibestream itself

<u>How to add the Floor Plan in Mist Portal:</u>

- Go to __Location--> Live View__ – here it will show all of the existing floorplans, if there are none then it will tell you to add the floorplan with a button.
<img width="731" alt="Screenshot 2023-04-15 at 8 26 32 PM" src="https://user-images.githubusercontent.com/122332297/232232555-c68cd442-fd37-4d93-8a4f-0399a120972d.png">


- To add a floor plan, click on the __"Add FloorPlan"__ or __"Import FloorPlan"__ button based on your requirements. You will be prompted to provide a name for the floor. Once you have entered the name, press __"Enter"__, and you will be asked to upload the floor plan image. Simply drag and drop the image into the designated area and click on the __"Upload"__ button.
<img width="540" alt="Screenshot 2023-04-15 at 8 26 39 PM" src="https://user-images.githubusercontent.com/122332297/232232572-84a5fe71-919d-437b-8881-5ec656be39fa.png">


- The final step in configuring the floor plan is to add the PPM (Pixels per meter) value. This indicates the distance in meters that each pixel on the floor plan represents.
    
## Positioning Access Points

Positioning the AP in the Mist Portal exactly as it is in the real world is crucial. Failing to do so will result in an inaccurate Mist Point.

<u>How to position APs in the floor plan in the <b>Mist Portal</b></u>

Go to __Location -> Live View -> Setup Floorplan__, from here you can see the list of APs that are claimed to that site and move them around to whereever you want. 

This is one of the examples of floor plan with AP installed.

<img width="601" alt="Screenshot 2023-04-15 at 8 26 46 PM" src="https://user-images.githubusercontent.com/122332297/232232592-96ab55a3-d677-4585-8a27-bdc85eb06344.png">


## Wayfinding Paths

Wayfinding paths can be created to help the location estimate gravitate towards the paths drawn out. The wayfinding paths can also be used by your app to draw the shortest route for wayfinding. To generate the path, we can use the Mist portal and define the route directly on the map. For that

- Go to Location -> Live View -> Choose the floor plan
- Click the __Wayfinding paths__ button
<img width="477" alt="Screenshot 2023-04-15 at 8 26 50 PM" src="https://user-images.githubusercontent.com/122332297/232232602-4307212f-6ede-48dc-b529-7e3fddd932db.png">

- You will see the Following options
<img width="265" alt="Screenshot 2023-04-15 at 8 26 54 PM" src="https://user-images.githubusercontent.com/122332297/232232612-16ebbbc8-3fb5-49ee-9fa3-e43119b56c0c.png">

- Draw paths in areas where there will be people walking and moving through; be sure to draw paths in every area where you intend to utilize the SDK clients. Make sure that all path segments are connected to each other.
<img width="310" alt="Screenshot 2023-04-15 at 8 26 59 PM" src="https://user-images.githubusercontent.com/122332297/232232619-f0b3a1b5-9b9a-45bd-8b50-2547c6395116.png">

for more [https://www.mist.com/documentation/adding-wayfinding-paths/]

## Virtual Beacons

vBeacons are a Mist-patented technology that enables the provision of proximity-related information. The advantage of vBeacons is that they can be placed anywhere on the floor plan without concerns about battery life or relocation issues. Similar to real beacons, ranging APIs can be used for vBeacons. It’s important to note that these do not act as stand-ins for real beacons and are only for proximity-related notification information. Meaning that placing these vBeacons on your floorplan will not help increase accuracy.

__To add the vBeacons,__
- Go to __Location->Live View->__ select the floor plan->click the __Beacons and Zones__
<img width="512" alt="Screenshot 2023-04-15 at 8 30 28 PM" src="https://user-images.githubusercontent.com/122332297/232232669-7b02012f-0cbc-4774-9fa5-08f1109508cc.png">

- Now the user can create and move the vBeacon wherever he wants. All the Green circles are vBeacons
<img width="334" alt="Screenshot 2023-04-15 at 8 27 05 PM" src="https://user-images.githubusercontent.com/122332297/232232694-1e353cfa-7e93-4bea-b953-15e40cad7a46.png">


- Furthermore, we have the flexibility to customize the beacon according to your requirements. If you wish to remove a beacon, you can choose the "__Remove__" option, or if you want to make any modifications to the beacon, you can select the "__Edit__" option.
<img width="330" alt="Screenshot 2023-04-15 at 8 27 09 PM" src="https://user-images.githubusercontent.com/122332297/232232706-fa801797-5392-4e7d-bd4c-6ee8c0058bf4.png">


- If you intend to edit a beacon, you should fill the necessary details in the edit popup and save the changes. On the other hand, if you wish to delete a beacon, simply click the "__Delete__" button.
<img width="508" alt="Screenshot 2023-04-15 at 8 27 13 PM" src="https://user-images.githubusercontent.com/122332297/232232711-5f4103b5-d0e6-4829-a782-0f80942be72d.png">



## Zones

- A zone is a customized area defined on the Mist map that enables notifications to be sent to provide location-specific information to customers. We can send notifications when a user enters the specified zone in the Mist portal.
- To add zones, Go to Location->Live View-> select the floor plan->click the Beacons and Zones.
- And click add location Zone and drag the area on the floor plan to create the zone.
- Refer the highlighted area in the image for the zone.
<img width="282" alt="Screenshot 2023-04-15 at 8 27 18 PM" src="https://user-images.githubusercontent.com/122332297/232232716-94a229c9-3229-4747-ac6e-afe83d879977.png">
    
As same as virtual beacons, we have options to edit and delete the zones.

## App Wakeup

App wakeup refers to the act of bringing the app back to an active state when it enters the range of a registered beacon. This feature is primarily related to the app itself and not the Mist SDK. However, you can initiate the SDK in the background when you receive the callback in the killed state and utilize it for analytics purposes instead of navigation or location.

For wakeup we are using the [Apple CLBeaconRegion API using iBeacon](https://developer.apple.com/documentation/corelocation/determining_the_proximity_to_an_ibeacon) in iOS.
Apple had a method didEnterRegion and didExitRegion delegate methods in Core Location
package to handle such a scenario better.
For Android we are using ALTBeacon to achieve AppWakeup.


<br> 

# Integration Steps:       

1. Import the Mist SDK into your Swift file where you plan to use it.

    ```swift 
    import MistSDK
    ```

2. Create a Mist.Configuration object with your Mist Organization ID (orgId) and SDK token (sdkToken). Optionally, you can provide a unique clientUUID, set a logLevel, and enable or disable logs.

    ```swift 
    let sdkConfig = Mist.Configuration(orgId: <OrgId>,
                                       sdkToken: <Mobile SDK Token>
                                       clientUUID: <ClientId>,  // Optional
                                       logLevel: <LogLevel>,    // Optional
                                       enableLog: <true/false>) // Optional              
    ```
    To use default configuration:
    ```swift
    let sdkConfig = Mist.Configuration.default((orgId: <OrgId>, sdkToken: <Mobile SDK Token>)
    ```
    
    **<ins>Log levels:</ins>**<br></br>
      The names of the different Log levels and their description are given below.
      
      | logLevel     | Description                                          |
      | ------------ | ---------------------------------------------------- |
      | DEBUG        | The DEBUG log level should be used for information that may be needed for diagnosing issues and troubleshooting or when running application in the test environment for the purpose of making sure everything is running correctly. |
      | INFO         | The standard log level indicating that something happened, the application entered a certain state.|
      | ERROR        | The log level that should be used when the application hits an issue preventing one or more functionalities from properly functioning.|
      | WARNING      | The log level that indicates that something unexpected happened in the application, a problem, or a situation that might disturb one of the processes.|
      | VERSBOSE     | Very detailed information, intended only for development.|

3.  Initialize the `IndoorLocationManager`

    The `IndoorLocationManager` is responsible for handling location updates. You need to get the shared instance of this manager.

    ```swift 
    let mistManager = IndoorLocationManager.shared
    ```

4. Start the location SDK.

    Start the location SDK with the `start(with:delegate:)` method. This will initialize the SDK and begin location tracking. You will also need to assign a delegate to handle the location updates.
    
    ```swift 
    mistManager.start(with: sdkConfig, delegate: self)
    ```
    | Parameter   | Description                                                                                 |
    |-------------|---------------------------------------------------------------------------------------------|
    | `sdkConfig` | The configuration object containing Mist credentials (`orgId`, `sdkToken`) and optional settings like `clientUUID`, `logLevel`, and `enableLog`|
    | `delegate`  | The object (typically your view controller) that implements the `IndoorLocationDelegate` protocol to handle events such as location updates and errors|

5. Once we have done all the steps, we will be able to get all the required parameters in the respective events under `didReceive(event: Mist.Event)`.

    ### IndoorLocationDelegate
    To handle all the MistSDK events efficiently, you need to **override the `didReceive()` method** and manage the incoming events using a `switch` statement with `case` conditions.

    ```swift
    func didReceive(event: Mist.Event) {
            switch event {
                case .eventName():
                    // handle event here
    ```
    The following are the list of events:    
    
    > MistEvent 

    | Sub Events    | Description                                          |
    | --------------------------|---------------------------------------------------- |
    | OnReceivedClientInfo      | Event for client information when enrolment successful or client name has been updated from SDK |
    | OnReceivedAllMaps         | Event for all sites maps data                                                                   |
    | OnMapUpdate               | Event for current map data                                                                      |
    | OnUpdateVirtualBeaconList | Event for all Virtual Beacons for the current map                                               |
    | OnRelativeLocationUpdate  | Event for current mist point                                                                    |
    | OnEnterZone               | Event when the client enters the zone                                                           |
    | OnExitZone                | Event when the client exits the zone                                                            |
    | OnRangeVirtualBeacon      | Event when the client is in the range of a VirtualBeacon                                        |
    | OnError                   | Event for any error occurred                                                                    |
    | OnMessage                 | Event for current sdk status                                                                    |
   
    **<ins>Example</ins>**<br>
    ```swift
        func didReceive(event: Mist.Event) {
        switch event {
        case .onReceivedClientInfo(let client):
            debugPrint(">>> onReceivedClientInfo UUID => \(client.deviceId ?? "-")")
            
        case .onReceivedAllMaps(let maps):
            debugPrint(">>> onReceivedAllMaps \(maps.count)")
            
        case .onMapUpdate(let map):
            guard let url = map.url, let mapUrl = URL(string: url) else { return }
            currentMap = map
            delegate?.didUpdateMap(mapUrl)
            debugPrint(">>> onMapUpdate \(map.name ?? "-")")
            
        case .onUpdateVirtualBeaconList(let vBeacons):
            debugPrint(">>> onUpdateVirtualBeaconList \(vBeacons.count)")
            
        case .onRelativeLocationUpdate(let relativeLocation):
            guard let map = currentMap, let ppm = map.ppm else { return }
            let location = CGPoint(x: relativeLocation.x * ppm, y: relativeLocation.y * ppm)
            debugPrint(">>> didUpdateRelativeLocation x = \(location.x) y = \(location.y) lat = \(relativeLocation.lat), lon = \(relativeLocation.lon)")
            delegate?.didUpdateLocation(location)
            
        // ZONE - Notification
        case .onEnterZone(let zone):
            debugPrint(">>> didEnterZone \(zone.name!)")
        case .onExitZone(let zone):
            debugPrint(">>> didExitZone \(zone.name!)")
            
        // VirtualBeacon - Notification
        case .onRangeVirtualBeacon(let vBeacon):
            debugPrint(">>> didRangeVirtualBeacon \(vBeacon.name!)")
            
        case .onError(let error):
            debugPrint(">>> didErrorOccur = \(error.localizedDescription)")
            
        default: 
            break
        }
    ```
    ### Mist.Events
    - User can handle these events inside didReceive delegate from SDK.

    1. **<ins>onReceivedClientInfo:</ins>**<br>
    
        When a client successfully completes enrollment or updates their name, you can retrieve their updated information. This ensures that the most current client details are available, reflecting any recent changes. to get such a info add `onReceivedClientInfo` 
        ```swift
        case onReceivedClientInfo(MistSDK.Mist.Client)
        ```

        ><center> Mist.Client </center>
        | Property | Datatype | Description |
        |----------|----------|-------------|
        | name     | String?  | The name of the client. |
        | orgId    | String?  | The organization ID associated with the client. |
        | orgName  | String?  | The organization name associated with the client. |
        | deviceId | String?  | The device ID of the client. |

    2.  **<ins>onReceivedAllMaps:</ins>**<br>
         
         To obtain all site maps, simply add `onReceivedAllMaps` event to access all maps and sites.
         This event returns us maps for all sites in the entire organization.

        ```swift
        case onReceivedAllMaps([MistSDK.Mist.Map])
        ```
        ><center> Mist.Map </center>
        | Property             | Datatype               | Description                                                                 |
        |----------------------|------------------------|-----------------------------------------------------------------------------|
        | id                   | String?                | The ID of the map.                                                          |
        | name                 | String?                | The name of the map.                                                        |
        | siteId               | String?                | The site ID associated with the map.                                        |
        | orgId                | String?                | The organization ID associated with the map.                                 |
        | type                 | String?                | The type of the map.                                                        |
        | locked               | Bool?                  | Indicates whether the map is locked.                                        |
        | originX              | Double?                | The x-coordinate origin of the map.                                          |
        | originY              | Double?                | The y-coordinate origin of the map.                                          |
        | width                | Double?                | The width of the map.                                                       |
        | height               | Double?                | The height of the map.                                                      |
        | ppm                  | Double?                | The pixels per meter ratio of the map.                                      |
        | widthM               | Double?                | The width of the map in meters.                                             |
        | heightM              | Double?                | The height of the map in meters.                                            |
        | createdTime          | Int64?                 | The timestamp of when the map was created.                                  |
        | modifiedTime         | Int64?                 | The timestamp of when the map was last modified.                            |
        | url                  | String?                | The URL of the map.                                                         |
        | thumbnailUrl         | String?                | The URL of the map thumbnail.                                               |
        | wayFindingPath       | MistSDK.Mist.Path?     | The path data for wayfinding on the map.                                    |
        | wallPath             | MistSDK.Mist.Path?     | The path data for walls on the map.                                         |
        | siteSurveyPath       | [MistSDK.Mist.Path]?  | The path data for site survey on the map.                                   |
        | wayfinding           | MistSDK.Mist.Wayfinding? | Information about wayfinding on the map.                                   |
        | latlngBr             | MistSDK.Mist.LatlngBr? | The bottom-right latitude and longitude coordinates of the map.           |
        | latlngTl             | MistSDK.Mist.LatlngTl? | The top-left latitude and longitude coordinates of the map.               |
        | drInternal           | MistSDK.Mist.DRInternal? | Internal data related to DR                      |
        | geoRefParamsv2       | MistSDK.Mist.GeoRefParamsV2? | Georeferencing parameters for the map.                                 |
        | orientation          | Int?                   | The orientation of the map.                                                 |
        | occupancyLimit       | Int64?                 | The occupancy limit of the map.                                             |
        | intendedCoverageAreas| '[[String : String]]?   | The intended coverage areas of the map.                                     |

    
    3. **<ins>onMapUpdate:</ins>**<br>

        To get the current map data, simply add `onMapUpdate` event to retrieve the latest map information.
        
        - This event will be triggered in the following situations.
            - initially when the mobile receives relative location.
            - When the current floor plan has been changed (if the user moves from one floor to another).
        
        ```swift
        case onMapUpdate(MistSDK.Mist.Map)
        ```  

    4. **<ins>onUpdateVirtualBeaconList:</ins>**<br>
     
        To get all Virtual Beacons for the current map, simply add `onUpdateVirtualBeaconList` event to retrieve the complete beacon data.
        ```swift
        case onUpdateVirtualBeaconList([MistSDK.Mist.VirtualBeacon])
        ```

        ><center> Mist.VirtualBeacon </center>
        | Property        | Datatype                    | Description                                                                  |
        |-----------------|-----------------------------|------------------------------------------------------------------------------|
        | orgId           | String?                     | The organization ID associated with the virtual beacon.                      |
        | siteId          | String?                     | The site ID associated with the virtual beacon.                              |
        | mapId           | String?                     | The map ID associated with the virtual beacon.                               |
        | vbId            | String?                     | The ID of the virtual beacon.                                               |
        | vbUUID          | String?                     | The UUID of the virtual beacon.                                             |
        | vbMajor         | Int?                        | The major value of the virtual beacon.                                      |
        | vbMinor         | Int?                        | The minor value of the virtual beacon.                                      |
        | power           | Int?                        | The power of the virtual beacon.                                            |
        | powerMode       | String?                     | The power mode of the virtual beacon.                                       |
        | message         | String?                     | A message associated with the virtual beacon.                               |
        | createdTime     | Int64?                      | The timestamp of when the virtual beacon was created.                       |
        | modifiedTime    | Int64?                      | The timestamp of when the virtual beacon was last modified.                  |
        | tagId           | String?                     | The tag ID associated with the virtual beacon.                              |
        | name            | String?                     | The name of the virtual beacon.                                             |
        | url             | String?                     | The URL associated with the virtual beacon.                                 |
        | position        | MistSDK.VBeaconPosition?    | The position information of the virtual beacon.                             |
        | additionalInfo  | MistSDK.Mist.AdditionalInfo?| Additional information about the virtual beacon.                            |

    
    5. **<ins>onRelativeLocationUpdate:</ins>**<br>
    
        To get the current relative position on the map, simply add `onRelativeLocationUpdate` event to retrieve the data. This event will get triggered, when relative postions of the client is updated.
        ```swift
        case onRelativeLocationUpdate(MistSDK.Mist.Point)
        ```

        ><center> Mist.Point </center>
        | Property   | Datatype  | Description                                       |
        |------------|-----------|---------------------------------------------------|
        | map        | MistSDK.Mist.Map | The map associated with the point.     |
        | x          | Double    | The x-coordinate of the point.                   |
        | y          | Double    | The y-coordinate of the point.                   |
        | lat        | Double    | The latitude of the point.                       |
        | lon        | Double    | The longitude of the point.                      |
        | latency    | Int64     | The latency associated with the point.           |
        | heading    | Double    | The heading (direction) of the point.            |
        | speed      | Double    | The speed associated with the point.             |
        | hasMotion  | Bool      | Indicates whether the point has motion.          |

    
    6. **<ins>onEnterZone:</ins>**<br>

        To receive zone notifications onEnter, add this `onEnterZone` if you want to monitor when the client moves into a particular zone area.
        ```swift
        case onEnterZone(MistSDK.Mist.Zone)
        ```

    7. **<ins>onExitZone:</ins>**<br>
    
        To receive zone notifications onExit, add `onExitZone` event if you want to monitor when the client moves out of a particular zone area.
        ```swift
        case onExitZone(MistSDK.Mist.Zone)
        ```
        ><center> Mist.Zone </center>
        | Property       | Datatype              | Description                                                   |
        |----------------|-----------------------|---------------------------------------------------------------|
        | name           | String?               | The name of the zone.                                         |
        | timestamp      | String?               | The timestamp associated with the zone.                       |
        | origin         | String?               | The origin of the zone.                                       |
        | level          | Int?                  | The level of the zone.                                        |
        | recipient      | String?               | The recipient of the zone.                                    |
        | recipientId    | String?               | The ID of the recipient of the zone.                           |
        | userId         | String?               | The ID of the user associated with the zone.                  |
        | zoneId         | String?               | The ID of the zone.                                           |
        | mapId          | String?               | The ID of the map associated with the zone.                   |
        | siteId         | String?               | The site ID associated with the zone.                         |
        | orgId          | String?               | The organization ID associated with the zone.                 |
        | clientType     | String?               | The type of client associated with the zone.                  |
        | isRandom       | Bool?                 | Indicates if the zone is random.                              |
        | zonePosition   | MistSDK.ZonePosition? | The position information of the zone.                         |
        | trigger        | MistSDK.Mist.ZoneTrigger? | The trigger associated with the zone.                      |
        | time           | String?               | The time associated with the zone.                             |
        | sinceTime      | String?               | The since time associated with the zone.                      |
        | timeEpoch      | Int64?                | The epoch time associated with the zone.                      |
        | sinceTimeEpoch | Int64?                | The epoch time since associated with the zone.                |
        | sessionId      | String?               | The session ID associated with the zone.                      |
        | duration       | Int64?                | The duration associated with the zone.                        |

    8. **<ins>onRangeVirtualBeacon:</ins>**<br>  
    
        To receive notifications when the client is within the range of a Virtual Beacon, add `onRangeVirtualBeacon` event to monitor proximity.
        ```swift
        case onRangeVirtualBeacon(MistSDK.Mist.VirtualBeacon)
        ```
     9. **<ins>onError:</ins>**<br>  
    
        To receive notifications when the SDK faces any issues, add `onError` event.
        This event will get triggered, if the SDK faces any error rather than getting any positive response. And it will help us by giving us two values.


        ```swift
         case onError(let error)
        ```

        ><center> ErrorType </center>
        | Error                  | Description                                               |
        | ---------------------- | --------------------------------------------------------- |
        | invalidSDKToken        | The SDK token provided is incorrect or invalid.           |
        | sdkNotStarted          | The SDK was not started.                                  |
        | notConnected           | MistSDK is not connected to the cloud.                    |
        | authorizationFailure   | Authorization failure.                                    |
        | clientEnrollmentFailed | There was an error in Client Enrollment.                 |
        | clientUpdationFailed   | Failed to save client name                                |
        | unableToGetClientDetails | There was an error in fetching client details.                |
        | mapGraphDataNotAvailable | Map data not available.                                 |
        | noBleFound               | MistSDK is stopped. No vBLE Beacon found.                 |
        | noBleBeaconFound         | PreCheck - No Mist BLE Beacon found.                     |
        <br>



7. And finally we call the stop method to stop the sdk:

    _Swift_:
    ```swift 
    mistManager.stop()
    ```

## Methods Available in IndoorLocationManager


1. `start(with:delegate:)`
2. `stop()`
3. `getWayfindingPath(to:)`
4. `saveClient(name:)`
5. `getClientInformation()`
6. `clientUUID`

## 1 - start
- This method will start the MistSDK.
- **Usage:**

    ```swift
    mistManager.start(with: sdkConfig, delegate: self)
    ```
## 2 - stop
 - This method will stop MistSDK.
 -  It doesn’t take any arguments and won’t return anything.
 - **Usage:**

    ```swift
    mistManager.stop()
    ```    
-----
## 3 - getWayfindingPath
- This method will return a list of nodes to be traversed when we want to draw the path towards the destination.
- This is also the instance method, so invocation should be via instance of class only..
- We should pass the destination - (an object of type MistSDK.MistPosition) as an argument.
- It will return a sequence of nodes to be traversed in an array format of type <b>`[MistSDK.Mist.Node]`</b>.
- **Usage:**

    ```swift
    let nodes = mistManager.getWayfindingPath(to: MistPosition.init(x: 10, y: 10))
    ```

## 4 - saveClient

- This method saves the client information to the Mist server (the client is the current user in the session).  
- The user can send their name to the server via this method. The SDK will invoke the API to update the username on the server. After this process, the user can be easily found on the map using this name.  
- It takes the name as a parameter.  

- **Usage:**  
    ```swift
    mistManager.saveClient(name: "<username>")
    ```
## 5 - getClientInformation
- It fetches the client information from the server.  
- To get the client information, subscribe to `didReceive(event: Mist.event)` and use `case onReceivedClientInfo(let client)`
- **Usage:**

    ```swift
    mistManager.getClientInformation()
    ```

## 6 - clientUUID
- This variable will give us the current Mist User UUID from the server.
- **Usage:**

    ```swift
    let mistUUID = mistManager.clientUUID
    ```
<br>
<br>