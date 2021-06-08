# 006 GitHub and Azure DevOps

status of design doc:

![draft status](https://img.shields.io/badge/Status-Draft-red)

<!-- ![review status](https://img.shields.io/badge/Status-Being%20Reviewed-yellow)-->
<!-- ![finalized status](https://img.shields.io/badge/Status-Finalized-green) -->
<!-- ![archived](https://img.shields.io/badge/Status-Archived-lightgrey) -->

Authors: Kyle Meelker

Reviewers: TBD

## Overview

ESDC has indicated that projects should be using [Azure DevOps (ADO)](https://azure.microsoft.com/en-us/services/devops/?nav=min) to house code repositories, define CI/CD pipelines, and track status using their boards. The Alpha Site was started before getting these directions so we have to make a choice about porting everything over, or making some compromises. This document will outline the decisions we made and possible impacts.

## Context

The Alpha Site is being developed by DPS which has a mandate to work in the open. To this end, all code that doesn't need to be protected is hosted in public repositories on GitHub. We like using GitHub because it also provides many integrations that allow the developers to maintain the code and keep it secure.

ESDC has since made the recommendation to use ADO for everything (repository, boards, CI/CD), but we have already set up a lot of this infrastruture. Considering the tools that we are using, we decided keep our code in GitHub, to use GitHub Actions to run our testing suites and linting jobs, use Trello for our board (although Jira is the BDM recommendation), and to use Azure Pipelines to deploy the site.

## Goals and Non-Goals

### Goals

- Provide a summary of the CI/CD pipeline and deployment process
- Provide reasoning as to why we've made these decisions

### Non-Goals

- The decisions in this document should not be taken as default choices when starting a new project, but can be considered pending other options

## Milestones

[TODO]

What are the high level checkpoints and when do we want to achieve them

`Start Date: [ some date ]`

```
Milestone 1 - [ goal ] [date]
Milestone 2 - [ goal ] [date]
.
.
.
```

`End Date: [ some date ]`

## Existing Solution

The existing solution and the proposed solution are essentially the same until we get to deploying the site. The existing solution uses TeamCity to deploy to an Azure Web App in the BDM subscription, while the proposed solution will use ADO instead of TeamCity. The details of the procedure are outlined in the Proposed Solution section.

## Proposed Solution

### Summary

At a high level, GitHub is going to look after most of the integration pipeline while ADO will take care of depoying the site. The idea is to keep our testing workflow close to the code so that there is clear and immediate feedback when a pull request is created.

![high level github actions workflow](./images/design-doc-006/high-level-github-pipeline.png)

If the tesing workflow is successful and the pull request is approved and merged the build workflow will kick off. This workflow takes place in ADO, which is closer where the site is deployed and is aligned with what ESDC is asking for.

![ado build workflow](./images/design-doc-006/build-workflow.png)

### GitHub Actions and GitHub Pages

One benefit of using GitHub Actions is that we can include the workflow in the repository. It is defined in a file and this makes it clear what the workflow is intended to do, there isn't going to be some magic happening somewhere else. There are 3 main jobs that we want to check in GitHub Actions:

- Unit testing
- End-to-end testing
- Linting

We are using [Jest](https://jestjs.io/) for unit testing. It provides a quick and easy way to get the code tested, and provides the option for code coverage. With Jest, we are also generating a coverage report and deploying it GitHub Pages so anyone can easily check if there are enough tests.

Cypress is a great end-to-end testing tool and we want to verify that the site is performing as the designers expect.

Finally, we want to run linting on our code base to help remove code smells, or just so that the code is formatted consistently.

### Snyk and LGTM

We are using [Snyk](https://snyk.io/) and [LGTM](https://lgtm.com/) which are outside our repository, but provide a meaningful impact on our code quality and security. Snyk will verify that the packages we use in the project are not vulnerably by checking our package versions against their database of vulnerable packages. LGTM is similar to the linting we perform in GitHub Actions, but there are some differences and the checks it performs are sightly different, meaning that while there is some overlap, more issues are caught in the end.

These are a couple of tools that we would like to use, but don't have integration with ADO, helping us decide to keep our code in GitHub rather than move it over to ADO.

### Aure DevOps

As stated earlier, ADO has many features, but the one we are going to be actively using is Azure Pipelines.

The pipeline will follow these steps:

1. Build the Docker container and tag it with the latest version
2. Log into Azure
3. Push the container into an Azure Container Registry
4. Update the Azure WebApp instance to pull the new version

The dev and staging environments should have automatic deployments while production will have to be triggered manually. This will give stakeholders an opportunity to review the changes before they go live.

There will need to be some coordination with the two separate repositories since the frontend will not pick up changes made in the CMS. Fortunately, we can use webhooks in Strapi to notify the frontend that there are changes, which can trigger the build again.

## Testability, Monitoring and Alerting

The purpose of keeping our testing workflow in GitHub is to make sure that the code we commit will not break anything. Whenever a pull request is created, the workflow will inform the developers if anything is broken or if anything was missed.

Azure has built in monitoring and alerting features. Additional tools will be assessed if they are deemed necessary.

## Additional Impacts

- Devs will need permissions to view the project in ADO

## Open Questions

- Should at least some of the Devs have access to view logs from the Azure WebApp? As it is now, only SRE members have access to the BDM Azure subscription and we will be reliant on them if anything happens there.
