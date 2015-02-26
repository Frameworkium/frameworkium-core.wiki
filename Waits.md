You shouldn't need to do many waits - the pagefactory layer and @Visible tags will handle the majority of your waits behind the scenes.

However - there are times when you'll need to wait. For example:
 - we want to click a button
 - the button is initially hidden; but made visible by linking the 'more' arrow
We want to click the 'more' arrow, then wait for the button to be visible before proceeding

eg:
```java
@Visible
@Name("More Arrow")
@FindBy(css = "div#more-arrow")
private WebElement moreArrow;

@Name("Initially hidden button")
@FindBy(css = "div#button")
private WebElement initiallyHiddenButton;



public Page clickInitiallyHiddenButton()
{
  moreArrow.click();
  wait.until(ExpectedConditions.visibilityOf(initiallyHiddenButton));
  initiallyHiddenButton.click();
}
```