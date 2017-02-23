## Introduction
Using the different Google Api's is easy.
Google Maps, Places, Translate and Search is supported, and all follow the same pattern of usage.


`var request = new GeocodingRequest { Address = "285 Bedford Ave, Brooklyn, NY 11211, USA" };`
`var result = GoogleMaps.Geocode.Query(request);`