# Screener Intake Process

status of design doc:

<!-- ![draft status](https://img.shields.io/badge/Status-Draft-red) -->
<!-- ![review status](https://img.shields.io/badge/Status-Being%20Reviewed-yellow) -->
![finalized status](https://img.shields.io/badge/Status-Finalized-green)
<!-- ![archived](https://img.shields.io/badge/Status-Archived-lightgrey) -->

Authors: Omar Nasr, Paul Craig

Reviewers: 

- Yael Berger [May 11, 2021]
- Paul Craig [May 13, 2021], [July 20, 2011]

## Overview  

Our product requires a mechanism for users to register as participants in user research activities and usability testing for the various prototypes available on the site. The goal is to provide user experience (UX) researchers with a readily available pool of users that can be filtered by their answers to various screening questions. This design doc will outline how we plan to implement this feature in the user engagement site product.

## Context

> As a user, I want to provide my details electronically so that I can become a research participant to help improve Service Canada products.

The goal of the user engagement site is to provide a means for users to test and see upcoming products in their early stages (eg, prototypes or alpha products). We also want to be able to recruit a diverse userbase to participate in facilitated sessions with researchers. This will provide product owners with useful data can be used to inform decisions on which features and improvements are needed for their early stage product in order to better serve their users. 

Researchers should have access to a diverse pool of users that they can filter to find relevant groups of people to test their products with. For example, if the goal is to test a feature to see whether it is accessible to a visually impaired user, then you want to be able to invite users with visual impairments for a facilitated testing session. 

To accomplish these goals we require a mechanism for users to voluntarily provide their information to register as a potential participant for facilitated sessions. Researchers will have access to be able to view these submissions to be able to filter to their needs.

We plan on implementing this using [Azure's CosmosDB](https://azure.microsoft.com/en-ca/services/cosmos-db) NoSQL database (basically an MS-branded managed MongoDB database), and build the form itself using a [Next.JS web app](https://nextjs.org/). We will be using GC Notify to send the user a confirmation email after they sign up. To view the data, we plan on deploying a script that will run once a day to generate a CSV file and push to an Azure Storage Account, access-controlled by the corporate Active Directory and resource group Identity and Access Management (IAM) rules. The CSV will contain only the records of users who have confirmed their email by clicking a unique link in their confirmation email. 

Users can delete their data by filling out a form with their email and clicking a unique link in a deletion confirmation email sent using GC Notify.

## Goals and Non-Goals 

### Goals 

* To have an intake form on the user engagement site where users can submit their information to register for testing sessions.
* To provide an updated spreadsheet of confirmed user submissions to researchers such that they can filter users that can be potentially recruited for facilitated testing sessions. 

### Non-Goals 

* Filtering out of PII
* Payments and compensation for users.
* Managing which users have been contacted to participate in testing. In other words, any sort of CRM capabilities.

## Milestones 


`Start Date: TBD`

```
Milestone 1 - [ TBD ] TBD
```

`End Date: TBD`

## Existing Solution 

There is no existing solution.

## Proposed Solution

The proposed solution can be split into three main parts.

1) User Signup: The components necessary to allow users to be able to sign up as testers with the user engagement site
2) Delete My Data: The components necessary to allow users to be able to delete their data at any point and time they choose
3) Researcher Data Access: The components necessary to allow researchers to be able to access the CSV extract from azure storage using their Active Directory credentials. 

### 1. User Signup

![user signup architecture and flow diagram](./images/design-doc-004/usersignup.png)

User signup involves the user filling out a form on the React client application (using Next.JS) in which the submission sends a POST request to our NextJS application. A unique identifier called a Collision Resistant Unique Identifier (CUID) is generated and the record is created in the CosmosDB database. Once this record is created, a unique link is generated where the CUID is included as a query argument (eg, `https://alpha.service.canada.ca/validation?cuid=cjld2cyuq0000t3rmniod1foy`), which is sent to the user in an email, in the user's language of choice. After clicking the link, they will be marked as confirmed in the database and redirected to a thank you page. If users do not validate their email within 24 hours of registration, their record is removed from the database and will have to re-submit the form.

#### Why a NoSQL Database?

While it's definitely possible to use a traditional SQL DB here, a NoSQL database does not require a schema. Thus, we can modify, add, or delete fields on any user record without having to perform database migrations, which saves us some admin overhead. Our data is not relational in any way, (i.e. not more than one normalized table) thus we will ourselves time by not strictly defining a schema or worrying about data migrations.

#### What is a CUID and why are you using it?

A CUID is 25-character unique identifier that is collision-resistant across distributed systems — basically, it means it is unique. So in this way we are absolutely sure that each of our users have a unique identifier. 

#### Can people confirm other accounts by guessing CUIDs without access to the email address?

It's _extremely_ difficult to guess a CUID even with random guessing attacks! CUIDs were designed to be unique across distributed systems so the likelihood of 2 of the same being generated or 1 being guessed is nearly impossible. 

#### How do you prevent spam?

We will be using hcaptcha which is excellent and detecting bot behaviours based on movements of mouse and a myriad of other factors similar to Google's recpatcha but with more privacy. If a user is suspected of being a bot a challenge is presented to confirm they are not. We will also present a thank you page once a user submits, meaning that one would need to navigate back in order to resubmit. This should prevent a majority of spam attacks we may receive.

#### What about duplicate entries?

Only one unique record per email will be generated. If the same email is submitted twice, we will show an error.


### 2. Delete My Data

![user delete my data architecture and flow](./images/design-doc-004/deletemydata.png)

Users have a right to delete their data. How do we do this in a secure way such that we are sure that it is the actual user that wants to delete their data? 

The first step is for a user to fill and submit a form with their email. If this user exists in the database (their email matches that of a record), then the record is retrieved and a JavaScript Web Token (JWT) token with an expiry of 10 minutes and the user's CUID is generated and included in a unique link (eg, `https://alpha.service.canada.ca/users/delete?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyLCJjdWlkIjoiY2RzZnNkZmRzZmRzZmRGUyJ9.nZEHRqlNw8CCGBUL18XZkDWaFYeC7cxq1y_mzq93Vhg`). This will be emailed to the user in their language of choice. Once a user clicks on this link an HTTP GET request will be sent to the Next.JS application. If the JWT is valid (meaning that it hasn't been altered and the token is not expired) then the CUID is extracted and if the record exists in the database with the CUID, the record is deleted.

#### What the heck is a JWT and secure are they?

[JavaScript Web Tokens](https://jwt.io/introduction) (or JWT) tokens, are cryptographically secure tokens that store structured information called claims. Claims are tamper-proof; if the contents are changed, token is invalidated. This means we can send around these tokens knowing for sure we generated them and they have not been altered. 

Within a JWT token there is information such as when the token expires and the user's CUID that we can set such that when the token expires it's no longer valid. Since this token is only included via a link sent by email, the expiry time is short enough, and the token can't be tampered with, we are confident that it is the user that wants to perform this action. JWTs are widely used across distributed web and mobile applications. 

### 3. Researcher Data Access

![architecture and flow diagram of how a researcher can access user data](./images/design-doc-004/userresearch.png)

One of the main purposes of Service Canada Labs is to let researchers invite participants to test new ideas, but the researchers may be looking for specific kinds of users. We need a way to give the researchers a list of participants, so they can invite users who qualify for whichever specific project they are looking for. Originally, the idea was to create a Python serverless function that would scrape the database, convert the data to a .csv, and save the file in an Azure Storage Account. However, that turned into more work than we were willing to take on with a release date that was approaching quickly. The new idea uses tools that we are already using meaning that no new infrastructure is necessary and no one needs permissions to read from the production database or storage account anymore.

## Azure DevOps

We set up a pipeline in Azure Pipelines (a feature of Azure DevOps) that will run every day at midnight. This pipeline is just a bash script that uses curl to hit an api endpoint in our site (/api/generate-csv). The endpoint is protected by verifying an Authorization header in the request so that only the pipeline can trigger what the api endpoint does. The endpoint is fairly straight forward:

1. It gets all users that have verified their email addresses,
2. Converts the data into a .csv,
3. Uses Notify to send the .csv as an attachment to experience@servicecanada.ca

From the Service Canada Labs inbox, the .csv is placed into a sharepoint folder that the researchers have access to.

## Security

As mentioned above, the api endpoint will only execute the function if the incoming request contains the correct authorization header. This prevents anyone from spamming emails to the inbox since they will receive an HTTP 403 error when making a request to the endpoint.

## Testability, Monitoring and Alerting 

Azure alerting and logging has all been set up in the cloud. This solution leverages that infrastructure so that any errors or performance issues can be addressed. 

## Additional Impacts

* PII may be accidentally provided since there is no mechanism that can be implemented to filter this out?


## Open Questions 

1) How will PII be handled ? Is a disclaimer enough ? What if we find PII in our data, do we have protocols to dispense ? 


## Additional Impacts

* PII may be accidentally provided since there is no mechanism that can be implemented to filter this out?


## Open Questions 

1) How will PII be handled ? Is a disclaimer enough ? What if we find PII in our data, do we have protocols to dispense ? 



 