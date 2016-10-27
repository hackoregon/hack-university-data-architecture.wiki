## Two potential projects

### Project handoff and volunteer turnover
Some patterns from previous Hack Oregon cycles:
1. Historically, HO projects tend to be born and die within one cycle. This means they are not well documented and not cleaned up after the rush before presentation night.
2. Ugly hacks are used to get ready for presentation night and these generally aren't corrected afterward.  Presentation night usually marks the end of the project.
3. Team members _within_ a cycle are often coming and going, but this is particularly true _between_ cycles. This means constant on-boarding and transition.

If we want these projects to be something useful beyond this cycle, we will need to counteract the natural tendency to be cycle-driven.  These are a few ideas for things that might help with this effort.  Many of these have been mention by other students.
* Think in terms of modularity and reuse when teams are working on things that could potentially be shared. This might dovetail with Dan’s CI proposal.
* Better overall documentation of critical decisions, including "negative results" (i.e. we decided not to do foo because of bar).
* Better inline code documentation.  We have lots of juniors coming in each cycle and good code documentation will help them get up and running faster.
* Dedicate time after presentation night for code cleanup, documentation, etc...
* Tutorials for getting a development environment up and running.  Perhaps include links to longer explanatory articles if the user isn't familiar with a particular technology.  


### Plan for cross-project collaboration

* Might be helpful to meeting in disciplinary teams, but there is a danger losing focus on project end-goals.  Maybe do this at the start of projects but split back into teams when projects become the priority
* Encourage people to post in the General channel if they are starting to work on a module that might be of interest to others.  If it makes sense, create a new channel.  There's a danger of creating too many channels though.



## Detailed Spring 2016 Observations for Behind the Curtain

### General observations
* It was unclear to most of our team what the backend looked like until about halfway through the project.  The API was working but we didn't know where it was hosted, how it was set up, who had control over it etc...
* We were starting to run out of space on the API server.  This meant that we couldn't push the latest version of the source code to github, and we were always worried about running out of space and dropping data, or worse, crashing the server.
* The API server was set up two sessions ago and was beginning to look a little crusty.  Some of the referenced libraries were no longer available.  I can see this happening anytime the backend has been well-automated and the API "just works".
* Because we had very little experience with React (in any of the projects), we were madly trying new things and changing directions a lot.  While this is natural and completely expected, as a junior, looking at code that is no longer used can be really confusing.  
* We only got wireframes a couple/few weeks before presentation night, which wasn't enough to complete the front-end work that needed to be done.
* Many of the teams, including ours, resorted to some pretty ugly hacks to get ready for presentation night.  Timelines and communication may have prevented this.

### Potential Improvements:
* Clear custodial information for any hosted data/infrastructure, preferably with custody belonging to someone active in the current session.
* Better links between devops and project teams.
* Taking time during the session for code cleanup and documentation will help with onboarding new people.  Maybe spending a week or so after presentation night on clean up and docs would help button things down for the next group of people working on the project.
* Timelines for wireframes, component libraries, APIs etc... will help with many of the problems experienced.
* At some point, feature sets should be frozen, preferably not the day before presentation night.
* Even if there are existing APIs that are working, it might make sense to see if they need updating.