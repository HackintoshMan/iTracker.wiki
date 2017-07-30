## Distance from/to
A variable is created for each iDevice and the location of that device to each iLocation. The value will be the distance from the iDevice to the iLocation.

For example, if you have 2 iDevices:
* Jill's iPhone
* Dan's iPhone

And you have 3 iLocations:

* Home
* Jill's Work
* Dan's Work

Then you will end up with 6 variables:

* distance_from_Jill's-iPhone_to_Home
* distance_from_Jill's-iPhone_to_Jill's-Work
* distance_from_Jill's-iPhone_to_Dan's-Work
* distance_from_Dan's-iPhone_to_Home
* distance_from_Dan's-iPhone_to_Jill's-Work
* distance_from_Dan's-iPhone_to_Dan's-Work

These variables update every time new data is received from the iCloud API.

## Polling Period