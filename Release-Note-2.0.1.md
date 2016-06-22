# Frameworkium 2.0.1 Release Note

## Major Changes

### Client breaking changes

* Renamed `AwaitedConditions` to `ExtraExpectedConditions` to improve IDE support
* Removed `__stepStart(String)` and `__stepFinish()` from API `BaseTest`
  * Use `AllureLogger.stepStart(String)` and `AllureLogger.stepFinish()` instead
  * Methods will be removed from UI `BaseTest` for release 2.1

### New/Improved Functionality of Note

* Fixed bug whereby filtering tests cases using JIRA JQL failed
* Fixed bug where `visibility` in `BasePage` wasn't updated to reflect timeout passed in from `PageFactory.newInstance(Class<T> clazz, String url, long timeoutInSeconds)` when using `BasePage.get(String url, long timeout)`
* Fixed inclusion of `-Dthreads` into the allure environment section and added `-Dconfig`
* Added `configureBrowserBeforeUse()` to `BaseTest`
  * This is enables the use of `@BeforeClass` methods for test class setup
  * Simply call `configureBrowserBeforeUse()` to initialise the browser

## Minor Changes

* Moved to travis-ci.org for CI
* Added more unit tests to help prevent bugs
* Switched to the `1.4.x` branch of `allure-testng-adaptor` as it seems more recently active than `1.5.x`
* Updated `jackson-annotations`
* Removed test scope restricton for `groovy-all`; it is needed by rest-assured and others