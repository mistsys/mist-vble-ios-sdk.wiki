### Other Callbacks

```
- (void) mistManager: (MSTCentralManager *) manager didUpdateMap: (MSTMap *) map at: (NSDate *) dateUpdated;
```

This method returns the updated map for the organization.
    
```
-(void)mistManager:(MSTCentralManager *)manager beaconsSent:(NSMutableArray *)beacons;
```
    
This method returns the NSMutableArray of beacons that were found in the region of the registered organization.

```
- (void) mistManager:(MSTCentralManager *)manager didUpdatePressure: (double) pressure at: (NSDate *)dateUpdated;
```

This method returns the updated pressure when available to the app. The pressure will be a double measured in millibars.

```
-(void)mistManager:(MSTCentralManager *)manager didReceivedVirtualBeacons:(NSArray *)virtualBeacons;
```

This method returns an NSArray of virtual beacons associated with the current map of the Organization.

```-(void)mistManager:(MSTCentralManager *)manager didReceivedClientInformation:(NSDictionary *)clientInformation;
```
    
This method returns clientName information
    
```
- (void) manager:(MSTCentralManager *)manager didErrorOccurWithType: (ErrorType) errorType andDetails: (NSString *) errorDetails;
```

This method notifies the host application about any errors encountered.

```
-(void)manager:(MSTCentralManager *) manager receivedLogMessage: (NSString *)message forCode:(MSTCentralManagerStatusCode)code;
```
    
This method notifies the host application about the status of the MSTCentralManager.

```
-(void)manager:(MSTCentralManager *) manager receivedVerboseLogMessage: (NSString *)message;
```
    
This method notifies the host application about the verbose state of the MSTCentralManager status.


