# Extend Base Page

Test classes must extend com.bootstrapium.pages.internal.BasePage. This handles the setup and teardown of the WebDriver / AppiumDriver sessions.

For example:

`public class DynamicLoadingPage extends BasePage { ... }`

# Pages - Elements at the top, Operations at the bottom

## Elements
	  @Name("Username text field")
	  @Visible
	  @FindBy(css="input#inputEmail")
	  private WebElement usernameField;
	  
	  @Name("Password text field")
	  @Visible
	  @FindBy(css="input#inputPassword")
	  private WebElement passwordField;

## Operations
	@Step("Enter credentials and return logged in homepage")
	public LoggedInHomepage validLogin(String username, String password)
	{
		login(username, password);
		return PageFactory.newInstance(LoggedInHomepage.class);
	}
	
	@Step("Enter credentials and expect to stay on the login screen")
	public LoginPage invalidLogin(String username, String password)
	{
		login(username, password);
		return PageFactory.newInstance(LoginPage.class);
	}
	
	@Step("Enter username and password and click login")
	private void login(String username, String password)
	{
		usernameField.clear();
		usernameField.sendKeys(username);
		
		passwordField.clear();
		passwordField.sendKeys(password);
		
		loginButton.click();
	}