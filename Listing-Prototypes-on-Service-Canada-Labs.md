Service Canada Labs provides a catalogue of new and in-development experiences, so that we can collect feedback on them as early into the process as possible. However, ‘releasing’ prototypes is not something that is common in government, so there aren’t a lot of established precedents around this. The following document describes how prototypes can be “released” and listed on Service Canada Labs.

## Table of Contents

- [How it will appear to Canadians](https://github.com/DTS-STN/Alpha-Site/wiki/Listing-Prototypes-on-Service-Canada-Labs#how-it-will-appear-to-canadians)
  - [What about click-through wireframes?](https://github.com/DTS-STN/Alpha-Site/wiki/Listing-Prototypes-on-Service-Canada-Labs#what-about-click-through-wireframes-using-invisionfigma)
- [Prototype guardrails](https://github.com/DTS-STN/Alpha-Site/wiki/Listing-Prototypes-on-Service-Canada-Labs#prototype-guardrails)
  - [Feedback mechanisms](https://github.com/DTS-STN/Alpha-Site/wiki/Listing-Prototypes-on-Service-Canada-Labs#feedback-mechanisms)
- [Releasing “live” prototypes](https://github.com/DTS-STN/Alpha-Site/wiki/Listing-Prototypes-on-Service-Canada-Labs#releasing-live-prototypes)
  - [Web hosting](https://github.com/DTS-STN/Alpha-Site/wiki/Listing-Prototypes-on-Service-Canada-Labs#web-hosting)
  - [Application architecture](https://github.com/DTS-STN/Alpha-Site/wiki/Listing-Prototypes-on-Service-Canada-Labs#application-architecture)
  - [Domain names](https://github.com/DTS-STN/Alpha-Site/wiki/Listing-Prototypes-on-Service-Canada-Labs#domain-names)
  - [Preventing search engine indexing](https://github.com/DTS-STN/Alpha-Site/wiki/Listing-Prototypes-on-Service-Canada-Labs#preventing-search-engine-indexing)
  - [Cookies](https://github.com/DTS-STN/Alpha-Site/wiki/Listing-Prototypes-on-Service-Canada-Labs#cookies)
- [General workflow](https://github.com/DTS-STN/Alpha-Site/wiki/Listing-Prototypes-on-Service-Canada-Labs#general-workflow)
  - [Development release practices](https://github.com/DTS-STN/Alpha-Site/wiki/Listing-Prototypes-on-Service-Canada-Labs#development-release-practices)
  - [Automated tests](https://github.com/DTS-STN/Alpha-Site/wiki/Listing-Prototypes-on-Service-Canada-Labs#automated-tests)
  - [Code reviews](https://github.com/DTS-STN/Alpha-Site/wiki/Listing-Prototypes-on-Service-Canada-Labs#code-reviews)
  - [Accessibility scans](https://github.com/DTS-STN/Alpha-Site/wiki/Listing-Prototypes-on-Service-Canada-Labs#accessibility-scans)
  - [Bilingualism](https://github.com/DTS-STN/Alpha-Site/wiki/Listing-Prototypes-on-Service-Canada-Labs#bilingualism)

## How it will appear to Canadians

As a user browsing Service Canada Labs, I will be able to see all of the currently-existing prototypes [on the “projects” page](https://alpha.service.canada.ca/projects). A given project may link directly to a functional coded prototype or link to a “project description” page (similar to a blog post). Project description pages outline the goal of the project and may also link to its functional coded prototype.

Functional prototypes are preferred, as interacting with a functioning prototype gives users a more realistic experience of a future service. It is much easier to conveys aspects such as: 
- which interactions will be possible
- what the future interfaces will look like
- how the site adapts on larger or smaller screens

### What about click-through wireframes (using Invision/Figma)?

Building a functional coded prototype conveys the intended experience much better than a static page with screenshots, but it takes significantly more effort to build. Why not allow a third option: click-through wireframes, such as can be created with Figma or Invision?

Click-through wireframes are a good way to demo an experience, but due to their overwhelming reliance on visual information, they can’t be made accessible. 

For one-on-one testing, we will be able to pre-screen users ahead of time, to make sure they are comfortable using a set of Figma wireframes. However, any prototypes we list on SC Labs will be available for the general public to browse through — meaning we don’t have the same control over the audience that we would targeted testing scenarios.

Given that we are obligated to provide the same level of service to everyone who visits, we can’t link to click-through wireframes from SC Labs.

## Prototype guardrails

Coded prototypes are the most realistic experience we can provide, but they aren’t functional. As such, they don’t go through ESDC’s required Security Assessment and Authorization process, which is required to publish a functioning end-to-end service. Therefore, prototypes must adhere to certain functional limitations as well as clearly communicate to Canadians that they are not functional services.

Prototypes developed by DECD and listed on Service Canada Labs will follow the following guardrails to ensure that they remain low-risk to the security of ESDC and the Government of Canada: 

- No user accounts
- No persistent user data
- No access to ESDC production systems or production data
- All information is unclassified
- A banner notifying users that prototypes are not functional and do not provide a real service.
- Prototypes should include a method of delivering feedback to a protected location provided by SC Labs. 

### Feedback mechanisms

We would like to provide a consistent feedback experience across all prototypes, using a feedback widget in the site header (described in the [Feedback from prototypes Design Document](https://github.com/DTS-STN/Alpha-Site/wiki/Design-Doc-009-%E2%80%94-Feedback-from-prototypes)).

Product teams will be asked to create a local version of a collapsible feedback widget with an open text area that users can “submit”, which submits a POST request to an API hosted by SC Labs. 

- An unsuccessful form submission will return an error message, to be handled by local validation. 
- A successful form submission will return some kind of “thank you” confirmation message, either on a separate page or as an on-page update, and an email will be sent to “experience@servicecanada.gc.ca” via Notify.

Prototypes teams will not see submitted user feedback directly, but can ask the SC Labs administrator for feedback relating to their prototype.

## Releasing “live” prototypes 

Prototypes are not functional but they _are_ public and user-facing. Existing ESDC compliance activities around releasing public user-facing online services assumes that they are functional, end-to-end services, often using protected data. Our prototypes are of a vastly lower risk given the aforementioned guardrails. However, ESDC doesn’t have a notion of rapidly releasing user-facing public prototypes, so we will make do within that context. The guidance that follows is based on meeting existing ESDC assumptions rather than trying to overhaul them.

### Web hosting

For our first batch of released prototypes, we are going to standardize on our Protected-B, medium integrity, medium availability (PBMM) Azure subscription. (Note that while the environment is rated for Protected-B services, the prototypes themselves are unclassified.)

For end users, the specific web hosting we use is not relevant — however, as a live, citizen-facing release, the traditional expected hosting environment is an ESDC-controlled cloud subscription rated for production releases. This disqualifies PaaS platforms like Heroku, Netlify, or Github Pages, as well as our Azure dev subscriptions. This is an assumption we should challenge, but in the future.

### Application architecture 

It is recommended to contact the Digital Technology Solutions Site Reliability Engineering Team to discuss the goals and requirements of your prototype. The SRE team will work with you to ensure your prototype's deployment architecture is sound and will conform to the aforementioned guardrails. There are currently two BDM approved architectures for deploying to the prototype environment as identified below. If you would like to use a different architecture then you will need to be prepared to work with the BDM architecture and IT security assessors to obtain approval to deploy your prototypes on SC Labs.

#### Azure AppService ####

The SRE team has created templates written in Terraform that will give developer teams full infrastructure control. Developer teams choosing this model must understand that they will be responsible for end-to-end deployment of their application and infrastructure with this model. Any deviations from the templates will be required to be re-assessed by BDM Architecture and IT Security, and may be subject to other delays. Developer teams will be responsible for firewalls, SSL certificates, and ingress security.

#### Azure Kubernetes Service (AKS) ####

The SRE team provides fully secure and assessed development and prototype environments using Azure Kubernetes Service. Using this architecture will offload virtually all infrastructure requirements and guardrails to the SRE team, allowing developers to concentrate on application delivery. Additionally, hosting under the AKS infrastructures automatically provides your application with SSL connectivity, backups, full stack monitoring, and dashboard utilities. This is the fastest way to host your application and is suitable for anything from static websites to complex application architectures requiring databases and APIs. 

While the SRE team is actively researching new deployment architectures, at the moment other cloud deployment strategies that are not yet assessed or approved by BDM architecture will result in significant delays, the costs of which are not worth paying for our small prototypes. 

In order to run in our Azure hosting environment, all prototypes must be containerized: that is, applications must be possible to run as one or more Docker containers. For most applications, this is worth doing anyway, as containerized applications are portable across environments, so it means applications are more resilient.

This branch testing strategy diagram gives an illustration of how our cloud environment is set up to handle prototypes running in Kubernetes.  

![DTS Dev Workflow](https://user-images.githubusercontent.com/2454380/128883303-6d248006-560e-4f9d-8a5a-aa8755893ead.png)

### Domain names

Applications will be linked to under a subdomain of `alpha.service.canada.ca`. Each Product Owner will need to provide a bilingual subdomain path (eg, `pv-lj.alpha.service.canada.ca`).

Similar to site hosting, the domain name is often not important for end users trying out prototypes. In fact, it may arguably be an advantage not to use a `canada.ca` subdomain, as it signals to users that this is not a functioning service. However, current ESDC release assumptions require a `canada.ca` subdomain be used, and since we are in a production cloud environment anyway, we may as well. We are able to create subdomains under the `alpha.service.canada.ca` URL, so URLs should follow the pattern `app-name.alpha.service.canada.ca`.

### Preventing search engine indexing

Service Canada Labs is indexed, but we don’t want the prototypes themselves to be indexed by search engines, otherwise people discover them on Google and start using them without noticing they are prototypes. To quote [@neilmispelaar](https://github.com/neilmispelaar):

> It could confuse users coming from Search Engines and landing directly on the prototypes - they wouldn’t have the context of the product description pages to help them in their experience - worse still, they might think it's an actual official Canada.ca page (banner blindness is real)

To prevent indexing, prototypes should return a (`User-agent: *; Disallow: /`) response from the `/robots.txt` path (you can see [an example "disallow all" response on the SC Labs development site](https://alphasite.dts-stn.com/robots.txt)), or use one of the other strategies described on [this garish but accurate blog post about preventing search engine indexing](https://www.ilfusion.com/how-to-prevent-google-from-indexing-certain-web-pages).

### Cookies

If your prototype uses cookies, like those generated by Adobe Analytics, consult with Site Reliability Engineering to ensure that firewall rules are appropriately generated to accomadate those.

## General workflow

The general workflow for each prototype should broadly align to the process defined by the SC Labs site itself.

Teams are expected to have a backlog of features, an indication of what is currently being worked on, a code review process, an automated pipeline to build a container, and a manual process before the production application is merged. This is described in more detail below:

### Development Release Practices  

Feature development follows [a trunk-based development workflow](https://cloud.google.com/architecture/devops/devops-tech-trunk-based-development). The main branch has the most up-to-date code and is always production-ready. When starting a new feature (or a bugfix, etc.), a new branch is created from the tip of the main branch. Once the work is complete, the feature is merged back into main via a Pull Request (PR). PRs must pass a series of automated tests (unit tests, linting, etc), as well as a manual review by another developer. After the automated tests pass and the PR is approved, the code is merged into main and the feature branch is deleted. The main branch is protected from direct pushes or force pushes — pull requests are mandatory. 

### Automated tests 
Prototypes tend to be more volatile and are more risk tolerant than live services. Therefore, we are interested in tests that are easy to set up and configure.

At a minimum, automated tests should include:

- Code linting
- Unit tests
- Snyk (SaaS): checks for vulnerable dependencies
- LGTM (SaaS): checks for code smells and insecure coding practices 

Additionally, [GitHub automatically scans public repositories for known secrets](https://docs.github.com/en/code-security/secret-security/about-secret-scanning#about-secret-scanning-for-public-repositories) accidentally committed. 

### Code reviews 
All developers are expected to be able to review each other's code, outside of a handful of specialized skillsets (e.g., terraform configuration). Code reviews are mandatory on teams with 2 or more developers.

### Accessibility scans
At least one accessibility audit is required for any live release at ESDC. All prototype teams must submit a request for an accessibility scan, and prioritize results from accessibility audits when they are received. A prototype can only be listed on SC Labs after at least one audit has been performed and resulting issues have been addressed.

### Bilingualism
All prototypes must be fully bilingual to be listed on Service Canada Labs. This includes alt text, meta tags, and any screen reader-specific text. 
