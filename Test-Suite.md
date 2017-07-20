Running the test suite is fairly simple.  

Only a few settings needs to be specified in order for the test suite to work.  
The test project stores settings related to your Google subscription (free or paid) in `application.default.json`. Most importantly your `ApiKey`, used to identify you when invoking requests. More information about generating a key can be found here: https://console.developers.google.com/

The settings are loaded during test fixture setup, and accessible by all test implementations.  
The settings file looks like this (json):  
`{`  
  `"ApiKey": "",`  
  `"CryptoKey": "",`  
  `"ClientId": "",`  
  `"SearchEngineId": "",`  
  `"SearchEngineUrl": ""`  
`}`  