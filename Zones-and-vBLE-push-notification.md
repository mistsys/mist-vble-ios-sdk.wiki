Mist SDK provide you proximity related and area related notification. Using this you can provide contextual information to you user based on the proximity and area they are in.   

There're two types of notifications:      
1. zones
2. virtual beacon <em>(vBeacon)</em>.    


**zones**: zone is a custom area defined on the Mist portal to get the notification to provide vicinity related information to your customer.

**vBeacon**: vBeacon are Mist patented technology using which you can provide proximity related information and the good thing is you can move these vBeacon where ever you want to place them in your floorplan and never have to worry about any battery or relocation problems. You can use ranging API for vBeacon similar to what you can do for real beacons.  
 
#### You will get the vBeacon or zone notification in following callback:

```objectivec
//ObjectiveC
-(void)mistManager:(MSTCentralManager *)manager didReceiveNotificationMessage:(NSDictionary *)payload;
```

```swift
//Swift
func mistManager(_ manager: MSTCentralManager!, didReceiveNotificationMessage payload: [AnyHashable : Any]!) 
```

<em>The type of message let you know whether that is for *vBeacon* or *zone*, for *vBeacon* look for '**zone-event-vb**’ and for *Zone* look for '**zones-events**' in the payload dictionary</em>.    

For more detail, you can see the implementation in the sample app [Notification Use-case App](https://github.com/mistsys/mist-vble-ios-sdk/tree/master/DemoApp/Mist-sample-vbeacon-zone-notifications)



## DR Callbacks and Usage

#### Raw and Snapped DR Locations
```objectivec
//Objective C
 -(void)mistManager:(MSTCentralManager *)manager didUpdateDRRelativeLocation:(NSDictionary *)drInfo inMaps:(NSArray *)maps at:(NSDate *)dateUpdated {
    
    [Default performBlockOnMainThread:^{
        double sX = [[[drInfo objectForKey:@"Snapped"] objectForKey:@"X"] doubleValue];
        double sY = [[[drInfo objectForKey:@"Snapped"] objectForKey:@"Y"] doubleValue];
        double rX = [[[drInfo objectForKey:@"Raw"] objectForKey:@"X"] doubleValue];
        double rY = [[[drInfo objectForKey:@"Raw"] objectForKey:@"Y"] doubleValue];
        
        MSTPoint *rPoint = [[MSTPoint alloc] initWithX:rX andY:rY];
        MSTPoint *sPoint = [[MSTPoint alloc] initWithX:sX andY:sY];
        
        // using the dot
    }];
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

