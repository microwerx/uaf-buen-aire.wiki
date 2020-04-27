The Pin class in XF.GoogleMaps has an `Icon` property, which can be set by the programmer to display a custom pin icon when the pin is added to a map. `Icon` is of type `BitmapDescriptor`, which is a class that contains a PNG or a BMP. 

To set a pin's icon, use the `BitmapDescriptorFactory` class to generate a `BitmapDescriptor`. The source image can be loaded in one of three different ways:
  * From a *bundle* with `BitmapDescriptorFactory.FromBundle`
  * From a *stream* with `BitmapDescriptorFactory.FromStream`
  * From a *view* with `BitmapDescriptorFactory.FromView`

Of these three methods, the only method that worked was `FromBundle`, which loads the image from a platform-specific folder, for example the Assets/ folder on the Android platform. 

This is an example of creating a pin with a custom icon:
```C#
Pin pin1 = new Pin
{
    Position = new Position(64.83d, -147.71d),
    Label = "A Pin",
    Address = "There will be things said here",
    Icon = BitmapDescriptorFactory.FromBundle("Fifty.png")
};
```


