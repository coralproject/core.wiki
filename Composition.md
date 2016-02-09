# Composition

**Situation**: We need to install Coral Software in many different configurations, often multiple services that need to work together.

**Goal**: To decouple our apps and make them composable.  

**Solution**: Create a *composable* architecture that allows our apps to react to *requests* coming in from elsewhere, *events* happing in the local app, and *notifications* from other apps.

Core components will be available for all plugins to natively:

* Listen for and send Requests
* Listen for and send Events
* Listen for and send Notifications 

These are the glue of good Coral App design.  A fastidious developer will ensure that everything that happens is kicked off by one or more of these primitives and triggers one or more of them upon completion.

A sophisticated Coral setup will heavily use Queues to buffer notifications, and possibly even events and requests.  Doing so fully decouples components of the application and makes it easy to find bottlenecks / wasted resources for auto-scaling.

**Examples**:

* An *Identity App* wants to listen for https *requests* from the front end for profile management.
* A *Submissions Plugin* wants to trigger a *file resize step* after the *onUploadSuccess event* is triggered.
* Our *Comments App* listens for *On Comment Approval Notifications* so it can push new comments to all open browsers as soon as a comment is approved over in the *Moderation App*.  

