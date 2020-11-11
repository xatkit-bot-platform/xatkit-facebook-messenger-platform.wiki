While we did end up including system testing for the platform on the example bot and it works on occasion, there were several problems that we encountered in the process.

## Preconditions
One of the main issues with system testing is the incompatibility of different practices. This project deals with the creation of a connector between Xatikit Core and the Facebook Messenger API, allowing one to create a bot that converses through Facebook Messenger. Bots can only talk when they're talked to and they can only be talked to through pages they're associated to, which means one bot should not be able to talk to another.

Testing bots are the exception, but they cannot communicate through Messenger, so automatically testing our bot through them is not possible.

Alternative ways to do system testing would be do mock Facebook Messenger or Slack, but the code for both is private and we can only communicate to them through an API.

The third option is creating a bot that does not operate within the confines attributed to a bot. In other words to a platform they act the same way as a human would. This is what we ended up doing, but despite this the solution's effectiveness is limited by Facebook. In this case Facebook's system is working as intended, as they are against botting, possibly due to prior criticism against them. In essence, bots are in containment and for most features need to be approved by Facebook. If the system detects abnormal behaviour, it will ask the user to reset their password or even verify that they're a human, which breaks a link in our testing chain. There's also a one account per person policy.

There were also some incomplete solutions to the problem that we attempted. Botium will be mentioned in the next part, but it is likely that it would not have been able to test the system's bidirectionality regardless. We also set up a Sikuli testing system, but that one cannot be used automatically. To use it one currently has to log into Slack and Facebook and activate the scripts. However this can be done from the developers own Ip, so it avoids Facebooks login detection.

As a side, the connector is also a part of a larger whole. When it comes to system testing, it does not actually function on its own and a large part of its conduct with other platforms and the humans that it interacts with is made up by other modules.

## Resource Limitations
Since the 1st and 2nd option for system testing did not work, we also had to use the most resource-heavy option. We are using puppeteer, which has its own Chromium file which already takes up a lot of memory by itself. Chatbots also need to engage in Natural Language Processing, the data files for which are also large. These two factors together have led the bot to take up more space than it should.

There is also only one server slot for everything to be tested on, which leads into problems when accounting for the fact that our project consists of multiple modules that could each theoretically be tested separately.

Xatkit themselves recommended us to use Botium to test whether parts of the system are communicating with each other, but the cost of their services is too high for a student project.

## Instability Issues
The resource and architecture limitations already complicate the system, but the method we use to test it, complicates it further. First off, the connector needs to be connected to the internet to be tested. The tests expect the other side to answer somewhat consistently, but there is always a chance that some process on the other ends takes more time than expected. There's always the chance that the platforms our system is connected to change some variable name or functionality and the tests break, meaning we large dependency on the part of the platform staying the same that which they don't see necessary to keep the same. As is the case with Facebook Messenger, Slack may respond unexpectedly to our testing bot's strange and unintended behaviour. On one occasion the usual method of logging in did not work and the bot was parred from entry.

As a result of this, our testing system has most in common with a monitoring system. It cannot give a clear yes-or-no answer to whether the connector is working as a system. Instead its nature is probabilistic.