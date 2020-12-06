# [Release 1](https://github.com/xatkit-bot-platform/labs-ut-platform/releases/tag/0.1)
_2nd iteration_
## Features:
* The connector is able to connect Facebook and receive events.
    * The connector is able to receive `messages`.
    * The connector is able to receive `message_reactions` (has to be enabled in the configuration).
    * The connector is able to receive `message_reads` (has to be enabled in the configuration).
    * The connector is able to receive `message_deliveries` (has to be enabled in the configuration).
* The connector can respond to the sender tied to an event.
* The connector can create intents from raw text extracted from Messages and Reactions.
* The connector validates events.
* The connector can send messages with Text.
* The connector can send messages with Attachments, using URLs.
* The connector can send messages with Sender Actions, which are able to mark messages and can be utilized to mimic typing.
* The connector responds to Facebook Messenger with a `200OK` at the earliest possible moment.
* The connector can automatically set a message as seen. This feature has to be enabled in the configuration. Currently it is still experimental (works, but throws exceptions, has to be fixed)
## Bugs: 
* [#41](https://github.com/xatkit-bot-platform/labs-ut-platform/issues/41) SocketTimeoutException
* [#53](https://github.com/xatkit-bot-platform/labs-ut-platform/issues/53) Automatic mark as seen throws exceptions
## Configuration properties
* `xatkit.messenger.handle_reactions` to enable `message_reactions` handling (false by default).
* `xatkit.messenger.handle_deliveries` to enable `message_deliveries` handling (false by default).
* `xatkit.messenger.handle_read` to enable `message_reads` handling (false by default).
* `xatkit.messenger.auto_seen` to automatically mark message as seen (false by default).

# [Release 2](https://github.com/xatkit-bot-platform/labs-ut-platform/releases/tag/1.0)
_3rd iteration_
## Features:
* The connector is now able to able to receive `messaging_postbacks` and `message_reactions` as events .
    * The connector is able to receive `message_reads` (has to be enabled in the configuration).
    * The connector is able to receive `message_deliveries` (has to be enabled in the configuration).
* The connector is now able to receive `messaging_postbacks` as intents (has to be enabled in the configuration).
* The connector can send messages with Templates in attachments.
    * Templates can be Generic Message Templates
    * Templates can be Button Templates.
    * Templates can be Media Templates.
    * Templates also implement URL buttons and postback buttons.
* The connector can send messages with Attachments, using local files.
* Renamed the repo to _xatkit-facebook-messenger-platform_.
* There is now documentation that assist in installing the connector and a bot with examples on how to use the connector's features.
## Bug fixes: 
* [#41](https://github.com/xatkit-bot-platform/labs-ut-platform/issues/41) SocketTimeoutException (Won't be worked on, as it does not affect the program in a noticably negative way)
* [#53](https://github.com/xatkit-bot-platform/labs-ut-platform/issues/53) Automatic mark as seen throws exceptions
## Configuration properties
* `xatkit.messenger.intent_from_postback` to handle `messaging_postbacks` as intents instead of events (false by default).
* `xatkit.messenger.intent_from_reaction` to handle `message_reactions` as intents instead of events (false by default).
* `use_reaction_text` to use the reaction string to create intents instead of emojis on reactions (false by default).
* `use_title_text` to use the title string to create intents instead of payloads on postbacks (false by default).

# [Release 3](https://github.com/xatkit-bot-platform/xatkit-facebook-messenger-platform/releases/tag/2.0)
_4th iteration_
## Features:
* Refactored Strings in MessengerUtils and removed a typo.
* Added documentation about specific actions to example bot.
* Added readme documentation that gives an overview if intentproviders, events, actions, and options.
* Added javadocs to most methods and classes, in general our code is way more commented.
* Added an extra text naturalization feature (it makes typos).
* Refactored the Response system for Messages. Both normal and error responses now are of the same type, so there's no need to use instanceOf logic anymore.
* You can now send attachments directly, like you could before with strings. Everything else is taken care of for you.
* Refactored Actions in general to look cleaner and work better. There were briefly two methods that executed requests in order to send files, now there is one only method again called 'executeReply'.
* Cleaned our code based on Codacy's feedback.
## Configuration properties
* Configurations were refactored and should all have `xatkit.messenger` at the start now. They also now have common contexts for similar properties.
* Created a new boolean option called `xatkit.messenger.naturalize_text` to turn naturalization on and off (false by default).