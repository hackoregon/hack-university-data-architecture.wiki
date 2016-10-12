### Observations from Spring 2016 Season  

* Disparate deployment processes and toolchains
  - Hunger -> React -> No backend -> No automated deploy
  - Education -> React -> No backend -> No automated deploy
  - Cropcompass -> React -> Django/Rest backend -> Ansible automated backend deploy 
  - Campaign Finance -> No visibility into deploy
  - Plot PDX -> No visibility into deploy and back-end infrastructure
* Standardization and Visibility
  - [Hunger] (https://github.com/hackoregon/Hunger-frontend)
  - [Education] (https://github.com/hackoregon/programmingforprogress-frontend)
  - [CropCompass Front End] (https://github.com/hackoregon/cropcompass-ui)
  - [CropCompass Back End] (https://github.com/hackoregon/cropcompass-ui)
  - Campaign Finance - Where's the repo?
  - Plot PDX - Where's the repo?

* Infrastructure Arrangements
  - Some on AWS (Hunger, Education, Cropcompass, PlotPDX?)
  - Some use S3 for static hosting (good thing)
  - DNS and Domain Registrar - Most on GoDaddy?

* Late integration and deployments
  - Freakout at last moment to get deploys done
  - Manual steps to release

### My Opinionated Improvement Backlog
* Develop onboarding guides (desktop, toolchain...)
* Develop minimal standards docs e.g. coding, tools, workflow
* Develop hackoregon reference architecture (front end, back end, etl)
* Develop standard CI/CD toolchain by application pattern (front end only, full-stack)
* First delivery for every project is scaffolding and build workflow that deploys to AWS
* Develop minimal data governance policies. e.g data classification, PII scrubbing, secure storage
* Develop minimal security program (secure coding standards, security standards)
* Introduce some amount of unit testing standards e.g smoke tests prior to deploy
* Developer containerization strategy and standards that work with wide variety of desktops and OSes
* Data quality

### Links to current deployment automation
* [Ansible - Application Provisioning ](https://github.com/hackoregon/application-provisioning)
* [Ansible - AWS Infrastructure Provisioning](https://github.com/hackoregon/hacko-infrastructure)



