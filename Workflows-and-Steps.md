### Workflows and steps

## Code
https://github.com/coralproject/core/tree/master/pkg/flow

A step is something that happens.  Under the hood it is a call to a function.  A well design step is a single thing that happens with a simple explanation of what it is.

Workflows are a collection of steps.  Those somethings are *requests*, *(internal) events*, and *(external) notifications*.  Steps can play out in series or in parallel.

**Situation**: Clients need to be able to control this in order to experiment with various concepts/features that we offer.  Also, we want Coral to have a life of it's own, compelling companies to adopt it for all kinds of things.

**Goals**: To minimize the difference between the ordinary language we use with our clients and the technical reality of their application experience.  To be able to describe what's going on in our applications in a sane way at a configuration level.  To make developing new applications super fun and easy.

**Solutions**: Maintain parity in code between the simple descriptions of what happens when x and the configuration and code that defines the application behavior.  Share this across all of our apps.  Maintain discipline in communications with the rest of the team to protect this parity.  Do open-source right.

**Examples**: 

What do we want to happen when a Comment is submitted?  Let's look at two examples that we would like to support: a simple solution and a more complex one.

####A Simple Comment workflow

A small shop wants vanilla anonymous comments at the bottom of their page.  Posts are pulled on page load straight from the DB with a simple 'select * from comments where page - 'foo' and rejected = 0' statement.  Moderation is done passively by a simple page refresh based app.  Resources are tight so we don't even want to log...

**Simple Comment App: Create Workflow**

Our story begins when a POST comes in to the /comments/ endpoint.  We want to:

* Validate form authenticity (aka, detect xsfr, etc..)
* Validate data 
* Store the Data in the DB

**Simple Moderation App: Reject Workflow**

A moderator sees a comment and clicks "Reject", which fires an *event* that kicks off this workflow:

* Update rejected field in db to true.

And there we go.  We have just re-invented 1997.

####A Scenario that's a bit more complex

Here's an example in a larger organization with a bit more going on (aka, multiple / inter-app workflows with a mix of Coral, proprietary and 3rd party technology at play).  

We set up:

* A Coral service to capture, validate and store form input.
* A Coral service to deliver front end modules embedded in a publisher's site.
* A Coral dynamic moderation app with multiple people working at any given time.

But there's also this stuff:

* Their OAuth based user system.
* Pre-existing custom mobile app feed service that suddenly needs to know about comments...
* A 3rd party search index service that they already pay for so want to use.
* A hack day project built after our Coral apps are installed that visualizes posts coming in and how they move through the moderation workflow that someone wrote to put up on a huge tv that happened to be mounted on the wall.

*No problemo!*  Let's go through the Workflows that these systems would have that compose what happens from the point of view of a user POSTing a new comment.  

**Capture Service: Create Workflow**

Our story, again, begins when a POST comes in...

* Validate form authenticity (aka, detect xsfr, etc..)
* Read / Validate user permissions (using our oauth *driver*)
* Validate data 
* Store the Data in the DB
* Fire a *notification* that a new "Comment" has been stored, with references and metadata 

**Moderation Service: On New Comment Workflow**

Our **moderation interface** is listening for the *new comment* notification and...

* Updates the frontend that the mods are using
* Update internal counters/cache, etc...

**Moderation Service: On Comment Approval Workflow**

The mods do lots of things composed by other workflows.  Eventually, let's assume, the post is approved.  This workflow is triggered by the *event* of a moderator clicking the Approve button in their interface.

* Update DB record flags
* Update search index
	* Trigger a POST to the 3rd party **search service**.  (Tight coupling, I know, but we don't have the ability to implement a notification listener over there...  They graciously put our request for one on their backlog but I'm not going to hold my breath.......)
	* On response, fire the *search reindex* notification on behalf of that pesky 3rd party service.
	* If this needs to be done in multiple places, we could set up a Coral service that delegates all relevant notifications through a search driver to the 3rd party.  Here, let's assume, that the constraining factor is devOps so we don't want to set up yet another service...  

**FE Application: On Re-Index Workflow**

We've decided to run our FE solely off the Search Index.  We're ok with the slight delay that this incurs.

Our **FE application** is listening for just this search re-index notification. It just so happens that our that currently has 241 people connected via websockets, 7 of whom are on that article and 1 of whom is looking at the profile of the person who's comment was approved.  

* Look at event metadata to determine what has been updated
* Push notifications to appropriate fe clients

**(Pre-existing) Custom Mobile App: On Comment ReIndex Workflow**

The mobile app is owned by a team on the 3rd floor, so we just go up and introduce ourselves.  They're happy to integrate their app with our system because it's decoupled and real-time.  So we create a set of credentials that allows their app to listen for notifications and we're done.  They do whatever they need to do in their world.

**(Post Coral Install) Custom Visualization App: ... Multiple workflows**

An editor, moderator, designer and engineer teamed up for a hack day project.  Their new community features were getting a lot of traffic and they wanted to be able to show what was happening on that tv over there.

They build it *as a full Coral Application.*  They: 

* clone *Coral Core* and the *Comments Plugin*,
* create a new *visualization Plugin*,
* use the item, datum, policy definitions *from the Comments Plugin* to handle the data in their *visualization plugin*,
* create workflows *within the visualization plugin* for each relevant notification fired 
* use *Coral Core's websocket driver* to push the Items to the front end
* use something like d3 to visualize it
* ... and use coral devops to locally dev and then push it up somewhere permanent


