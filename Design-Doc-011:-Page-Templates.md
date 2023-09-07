# Page Templates

status of design doc:
![draft status](https://img.shields.io/badge/Status-Draft-red)

Authors: Jordan Willis

Reviewers: [Name of who reviewed this Design Doc and when]

## Overview  

One of the goals of our application is to make it as easy and seamless as possible for client product teams to be onboarded and put their content on SCLabs (project pages and associated articles). This document proposes a way to enable easier, more seamless and less process-heavy onboarding of new client content, and modifying already existing client content.


## Context

In terms of clients working with content on SCLabs we have two scenarios:

### Scenario 1: Client wants to add a new project/product to SCLabs through the addition of a project page and associated article(s)

Current state of the process for both project pages and article pages is as follows:

1. Content is finalized in AEM

2. Developers are notified

3. Developer creates a graphql query that fetches that data

4. Developer creates a new page file that will render that data based on figma design provided by designers

5. Developer take the response of the graphql query and maps it into the correct html elements (images, paragraphs, buttons etc.)

6. Developer puts up a pull request for code review by other developers

7. Once approved, the code is merged into main and is automatically deployed to the remote dev environment

8. In the remote dev environment, designers, product owners and other stakeholders review it for visual quality and expected behaviour

9. Once approved, the new page is ready for production and a new release is made and the code is released to production

### Scenario 2: Client already has a project/product page and/or article page(s) on SCLabs and would like to modify or add content

In this scenario, there is some variation in the process that is dependent on the scope of the change being made. This creates two "sub-scenarios".

**Scenario 2a:** Client wants to:

a) Change an image

b) Modify paragraph and heading content that already exists (i.e. they want to change the wording or structure of a sentence or specific word)

c) Modify the text content of a button or other element

d) Modify metadata

There are other changes where this applies but fundamentally, this scenario covers all situations in which we are taking text content that already exists and replacing it with something else.

In scenario 2a, the process is currently as follows:

1. Modification is made to the existing content and finalized

2. If the page is using [Incremental Static Regeneration (ISR)](https://nextjs.org/docs/pages/building-your-application/data-fetching/incremental-static-regeneration), the changes are applied automatically in production and the process is complete (the appropriateness of this straight-to-production approach for content is still an open question)

3. If the page does not have ISR configured, the developers are notified of the new change

4. Developers run a new build of the current version of the site (no new code) and during build-time the modified content is fetched and built into the page

5. Changes are released to production

**Scenario 2b:** Client wants to:

a) Add a new paragraph to the main content section

b) Add a new element to the page that was not previously there (buttons, images, headings etc.)

In this scenario the process is as follows:

1. New content is finalized

2. Developers are notified

3. Developers work off the figma design and create the new elements in code for the respective page, modifying the graphql query as required to support the new content of those elements

4. Developers submit the new code that includes the new elements in a PR for review by other developers

5. Once approved, the code is merged into main and is automatically deployed to the remote dev environment

6. In the remote dev environment, designers, product owners and other stakeholders review it for visual quality and expected behaviour

7. Once approved, the new page is ready for production and a new release is made and the code is released to production

So what is the problem we are solving and what is our goal?

We want to make it as quick and seamless as possible to not only onboard new client projects to the site, but to make it as easy as possible for client project teams to manage and release their own content on the site. To accomplish this goal we need to remove as much of the development process as possible. The way we can do this is with templates and leveraging NextJS [dynamic routes](https://nextjs.org/docs/pages/building-your-application/routing/dynamic-routes).


## Goals and Non-Goals 

### Goals 

* Client projects can be onboarded on to SCLabs as simply as entering content into AEM
* Clients can own and manage their own content without having to go through an integrated process that involves design and development

### Non-Goals 

* This solution does not describe what the best release process for new content is, that is, whether it should be fully automated (ISR in production) or whether it should be gated and developers involved at some minimal level (running a new build)
* This solution does not address that there is currently no AEM staging/development environment to test out new content releases


## Milestones 

```
Milestone 1 - First iteration of templates have been designed
Milestone 2 - Article pages can be dynamically rendered and pathed based entirely on received data
Milestone 3 - Project pages can be dynamically rendered and pathed based entirely on received data
```


## Existing Solution 

See the Context section above

## Proposed Solution 

The proposed solution to this is to use templates. What are templates? Templates are prescribed designs for our page's visual look and their content which give us a way to predict the page data and consequentially the page structure at build-time and thus enable us to programatically render the pages based on that data received. So how will this change our processes and empower client projects to manage their own content? We can take a look at the effect it will have on the scenarios described in the Context section.

*Note that the actual production release process for new or modified content in the context of this solution is still to be discussed

Scenario 1 becomes as such:

1. Content is finalized in AEM

2. For the new page to be generated without running a new build, the dynamic page file must include `fallback: 'blocking'` in `getStaticPaths`. You can read about that [here](https://nextjs.org/docs/pages/api-reference/functions/get-static-paths#fallback-blocking). If the page includes this then requests for paths that were not part of the original build will be rendered through Server Side Rendering for the first request and will be cached statically for future requests.

 OR

2. The new page(s) can be generated by running a new build.

Likewise in both sub-scenarios of Scenario 2, developer intervention is reduced to a minimum as in the above scenario. For changes to be applied to new pages without running a new build, we would leverage one of two features: [Incremental Static Regeneration](https://nextjs.org/docs/pages/building-your-application/data-fetching/incremental-static-regeneration) or [On-Demand Incremental Static Regeneration (Revalidation)](https://nextjs.org/docs/pages/building-your-application/data-fetching/incremental-static-regeneration#on-demand-revalidation) the first would apply new changes automatically based on a time window, and with the second, a request containing the path for the modified page must be sent to an API endpoint on our server that leverages [On-Demand Revalidation](https://nextjs.org/docs/pages/building-your-application/data-fetching/incremental-static-regeneration#on-demand-revalidation).

As long as new, additional, or modified content fits within the scope of the templates, the majority of development steps can be removed. In that circumstance, developers can focus work on iterations and additions to the templates and new components for these templates as the needs of client project teams becomes clearer. 

![image](https://github.com/DTS-STN/Service-Canada-Labs/assets/31868510/beba6c24-a2a4-4146-9a5f-1580ee991728)


## Testability, Monitoring and Alerting 

Templates can be integration tested using real and mock data. Methods used to render can be unit tested.

## Additional Impacts
 
* Discussion will be required on how production release of new, additional or modified content will occur

## Open Questions 

Any open questions that can't be currently addressed
 