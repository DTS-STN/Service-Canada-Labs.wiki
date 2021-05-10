# Screener Intake Process

status of design doc:

![draft status](https://img.shields.io/badge/Status-Draft-red)
<!--![review status](https://img.shields.io/badge/Status-Being%20Reviewed-yellow)
![finalized status](https://img.shields.io/badge/Status-Finalized-green)
![archived](https://img.shields.io/badge/Status-Archived-lightgrey) -->

Authors: Omar Nasr

Reviewers: [Name of who reviewed this Design Doc and when]

## Overview  

Our product requires a mechanism for users to register as testers for the various alphas listed on the site. The goal is to provide user experience researchers with a readily available pool of users that can be filtered by their answers to the various screening questions that will be asked. This design doc will outline how we plan to implement this feature in the alpha site productz

## Context

>As a user I want to fill out a form with my details so that I may register to participate in a facilitated testing session of the various alpha products listed on the alpha site

The goal of the alpha site is to provide a means for users to test and see upcomming products in their early stages or alpha stage. We also want to be able to recruit users from various backgrounds and experiences to participate in facilitated sessions with researchers. This will provide prodcut owners with useful data can be used to inform decisions on which features and improvements are needed for their early stage product in order to better serve their users. 

Researchers should have access to a rich pool of users that they can filter in order to find a representative sample for who they want to test their products according to user backgrounds. For example if the goal is to test a feature to see whether it is accessible to a visually impaired user. Obviously, you only want to recruit users with visually impairments for a facilitated testing session. 

To accomplish these goals we require a mechanism for users to voluntarily provide their information in order to register as a potentional tester for faciliated sessions. Researches will have access to be able to these submissions to be able to filter to their needs.

We plan on implementing this using a NoSQL MongoDB database as well as NextJS to build the nessecary form components and API routes to enable users to be able to fill up the form and sign up as a tester. We will be using GC Notify in order to send the user a confirmation email once they sign up. To view the data we plan on deploying a script that will run once a day to generate a csv and push to an Azure Storage Account who's access will be controlled by the corporate Active Directory and resource group Identity and Access Management (IAM) rules. The CSV will only contain the records of users who have confirmed their email by means of navigating to a unique link included in their confirmation email. 

Users can chose to delete their data by filling out a form with their email and navigating to a unique link provided in a confirmation email sent using GC Notify.

## Goals and Non-Goals 

### Goals 

* To have an form on the alpha site that users can fill in with their information to register for testing.
* To provide an updated spreadsheet of confirmed user submissions to researchers such that they can filter users that can be potentionally recruited for facilitated testing sessions. 

### Non-Goals 

* filtering out of PII
* Payments and compensation for users.
* Managing which users have been contacted to participate in testing. In otherwords any sort of CRM capabilities.

## Milestones 


`Start Date: TBD`

```
Milestone 1 - [ TBD ] TBD
```

`End Date: TBD`

## Existing Solution 

There is no existing solution 

## Proposed Solution

The proposed solution can be split into three main parts.

1) User Signup: The components nessecary to allow users to be able to sign up as testers with the alpha site
2) Delete My Data: The components nessecary to allow users to be able to delete their data at any point and time they choose
3) Researcher Data Accesss: The components nessecary to allow researchers to be able to access the csv extract from azure storage using their Active Directory credentials. 

### User Signup


### Delete My Data

### Researcher Data Access 

The propese solution is to use MS Forms as part of our O365 subscription in order to create a multilingual form with the fields that will be provided by the product owner. This form will be embedded using an iframe in the Next JS application where it is specified in the design. The form submissions will be collected to linked spreadsheets that researches will be able to download and filter based on answers to the fields that will be created.

MS Forms supports internationalization and so one form can be used for both official languages. 

## Testability, Monitoring and Alerting 

MS Forms is a SaaS product that is provided through ESDC's O365 cloud subscription.

## Additional Impacts
 
* Will require manual effort to filter and clean data from submissions
* PII may be accidently provided since there is no mechanism that can be implemented to filter this out as MS Forms is a SaaS product. 
* No spam prevention mechanism. This makes our site vulnerable to spam bots.


## Open Questions 

1) How will PII be handled ?
2) How will spam be prevented ? Are their features that are built in to MS Forms to prevent this? Currently this looks like [this is not possible](https://techcommunity.microsoft.com/t5/microsoft-forms/is-there-a-way-to-prevent-spam-responses-using-bots-in-forms-e-g/m-p/2000879)


 