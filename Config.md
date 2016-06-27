The config package contains the bulk of the code which configures each driver, understands the type of platform/browser which is needed and returns it to the test to be utilised.

### Property.java
This file handles all the maven parameters which get injected through the CLI in test execution. The full list of parameters below can be configured from a yaml file in `src/test/resources` and a specific file chosen at run time with the param `-Dconfig=MyFile.yaml`:
* browser: 
* firefoxProfile:
* browserVersion:
* platform:
* platformVersion:
* device:
* captureURL:
* gridURL:
* build:
* appPath:
* sauce:
* browserStack:
* jiraURL:
* spiraURL:
* resultVersion:
* zapiCycleRegEx:
* jqlQuery:
* sutName:
* sutVersion:
* jiraResultFieldName:
* jiraResultTransition:
* jiraUsername:
* jiraPassword:
* maximise:
* resolution:
* proxy:
* maxRetryCount:

### WebDriverWrapper.java
Due to the multiple types of drivers used inside frameworkium, a wrapper is used to support RemoteWebDriver, AppiumDriver and WebDriver.
