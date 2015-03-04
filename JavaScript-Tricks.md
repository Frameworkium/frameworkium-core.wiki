**DO NOT USE ANY OF THESE UNLESS IT'S THE ONLY OPTION LEFT!**

Your tests are supposed to be simulating user actions and user flows, so injecting javascript is not to be used unless some weirdness means that selenium cannot do something that a user can.

### Unhiding hidden controls

**Example**

In order to upload a file to a site, the 'choose files' input control is used. To a user, this will open a file browser on whatever platform they're on. To selenium, clicking this link will open a screen that it then cannot interact with.

In order to get around this, as we've seen in example tests, we can SendKeys(/path/to/file) directly on the input control - eg `chooseFilesInputButton.sendKeys("/path/to/file");`, which bypasses the file browser that selenium cannot handle.

**Problem**

However, in some cases, the input control might be hidden on the page, with a prettified div used on top of it:

```html
<div id="input-button">
  <input class="hidden"... ... ... >
</div>
```

SendKeys to the div does not have the same effect as SendKeys to the 'input', and because the input control is hidden, selenium cannot interact with it (though you can see it in the html).

**Solution**

The solution is to use a javascript executor in your page object to modify the style of the input button such that selenium can interact with it. The method below demonstrates this.

```java
@Name("Upload input")
@FindBy(css="div#upload-button input")
private WebElement uploadInput;


@Step("Upload a file")
public void tryAnUpload(File fileToUpload)
{
  //Css Locator for the hidden input button
  String locator = "document.querySelector('div#upload-button input')";

  //Use Javascript executor to make the input button visible
  ((JavascriptExecutor) driver).executeScript(locator + ".style.width = '200px'");
  ((JavascriptExecutor) driver).executeScript(locator + ".style.height = '10px'");
  ((JavascriptExecutor) driver).executeScript(locator + ".style.opacity = '100'");

  //Send the file path directly to the input button via sendKeys - this performs the upload
  uploadInput.sendKeys(fileToUpload.getAbsolutePath());

}
```