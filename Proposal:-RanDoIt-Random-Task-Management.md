# RanDoIt: Randomized Task List

* Charles Wetherell
* Version 1
* 13 March 2022

## Overview

I have a long list of tasks, chores, and recreations which are not pressing. Nonetheless, I would like to do them — *I think* — sometime. Similarly, I often find myself with a few spare minutes or hours when my current required work is either blocked, finished, or unappetizing. Often enough, I waste time on something not very fulfilling — browsing YouTube jumps to mind or perhaps just staring blankly — only to realize that there were several of those *sometime* tasks I could have been doing.

My solution has two basic components:

* A way to add tasks to a list.
* A way to ask for a random task to do when I need to fill the time.

For example, I have had the task *Write a RanDoIt proposal* on my mind (but not on any list) for several months. If **RanDoIt** existed, that task might have popped up just now as I was taking some time this afternoon.

What follows is informal — one might even say impressionistic. If it serves to stimulate useful thought or any interesting tool, the proposal has done its job.

## Terminology

Some loose definitions of some terms provide a little structure for the proposal.

### Task — Chore — Job — ToDo — Item

Generally, task managers (and managers as well!) think of life as a series of *tasks* which must be done. 
A *chore*, a *job*, something *to do*.
Also, tasks are often arranged in chains or graphs (do *this* after *that* and before *those*) and come with due dates or deadlines.
Very efficient and useful when organizing required work. 
Not so good when the effort is for pleasure, probably outside any project or required activity, personal, or otherwise not for the benefit of others.

The *items* on my personal list are something like this:

* Organize some of the Pocket items I have saved.
* Catalog one more of my CD's.
* List the BritBox shows I want to binge.
* Pick one of my downloaded potato recipes and make it.
* Finish putting the math books in the bookshelf.
* Type another chapter of *Etudes* in LaTeX.
* Read some of that book on popular music; see what music I am missing and should try.
* Go over to Stanford and visit the Rodin garden.
* Learn how to use Docker.
* ...

Thinking of these as tasks is depressing; generally they are not work.
Rather, they are small steps along an explorer's path and, sometimes, restful little spots to relax from the journey. 
If I could think of a better term than *task*, I would use it.
A thesaurus check only came up with words that are yet more deadening and negative.
So *task* it is.

### Tool — Application — App

We loosely speak of various bits of software as *tools*.
One dictionary definition of tool is

* an implement, especially one held in the hand, as a hammer, saw, or file, for performing or facilitating mechanical operations.

And a further definition which is more metaphorical:

* any thing used as a means of accomplishing a task or purpose.

Together, these capture my *feeling* about **RanDoIt** — it is a tool to help me manage my life better.
In itself, it is not much.
Many of my kitchen tools are just shaped pieces of wood, plastic, or metal. 
The ones I use most happen to fit nicely a common or, alternatively, awkward cooking task.

For example, I drink a lot of tea out of either deep mugs or even deeper ice tea glasses.
So I need a long spoon to stir the sweetener — a job for some elongated iced tea spoons.
I make my tea in a combination tea kettle/tea pot.
After the tea has steeped, the tea basket must be removed from the pot.
This is awkward because it nestles down in the top of the kettle, the tea and the top of the pot are still near boiling temperature, and the basket easily slips down into the pot rather than coming out.
Once in, it resists coming back out because of the odd shapes on its rim that are intended to hold it in place and because of how hot the tea is.
The solution is that two of my iced tea spoons (out of half a dozen) have a particularly narrow handle that comes almost to a point. 
The point just fits into a little hole on the rim of the basket which, in turn, allows me to lift the basket *just* high enough to lift it out securely without burning my fingers.
So these spoons are the *tool* I need for this particular task — even if they were not initially designed that way — and are in constant use in my kitchen.

I do wish that the teapot designer had foreseen this problem. 
It would likely have been possible to design a small handle of some sort on the basket which would have made its removal much easier.

Still, the tea kettle/tea pot is an excellent tool for me.
I drink over 1.5 liters of tea a day.
This pot boils the water, brews the tea, and holds what I drink immediately for ice tea later in the day — all in one device.
It also has the advantage that the water has been boiling just a moment before the tea leaves go in; black tea should be brewed at 212F° = 100C°.
The basket is large, easy to clean, holds plenty of loose tea for a full and strong pot, and has only the minor flaw discussed above.
 
