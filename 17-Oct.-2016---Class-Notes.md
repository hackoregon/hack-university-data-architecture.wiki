# 17 Oct. Hack Univ. Data Architecture Notes

[Technologies to discuss through rest of course](https://github.com/hackoregon/hack-university-data-architecture/wiki/Technologies-to-Focus-On).

**FOR WEDNESDAY:**

* 1 page for each project (can be collaboartory)
* Post on wiki
* Page defining the project proposal and goals
* Something we want to implement in our project that is relevant to the data architechture course.

## Course Project

* Decide on a project to focus on by Wednesday.
* What is the final deliverable for this course?
* How do we define the end goal for this course and the future data architecture for HO?
* Are we each going to build our own parts or class delivering on system together?

## Notes

* Data flow discussions
* Onboarding process - how do we start defining an onboarding process when we are already starting now.

### Meta Notes

* How to balance discussion & exploration with specific goals for each evening?
* Allow 15 minutes of exploration and get back to focus.
* Group artifacts coming out of this course should be set of best practices about what we know right now. Created with input from projects.
* Automated documentation process, if possible.
* Projects are instances of the class. Each project can optimize around the standards set by this class.


## Example Data Flows 

* We have common data source types.
    * SQL Dumps
    * Files (csv, excel)
    * Relational Databases
* We have to be careful to not confuse project stage with data flow.
    * Project stage - where we are in a specific part of the project, e.g. receiving data, analyzing data, building front end/api for data.
    * Data flow - where data source starts, data getting cleaned, data pushed to API, etc. Ongoing data updates.
    * The two processes overlap but the data flow needs to be able to happen continuously.
* From here, we would come up with project workflow but also the overarching goal for data flow.
* Project for this class would be to create data flow for all Hack Oregon projects.

### Nike Data Flow

* Reviewing example Nike data flow diagram from Hugo.
    * Many data sources
    * One service to go from outside firewall to inside firewall
    * After processing, several places to staging data. All data converted to standard file formats (will be different in our case b/c data is different).
    * Batch process because data is coming in chunks
    * After batching, merge to normalized production database - used for analytics
    * Then final database
    * Final database can be used to create specific subsets for analytics purposes. Allows faster consumption on smaller sets of data.
    * Reports, dashboards, etc.
* Discussion/Notes on ^ Nike Data Flow:
    * All of the post-processing data has gone to hadoop now.
    * Before each analyst was doing their own cleaning/processing at different parts of pipeline.
    * Heavy use of Informatica (not FOSS)
    * How can we model similar process to Informatica? Data processing/cleaning/etc.
    * Platform can have common API technologies even though we differntiate how we interact with endpoints.
    * Whole process is similar to how we may approach. Following similar steps will give us benchmarks to know where we are in this process.
    * Data input/landing area -> Validate & Process Data -> Standardization -> Staging DBs -> Batch updates to merge -> Production DB -> APIs
    * Data flow model is being developed as project is developed. Both are happening at the same time.
    * Data flows will devlop with projects. HackO should have common framework for how data will go from landing to API.

### Campaign Finance (Previous Project)

* 1 Large SQL => ?
* No data dictionary
* Might have been excel file somewhere
* Wasn't a previous tech lead - had to spend a lot of time investigating previous work, undocumented APIs, etc.
* Once they had backend, was hard to get working. 
* Postgres, nginx, OpenResty
* Github workflow: started with merges but then had issues. Went to doing PRs into a specific branch.
* Working off Trello to start. But then all facilitators left. Started using waffle.io (uses GH issues to make Trello board).
* New data came in (CSV, scraping), had to make separate DB instance because of unknown data flow. Input to postgres -> OpenResty
* OpenResty was easy enough to figure out (since you could do direct SQL queries) and performant that it wasn't worth rewriting.

### Other Projects

* Crop compass had a lot of data that hadn't been analyzed before. Lots of confusion about what API endpoints would look like.
* Education project - similar experience. Received a bunch of CSV files. Wasn't sure what the fields meant. 
* Not clear where data went, who managed it, how it was supposed to be structured.
* Part of open source project management is to lay out the features and plans of the project. Similar idea could be useful for the new projects. Take bigger picture view of things.

## Onboarding

* (Previous hunger project experience) - did not have data at first. Started with research on issues around hunger. Getting everyone onboard with a similar viewpoint was helpful. These aren't just data projects, they are civic projects. Being able to think about something in the way people talk about is very helpful. Storytelling about the experience of hunger in Oregon. 
* _From above, what could be reproduced in other projects?_ Common nomeclature on topic, knowledge, articles about the project topic.
* Visuals around the major issues. Make it easier to understand the problem and how data fits into it.
* Onboarding docs may be role specific. Data techs. may be more interested in specific tools/data things.
* What to do with the Divergents?
* Working across the domains is also important to create stories that make sense. Need bigger picture thinking as well.
* Onboarding should also be experience-specific.
* How to balance mentoring/onboarding juniors, who may drop out, with delivering project?
* Pair programming - still being productive, showing them stuff. 
* It can be hard if to have a difficult & new ctask and can't complete task & need help. How to improve completion of task with pairing or other methods?
* Be helpful to have some information of what they're learning and some way to structure their learning.
* __Talk to people with respect.__
* How to balance learning process with need to deliver product?
* Work with the teachers on syllabus and where students may be able to jump into the project.
* Functional engagement.




