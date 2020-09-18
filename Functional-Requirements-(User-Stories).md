The meaning of the roles is as follows:  

**Developer** is a user who is writing a bot using Xatkit and Facebook connector.  

**The connector** is the system itself.  

**Bot** is the written program by the user that uses Xatkit and Facebook connector.  
1. The connector should follow Xatkit architecture (e.g. IntentProvider), because it is a module of Xatkit
1. Developer should be able to authenticate his bot.
    1. Developer should be able to write his authentication token to the configurations file.
    1. Bot should be able to read it automatically upon starting the session.
1. The connector should be able to automatically connect to Facebook
    1. The connector should automatically use the given authentication token to authenticate itself
1. The connector should create a new session for every incoming connection
1. The connector should be able to receive messages from Facebook
    1. The connector should be able to get some info from these messages WIP
1. The connector should be able to send messages to Facebook
    1. reply
    1. direct chat using token
    1. use templates / buttons
