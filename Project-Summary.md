## Introduction
We created a Messenger extension for Xatkit, which allows developers to create bots without having to deal with the nitty gritty details that various platforms have for their APIs. In order to showcase the features we implemented from the Messenger API, we also built one proof-of-concept bot and one tutorial bot. The latter just uses most of the features revealed by the connector, the other is more like a working example of what an actual complex bot would be like. In addition to communication with Messenger, it also makes use out of Xatkit's modularity and bidirectionality by forwarding some conversations to Slack and back. For this bot, due to Facebook turning off some features to comply with European law, we also made 2 versions of it - one for mobile and one for desktop.
## What went well  
*  Tasks distribution and overall teamwork and communication.
*  Scoping and scheduling.
*  Teamwork with the client went well - we shared enough information between eachother to complete tasks and have similar understandings while not annoying eachother.
*  Communicating without mentor and clients. We didn't have more less meetings with our client than was necessary. We kept them up to date on problems we ran into and what we were working on.
*  We didn't have any problems with documentation, since we did it consistently and throughout and had a good grasp of what our clients required and what we were planning to do.
## What could have been improved  
*  Version managemet. Some problems arose from the team having different or old versions of Xatkit. Some hours of development time could have been saved had we checked more regularly whether we were all on the same build.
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