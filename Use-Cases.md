## UC-1: reply

## UC-2: direct message / template

## UC-3: receive intention

## Subroutine UC-4: Authentication
**Preconditions:**  
User has a Facebook Developer account and created an app and has a webhook URL.
**Primary actor:**  
Developer  
**Main scenario:**  
1. Developer enters their own selected verified token to the Facebook app
2. Developer writes the Facebook access token to their bot code
3. Developer writes their own selected verified token to their bot code
4. Developer runs the code
5. Connector sends both codes to Facebook
6. Facebook checks if the codes match
7. Facebook accepts the codes and returns an "OK"    

**Alternative scenario(/s):**  
If the developer enters an incorrect verified token / access token then Facebook will not accept them and will return an error in addition to logging the event on Facebook (for the developer to see)