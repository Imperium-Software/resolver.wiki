Here is a transcript of a WhatsApp meeting held with the lecturer Emilio Singh:

```
[23/07, 11:47] ‪+27 82 592 5693‬: Right so report
[23/07, 11:48] Ernst: Hi guys. Just made this group for our meeting. Hope 5pm is fine with everyone
[23/07, 11:48] ‪+27 82 592 5693‬: Oh right. I'll get the report then at 5
[23/07, 11:48] Ernst: Hey. Sorry Im just setting the group up so long. The guys are still a bit indesposed. Is it ok if we meet at 5?
[23/07, 11:48] Ernst: Yeah. 😀
[23/07, 11:48] Ernst: Hope thats fine
[23/07, 11:49] ‪+27 82 592 5693‬: Sure. I'm fine with 5
[23/07, 11:50] Ernst: Awesome! thanks. I just thought it best to set up the group now and keep you informed of when we planned to report. 🙂
[23/07, 11:51] Dewald: Sounds good, thanks Ernst and Emilio!
[23/07, 12:04] ‪+27 82 592 5693‬: Plan out what you want to say so there's no spam
[23/07, 12:04] ‪+27 82 592 5693‬: But until then, I will see you later
[23/07, 12:07] Ernst: Cool. thanks will do! cheers
[23/07, 16:59] Regan: Good afternoon Emilio,

Since the 25th of May we have been maintaining a log of all major meetings. We have had such a meeting, on average, once every 4.75 days. You can read the log here:

https://github.com/ErnstEksteen/COS301_GA-SATSolver/wiki/Log

This log includes our *bi-weekly sprint* meetings, *half-sprint* meetings and *pair-programming sessions* (all of which continued as expected through the recess).

We have completed a large portion of the programming, and have begun core testing. We have 100% test coverage on two modules, *server* and *individual*, both of which are passing all their tests. We are working to finish adding tests to *GA*, our most important module, during the remainder of this sprint.

The boilerplate and basic navigation of the interface is complete. We will demonstrate this later this week in our demo. The interface can make primitive, ping-style requests to our server. We have also created data-objects that bind to the interface (so information such as "solving progress" lives independently from the "view" of the interface).

The server works using a small domain-specific language of our own design. We have documented the language here:

https://github.com/ErnstEksteen/COS301_GA-SATSolver/wiki/Server-DSL

We are currently working on a decoder, which will allow the interface to finally have access to the full processing of our central code, and start making real requests, binding the whole software system together.

All of our code is *PEP8* complient, meaning all our code is confirmed valid against our coding standards. Most functions have docstrings to allow automatic documentation generation in the near future. We have also just started creating User documentation.

This information can all be read on our wiki, which is (hopefully) logically organised for someone who is not involved with the project to read and understand. If there are any further questions, please do not hesitate to ask :+1:
[23/07, 17:00] ‪+27 82 592 5693‬: What parameter tuning have you done on the ga?
[23/07, 17:01] Dewald: None yet - We are verifying the tuning performed in the paper.
[23/07, 17:02] ‪+27 82 592 5693‬: Can't always trust the parameters used in papers
[23/07, 17:03] Dewald: Exactly!
[23/07, 17:03] ‪+27 82 592 5693‬: From personal experience I will say that it is not always true that authors do full and just parameter tuning for problems
[23/07, 17:03] ‪+27 82 592 5693‬: Especially complex ones on which the parameter tuning can often take months
[23/07, 17:05] Regan: We are actually considering getting into contact with the original authors of the paper to discuss some of the concerns we had about implementation
[23/07, 17:06] ‪+27 82 592 5693‬: I would not advise that course of action.

Often times, it is that if the implementation can be called into question, then the authors are unlikely to respond to inquiries without perceiving it as an insult
[23/07, 17:07] ‪+27 82 592 5693‬: I would advise that you make your own way, and produce your own justification for the parameters as you wish.

Landscape analysis would be a simple thing to do here since you are not writing a formal academic paper as design
[23/07, 17:09] ‪+27 82 592 5693‬: Have you done any landscape analysis? Any optimality analysis?
[23/07, 17:11] Dewald: Not entirely. We started looking into landscape analysis, but can't think of too many applicable metrics other than fitness distance correlation.
[23/07, 17:12] Dewald: Right now we are still testing the correctness of the implementation and getting full test coverage, after which we will continue scrutinizing the implementation with the help of Mr Stallmann.
[23/07, 17:13] ‪+27 82 592 5693‬: Excellent
[23/07, 17:13] ‪+27 82 592 5693‬: I'm merely asking as a formality
[23/07, 17:13] Ernst: No. Its good you ask these questions. Makes sure we cover our bases
[23/07, 17:14] Dewald: And you've given us some good pointers on what we should do as soon as we move on to that stage.
[23/07, 17:16] ‪+27 82 592 5693‬: This is rather the field I am most familiar with so I am glad to be of service
[23/07, 17:17] Ernst: I wanna say "we are still testing the main implementation of our core GA functionality. Finding edge cases, and squashing bugs. We found a iteration bug within our code that we are trying to track down at the memont as it only pops up every other execution"
[23/07, 17:18] Ernst: * just wanna
[23/07, 17:18] Ernst: donno why i put it that way. 😆
[23/07, 17:18] ‪+27 82 592 5693‬: When I write these things, I always follow a totally modular design
[23/07, 17:19] ‪+27 82 592 5693‬: The framework for the experiment is built first and filled in with the component parts and tests
[23/07, 17:19] Dewald: I'm not sure if this is the place, but Ernst mentioned you asked for something along the lines of a formal verification of the implementation. We are already doing this schematically using SOFL, but I was hoping you could give us some hints as to how we can do this better? Especially due to the incompleteness of the algorithm.
[23/07, 17:21] ‪+27 82 592 5693‬: A formal software proof is a eminently complex mathematical endeavour
[23/07, 17:23] Ernst: Yeah we have mostly been doing that. In pair programming sessions, so we can all understand whats poting, and have a group understanding and agreement of implementation and we are now ensuring that all the bits run toghether as we fill em in and test them. Most of the core parts are there but, as we mentioned prior, we wanted to check with the auther about the implementation of some things such as the tabu search as right now we have set up to veriations of it but realise that we might need only one function. But I think we will come together and make a decision about that implementation on our own.
[23/07, 17:24] ‪+27 82 592 5693‬: My suggestion is to diverge
[23/07, 17:24] ‪+27 82 592 5693‬: It is likely that the original implementation is incomplete or otherwise flawed in some way
[23/07, 17:25] Dewald: That's exactly what we thought. Which seems like something we don't yet possess the skills to do properly. Could you advise us on what it was that you meant when mentioning it to Ernst and what you expect of us?
[23/07, 17:26] Dewald: What has served to be useful in clearing up misunderstandings is the C implementation of the algorithm by the authors, as there are a few contradictions as well as things left open for interpretation in the paper.
[23/07, 17:27] Ernst: Ok. I think our testing will sort of show us where the problems come from. Because as Dewald metions Im not sure how to go about the testing. Like we can implement unit-tests on each of the functions and systems but how would we mathmatically create tests that prove correctness. Sorry for my ignorance 🙁
[23/07, 17:29] ‪+27 82 592 5693‬: I will run through a software proof if I feel it necessary for the project
[23/07, 17:29] ‪+27 82 592 5693‬: It seems you need to make decisions and then stick by them
[23/07, 17:29] ‪+27 82 592 5693‬: Which I recommend you do
[23/07, 17:29] ‪+27 82 592 5693‬: As long as you clearly show where you diverge it will be fine
[23/07, 17:29] Ernst: Thank you!! that will be very helpful
[23/07, 17:31] ‪+27 82 592 5693‬: Only if I think the project needs it. Otherwise I will be happy with the current burden of proof
[23/07, 17:31] Ernst: Yeah. I feel we tend to stick to the decisions we make. But have been following the paper quite closely. But with your say so I think we will gladly diverg a bit to provide a better product
[23/07, 17:32] Ernst: We have been keeping a log of our decisions and process on the wiki thankfully. We have really found the log system to be very helpful
[23/07, 17:33] ‪+27 82 592 5693‬: If I can relate some advice I once got
[23/07, 17:33] ‪+27 82 592 5693‬: "If the paper doesn't have everything you need to fully implement and understand the algorithm it proposes, then it is likely there was trickery involved in making it"
[23/07, 17:34] ‪+27 82 592 5693‬: Therefore, by plugging the gaps, you can offer a reasonably good alternative
[23/07, 17:34] Vignesh: There are some inconsistencies and ambiguities 
We have identified the grey areas 
We are looking into it
[23/07, 17:36] ‪+27 82 592 5693‬: Well, you are all reasonably clever people. I would opt for the easiest solutions that make sense
[23/07, 17:36] Ernst: I feel we have more agency now. Thank you Emilio.
[23/07, 17:37] ‪+27 82 592 5693‬: Well,you're welcome. I too have had to improvise an algorithm where the technical specification is not sufficiently described.
[23/07, 17:38] ‪+27 82 592 5693‬: Is there any more business to discuss?
[23/07, 17:38] Regan: Is there anything for Friday you think we must focus on, other than what we are right now?
[23/07, 17:38] Dewald: Is there anything in particular that you wish to see in the demo on Friday?
[23/07, 17:39] ‪+27 82 592 5693‬: Your group has a particularly bad presentation form I would say
[23/07, 17:39] Vignesh: With regard to the demo on Friday, what would you and the other lectures be looking for?
Should all the docs be fully complete or following agile model can we keep it simple and to point
[23/07, 17:40] Dewald: Could you perhaps elaborate and give us something concrete we could work on improving, please?
[23/07, 17:40] Ernst: So would you sugest a more structured presentation?
[23/07, 17:41] ‪+27 82 592 5693‬: More of you need to speak in the demo
[23/07, 17:41] Ernst: Or was it more of a visual aid issue.
[23/07, 17:41] ‪+27 82 592 5693‬: The demos prior to this have been largely instructed to you
[23/07, 17:42] ‪+27 82 592 5693‬: So that would not fundamentally change
[23/07, 17:42] ‪+27 82 592 5693‬: The issue that I have is that your group doesn't really speak evenly
[23/07, 17:44] Ernst: Ah. So we dont all contribute equally. I thik we are just too careful to step on each others toes 🙂
[23/07, 17:44] Ernst: *think
[23/07, 17:44] Ernst: we will definitely  look into that if that is the case
[23/07, 17:45] Vignesh: In this demo we will ensure everyone speaks about particularly how they contributed in the project
In this way you will see that we have all applied ourselves well enough 👍
[23/07, 17:45] Dewald: And hopefully through doing so we can all show you the good progress we have made!
[23/07, 17:45] ‪+27 82 592 5693‬: The other major issue
[23/07, 17:45] ‪+27 82 592 5693‬: Is more of a warning
[23/07, 17:47] ‪+27 82 592 5693‬: Clarity is the issue
[23/07, 17:47] ‪+27 82 592 5693‬: I had a project just like yours and by far the biggest problem was explaining to non-ai what we were doing
[23/07, 17:47] ‪+27 82 592 5693‬: And why
[23/07, 17:47] ‪+27 82 592 5693‬: I get what you are saying but Stacey and Dr Pieterse won't necessarily get it
[23/07, 17:48] ‪+27 82 592 5693‬: So my warning is to really think about what you are going to say and practise non-technical answers to technical questions
[23/07, 17:49] Regan: We remembered you mentioning this in the first demo, we have actually been really careful about this point. We are really excited to show you and the other lecturers what we call "Playground", which addresses this very issue. We will continue to try make our project as accessible as possible.
[23/07, 17:50] Ernst: Ok. That helps a lot. Thanks you. I think we will sit together and break it down, as you advise, and set up a structure on the points we want to make and how we can best explain terms and how they work.
[23/07, 17:51] ‪+27 82 592 5693‬: Issue 2
[23/07, 17:51] ‪+27 82 592 5693‬: My strong suggestion is to sideline most of your technical explanations
[23/07, 17:51] ‪+27 82 592 5693‬: And focus on the software engineering aspect
[23/07, 17:51] Ernst: Yeah. We have yet to implement it but its a explanation and breakdown of the GA and the terms related to it for non-ai folks to understand.
[23/07, 17:51] ‪+27 82 592 5693‬: Ultimately, if your project fails to work
[23/07, 17:52] ‪+27 82 592 5693‬: But you followed the process, you can still get a good mark
[23/07, 17:52] ‪+27 82 592 5693‬: But if it works well, and no se was done, I'll have no choice but you fail you
[23/07, 17:52] Vignesh: Yes 
And this so called "Playground" is aimed particularly at the final demo in October for completely new people to this domain - students who don't know about AI either
[23/07, 17:52] Ernst: Ok. Thats a huge bit of advice. Thanks!
[23/07, 17:52] ‪+27 82 592 5693‬: So make sure you alter the words you choose to reflect that this is se
[23/07, 17:52] ‪+27 82 592 5693‬: Use the words we expect
[23/07, 17:52] ‪+27 82 592 5693‬: Patterns
[23/07, 17:52] ‪+27 82 592 5693‬: Architecture
[23/07, 17:52] ‪+27 82 592 5693‬: Deployment
[23/07, 17:55] ‪+27 82 592 5693‬: It took us 3 demos
[23/07, 17:55] Ernst: Yes. Thank you that helps a lot. Makes sense. Shows we are hitting the criteria of the course, so to speak. Because its not about if we can make ai as this isnt an ai project but about if we can design and build software from a software engeneering point of view
[23/07, 17:55] ‪+27 82 592 5693‬: 3 demos before Dr Solms, Dr Petierse and Stacey understood what we were trying to do
[23/07, 17:55] Ernst: *ai course I mean
[23/07, 17:55] ‪+27 82 592 5693‬: The Ai is really a secondary concern
[23/07, 17:55] ‪+27 82 592 5693‬: I enjoy this and I would prefer to focus on it but that is not the point
[23/07, 17:57] Vignesh: Yes 
Software development process and project management is very important to the course 
We understnad this and are doing are best to ensure we follow best practices 
Thanks for reiterting that you look for this
[23/07, 17:58] Ernst: Yeah. That was an ah ha! moment. Because we have been fairly focused on being the 'tool makers' not focusing on us being 'software engeneers'. Thank you again
[23/07, 18:01] Ernst: Else I cant think of anything further to ask about.
[23/07, 18:01] ‪+27 82 592 5693‬: Well, I'm old and my back is hurting so I'm going to bow out of this.

Good bye everyone
[23/07, 18:02] Regan: Cheers Emilio, thanks for all the help 👍
[23/07, 18:02] Dewald: Thanks for the help, Emilio. I hope your back feels better :)
[23/07, 18:02] Vignesh: Thank you
[23/07, 18:02] Ernst: Cheers Emilio and thanks for the help.
[23/07, 18:02] Craig: Cheers thanks for the help😁👌🏻
```

