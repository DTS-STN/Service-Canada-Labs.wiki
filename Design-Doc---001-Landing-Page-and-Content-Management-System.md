# 001 Landing Page and Content Management System

status of design doc:
<!-- ![draft status](https://img.shields.io/badge/Status-Draft-red) !-->
![review status](https://img.shields.io/badge/Status-Being%20Reviewed-yellow)
<!-- ![finalized status](https://img.shields.io/badge/Status-Finalized-green) -->
<!-- ![archived](https://img.shields.io/badge/Status-Archived-lightgrey) -->

Authors: Omar Nasr

Reviewers: Jordan Wills, Ephraim Assi, Kevin Nghiem, Paul Craig, Xiaopu Fung

## Overview

The Alpha Site will display different types of content such as current experiments, information on what the alpha site is, blog posts, information pages and much more. The content is not just simple text it is also different types of media such as videos, images, pdf files and a plethora of other media types. While hosting this content can be done simply by using markdown files within the Next JS project, we have the additional challenge of multiple users of different roles needing to edit and create content. While it is definitely possible to achieve this using git and markdown within the Next JS project as stated, this does not provide a simple user experience ( for non-technical users ) and relies on us having to approve and pull in content constantly. 

Thus, this brings up the need of implementing a Content Management System (CMS) which will provide a easy to use UI for creating and editing content, central storage of media and an API from which to pull content in client applications ( at the time of writing currently only the Next JS front end application ). 

The team has decided on the use of [Strapi](https://strapi.io/) which is a headless CMS built in Node JS that provides a simple, flexible, and fully customizable UI, content type builder and RESTful API to pull content and media from in our client application. This document outlines the implementation and deployment of Strapi in this product and the use of its API in our Next JS application.


## Context

Here is the user story we are trying to implement:

> As a user, as media, or as another public servant or civic technologist, I want to know right away when I arrive at the Alpha Site what it is, how I can use it, and why it adds value for me so that I trust I'm in the right place, and so I feel welcome to explore the site and the prototypes, and so that I'm interested in joining the user research pool. 

Outlined in the user story there are several content types:

1. Information sections: These can be on the usage of the site, what it consists of, who we are ect ect 
2. Prototypes: The current active alphas that a user should be able to click on to learn more information on.

These content types are not going to just consist of plain text. A user should feel welcome and enticed to explore the site and the various prototypes and thus there will be several different types of media including videos and images that need to be embedded as well to create a rich experience. 

While this could definitely be achieved via categorized markdown, use of the public folder for media and static site generation in Next JS. It is not a friendly user experience for content creators which as the product grows will involve a plethora of users who may not have technical backgrounds. Furthermore, even if all users had the capability to use git, a process would need to be designed for review and deployment of content which is prone to errors. Hard-coding is also not an option as the development team cannot feasibly field a large volume of change requests for content nor should they. The users writing content should own that content meaning they should be able to edit, create and review their content on their own.

The solution to this is to use a Content Management System (CMS). If you are unfamiliar as to what a CMS is, a simple google search should satisfy your understanding. Essentially however, it is a system that stores and serves content and usually includes useful modules such permissions that give various users with different roles capabilities related to the management and creation of content. 

Our chosen CMS is Strapi CMS. Strapi CMS is a headless meaning it does not come with an included front end to display content. It consists of two components.

1. Admin UI: An authenticated UI which allows for the creation, editing and management of content, content types, and media 
2. API: RESTfull API that allows the retrieval and management of content and media through any client applications that can interact with the API

While there is a plethora of CMS solutions out there that perform much of the same function as Strapi, we found Strapi to be the most flexible solution. You can find a full comparison of Strapi and various other CMS solutions [here](https://confluence.dts-stn.com/pages/viewpage.action?spaceKey=MTS&title=CMS+Bake-off+Findings) note you'll need access to confluence to see this document. 

The strength of strapi is outlined by its concept of content types 

![various different elements on the home page that can be represented in strapi](./images/design-doc-001/content-types.png)

This is taken from the Alpha Site mockups which can be found [here](https://wireframepro.mockflow.com/view/Mda3da2799d9ded7c548afa949aa158261615481991363#/page/D948034d03ff2cd1ee3c09b7e0c5cc74f)

As we can see there is varying elements on the page. Strapi allows us to represent these elements in the form of content types. The admin UI provides an editor in which we are able select from a wide variety of different fields to create the content type including rich text, image fields, JSON ect ect. A full list of strapi fields can be found [here](https://strapi.io/documentation/user-docs/latest/content-manager/writing-content.html#filling-up-fields). Once the content type is created, strapi automatically creates and editor for the specific content type a user can fill the fields in and an API endpoint is automatically created to retrieve and manage content type enteries. This is perfect for our usecase and means that all content on the page can be fully dynamic.

Since we are free to create whatever fields in our content types. Relating French and English content to comply with the official languages act also becomes simple. There are several approuches which will be discussed in the Proposed Solution section.

Strapi also supports relational fields allowing us to link various content pieces together. This is vital for content designers to be able to develop a content architecture that provides the best user experience.


## Goals and Non-Goals 

### Goals 

* Provide a simple to use UI for content creators to manage content and upload associated media
* Provide a simple to consume RESTful API so that client applications can consume and manage content ( Next JS front end application )
* Provide a central location to upload and manage media including PDFs, images of various formats, and videos.

### Non-Goals 

* Content Design.... that is left to the product owner to decide and tell us how to implement
* Any sort of interactive functionality that does not have to do with serving and managing content ( signing up for prototypes, creating a user profile ect ect )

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

This section is not applicable as there is no existing solution

## Proposed Solution 

### Summary 

In summary the proposed solution is to deploy strapi to Azure App service in the BDM subscription creating a development and production environment. We will be using a managed PostgreSQL database as well as Azure Blob Storage for uploaded media. For the SMTP service we will configure a [GC Notify account](https://notification.canada.ca/).

![cms architecture](./images/design-doc-001/cms-architecture.png)

### Content Type Creation

To create our content types strapi provides a content type editor in the admin UI. By default this is disabled in production. The reason for this being is that creating content types does two things

1. Alters the database schema either creating or modifying tables with new fields according to what you have defined
2. Creates files to configure the API on the new routes for the content types. This requires the application to restart as the configuration needs to be loaded into memory.

![files created for content type](./images/design-doc-001/files-created-for-content-type.png)

This would be fine with a single instance of the API however, as we plan to scale whereby we have multiple load balanced instances....It will not be possible to change content types on the fly in production.

Furthermore as we will be deploying strapi from source ( repo hosted in GitHub ) it will cause a drift between local development and deployed environments.

The strategy hence is to use the Admin UI locally to create content types and then commit and deploy the resulting created files to the environments. When strapi starts up it compares the configurations and the schema in the Postgres DB, any migrations of the schema against the generated configurations will then be performed automatically. It is however important to note that some migrations may have to be done manually depending on the changes (i.e. adding a new field that is required). Thus for every PR with content type changes we will need to evaluate migration to ensure nothing breaks.

We're keeping content types simple. Anything to do with styling or position will be done in the client side.

### English French 

While we can create relational fields to link english and french content, the more simple approuch is just to have a duality of english and french fields and thus this approuch will be taken.

The approach we're taking is to have English and French fields within the same content type. This will not allow simultaneous editing by two editors.

### Admin UI

The Admin UI is a react application that can be modified and should be deployed seperately from the API.

### Storage of Media

Strapi comes with a built in media library tool to manage media. By default, strapi stores any uploaded files to the filesystem and retrieves it from there when requested. 

Again this would we fine if we plan on having one instance however, we want a scalable solution. Thus, we can modify strapi to use external storage for media, thus making the API instance ephemeral ( stateless ), making it trivial to spin up new instances and scale.

We are required to use the BDM azure subscription and thus the proposed solution is to use an Azure Blob Storage service ( similar to an S3 bucket on AWS ) to store and server media. 

In strapi we can configure this by using [upload providors](https://strapi.io/documentation/developer-docs/latest/development/plugins/upload.html#using-a-provider). While there is not an official Azure Blob Storage providor there is a community created package that can be used [strapi-provider-upload-azure-storage](https://www.npmjs.com/package/strapi-provider-upload-azure-storage). Alternatively it is trivial to create our own by following the strapi and azure documentation.


### Roles and Publish Flow

Strapi provides fine grained RBAC controls and a built in publishing flow that involves draft --> published. We can configure roles to have permissions to specifically be able to create drafts or be able to review and publish those drafts.

Specific fine grain controls are not needed. Previewing drafts will be down the road

We can either configure each individual strapi instance with the respective permissions. Or we can use the [boostrap function](https://strapi.io/documentation/developer-docs/latest/setup-deployment-guides/configurations.html#functions) as can be seen in [this stack overflow post](https://stackoverflow.com/questions/57106760/bootstraping-new-strapi-role-permissions) to automatically create roles for every instance on start up. This is the ideal case as it ensures all the permissions, locally or in any environment are the same.


## Testability, Monitoring and Alerting 

Since we are using managed services, these come in with built it monitoring and alerting that at maximum just need to be altered slightly to our needs. For testing we will have a dev environment where we can test flows. In the future we can look at automated tests however for the current use case this is unnessecary 

## Additional Impacts

* SRE will need to provide us with two additional app service environments as well as two seperate managed Postgres databases and Azure Blob Storage accounts in the BDM subscription for strapi
* Work needs to be done with content designers to get content types 


## Open Questions 

* What permissions and roles do we currently need?

We do not need any specific permissions... This will be needed after the june/july release

* What content types do we need to create and what fields should they have ?

Work with steph to define as best as possible

* How important is it that the Admin UI is fully bilingual

It is not a high priority

* BDM app service environments

Working with SRE to define