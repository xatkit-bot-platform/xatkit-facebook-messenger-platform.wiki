### Issues from the Peer Review that we have addressed and changed:

```Used nested try-catch block in MessageReply.java. In some cases it could make sense. But I believe that this pattern (or antipattern) is avoidable.```

* The structure of that class has been changed. [See Issue.](https://github.com/xatkit-bot-platform/xatkit-facebook-messenger-platform/issues/65)

```Code contains some comments that helps to understand from our side. However, some code blocks would need more comments.```

* We have added more comments and Javadoc documentation. Also, we have added additional documentation on how to use the platform for development via the readme. [See Issue1.](https://github.com/xatkit-bot-platform/xatkit-facebook-messenger-platform/issues/60) [See Issue2.](https://github.com/xatkit-bot-platform/xatkit-facebook-messenger-platform/issues/61)

### Issues that we have not changed:

```In MessengerIntentProviderTestUtils.java file, another approach of composing string values with defined variables would be better and more concise```

* We felt that the effort needed to improve that part of the test would not have been worth it for the small result, as it would only help read a small part of testing and for creating a JSON file nesting is needed anyway.

**Thank you to the "Freshmen mentoring course" project team for the peer review!**