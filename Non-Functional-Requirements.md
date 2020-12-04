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

## Detailed testing description  
### The connector will be able to handle connection issues. We will test this by attempting to send messages over an intentionally broken connection.  
This issue was tested just as described in the title:
1. We first used a working platform and bot (HelperBotDesktop) to verify our bot to Facebook (as Facebook requires the webhooks to be verified by exchanging keys upon first contact)
2. We then stopped running the bot (which does not break the webhook verification in Facebook).
3. We then edited our platform's SEND_API_URL variable, to send outgoing events and intents instead of the Facebook API URL to a nonexisting URL
4. We then restarted the bot with the altered platform
5. We then sent a variety of messages to the bot on Messenger ("How are you", "Random text" and "GenericTemplate").
6. We then checked the logs to see what happened inside the platform.
7. According to the  logs, the platform receives the message and makes a fitting intent from it. Then the bot has the platform send a POST request to SEND_API_URL (which is a nonexisting URL).
8. After 10000 ms the platform stops trying to connect a socket to the given URL and returns a ConnectTimeoutException.
9. The platform  then tries to for the first time resend the POST request (500 ms delay)
10. Step 8 repeats
11. The platform tries to send it again for the 2. time (1000 ms delay)
12. Step 8 repeats
13. The platform tries to send it for the last time (1500 ms delay)
14. Step 8 repeats
15. The platform stops trying to send the request and instead just logs the error of ConnectTimeoutException and throws the error, allowing the rest of the code to handle it how it wants.  
  
**This is according to plan, as the platform sent the message 3 times with increasing intervals and the outcome is returned for the rest of the code to use**  

Image of intent processing and the first resending  
![Image of intent processing and the first resending](https://user-images.githubusercontent.com/44434441/101167864-3a138a80-3643-11eb-8164-8ccc96bfa836.PNG)
Image of the second and third resending + action conclusion   
![Image of the second and third resending + action conclusion](https://user-images.githubusercontent.com/44434441/101167866-3aac2100-3643-11eb-9b7a-b084a62e8773.PNG)
### The connector takes care of validating web-hook events. This is tested by sending fake web-hook events to the connector and seeing whether it notices.
1. We successfully managed to spoof a message sent to our MessengerBotBasic, saying "Hi" and got the normal response to "Hi".
![Screenshot of a message spoof with a 200OK response](https://user-images.githubusercontent.com/44434930/101167604-d9844d80-3642-11eb-8f3f-3062e789df87.PNG)
2. We edited one digit in SHA1 and the bot didn't send the normal response to "Hi".
![Screenshot of a failed spoof with an incorrect SHA1 and a 403FORBIDDEN](https://user-images.githubusercontent.com/44434930/101167607-dab57a80-3642-11eb-83a9-a24a351b55ba.PNG)
3. We removed the sender id in the the spoofed message and recalculated the SHA1 for the new body. The bot didn't send the normal response to "Hi".
![Screenshot of the message with a body, where sender id is missing.](https://user-images.githubusercontent.com/44434930/101167613-ddb06b00-3642-11eb-8a92-9e5e48f6d891.PNG)

**Addendum.** Unless you perform a MITM attack, there is no way for you to know either the body (or the SHA1 you calculate based off of it) or the sender id that you need to intercept communications with another person. It should be noted that the message itself is not encrypted end-to-end.