**Bootstrapium** is a template designed to get up and running quickly with Selenium and Appium. By abstracting away the complex setup and configuration, Bootstrapium enables you to write more reliable and maintainable automated tests which you can run against multiple platforms and browsers with ease.

## Getting Started

The easiest way to get starting is by using [bootstrapium-vagrant](https://github.com/jvanderwee/bootstrapium-vagrant) to create a VM with Bootstrapium and its dependencies pre-installed.

If you do not wish to use Vagrant then clone this project and ensure [PhantomJS](http://phantomjs.org) and [chrome-driver](https://sites.google.com/a/chromium.org/chromedriver/) are on your path.

Open the bootstrapium directory in a terminal window/command prompt and run the following to execute the example tests using PhantomJS.

```bash
mvn clean verify
```

Want to run your tests on a different browser? No problem, just provide the 'browser' property:

```bash
mvn clean verify -Dbrowser=chrome 
```

Running your mobile web tests using Appium on Sauce Labs is only slightly more involved:

```bash
export SAUCE_USERNAME=<username>
export SAUCE_ACCESS_KEY=<access_key>
mvn clean verify -Dplatform=ios -Dbrowser=safari -Dsauce=true 
```

A full list of commands can be found on the [Command Line Interface](https://github.com/jvanderwee/bootstrapium/wiki/Command-Line-Interface) page.

After running your tests, you can generate an [Allure](http://allure.qatools.ru) test report by simply running:

```bash
mvn site 
```