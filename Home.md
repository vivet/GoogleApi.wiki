Using the different GoogleApi is easy.  
Google Maps, Places, Translate and Search is supported, and all follow the same pattern of usage.  

Below is a simple geocoding example:  

```csharp
var request = new GeocodingRequest
{  
    Address = "my address"`  
};
var result = GoogleMaps.Geocode.Query(request);
```

Most request are as easy as the above, and all properties are documented from Googles online documentation.  

Enjoy!