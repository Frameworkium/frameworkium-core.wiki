The config package contains the bulk of the code which configures each driver, understands the type of platform/browser which is needed and returns it to the test to be utilised.

### DriverSetup.java
This file is called from BaseTest.java to return the correct DriverType based on all the parameters given into the test execution.

### DriverType.java
The abstract class for drivers. Each browser will extend this class to give it the ability to have the default methods such ass instantiate, clear session and tear down. This is the object type which gets returned to the test to be used. Each browser which extends DriverType are located in the browsers package inside config.

### SystemProperty.java
This file handles all the maven parameters which get injected through the CLI in test execution. The full list of paramaters:
* browser
* browserVersion
* platform
* platformVersion
* device
* captureURL
* gridURL
* appPath
* sauce
* browserStack
* jiraURL
* spiraURL
* resultVersion
* zapiCycleRegEx
* jqlQuery
* sutName
* sutVersion
* jiraResultFieldName
* jiraResultTransition
* maximise

### WebDriverGuiceModule.java
The Guice module for Webdriver injection

### WebDriverWrapper.java
Due to the multiple types of drivers used inside frameworkium, a wrapper is used to support RemoteWebDriver, AppiumDriver and WebDriver.
