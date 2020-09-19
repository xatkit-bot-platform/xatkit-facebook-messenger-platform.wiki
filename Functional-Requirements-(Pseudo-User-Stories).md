The meaning of the roles is as follows:  

**Developer** is a user who is writing a bot using Xatkit and Facebook connector.  

**The connector** is the system itself.  

**Bot** is the written program by the user that uses Xatkit and Facebook connector.  
1. The connector should follow Xatkit architecture (e.g. IntentProvider), because it is a module of Xatkit
1. Developer should be able to authenticate his bot. [UC-3](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#subroutine-uc-3-authentication)
    1. Developer should be able to write his verified token to the configurations file.
    1. Developer should be able to write his access token
    1. Bot should be able to read it automatically upon starting the session.
1. The connector should be able to automatically connect to Facebook [UC-3](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#subroutine-uc-3-authentication)
    1. The connector should automatically use the given authentication token to authenticate itself
1. The connector should create a new session for every incoming connection [UC-1](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#uc-1-reply-to-incoming-message)
1. The connector should be able to receive events from Facebook 
    1. The connector should be able to extract sender ID from these messages  [UC-1](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#uc-1-reply-to-incoming-message)
          1. The connector should be able to get the sender's first and last name + profile picture
    1. The connector should be able to read messages [UC-1](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#uc-1-reply-to-incoming-message)
    1. The connector should be able to receive message reactions
    1. The connector should be able to see if a message was read
    1. The connector should be able to see when postback button / Get Started button or persistent menu item are tapped
    1. The connector should be able to know when the sent messages are delivered
    1. The connector should be able to know when someone wrote on a certain Facebook page
1. The connector should be able to send messages to Facebook [UC-1](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#uc-1-reply-to-incoming-message)
    1. The connector should be able to send standard messages 
    1. The connector should be able to one-time Notification
    1. The connector should be able to send Private replies
    1. The connector should be able to send messages using Facebook Tag system
        1. The connector should be able to set Tags for user
    1. The connector should be able to attach audio, images, videos and files with these messages.
        1. The connector should be able to send those attachments using URL
        1. The connector should be able to send those attachments using the files on the developer's server
        1. The connector should be able to send those attachments using attachment_id (for files that have already been uploaded once)
1. The connector should be able to send message templates to Facebook 
    1. The connector should be able to send generic templates to Facebook [UC-2](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#uc-2-sending-a-template-to-every-person-upon-receiving-events-from-other-platform)
    1. The connector should be able to send media templates to Facebook
        1. The connector should be able to send media using attachment_id
        1. The connector should be able to send media using Facebook URL