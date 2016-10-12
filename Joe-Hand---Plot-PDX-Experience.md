I jumped into the [Plot PDX](plotpdx.org) project (formally urban development) a few weeks into last session. 

There was already existing infrastructure in place when I started. Even as an experienced developer, I found it difficult to get acquainted with the stack - especially around the data access and processing.

## How could your experience on the project have been improved? 

* Documentation! I jumped into the project mid-way and there was very little documentation about how things worked. Making these data services more standardized and well documented will be really helpful.
* Clear separation of processes. Going from the raw data to API, it was murky about where the data was processed and what was raw vs processed. It should be very clear where raw data is and where processed data is and what separated the two.
* We were using vagrant in the project. Many of the developers I worked with were having trouble with getting the vagrant services up and running. Container tools are useful for standardizing things across platforms but they also have a high knowledge overhead. It wasn't clear to me if using Vagrant offered enough benefits to outweigh the many pain points developers encountered.

## What tools, services, process, policy infrastructure would have made the project more effective? 

* Checklists for doing common tasks (e.g. I need to publish raw data for others to use. What do I do?)
* Forking standard repos. Documentation is hard. We should have standard documentation requirements before any repository is published. The easiest way to do this is have forkable repos each project may create.
* Make it easier to get up and running & experiment with data. Getting started on a specific part of the project shouldn't require knowledge of the rest of it (or installation of a vast array of tools).

## Specific Notes from PlotPDX

### Data Ingestion & Analysis

* We had several data sources. It was never clear where exactly the data came from, what the processing steps were, and where it ended up.
* Data was processed before and after ingestion. But the processing should have more clear about when it happened and where the raw data was stored vs processed data.

### Data Storage & APIs

* Data was stored in Amazon cloud services. But the information on access and usage was not well documented.
* I was less involved in the front-end work. But the communication from the backend data work to frontend could be improved as well.

The repos we used:

* https://github.com/hackoregon/urbandev-etl
* https://github.com/hackoregon/urbandev-frontend-2016
* https://github.com/hackoregon/urbandev-experiments
* https://github.com/hackoregon/urbandev-vagrant
* https://github.com/hackoregon/urbandev-frontend
* https://github.com/hackoregon/urbandev-backend
* https://github.com/hackoregon/urbandev-docker