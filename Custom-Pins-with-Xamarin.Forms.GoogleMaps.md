The Pin class in XF.GoogleMaps has an `Icon` property, which can be set by the programmer to display a custom pin icon when the pin is added to a map. `Icon` is of type `BitmapDescriptor`, which is a class that contains a PNG or a BMP. 

To set a pin's icon, use the `BitmapDescriptorFactory` class to generate a `BitmapDescriptor`. The source image can be loaded in one of three different ways:
  * From a **bundle** with `BitmapDescriptorFactory.FromBundle`
  * From a **stream** with `BitmapDescriptorFactory.FromStream`
  * From a **view** with `BitmapDescriptorFactory.FromView`

Of these three methods, the only method that worked was `FromBundle`, which loads the image from a platform-specific folder. 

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
The pin was given the image `fifty.png` as an icon, which was simply a PNG placed in the Android Assets/ folder or the iOS BundleResource/ folder.

For more information, see [CustomPinsPage.xaml.cs](https://github.com/amay077/Xamarin.Forms.GoogleMaps/blob/master/XFGoogleMapSample/XFGoogleMapSample/CustomPinsPage.xaml.cs) in the XF.GoogleMaps repository.

