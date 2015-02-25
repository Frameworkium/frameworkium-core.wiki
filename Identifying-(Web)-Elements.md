As per the examples on the [Page Objects] page, we identify elements on Web pages using the @FindBy annotation, and passing in selector strings.

###@FindBy(linkText = "Click here to view")
linkText does exactly what it says on the tin - searches for any links on the page that display the text specified

###@FindBy(css = "input#fromButton")
css selectors. _These are the preferred means of identifying controls_. Css selectors are generally easier to read than xpath, and (in certain scenarios) far faster. See [here](http://flukeout.github.io) for an interactive game to help you learn the syntax

Click [here](http://www.cheetyr.com/css-selectors) for a cheat sheet for css selectors

###@FindBy(xpath = "//div")
xpath selectors. Useful for when you need to identify an element based on the text _within_ an element, as you can specify "contains":

eg: `//div[contains(.,'Click here')]` will select the div `<div>Click here</div>`

##Tips
* If you can, try to select the actual element that you want to perform the operation on. 

eg `<div id="link-button"><a href="blah">Link</a></div>`:

`css="div#link-button a"` will be more robust to _click_ than `css="div#link-button"` since it's actually the link that you want