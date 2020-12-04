## UC-1: Reply to incoming message
**Preconditions:**  
User has a Facebook Developer account, a Facebook Messenger app, a webhook app, and an URL to connect it through. The app is already authenticated (UC-3).  
**Primary actor:**  
Developer  
**Main scenario:**  
1. The developer sends a message to the bot through Facebook Messenger.
    1. The message includes a text.
    2. Or it included an attachment instead. 
    3. Optionally it can also respond to the message with a Sender Action, marking the message as seen and / or setting the typing animation on for a set amount of time
1. The connector takes care of receiving the message and confirming to Facebook that the message has been received.
1. The connector creates a new session for this specific user (in this case developer)
1. The developer now uses the methods provided by Xatkit Core and the connector to creature conversational logic. The sausage-making is hidden from the developer.
1. The connector takes the developer's programmed reply and sends it back to the Facebook Messenger app. The connector checks whether Facebook has received the message.

**Alternative scenarios:**  
1. The connector loses connection and can't send the message. It will then try to send the message again 3 times with increasing intervals. Upon further failure, the issue will be logged.




## UC-2a: Sending ~standard templates~ messages upon receiving events from another platform  
**Preconditions:**  
User has a Facebook Developer account, a Facebook Messenger app, a webhook app, and an URL to connect it through. The app is already authenticated (UC-3).  The connector already has at least one active session. User has some other platform that has events.  
**Primary actor:**  
Developer  
**Main scenario:**  
1. The developer uses methods provided by Xatkit Core to program their bot to receive events from another platform and to keep track of the state any given session is in. The state determines how their bot reacts.
1. The developer runs the programme.
1. The bot receives an event from the other platform and, if an individual is in a state waiting for a message, asks the connector for it. If multiple individuals are in the same state, waiting for the message, they will all receive it at once. _[Due to [Facebook changes](https://developers.facebook.com/docs/messenger-platform/europe-updates) the originally developed and working templates will probably not work on non-mobile devices, therefore we can at best just send a message with an image (which has not worked (01.12.2020 - 04.12.2020+) due to [Facebook's own bug](https://developers.facebook.com/support/bugs/227292448744198/)) however the bot we created does not send images upon receiving events and we did not want to change the idea and working  mechanics of the bot this much to fit the usecase]_
1. The connector takes the developer's message (with an optional image) and transforms it into a JSON and sends it to Facebook Messenger and waits for a response. _[See last comment]_  

**Alternative scenarios:**  
1. The developer's defined standard template is not accepted for any reason. The connector will receive an error code from Facebook Messenger and log the incident. _[See last comment, but we can also log image sending failures]_
1. The connector loses connection and can't send the message. It will then try to send the message again 3 times with increasing intervals. Upon further failure, the issue will be logged.

## UC-2b: Send message to another platform when something happens in Messenger 
_[ADDED DUE TO CLIENT WANTING MESSENGER -> OTHER PLATFORMS DIRECTIONAL  BOT FIRST]_  
_[2a and 2b are different use cases in essence]_  
**Preconditions:**  
User has a Facebook Developer account, a Facebook Messenger app, a webhook app, and an URL to connect it through. The app is already authenticated (UC-3).  The connector already has at least one active session. User has another platform to which he can send messages.  
**Primary actor:**  
Developer  
**Main scenario:**  
1. The developer uses methods provided by Xatkit Core to program their bot to receive events / intents from Messenger and to keep track of the state (defined according to the standard template) any given session is in. The state determines how their bot reacts.
    1. The events could come from the user pressing postback buttons / using reactions or alternatively intents from the same postback buttons / using reactions  _[Due to aformentioned Facebook changes, postback  buttons /  reactions won't work on desktop, but intents and sentiment from text still works]_
1. The developer runs the programme.
1. The platform receives an event / intent from Messenger and sends it to the bot. If the intent leads the bot to a state of sending messages to another platform, that platform's connector will take care of it.


## Subroutine UC-3: Authentication
**Preconditions:**  
User has a Facebook Developer account, a Facebook Messenger app, a webhook app, and an URL to connect it through.  
**Primary actor:**  
Developer  
**Main scenario:**  
1. Developer selects and enters a verification token into their Facebook Messenger app.
1. Developer enters their Facebook Messenger access token to the configuration file.
1. Developer enters the verification token to the configuration file.
1. Developer runs the programme.
1. Facebook Messenger sends a 'GET' request to the webhook's URL.
1. The connector sends requested data to Facebook along with the verificaiton token.
1. Facebook Messenger checks whether the codes match. On acceptance, it returns an 'OK'.    
1. _[FOLLOWING STEPS APPLY, IF THE CONNECTOR SENDS JSON FILES]_ Connector sends some JSON files to Facebook Messenger along with the access token.
1. Facebook Messenger checks the access token. On acceptance, it returns an 'OK'.  

**Alternative scenarios:**  
1. If the developer's verification or access token is not accepted, Facebook Messenger will return an error code in addition to logging the event on their own side. The connector will also log the incident.



## UC-4: Using the Facebook Messenger Connector as a modular extension of Xatkit  
**Preconditions:**  
The developer is already familiar with Xatkit architecture.  
**Primary actor:**  
Developer  
**Main scenario:**  
1. The developer wants to write a bot for Facebook Messenger, using Xatkit, but hasn't done so before.
1. They look at how an example bot is written for any other platform and use the formula for writing a Facebook Messenger bot with the connector.
1. Converting a bot to work for Facebook Messenger is doable just by following a few steps according to the wiki and punching in the tokens.



## UC-5: Extending and repairing the Connector  
**Preconditions:**  
The developer is already familiar with Xatkit architecture.  
**Primary actor:**  
Developer  
**Main scenario:**  
1. Something is wrong with the connector.
1. The developer can start out by seeing where the failure could have occurred, since most of the code has test coverage.
1. The developer can also dive in deeper and read the code. It will be clean and easy to read.
1. The structure of the project makes sense and adheres to the style recommended by the OOP paradigm.