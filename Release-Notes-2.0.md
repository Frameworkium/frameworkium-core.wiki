# Frameworkium 2.0 Release Note
## Major Changes
### Client breaking changes
* Change Java package structure, notably:
  * `pages.internal.BasePage` -> `core.ui.pages.BasePage`
  * `pages.internal.Visible` -> `core.ui.annotations.Visible`
  * `pages.internal.Invisible` -> `core.ui.annotations.Invisible`
  * `tests.internal.BaseTest` -> `core.ui.tests.BaseTest`
  * `pages.internal.PageFactory` -> `core.ui.pages.PageFactory`
* Introduced `ForceVisible` visibility annotation which should only be used as a last resort when trying to make an element, which is normally occluded or not displayed, visible
* Enforced only one Visibility related annotation per field i.e. one of `Visible`, `Invisible`, `ForceVisible`
* Enforced only one TestID Annotation i.e. one of `TestCaseId` or `Issue`
* Visibility annotations now work with `WebElement`s, `HtmlElement`s, `TypifiedElement`s and `List`s thereof.

### New/Improved Functionality of Note
 * Rewrote Visibilty annotation
 * Added Visibility class
   * e.g. `new Visibility().forceVisible(element)`
 * New PageFactory method for specifiying timeout
   * e.g. `PageFactory.get(Page.class, 60)` or `PageFactory.get(Page.class, url, 60)`
 * REST API testing
   * `com.frameworkium.core.api.services.BaseService`
   * `ServiceFactory`
* Updated ngWebDriver and added method `waitForAngularRequestsToFinish` to `BasePage`
* Send screenshots to Capture asynchronously i.e. no longer block test execution. 

## Minor Changes

* Started a [Release Notes page](https://github.com/robertgates55/frameworkium-core/wiki/Release-Notes)
* Removed Eclipse Formatter
* Updated all dependences to latest versions
* Improved logging
* Utilised more Java 8 goodness: Streams, lambdas etc.
* Added tests to core to help prevent introduction of bugs