### Other Callbacks

### didUpdateDRMap:        
This method returns the updated map for the organization.           
```objectivec
- (void) mistManager: (MSTCentralManager *) manager didUpdateDRMap: (MSTMap *) map at: (NSDate *) dateUpdated;
```


###  beaconsSent:             
This method returns the NSMutableArray of beacons that were found in the region of the registered organization.
```objectivec
-(void)mistManager:(MSTCentralManager *)manager beaconsSent:(NSMutableArray *)beacons;
``` 

### didUpdatePressure:           
This method returns the updated pressure when available to the app. The pressure will be a double measured in millibars.
```objectivec
- (void) mistManager:(MSTCentralManager *)manager didUpdatePressure: (double) pressure at: (NSDate *)dateUpdated;
```

### didReceivedVirtualBeacons:          
This method returns an NSArray of virtual beacons associated with the current map of the Organization.
```objectivec
-(void)mistManager:(MSTCentralManager *)manager didReceivedVirtualBeacons:(NSArray *)virtualBeacons;
```

### didReceivedClientInformation:               
This method returns clientName information

```objectivec
-(void)mistManager:(MSTCentralManager *)manager didReceivedClientInformation:(NSDictionary *)clientInformation;
```
    
### didErrorOccurWithType:                         
This method notifies the host application about any errors encountered.   
```objectivec
- (void) manager:(MSTCentralManager *)manager didErrorOccurWithType: (ErrorType) errorType andDetails: (NSString *) errorDetails;
```

### receivedLogMessage
This method notifies the host application about the status of the MSTCentralManager.
```objectivec
-(void)manager:(MSTCentralManager *) manager receivedLogMessage: (NSString *)message forCode:(MSTCentralManagerStatusCode)code;
```

### receivedVerboseLogMessage:           
This method notifies the host application about the verbose state of the MSTCentralManager status.
```
-(void)manager:(MSTCentralManager *) manager receivedVerboseLogMessage: (NSString *)message;
```
    


