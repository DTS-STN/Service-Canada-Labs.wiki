# 001 Landing Page and Content Management System

status of design doc:
![draft status](https://img.shields.io/badge/Status-Draft-red)
<!-- ![review status](https://img.shields.io/badge/Status-Being%20Reviewed-yellow) -->
<!-- ![finalized status](https://img.shields.io/badge/Status-Finalized-green) -->
<!-- ![archived](https://img.shields.io/badge/Status-Archived-lightgrey) -->

Authors: Omar Nasr

Reviewers: TBD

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

[TODO]

![cms architecture](./images/design-doc-001/cms-architecture.png)

Technical Architecture section... describe in technical details the new solution and how it will solve the outline problems. Be detailed here... diagrams are always an asset. A developer should be able to read this section and understand what they need to do while you not being there

## Testability, Monitoring and Alerting 

How will this solution be tested, once in production how will things be supported and how alerts will be sent out when things go wrong

## Additional Impacts
 
examples:
* Will this require an increase resources ( Devs, DevOps ect )
* Any security implications ? 
* Does this need to be communicated in any way to effected stakeholders ? 


## Open Questions 

Any open questions that can't be currently addressed