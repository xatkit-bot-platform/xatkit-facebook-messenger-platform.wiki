## Application Functionality
* Our Facebook Messenger connector can receive and send different types of messages. 
* [UC-1](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#uc-1-reply-to-incoming-message) has been completed
## Continuous Integration
* Continuous integration has been set up using Travis CI, which builds the platform connector, runs the tests and let's the team know if one of them does not pass. 
## [Detailed Requirements](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases)
## Input-Output Flow
Communications are based on sending rest requests. The body content is written in JSON and must follow the format specified by the [Send API](https://developers.facebook.com/docs/messenger-platform/reference/send-api/).  
The Basic pattern of communication that everything follows goes like this:  
1. Somebody writes to a bot using the connector on Facebook Messenger.  
1. Facebook Messenger sends out Webhook Events that the bot is subscribed to a domain with a ssh certificate.  
1. The connector listen to a port and receives events on its Rest Endpoint.  
1. Rest are handled in the MessengerIntentProvider, where the request are validated by their headers.  
1. The bodies are translated into objects in the MessengerIntentProvider. This is done according to Send API format.  
1. The connector creates intents from the objects it received and sends out Recognized Intent instances.  
1. Xatkit core receives the intent and processes it, returning it to the bot.  
1. The bot chooses a reply according to its logic.  
1. The connector translates the reply into the Send API format.  
1. The reply is sent back to Facebook Messenger, using the id of the sender that initiated the interaction.  

**You can see that the communication pattern being followed is the client-server model.**  
## Scope
* For iteration 3, the main goal is to finish the functionality of the platform connector, so that for iteration 4 we could create a bot that shows the connectors functionality.
* [Iteration 3 tasks.](https://github.com/xatkit-bot-platform/labs-ut-platform/issues?q=is%3Aopen+is%3Aissue+milestone%3A%22Iteration+3%22)
* [Iteration 4 tasks.](https://github.com/xatkit-bot-platform/labs-ut-platform/issues?q=is%3Aopen+is%3Aissue+milestone%3A%22Iteration+4%22)
## [Release Notes](https://github.com/xatkit-bot-platform/xatkit-facebook-messenger-platform/wiki/Release-Notes#release-1)
## [Release Tag](https://github.com/xatkit-bot-platform/labs-ut-platform/releases/tag/0.1)