All the other tea making routines I have used in the past are not nearly so neat.
They all used several devices to make the tea, none of which was perfect in itself.
Much like the teaspoon was forced into use to lift the tea basket, the various kettles and pots and teaballs were not an integrated mechanism but more a juryrigged solution.
Not, in other words, a tool.

### Application

An *application* is, in software terms, the tea kettle/tea pot of software.
It solves one particular problem quite well.
Many of the common Unix commands are these well-adapted solutions.
Some of them are not needed very often but very handy when needed.
For example, *cut*, *paste*, *diff*, *sdiff*, *grep*, *awk*, and the various shells are all small applications; each is particularly handy for a small universe of common needs.
Larger applications pointed to end users are very common. 
Almost everybody uses *Word* and *Excel* (or *Numbers* and *Pages* or some other substitute) almost continuously.
Or email (in some form) and text messages with any of half a dozen interfaces.
For programmers, some editor (*Emacs*, *Vi*, *Vim*, *VSCode*, ...) is a necessity.
Each of us prefers one application over another similar one; 
it is unlikely that any two people make the same choices.
In the end, though, applications *aka* good tools increase productivity enormously. 

### App

An *app* is, in some sense, just a baby application which runs on a baby computer.
The term *app* might also have come from the techie's insatiable need to speak jargon;
the original Mac's had *killer apps* and that was well before mobile phones.
As I understand it, apps arose for early mobile phones and perhaps on other similarly limited devices.
An app presumes to offer all the services of an application but is constrained by the limitations of its host.
While I can access and do some operations over my various bank and credit card accounts with my phone apps, the apps pale when compared with the capabilities of *Quicken*, my money manager, and of web applications offered directly from the financial services themselves.

For example, my computer and my phone can both take photos. 
The phone photo app solves the problem of photography in the wild;
the computer's camera is not very useful because lugging a 20 pound iMac around to scenic sites would be awkward, not to mention the length of the necessary extension cord.
On the other hand, except in an emergency or for trivial changes, photo editing apps are, at best, toys; 
my computer applications have far more power, delicacy, and choice for photo edits.

I find this disparity time and again.
An app that does one thing well (iMessage, my health app which keeps my blood pressure, weight, and exercise records, my bank app that can deposit the random paper check I get, my *Kindle* reader, my tiny solitaire game, a quick calculator, the camera app, ...) are wonders.
But even writing this simple note on either my phone or my iPad is harder than it needs to be.
Even a simple spreadsheet is difficult.
I hesitate to think about programming.
No doubt some experienced users can do more than I do.
Even when the app is a sibling of an application, I am usually disappointed.
For example, one health app will show me results of my most recent blood tests easily.
The application, though, will give me a graph over time of all the results of that test.
Because trend is so important for medical information, the app is frustrating, particularly when I am in a doctor's office and trying to remember how a specific test result has moved around in the past.

### System

A *system* is a coherent assemblage of applications, apps, and (probably) hidden and anonymous components to deal with a larger problem array than the single issue usually addressed by an application.
For example, my bank's online portal (an application appearing as a web site) and its phone app work together to provide financial services to me.
Generally, the portal is more useful for writing and reviewing payments and the app is more useful for depositing checks and doing quick looks at the current status.
Similarly, the Apple *Wallet* app is just the external face of a whole system that links credit cards, debit cards, plane tickets, ID information (coming soon), vaccination status, concert admissions, and the like.
The purpose is still relatively small, but the system lies in the tendrils underneath which link the isolation information into one coherent display.

Those tendrils are part of a large system, the Apple *iCloud*, which allows the information to flow between applications, apps, and the *Wallet*.
The same substrate links many other services: email, message, calendars, files, phone service, backups, what have you.
The *iCloud* system does have a little, almost useless application.
The value lies in the plumbing, not in the interface.
This is a particular, consumer oriented cloud service.
Other cloud services hide behind a carefully designed screen of "just a virtual version" of your favorite hardware computer.
The system is mostly hidden; the result is far larger than any one application (even large business oriented applications) can support.

### Summary

