# For Friday
Cat will mostly be talking about high level and logistical issues.  For the technically-oriented A-list and Student team members, it would be good to give them a sense of where we are in the project cycle and how we will plug them into it.  To this end, having a sense of what the different technical “domains” could be (e.g. web frameworks, SQL, ETL), and when they can expect to start working would be helpful

- Want individuals to self-select into disciplines
- We really just want people to get involved in data triaging
- Can we organize around disciplines starting in a week or two
- Possibility that in the beginning, the data-focused people will be working on whichever project has data.  The more project focused work will come later in the cycle.
- Hassan (teaching Py foundations) is willing to spearhead an effort to ingest PDF files
- Liz (teaching Web Frameworks) may be available next week to help as well

# Miscellaneous notes

Data

- Cat is going to get us to the right City people so we should be able to view at least some of our data by Friday
- We could use whatever data we have to get a jump on the data flow architecture that the rest of the teams can use

**It would useful to have tutorials on Postgres setup, DAT setup, and Jupyter setup relatively soon.**

Other notes/ideas:

- Set aside some time during subsequent classes for project updates, requests for help, etc...
- Future classes work on maintenance projects.
- David used BTC data for one of his classes so they could redo one of the visualizations
- Use classes to move something like an API forward, but develop it on a dev branch.  Potentially publish to npm.
- If we can think one season ahead of time, get the data, have the classes do the cleaning and make it available for the projects, it would help projects get up and running faster
- Warren is going to post links to syllabuses for courses
- We should avoid infrastructure lock in as much as possible!
- We should investigate NoSQL, but it may be on a project by project basis with the default still postgres

# Project Notes:
These will be covered/superseded by each individual’s project pages.  But for posterity’s sake...

Hugo:
     Data flow

- Data flow diagram is in wiki, done in Visio
- Shows how data will be ingested
- Lists different firewalls they will need to go through
- Will the data be pushed or pulled?
- Outlined zones of functionality
- Outlined data marts or data sources
- Shows how end users might access data, either through an internal hack oregon pipeline or on a public site.
- Anticipates taking project from concept to logical to physical
- Thought about how we get HO members focused on what they can contribute to
- Need to work out how to automatically consume new data when it’s available
- Security across different data sources will be challenging.  Need to attribute the data with permissions information
- Will start with the budge project
- Looking to use other data that ties into budget data to provide something value added.  Four audiences:  city workers (incl mayor), councilors, budget committee members and workers, and general public.
- He will upload visio file to github with a template for each of the 5 projects

Zak:
     Tutorials

- Start writing tutorials that help on-board new HO members
- Reach out to HO teachers to see if they have appropriate materials

Jeanette:
     Better integrate HU and HO

- strategic scheduling
- standardize what core things need to be taught to prepare them for projects
- standardize invitation systems
- standardize communications
- see how well HU acts as a pipeline for HO projects

Scott:

- Work on a tutorial for how to set up the the toolchain, by role
- e.g. how do you get Jupyter up and running?

David:
     Can we figure out how to set up Hadoop?

- Installation is tricky but there are services that might work
- If we can prove our non-profit status, AWS may be willing to provide us with a service for free
- It is the next generation analytic platform, so we should really investigate.  Even if we get something minimally running, it might develop knowledge that we could put to use in the next session
- Cloud infrastructure is hard to move around so exploring IBM might not be worth it.
- Even if it costs some money, we might be able to pass it through.  AWS can provide access and they permit you to charge a for-profit for that.

     Front end architecture for React

- Would be good to have a component library
- Could be pulled into every project
- A default React setup that allows projects to get started without having to worry about the minutia.

Warren:
     Can we start down the path of setting up a data lake.  This might be complementary to working with Hadoop

- Similar to Hadoop, it’s described as a bear to set up
- Hugo’s provisioning schema is compatible with the development of a data lake
- NoSql might also mesh with a data lake.

     How can we publish APIs so people know about them

Joe:
     DAT

- Working on ways to connect DAT to data pipelines.
- Once data gets updated, what gets triggered?  How do we connect it to the databases?
- Versioning is currently stored, but it’s not actually accessible in the UI.  Need to figure out how to do that.
- Make sure that the city can use it and that appropriate security system is in place
- Ideally, we’d like to have the city own the files but share them with us.  Less ideally, they would use DAT but would email us the files or get it to us in some other way.

     Documentation

- Making it easy to document anything.  A structure or methodology for documentation.
- Centralize documentation for each project, rather than having documentation spread across multiple github repos

Rob:
     Milestone templates for projects

- Backend milestones, frontend milestones
- Template that each project could use
- Outline dependencies for each milestone
- Good milestone map would help with on-boarding.  Whole project could be viewed at a glance.
- Milestones would be simple things that are fairly universal across projects

Sanjuro:
     How do we foster projects' longevity?

- Historically, HO projects tend to be born and die within one cycle.  This means they are not well documented and not cleaned up after the rush to present.
- Ugly hacks to get ready for presentation night
- Team members within a cycle are often coming and going, but this is particularly true from cycle to cycle.  This means constant on-boarding and transition.
- Think it terms of modularity and reuse when teams are working on things that could potentially be shared.  This might dovetail with what Dan’s CI proposal.
- Generally, the things that other people have mentioned are all things that will help with project transitions.

     How do we prevent duplication of effort when different teams are working on similar things (e.g. maps)

- Might be helpful to meeting in disciplinary teams, but there is a danger losing focus on project end-goals.
- We have mentioned domain specific Slack channels but we already have so many.

Kyle:

- Best practices for data cleaning
- Best practices for creating data dictionaries
- Google has a tool that runs stats tools on columnar data, which is great for ETL.  Also does duplicate analysis

Danny:
     How do we help onboard Juniors

- Guides for basics of how HO uses python, R.
- Could work with education data as sample data
- Documentation on what the data looks like.  This will help with on boarding as well as as long term project maintenance.