### Introduction
Currently the HackOregon project lacks a standard development lifecycle that supports different application development styles and technology stacks prevelant across projects. This result is inconsistent quality, long onboarding times and too much focus on deployment and configuration. This proposal addresses many of these issues throught the development of standard delivery pipeline processes and toolchains.

### Benefits to HackOregon community
* Reduced onboarding time - Fork the approriate toolchain scaffolding and go
* Increased quality - Supports a shift-left mentality by integrating, testing and deploying earlier
* Industry best practices - Exposes junior team members to leading software engineering practices used in the workplace

### Proposed Workflow and Delivery Pipeline 
#### React Frontend Pipeline
![](https://github.com/hackoregon/hack-university-data-architecture/blob/master/devops/frontendpipeline.png)

#### Backend Pipeline

![](https://github.com/hackoregon/hack-university-data-architecture/blob/master/devops/backendpipeline.png)

### Proposed High-Level Cloud Architecture (Needs refinement and iteration)
![](https://github.com/hackoregon/hack-university-data-architecture/blob/master/devops/networkarch.png)

### Candidate Technology Assets and Costs
* GitHub - Free for public projects
* Travis CI - Free for public projects
* Docker - OpenSource
* AWS EC2 Container Service (ECS) - consumption-based pricing
* AWS Relational Database Services (RDS) - consumption-based pricing
* AWS DynamoDB noSQL DB - consumption-based pricing



