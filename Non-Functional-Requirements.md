## Architecture
The language of the project is Java. For testing, we will use Mockito and JUnit _(later added Sikuli for larger scale testing)_ . For continuous integration, we will be using TravisCI. This project is a extension module to Xatkit Core, meaning it will conform to its existant architecture and standards.  

For development, we will use IntelliJ IDEA Ultimate. For testing the quality of our code, we will use Codacy and Codecov _(Codecov not in use due to organisation problems)_ . For webhook testing, we will ngrok.
## List of Requirements
1. The code will be be clean and maintainable. This will be checked by the Xatkit developers. [UC-5](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#uc-5-extending-and-repairing-the-connector)
    1. We will adhere to [Checkstyle's coding standards](https://checkstyle.sourceforge.io/). Code quality will be checked by Codacy in continuous integration, for which our rating goal will be an A. _As of writing this message [02.12.2020], our rating is A based on [our dashboard](https://app.codacy.com/gh/xatkit-bot-platform/xatkit-facebook-messenger-platform/dashboard?branch=develop)_
    1. We will strive for 100% code coverage, which we will check using Codecov. _[REMOVED due to Codecov not working for an organisation's subproject and due to the difficulty  of writing automated tests for outgoing messages]_
1. The connector will be able to handle connection issues. We will test this by attempting to send messages over an intentionally broken connection. [UC-1 Alternative Scenario](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#uc-1-reply-to-incoming-message)
    1. A Xatkit standard is to resend the last message 3 times with increasing delays if there is no response.
1. The connector takes care of validating web-hook events. This is tested by sending fake web-hook events to the connector and seeing whether it notices.
1. The connector will be secured against injections and spoofs. This is tested by mocking the connector and attempting to use common attacks on it.
