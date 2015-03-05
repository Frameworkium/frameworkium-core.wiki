_NB - you can use any IDE you like (eg IntelliJ) but we've generally been using Eclipse to write tests_

Download the latest Eclipse IDE for Java developers from [here](http://www.eclipse.org/downloads/)

1. Install testNG for eclipse - as described [here](http://testng.org/doc/download.html)
2. Create a new workspace and open package explorer. Right click the package explorer and select **'Import'**. 
3. Select **Maven > Existing maven projects**, and select the frameworkium folder containing the pom.xml. The project should then be loaded into the package explorer.
4. Expand the solution to the 'tests' level, and expand  to com/frameworkium/tests/web/TheInternetHerokuWebTest.java
5. Right click this java file and choose **Run As > TestNG Test**
6. The dependencies should all load,  the project should build, and the sample Heroku tests should now run.

You're ready to go!