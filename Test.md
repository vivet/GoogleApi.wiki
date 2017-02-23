Executing the test suite, requires a few client dependent settings to be specified.  
These settings are loaded from `application.default.json`, during fixture setup. By default the settings are empty as they depend on your own subscription at Google.  

The settings file looks like this:  
`{`  
  `"ApiKey": "",`  
  `"SearchEngineId": "",`  
  `"SearchEngineUrl": ""`  
`}`  

Another settings file will override the default if present, `application.json`. This file is ignored by git.
