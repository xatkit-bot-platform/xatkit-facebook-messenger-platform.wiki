* Code quality follows checkstyle's guidelines - is checked using Codacy in continuous integration. Using Codacy it should be an A.
* Code coverage is 100% - is checked using Codecov.
* The code should be maintainable to acceptable extent by Xatkit developers after Team Tutkit is done writing it. This is checked by Xatkit developers.
* Network Resilience - upon a connection issue, the last message should be resent at least 3 times with increasing delays. This is tested by breaking the connector and sending messages (which are logged).
* The connector takes care of validating web-hook events. This is tested by sending fake web-hook events to the connector and seeing whether it notices.

**Used architecture**  

We will use Java as the language of our code. We will use Mockito and JUnit for testing purposes. For CI we will be using TravisCI. We will also use Xatkit Core. We will use them because we are making a module for an already existing project, therefore these systems will conform to already existing architecture and standards.  

We will also use IntelliJ IDEA Ultimate, because it is good to use the same IDE for compatibility. We also use Codacy and Codecov for checking Non-Functional requirements. Finally we will use ngrok for development to save us from the effort of having to set up a server.