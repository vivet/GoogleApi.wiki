Running the test suite is fairly simple.  

A couple of settings must be specified in the `application.default.json` of the test project.
The most important setting is the `ApiKey`, which identifies you towards Google and your subscription to their Api's. Most can be used for free, with a request usage cap. Some requires a paid subscription. Some Api's can even be used without a key. More information about how to get a key, see here: https://console.developers.google.com/

The settings file is loaded during test fixture setup, and accessible by all test implementations.  
The settings file looks like this:  
`{`  
  `"ApiKey": "",`  
  `"SearchEngineId": "",`  
  `"SearchEngineUrl": ""`  
`}`  