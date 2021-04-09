# Report a Problem

status of design doc:

![draft status](https://img.shields.io/badge/Status-Draft-red)
<!--![review status](https://img.shields.io/badge/Status-Being%20Reviewed-yellow)
![finalized status](https://img.shields.io/badge/Status-Finalized-green)
![archived](https://img.shields.io/badge/Status-Archived-lightgrey) -->

Authors: Omar Nasr

Reviewers: TBD

## Overview  

The canada ca design system specifies that there must be a report a problem mechanism on each and every page. This is used to report issues such as bugs or typos on a page. This design doc will outline how we plan to implement this feature in our application.

## Context

Along with our user story 

> As a user I want to be able to tell the people in charge of this site if I experience a usability issue, an accessibility issue, a typo, or a bug so that it can be fixed quickly and I can help be part of improving this product. 

There is a requirement according to the canada ca design system as mentioned that [all pages must include a report a problem mechanism](https://design.canada.ca/common-design-patterns/report-problem.html). Specifically this should be a button that when clicked will show a form where a user can specify the problem and then submit the form to send the feedback

![report a problem button](./images/design-doc-002/report-a-problem-button.png)

This allows us to collect valuable user feedback on things such as bugs, typos and other technical feedback.


## Goals and Non-Goals 

### Goals 

* Provide a mechanism for users to report problems in different categories 
* Have a central location to collect technical feedback

### Non-Goals 

* A generic feedback service, this is only meant for technical feedback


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

We do not have an existing solution currently.

## Proposed Solution 

The canada ca design system specifies that this must be included on every page however it does not specifically mention exactly how feedback is collected

>Sending the form: Make sure to replace the "#" placeholder in the form action line with whatever your institution uses to collect the data from the form. Consider sending the form to a generic email inbox if you don't have a server set up to handle this type of form.

We have two main options

1) Build an API and UI applications to collect submissions from form and display feedback to admin users ( aka developers, product owner ect )

2) Use a generic inbox and send an email using the [GC Notify Service](https://notification.canada.ca/) with the form fields on form submission

Option 1 would require a lot of effort since we would first need to build an API, secure it with some sort of authentication system and also a UI application to display and provides a means to search the information. This offers little return when compared to option 2

Option 2 is ideal as it requires much less effort and by virtue of using a generic inbox information is secured via access to the inbox and is searchable via outlook. In fact option two is how [ESDC](https://www.canada.ca/en/employment-social-development.html) currently implements its report a problem feature on its pages

![report a problem architecture](./images/design-doc-002/report-a-problem-architecture.png)




## Testability, Monitoring and Alerting 

How will this solution be tested, once in production how will things be supported and how alerts will be sent out when things go wrong

## Additional Impacts
 
examples:
* Will this require an increase resources ( Devs, DevOps ect )
* Any security implications ? 
* Does this need to be communicated in any way to effected stakeholders ? 


## Open Questions 

Any open questions that can't be currently addressed


 