* A *tool* is a device which solves a problem.
* A tool can be particularly designed for the particular problem: my teakettle, the iPhone camera app, the TurboTax application for filing US income taxes).
* A tool can also be a makeshift adaptation: my teaspoon lever to lift the tea basket, an Excel spreadsheet to keep project timelines (instead of a project management application), the chimpanzee's stick to knock down the bananas.
* An *application* is a completely worked out software system (maybe more than one program or component) to solve a particular problem.
* Therefore, an application is a species of tool.
* Like all tools, applications can be small, large, well suited, poorly designed, very specific, general purpose, built for experts, usable by anyone. 
* In other words, it is the coherent approach that turns a software "chewing gum and spit" solution into an application.
* An *app* is a constrained application.
* The constraint may be by design (I have some Mac apps that do exactly one well-defined and single operation) or by external limits (no keyboard on a phone).
* Applications and apps often come in pairs or small suites with each facet emphasizing the strength of its platform.
* Systems enlarge the scope of applications and apps.
* All fall on a spectrum from isolated single actions to "run your whole life" power.
* Well designed tools are not inherently one or another of these: there are terrible hammers (it seems hard to misdesign a hammer) and tremendous passenger planes (talk about a good design taking flight).
* The right tool (app, application, system) can change how the world works, at least for some people. My first personal computer was a Mac and I bought it because the first personal tax preparation program was available in ~1985. I was already hand-building financial apps for myself. The first tool to help with my taxes and, soon after, the first personal finance programs, definitely changed my world. I would still own a computer if finance and taxes were the only thing it was useful for. And that simple, stand-alone application has now grown into a complete system which involves not just software but also the active cooperation of governments and financial institutions worldwide.

## How RanDoIt Works

A project should have 

* Requirements
* Designs
* Implementation notes and constraints

In the ideal world! 
In the real world, projects grow from inchoate desires, needs, and interests. 
**RanDoIt** is somewhere between the bluest of blue sky and the start of experimental coding.
This sketch muddles what should be the three separate phases in the hope that others will help improve my thinking.


### The Basics

What does **RanDoIt** do?

	When I want a break, **RanDoIt** suggests a different activity for me.
	
That's it. 

How does **RanDoIt** know what to suggest?

* **RanDoIt** accepts descriptions of tasks from me.
* From the tasks suggested, **RanDoIt** selects one *at random* when asked.
* I can accept and do the task or defer it.
* A deferred task is not removed. It can show up again later.
* An accepted task is removed in general.

So far, **RanDoIt** could be implemented with a pack of index cards and a pencil.

* Add a new task by writing it on a blank index card.
* Select a task by shuffling the deck and pulling a random card.
* Defer a task by putting it back into the deck.
* Complete and remove a task by tearing up the index card.

In the past, I have used the method — briefly.
It suffers from two defects: I find it hard to have the materials to make a note at hand and I find it hard to have the card deck at hand when I want a new task.
This may be personal ineptitude. 
My phone, though, seems like a better solution than a ragged deck of cards.
The card deck does have one virtue that should be added to the original usage list:

* A completed task is easily recycled. For example, take a walk is eligible for multiple uses and it would be a pain to have to enter it again after each completed walk.

The initial description suggests some attributes for **RanDoIt** and also some features and implementation.

One might also imagine a spreadsheet could provide a simple **RanDoIt**.
At least that would provided cross platform access and persistence (at least in my world of the Mac and the iCloud).
It seems to me, though, that the interface would be awkward at best and some of the features suggested below would be very hard to implement.
So a spreadsheet might work as a *breadboard* version, but I think it unlikely to be a workable real solution.


### Wider Appeal

Does **RanDoIt** appeal just to me?
Two observations suggest that other people would find it desirable.

