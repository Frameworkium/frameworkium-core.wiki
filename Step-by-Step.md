# A Step by Step Guide

## Development Machine Setup
You can either:

* Use our [Vagrant VM](https://github.com/robertgates55/frameworkium-vagrant)

**OR** install:

* [Firefox](https://www.mozilla.org/en-GB/firefox/new/)
* [Java (JDK 7 or 8)](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [git](http://git-scm.com/downloads)
* [eclipse](https://www.eclipse.org/downloads/)
* [maven 3](http://maven.apache.org/download.cgi)
 * extract it to `C:\maven-3.2.5\`, for example, 
 * then add `C:\maven-3.2.5\bin` to your `PATH`

## Frameworkium
* Clone the latest `git clone https://github.com/robertgates55/frameworkium`
* Create a branch for your work `git checkout -b my_branch_name`
 * Tip: Understand [how to use git](http://git-scm.com/book/en/v2)

### Eclipse Configuration
* Import `eclipse-formatter.xml` in `Window -> Preferences -> Java -> Code Style -> Formatter`
* Enable **Save Actions** in `Window -> Preferences -> Java -> Editor -> Save Actions`
* Install TestNG `Help -> Eclipse Marketplace`. Search for TestNG and install

### Import
* Import Frameworkium into Eclipse: `File -> Import` then select **Existing Maven Projects** and find your local frameworkium - wait for maven to download the project dependencies
* Create a new package for your _Test Scripts_ and _Page Objects_ e.g. com.mycompany.myproject

### Your Tests

* Start by looking at the existing example tests and pages e.g. `com.frameworkium.tests.web.TheInternetHerokuWebTest` and `com.frameworkium.pages.web.WelcomePage`
* Create your own package e.g. `com.mycompany.myproject.tests` and `com.mycompany.myproject.pages`

## Other Browsers

### Chrome

### IE

### PhantomJS

## The Grid

## Test Code Architecture

### Test Scripts

### Page Objects

### Page Components