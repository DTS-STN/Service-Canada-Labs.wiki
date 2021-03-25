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

A description of the problem trying to be solved. This is a good place to include the related user story and explain why this solution is necessary

## Goals and Non-Goals 

### Goals 

* describe the desired user impacts of the solution and what you want it to achieve from different user perspectives
* describe how you will measure success

### Non-Goals 

* describe what this solution is not trying to achieve and what will not be fixed or implemented by this solution 


## Milestones 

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

If there is an existing solution what is it, why does it need to be changed ( maybe illustrate problems through a diagram ) ... link to the old design doc if necessary 

## Proposed Solution 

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