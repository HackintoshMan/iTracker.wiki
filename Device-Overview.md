## iDevice
This device links an iOS device from your iCloud account to Indigo. iDevices currently have the following states:
* Latitude
* Longitude
* Battery
* iCloud token
* Location
* Previous Location

These states are updated every time the plugin requests new data from iCloud. The Location and Previous Location states will be populated with the name of the closes iLocation device. If the iDevice is not close enough to an iLocation, then the location state will be set to "Away".

## iLocation
This device specifies a point of interest that you want to monitor. This device requires that you specify the locations latitude, longitude, and a detection radius. The detection radius is used to determine how far away a device can be before it is considered at the iLocation.

There is 1 other main state that iLocations have, the total number of iDevices considered to be at this point. This value is not just the number of devices at this current location, but the number of devices within the detection radius. This means that you can have multiple iLocations setup around a single point in order to get a better idea of what the iDevice is doing.

For example, you could create an iLocation, called "Home", at your home with a detection radius of 0.25 miles. You could also create another iLocation, called "Neighborhood", also at your home, but with a detection radius of 2 miles. If your iDevice is at home and within 0.25 miles of the iLocation, then the state for the iDevice will be "Home". However, the number of devices for the iLocation of "Home" will be 1 and the number of device for the iLocation "Neighborhood" will also be 1. This can be helpful in determining when to perform certain actions. You may want to turn out some lights when a device leaves "Home", but not turn the AC off if they are simply going for a walk.