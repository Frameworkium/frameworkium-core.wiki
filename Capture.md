Capture is an application which was developed to provide simple/easy reporting and visibility of the running of tests inside frameworkium. It'll provide a list of recently ran tests which can be filtered by time/browser/script and provides step by step screenshots.

### ScreenshotCapture.java
Screenshot Capture is the file which contain the methods which talk to a capture instance based on the capture url maven parameter.

### ElementHighlighter.java
When screenshots are going to be taken, this class is used to provide highlighting on the selected element which is being actioned on that page. Once the screenshot has been taken, the element is un-highlighted.

## model package
The model package contains all the object types which are used by the capture package to aid it in the message/screenshot creation and capture communication.