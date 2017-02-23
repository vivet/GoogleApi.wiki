Using the different Google Api's is easy.  
Google Maps, Places, Translate and Search is supported, and all follow the same pattern of usage.  
Below is a simple geocoding example:  

`var request = new GeocodingRequest`  
     `{`  
        `Address = "my address"`  
     `};`  
`var result = GoogleMaps.Geocode.Query(request);`  