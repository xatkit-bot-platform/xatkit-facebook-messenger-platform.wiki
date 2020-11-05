## Terms
**The developer** is a user who is writing a bot using Xatkit and Facebook connector.  
**The connector** is the system itself.  
**Bot** is the written program by the user that uses Xatkit and Facebook connector.  
## List of Requirements
1. The connector follows Xatkit architecture (e.g. IntentProvider). It is a module of Xatkit and must therefore extend it. [UC-4](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#uc-4-using-the-facebook-messenger-connector-as-a-modular-extension-of-xatkit)
1. The connector takes care of authentication with minimal effort on the developer's part. [UC-3](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#subroutine-uc-3-authentication)
    1. The developer has to insert a verification token into a configurations file, which the connector knows how to read.
    1. The developer has to insert an access token into a configurations file, which the connector knows how to read.
    1. The connector takes care of the rest automatically upon starting a session.
    1. The connector should automatically verify the webhook post requests.
1. The connector connects to Facebook automatically. [UC-3](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#subroutine-uc-3-authentication)
    1. The connector automatically authenticates itself with the inserted tokens.
1. The connector is able to handle multiple sessions at the same time. [UC-1](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#uc-1-reply-to-incoming-message)  
    1. The connector creates a new session for every incoming connection. 
1. The connector receives events from Facebook Messenger. 
    1. _[REMOVED]_ The connector extracts and keeps track of sender IDs.  [UC-1](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#uc-1-reply-to-incoming-message)
          1.  _[REMOVED]_ The connector also implements reading additional information about the sender's, like their name and their profile picture. _[Removed due to feature requiring validation (from Facebook) and platform requiring memory and mapping]_
    1. The connector is able to receive raw text. [UC-1](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#uc-1-reply-to-incoming-message)
    1. The connector accepts message reactions.
    1. The connector sees if a message is read.
    1. _[ALTERED]_ The connector is able to see when rich messaging features are interacted with. ('postback' button _, 'get started' button, 'persistent menu'_ ) _[Only postback button will be implemented due to other features not being implemented (due to Facebook validation)]_
    1. The connector handles the message delivery process.
    1.  _[REMOVED]_ The connector sees if someone writes on its Facebook page. _[Removed due to this feature requiring the feed webhook which in turn requires Facebook's validation, which due to DAVID19 is made even more difficult]_
1. The connector handles sending messages to Facebook [UC-1](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#uc-1-reply-to-incoming-message)
    1. The connector can send standard messages 
    1.  _[REMOVED]_ The connector can send one-time Notification _[Removed due to the system requiring your page to request validation]_
    1.  _[REMOVED]_ The connector can send Private replies. _[Removed due to the Private replies requiring the page feed webhook (that gives private replies the required ID to respond to)]_
    1.  _[REMOVED]_ The connector can send messages using the Facebook Tag system.
        1. _[REMOVED]_ The connector can set Tags for user _[Removed due to the Tag system requiring long term memory]_
    1. The connector can attach multimedia to messages. (audio, images, videos, files)
        1. The connector can send embeds using an URL.
        1. The connector can send files directly from its server.
        1. The connector can use attachment_id, so that reused multimedia does not need to be uploaded more than once.
        1. The connector can send Message Templates to Facebook Messenger. 
        1. The connector can send generic templates. [UC-2a](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#uc-2a-sending-standard-templates-upon-receiving-events-from-another-platform)
        1. The connector can send media templates.
        1. _[ADDED]_ The connector can send button templates. _[Added as it increases the interactability of the bot]_
        1. The connector can send media using attachment_id.
        1. The connector can send media using Facebook URL.
1. The connector can send Sender Actions (typing on + typing off + mark seen). [UC-1](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#uc-1-reply-to-incoming-message)
    1. How they are used is configurable by the developer
1. The connector can recognize postbacks and reacts as events instead of intents.  [UC-2b](https://github.com/xatkit-bot-platform/labs-ut-platform/wiki/Use-Cases#uc-2b-send-message-to-another-platform-when-something-happens-in-messenger)
    1. Which system is used is configurable by the developer
