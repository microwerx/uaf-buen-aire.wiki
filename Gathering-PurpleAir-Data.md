See also [PurpleAir's public Google Doc](https://docs.google.com/document/d/15ijz94dXJ-YAZLi9iZ_RaBwrZ4KtYeCy08goGBwnbCU/edit)

PurpleAir's sensor data is conveniently provided at a public API, [purpleair.com/json](https://www.purpleair.com/json). This API returns one long JSON file containing the current data of every PurpleAir sensor in the world. For our applications, that is too many. The API *can* return specific sensors by using the syntax `purpleair.com/json?show=<SensorID>|<SensorID>|...` but that only works if one knows beforehand the IDs of the sensors one wants. There is no good solution for getting all the sensors in an area, which is what this app needs to do.
In order to make that happen, Buen Aire's server-side needs to do a few things:

1. Get the global sensor list
2. Filter all of the sensors in Alaska into a smaller JSON file
3. Provide an API for the app to query that filtered list of sensors by location

The JSON files on the server are refreshed every few minutes. The sensors in the filtered "Alaska" JSON file are chosen by selecting every sensor from the global list whose coordinates are within a rectangular bounding box around Alaska. This method also selects some sensors from Canada, but not enough to be significant. The additional information may even be considered an advantage.

Access to the filtered sensor data is granted through a REST API at [uafbuenaire.azurewebsites.net/api/purpleair](https://uafbuenaire.azurewebsites.net/api/purpleair). This, similar to purpleair.com/json, returns the full filtered list. 

Additionally, the API can return more specific results by supplying a bounding box in the URL defined by the coordinates of the NE corner and the SW corner of the box. To get all of the data offered by a single sensor, use `/api/purpleair/all/<LatNE>/<LonNE>/<LatSW>/LonSW`. To get just the sensor's name, coordinates, and current PM 2.5 reading, use `/api/purpleair/simple/<LatNE>/<LonNE>/<LatSW>/LonSW`.