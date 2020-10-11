# Release 1 #52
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
* The connector can automatically set a message as `read`. This feature has to be enabled in the configuration. Currently it is still experimental (works, but throws exceptions, has to be fixed)
## Bugs: 
* [#41](https://github.com/xatkit-bot-platform/labs-ut-platform/issues/41) SocketTimeoutException
