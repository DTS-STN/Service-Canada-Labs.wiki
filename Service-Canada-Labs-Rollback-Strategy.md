# Service Canada Labs Rollback Strategy

Authors: Jordan Willis

## Introduction

On the Service Canada Labs team, we follow a philosophy that all code being merged to main should be closely reviewed and quality assured with the thought in mind that it be "releasable", that is, the code is considered production-ready. Service Canada Labs has a robust workflow for unit testing, a11y testing, integration testing, and code review that occurs before any code is merged into the main branch.

Of course, even with robust automated testing, devs testing on their systems and code review, bugs related to implementation at the application level can arise in production.

So how do we deal with this? By having a rollback strategy.

## What is a rollback strategy?

A rollback strategy is the documented methodology of how a team:

* Reverts a **build** with problems in production to an older, "working" build

## SCLabs Context

Rollbacks are generally only required when a bug/issue arises in the final production environment and consequently must be addressed quickly to prevent a loss of service or an unintended experience to users. We do not rollback builds in the development environment. You can read about that [here](https://github.com/DTS-STN/Alpha-Site/wiki/Design-Doc-006-Azure-Devops-and-GitHub#azure-devops) but the main points are:

Development:
After code is tested and reviewed and merged into main, it is automatically built and deployed to the development environment in Azure. Here, it can be reviewed once again to ensure it is working in a remote environment.

Production:
You can read about our [release process here](https://github.com/DTS-STN/Alpha-Site/wiki/Release-Process). In summary we create a new version release through Github which triggers a build in the production pipeline. This build is created from main and the commit pointed to in the release. Once the build is complete, it is deployed to the staging environment in production, where it can be reviewed once again before being manually swapped into full production deployment and become client-accessible.

## Our Rollback Strategy

These are the scenarios we consider and how we address them:

### Breaking bug/issue found on current release & last release **works**:

*Ensure that no new releases have been made in the production pipeline using the bugged release as a base.

1. Access sclabs-appservice-prod, our production AppService resource

<img width="234" alt="appserviceprod" src="https://user-images.githubusercontent.com/31868510/184420107-96f3cfa7-d810-45a6-bad0-5be100ae61db.PNG">

2. Select "Swap" from the overview toolbar

<img width="365" alt="appserviceswap" src="https://user-images.githubusercontent.com/31868510/184420122-fd200189-abcb-4282-b173-a0b5b535bbce.PNG">

3. See "Source" (production-staging) and "Target" (production). If no new releases have been made since detection of the bug(s) requiring rollback, "Source" will contain the immediately previous release that was deployed in production.

<img width="444" alt="swapsourcetarget" src="https://user-images.githubusercontent.com/31868510/184420158-d5a97e08-3ddd-4b1e-8b7c-42c1a145dd3d.PNG">

4. Select "Swap". This will take the release currently in production, the "Target", and literally swap it with the previous release held in "Source".

<img width="433" alt="swapbutton" src="https://user-images.githubusercontent.com/31868510/184420180-f9353283-89a4-47c1-b71a-bfdc51e7f751.PNG">

5. Swapping will take up to 5 minutes (usually much less) and once complete will immediately serve the previous release to users and clients.

6. Assuming the previous release was a working release, developers can then take the time to fix the issues found in the latest release codebase and deploy a new version or -fix version. Once this fixed version is put through the production pipeline, it will replace the bugged release now residing in the "Source" and can be swapped into full production when ready.

### Breaking bug/issue found on current release & last release **does not work**:

1. Developers go to the production pipeline `DTS-STN.PROD-Alpha-Site` in AzureDevOps and find a working build/release of the application under "Runs"

<img width="741" alt="prevbuilds" src="https://user-images.githubusercontent.com/31868510/184422562-84064514-8111-4ba3-acfe-5b22ba8897e4.PNG">

2. Developers run that build and it is built and sent to the production-staging slot ("Source") in production.

<img width="718" alt="runnew" src="https://user-images.githubusercontent.com/31868510/184422962-1a279461-dd2b-45d9-9b20-e8ce92543ea4.PNG">.

<img width="377" alt="runpipeline" src="https://user-images.githubusercontent.com/31868510/184422982-b13b0d73-12fa-4245-ac6f-2bb57861e334.PNG">

3. Once available in the production-staging slot, follow the process above to swap the old, working build into full production.

4. Developers fix the bugs/issues found on the most recent release and then create a new release in Github to be sent to production.