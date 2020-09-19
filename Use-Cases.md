## UC-1: Reply to incoming message
**Preconditions:**  
User has a Facebook Developer account and created an app and has a webhook URL. The app is already authenticated (UC-3).  
**Primary actor:**  
Developer  
**Main scenario:**  

1. The developer sends a message to the bot through Facebook Messenger.
1. The connector takes care of receiving the message and confirming to Facebook that the message has been received.
1. The connector creates a new session for this specific user (in this case developer)
1. The developer now uses the methods provided by Xatkit Core and the connector to creature conversational logic. The sausage-making is hidden from the developer.
1. The connector takes the developer's programmed reply and sends it back to the Facebook Messenger app. The connector checks whether Facebook has received the message.
1. The connector returns to the state where it waits for a message -- 'READY'.  

**Alternative scenario(/s):**  
1. The connector is sent a message before it returns to its 'READY' state. The connector saves the message in a queue. (How should we actually handle this?)
1. The connector loses connection and can't send the message. It will then try to send the message again 3 times with increasing itervals. If that does not work, the connector will log the event and stop trying to send the message.




## UC-2: Sending a template to every person upon receiving events from other platform
**Preconditions:**  
User has a Facebook Developer account and created an app and has a webhook URL. The app is already authenticated (UC-3).  The connector has already at least 1 person who has connected to it.
**Primary actor:**  
Developer  
**Main scenario:**  
1. The developer writes into his bot using Xatkit core methods that upon receiving events from non-Facebook platform (like some GitHub project getting a star) the bot should write a standard template to people in defined states (which are defined using Xatkit core).
1. The developer runs the program
1. The bot receives an event from said non-Facebook platform and if individuals are in defined states, asks the connector to send them a standard template
1. The connector takes the programmer's defined standard template, transforms it into JSON file and sends it to Facebook. The connector checks whether Facebook has received the message.
1. The connector returns to the state where it waits for a message -- 'READY'.  

**Alternative scenario(/s):**  
1. The connector is sent a message before it returns to its 'READY' state. The connector saves the message in a queue. (How should we actually handle this?)
1. The programmer's defined standard template had issues had issues (like file missing / nonexistent). The connector will receive an error code from Facebook and log the incident.
1. The connector loses connection and can't send the message. It will then try to send the message again 3 times with increasing itervals. If that does not work, the connector will log the event and stop trying to send the message.



## Subroutine UC-3: Authentication
**Preconditions:**  
User has a Facebook Developer account and created an app and has a webhook URL.  
**Primary actor:**  
Developer  
**Main scenario:**  
1. Developer enters their own selected verified token to the Facebook app
2. Developer writes the Facebook access token to their bot code
3. Developer writes their own selected verified token to their bot code
4. Developer runs the code
5. Facebook sends GET request to webhook  URL
6. Connector sends requested data to Facebook along with verified token
7. Facebook checks if the codes match
8. Facebook accepts the codes and returns an "OK"    
9. _[FOLLOWING STEPS APPLY, IF THE CONNECTOR SENDS JSON FILES]_ Connector sends some JSON files to Facebook along with access tokens
10. Facebook checks the access token
11. Facebook returns OK  

**Alternative scenario(/s):**  
1. If the developer enters an incorrect verified token / access token then Facebook will not accept them and will return an error code in addition to logging the event on Facebook (for the developer to see). The connector will also log the incident.