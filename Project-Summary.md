## Introduction
Our project is about creating a Messenger extension for Xatkit, which allows developers to create bots without having to deal with the small details in various platforms' API's. In order to showcase our built features for Messenger, we also built demonstrative bots. One, which just contains the different features of the connector, and a more complex bot, which can connect Messenger and Slack and provide entertaining conversation for the user. The latter bot has 2 versions - one for mobile and one for desktop version.
## What went well  
*  Teamwork and tasks distribution went well between teammates. This includes scheduling of tasks.
*  Teamwork with the client went well - we shared enough information between eachother to complete tasks and have similar understandings while not annoying eachother.
*  Mentoring sessions went well as we got all the information we wanted about the course and project related problems and [hopefully] informed the mentor to a satisfying extent.
*  Editing the wiki and writing documentation went well.
## What could have been improved  
*  Some problems arose from the team having different or old versions of Xatkit. Some hours of development time could have been saved had we checked more regularily, if we all had the same version.
*  During the development of our connector, Xatkit changed the way their connectors are structured. Our connector currently has the old structure due to time constraints, but it could be refactored to reflect the Xatkit's new structure. It would probably have been better, had we just refactored the code once the new structure was released.
*  Facebook's development changes should have been read more carefully. That way we would have had more time to deal with all the new rules by Facebook. Facebook sent messages about upcoming changes at times, but sometimes these messages came too late.
*  The automated system tests could have been handled better. As we faced a multitude of problems writing them in both Iteration 3 and 4, mostly due to Facebook and its authentication, it would have probably been better to just give up and focus on developing the connector.
## What was changed compared to the original plan  
*  Originally a lot more features were planned for the platform
    *  Events from the page itself were planned, like when someone comments on the page or likes the page, however due to Facebook requiring validation for those developers to get those events, those events were not implemented.
    *  Various templates, reactions and file sending were planned and implemented, however due to upcoming Facebook changes on the 16th December, these features will be removed (at least on desktop version). Therefore we had to create 2 variations of our final bot, so that hopefully one would work even after the changes. Also more documentation was needed in order to show which methods and features will be deprecated  
*  Originally just 1 bot was planned, but as it is hard to write a bot with a logical character, if it has to do showcase most of the connector features at once, a new connector showcasing bot was created. A perk that comes with the new bot is that the methods used are not clogged up by bot dialog. 
## Future  
WIP (need client response)