As per the examples on the [Page Objects] page, we identify elements on Web pages using the @FindBy annotation, and passing in selector strings.

##@FindBy(linkText = "Click here to view")
linkText does exactly what it says on the tin - searches for any links on the page that display the text specified

##@FindBy(css = "input#fromButton")
css selectors. ••These are the preferred means of identifying controls**. Css selectors are generally easier to read than xpath, and (in certain scenarios) far faster. See [here](http://flukeout.github.io) for an interactive game to help you learn the syntax

Click [here](http://www.cheetyr.com/css-selectors) for a cheat sheet for css selectors

##@FindBy(xpath = "//div")
xpath selectors