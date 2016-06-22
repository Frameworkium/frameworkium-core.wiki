# Frameworkium 2.0.0 Release Note
## Major Changes
### Client breaking changes
* Change Java package structure, notably:
  * `pages.internal.BasePage` -> `core.ui.pages.BasePage`
  * `pages.internal.Visible` -> `core.ui.annotations.Visible`
  * `pages.internal.Invisible` -> `core.ui.annotations.Invisible`
  * `tests.internal.BaseTest` -> `core.ui.tests.BaseTest`
  * `pages.internal.PageFactory` -> `core.ui.pages.PageFactory`
* Enforced only _one_ Visibility related annotation per field i.e. one of `@Visible`, `@Invisible`, `@ForceVisible`
* Enforced only _one_ Test ID Annotation
  * Either `@TestCaseId` or `@Issue`
* Upgraded to RestAssured 3.0.0, see [release notes](https://github.com/rest-assured/rest-assured/wiki/ReleaseNotes30) for details
* Updated AspectJ to 1.8.9 (clients need to update `aspectj.version` in your frameworkium `pom.xml`)

### New/Improved Functionality of Note
* Rewrote Visibilty annotation parsing code:
  * Visibility annotations now work with `WebElement`s, `HtmlElement`s, `TypifiedElement`s and `List`s thereof.
* Introduced `@ForceVisible` annotation. This should only be used as a _last resort_ when trying to make visible an element that is occluded or not displayed
* Added Visibility class
  * e.g. inside a Page `visibility.forceVisible(element)` or inside an HtmlElement component `new Visibility().forceVisible(element)`
* New PageFactory method for specifiying timeout
  * e.g. `PageFactory.get(Page.class, 60)` or `PageFactory.get(Page.class, "http://url", 60)`
* Updated ngWebDriver and added method `waitForAngularRequestsToFinish()` to `BasePage` for use in page objects where necessary 
* Send screenshots to Capture asynchronously i.e. no longer block test execution. 
* Added support for [Marionette](https://developer.mozilla.org/en-US/docs/Mozilla/QA/Marionette/WebDriver)
* REST API testing
  * Added new `BaseService` and `BaseTest` for API testing, for examples see the frameworkium repo.

## Minor Changes

* Started a [Release Notes page](https://github.com/robertgates55/frameworkium-core/wiki/Release-Notes)
* Removed Eclipse Formatter
* Updated all dependences to latest versions
* Improved logging
* Utilised more Java 8 goodness e.g. Streams and lambdas
* Added tests to core to help prevent introduction of bugs