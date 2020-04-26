[Xamarin.Forms.GoogleMaps on GitHub](https://github.com/amay077/Xamarin.Forms.GoogleMaps)

Xamarin.Forms.GoogleMaps is a package for Xamarin that is focused on creating custom Google Maps elements in an application. It is more feature-rich than the default Xamarin.Forms.Maps, which is more extensible but requires complex platform-specific code to implement many of the features that XF.GoogleMaps has built-in. These three were especially helpful in the creation of this application:

* Custom pin icons
* Tile layers
* Events for camera movement

For example, here is the client-side code for putting a tile layer on a map, using OpenStreetMap as an example:
```C#
Map map = new Map();
TileLayer tileLayer = TileLayer.FromTileUri((x, y, zoom) => new Uri($"https://tile.openstreetmap.org/{zoom}/{x}/{y}.png"));
map.TileLayers.Add(tileLayer);
```
The equivalent functionality in Xamarin.Forms.Maps requires extending multiple classes, and writing platform-specific code. XF.GoogleMaps does it in two lines for all platforms.