This package contains the code which manages your page objects and element checking upon page load. Any documentation around how page objects are constructed inside frameworkium is found [here](https://github.com/robertgates55/frameworkium/wiki/Page-Objects).

##  BasePage.java
This is the class which should be extended by every one of your page objects inside your automation project. This class will handle all the expected visible elements and any javascript frameworks like AngularJS. Due to being a key file, the methods are described below:
### then
This returns the current page object. This is important to have readable tests as the actions can be written in english. For example:
MyPage.get().then().doSomething();
### with
This returns the current page object. This is important to have readable tests as the actions can be written in english. For example:
MyPage.get().then().with().navBar().clickLink();
### get
This method will populate the page object which you're loading. It will wait until the page fully loads, all JS calls have completed and all the @Visible elements are there before the test can action on the page.
### get(url)
This will call the driver to load the page based on the url given to it, then call the get method to ensure the page loads correctly.
### waitForExpectedVisibleElements
This method retrieves all the @Visible tags from the page object, and queries the page to see if they're there.
### waitForObjectToBeVisible
Destructs the PageObject and waits for the @Visible tags to exist.
### tryToEnsureWeHaveUnloadedOldPageAndNewPageIsReady
Uses javascript calls to check whether the document.readyState is true.
### isPageAngularJS
Queries the loaded page to check whether the angular JS object exists on the page
### waitForAngularJSToBeReady
If Angular does it exist, it uses the angular method 'notifyWhenNoOutstandingRequests' to ensure that every Angular action has completed.
### executeJS
Executes JS code on the loaded page
### executeAsyncJS
Executes Async JS code on the loaded page
### getTitle
Returns the <title></title> of the page
### getSource
Returns the complete page source