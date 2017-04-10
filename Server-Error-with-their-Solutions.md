**error1:-server is not installed already having a server**

steps for remove server & add new server

1>Open Window -> Preferences -> Server -> Installed Runtimes to create a Tomcat installed runtime.
2>Click on Add… to open the New Server Runtime dialog, then select your runtime under Apache (Apache Tomcat v7.0 in this example).
3>Click Next , and fill in your Tomcat installation directory :
4>Ensure the selected JRE is a full JDK and is of a version that will satisfy Apache Tomcat. If necessary, you can click on Installed JREs… to add JDKs to Eclipse.
Click Finish .

Link:-http://crunchify.com/eclipse-how-to-fix-installing-apache-tomcat-server-issue-blank-server-name-field/

**error2:-SEVERE: Error configuring application listener of class org.springframework.web.context.ContextLoaderListener**

solution:-

    Open the project's properties (e.g., right-click on the project's name in the project explorer and select "Properties").
    Select "Deployment Assembly".
    Click the "Add..." button on the right margin.
    Select "Java Build Path Entries" from the menu of Directive Type and click "Next".
    Select "Maven Dependencies" from the Java Build Path Entries menu and click "Finish".

Link:-http://stackoverflow.com/questions/6210757/java-lang-classnotfoundexception-org-springframework-web-context-contextloaderl
