The tests internal package contains BaseTest. That is the class which is extended by every test, and is used to initialise the driver object which will be used in the test.

## BaseTest
BaseTest is extended by every test to create the correct driver type, and to set-up the framework in the correct manner to provide all functionality.

### instantiateDriverObject
* This calls DriverSetup's 'returnDesiredDriverType' to return the correct DriverType to be initialised by the test and utilised.
* Sets the requiresReset flag as false, to ensure it's then reset on the next run
* Configures the driver based on parameters for:
** Requires reset
** Maximising browser window
** Setting user agent

### initialiseNewScreenshotCapture
Initialises the screenshot capture mechanism and uses the Issue/TestCaseId if annotated in the test.

### getDriver
Returns the wrapped driver object

### setUserAgent
Sets the user agent retrieved from the browser, to the class

### closeDriverObject
After all tests have been ran, it loops through all active driver types and tears down each driver.

### createAllureProperties
Runs after every test to create the allure properties for that run

### getSessionId
Gets the session ID from the driver of the current test

### getUserAgent
Retrieves the user agent from a JS call in the browser