_NB - you can use any IDE you like (eg IntelliJ) but we've generally been using Eclipse to write tests_

1. Download the latest Eclipse IDE for Java developers from [here](http://www.eclipse.org/downloads/)
2. Install testNG for eclipse - as described [here](http://testng.org/doc/download.html)
3. Create a new workspace and open package explorer. Right click the package explorer and select **'Import'**. 
4. Select **Maven > Existing maven projects**, and select the frameworkium folder containing the pom.xml. The project should then be loaded into the package explorer.
5. Expand the solution to the 'tests' level, and expand  to com/frameworkium/tests/web/TheInternetHerokuWebTest.java
6. Right click this java file and choose **Run As > TestNG Test**
7. The dependencies should all load,  the project should build, and the sample Heroku tests should now run.

You're ready to go!