* When I have discussed this with other people, some — by no means all — have had a small light-bulb moment and said "I want that".
* [This article about time for oneself](https://www.theguardian.com/lifeandstyle/2022/mar/05/how-just-20-minutes-a-day-to-yourself-could-transform-your-life) argues that time doing the "tasks" that **RanDoIt** proposes is quite valuable. The author approaches from the classical *make sure you schedule some time for yourself* viewpoint. At the end, though, it is clear that **RanDoIt** would provide the benefit requested even though the author has not thought of the mechanism.


### Personal Nature

**RanDoIt** is a personal tool.
It supports one person (me).
By its very nature, each **RanDoIt** instance is specialized to its owner.
This suggests that it should be an *app*, not a full fledged application.
In this case, the resource limitation is not particularly hardware or 
performance.
It is that the interface should be almost as simple as the deck of index cards.
Apps are not limited to phones and similar small devices;
personal computers and browsers can support apps perfectly well.

This does not mean that **RanDoIt** is isolated.
It should be accessible from all my devices: desktop computer, phone, tablet, portable computer, the web.
No matter where I am or what device I have available, tasks should be accessible and manipulatable.
Insofar as possible, the interface should be the same for all versions of the app and should not expand simply because the current platform offers more capability.
In practice, this pushes the more limited platforms (phones) to be more powerful and the more powerful platforms (desktops) to rein themselves in.
This generalizes the term *app* discussed in the Terminology section: it has become a tiny system which projects facets onto its supported platforms.

To make this more explicit, I expect

* to enter and manage tasks on my desktop because I like typing on a traditional keyboard much more than on a phone or tablet.
* to request and defer tasks more often on my phone and tablet because they are likely to be in my hand when I am away from my desk.


### More Features

At the risk of turning a simple Mozart theme into a baroque farrago, there are some other abilities **RanDoIt** might have.

* Tasks should be allowed to have subtasks. That is, a task A should not be selected until tasks B and C are complete. For example, *paint the bedroom* should depend on *choose bedroom paint colors* and *buy the paint*. Of course, paint should not be bought until colors have been chosen.
* Maybe tasks with dependents could be selected but ghosted so that they are not eligible for action when selected but suggest that doing one of the subtasks would be a good idea.
* Tasks can form acyclic graphs. For example, *sort the junk* needs to be done before any one of *trash the bad stuff*, *sell the good stuff*, and *donate the rest of the stuff*. On the other hand, once the junk is sorted, the other tasks become independent.
* There may be a way to automatically *spin out* partially completed results. For example, enough of the junk might be sorted so that a trash run is appropriate (that old mattress really has to go!) without completing and ending the dependency.
* Tasks may be continuing or repeatable. *Water the plants* is like that in my house. At my house, that is a 5-10 minute chore whose need depends on the weather; it does not have to be done on a regular schedule. The task, when completed, should automatically go back on the task list. Also, the priority should probably not decrease if it is deferred.
* Some tasks have a deadline but need not be done immediately; for example, *Get those boots repaired before ski season* is not necessary in April and becomes more important as time goes on. Even without a deadline, the priority should go up at each deferral.
* Some other tasks such as *Schedule the annual eye exam* should not begin to appear until some (perhaps vague) date in the future. These tasks should also rise in priority with deferral.
* Perhaps tasks could have a *timeout period* so that if they are done once, they will not reappear for some time. Plant watering never has to be done more than once every 3 days or so. *Take a walk* has at least a 24 hour time out.
* Tasks should have a priority so that higher priority tasks are more likely to be selected. For example, *start doing income taxes* should have quite a high priority around January 30.
* Priorities run from 1 upward — a larger number means a higher priority.
* Probably the range should be limited. The range 1 to 100 is surely sufficient. The range 1 to 5 is probably not.
* In a bug tool I wrote long ago, priorities ran up to 50. In practice, no priority higher than about 35 was ever needed and nothing with a priority lower than about 12 was ever done although once in a while a low priority bug had its priority manually raised.
* Bugs are not quite a good parallel to **RanDoIt** because high priority bugs must be fixed. However, this tool was also used to manage implementation subtasks as well as bugs and those model more closely personal tasks; something like *investigate array storage performance* as part of a compiler system is something like *find a potato recipe to cook*.

Up to here, I believe that the features are necessary for a useful **RanDoIt**.
There are some more advanced ones which might not be required for a first version of a functional app.

* Suggest tasks that might be relevant based on an analysis of existing or completed tasks.
* Suggest tasks that might be relevant based on observation of other work.
* Suggest dependencies between tasks.
* Suggest modifications of tasks that keep them from being deferred.
* Suggest review of tasks that seem never to get done.
* Suggest tasks based on tasks from other users (after careful anonymization, of course).
* Provide usage data such as tasks completed, time analysis, and the like.
* Particularly create tasks from common activities like saving of articles to Pocket, saving bookmarks, or browsing Amazon and the like.

Finally, **RanDoIt** must have a way to persist tasks from one invocation to the next.
The advanced features will require some more sophisticated mechanisms: scrapping, watching, intelligent analysis.


### A Little Implementation

**RanDoIt** is an experiment.
It need not meet all the goals in a first prototype.
I imagine it should begin as a platform agnostic app on one particular platform. 
I could write a command line (CLI) Ruby version, for example.
That would be quick — and dirty.
After that demonstrated viability, it could be used as a guide to start over in a more with a more polished and powerful mechanism.

From the start, though, I have thought that **RanDoIt** is great candidate for a Flutter/Dart implementation.
The virtues are

* Flutter/Dart is (largely) platform agnostic.
* Flutter/Dart encourages apps to be limited in scope and interface.
* Flutter/Dart has a library to provide the (relatively) simple system tools that **RanDoIt** might need — notably data persistence.

I have recently read that there are Python platforms that are similar.
I am not a fan of Python for larger projects of any sort because the language is not well-suited for safe, large-scale development.
Better C with the loopholes I know than Python with the loopholes I don't.
Still, there may be other frameworks, libraries, and platforms that would be suitable.

Two final points here:

* It will be a long time before **RanDoIt** ever needs sophisticated libraries beyond those commonly found.
* Commercial application frameworks like Ruby On Rails seem like overkill for **RanDoIt**.


### Priorities And Randomization

Task priority suggests that higher priority tasks should be suggested more often than lower priority tasks.
How is that to be done?
A simple method springs to mind.

1. Make a list of eligible tasks (remember, dependencies and timeouts may make some tasks ineligible at any moment).
2. Sum the priorities of the tasks. Let the sum be $S$.
3. For each task with its associated priority P, let the probability of selecting the task be $P/S$. Notice that this makes the sum of the task priorities exactly 1 — as all well-behaved probability distributions should  do their sums.
4. Now spin the wheel and select one of the tasks according to this implied probability distribution.

Step 4 hides a small difficulty.
If the priorities are 7, 3, 2, 19, 4, 21, 22, 4, and 6, the associated probabilities are — well, the reader can do the math. 
But it is unlikely that the standard math library has a method that takes a vector of arbitrary probabilities and selects an index according to the non-uniform distribution.
What to do?

Fortunately, a there is a simple algorithm which will take any vector of *proportions* or *weights* (so long as they are all strictly positive) and, with the aid of a uniform random number generator, select one item following the probability distribution the proportions imply. 
In other words, if there were three tasks of priorities 10, 20, and 30, the algorithm would elect the first task $1 \over 6$ of the time, the second $1 \over 3$ of the time, and the third $1 \over 2$ the time.
In effect, the algorithm rolls a die with three faces weighted according to the proportions.
And, as noted, the algorithm works with any weights — even $\sqrt{2}$, $\pi$, and $log(3)$, for example.

If weights are in hand, then a *random* task selection may be made.

There still remain policy questions to answer.

* Should a priority 90 task really be 9 times as likely as a priority 10 task?
* Should priorities change when tasks are deferred?
* How about when repeatable tasks are completed?
* Should **RanDoIt** try to learn better ways to adjust priorities?

Here are some proposed answers.

* **Weighting:** For $P \ge Q$ priorities, the associated weights should be something roughly $\sqrt{P}$ to $\sqrt{Q}$. 

* **Deferrals:** A deferred task should have its priority $P$ lowered to something like $P {{N-2} \over N}$ where the priority range is 1 to $N$. This should never allow the priority to drop below 1.

* **Completed Tasks:** Completed tasks should be treated like deferrals.

* **Training:** A good experiment motivated by the thought that too many deferrals suggests that some tasks were originally rated too high. Also, there is some room for constants and linear terms in these adjustments.

## Final Thoughts

I really wish I already had **RanDoIt** to use.
How wonderful it would be if it magically appeared.
That said, some thoughts and meta-thoughts.

* I think **RanDoIt** is a two or three person project. Not because the implementation is so hard but so that ideas and styles from more than one person can improve the result.
* This presentation is intentionally not very formal because I believe that a prototype should be in hand before many of the more formal analyses can or should be made.
* I am very happy to hear comments and criticisms concerning *RanDoIt* itself and about the presentation.
* The long digressions, particularly on apps, applications, and systems are intended to help us all think about the scope of projects and tools.
* That, in turn, helps me (at least) understand deeper issues about programming and development.
* Finally, what we learn from **RanDoIt** we can use to help others learn and do better when they have problems to solve.

[RanDoIt_Randomized_Task_List.md](https://github.com/Group3C/Group3CWiki/files/8241003/RanDoIt_Randomized_Task_List.md)

