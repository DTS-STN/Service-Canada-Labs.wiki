# [ 010 Data Overview ]

status of design doc:

![review status](https://img.shields.io/badge/Status-Being%20Reviewed-yellow)

Authors: Maciej Czop

Reviewers: Yael Berger, September 3, 2021

## Overview
The Service Canada Labs (SC Labs) is a product built by the Digital Experience and Client Data (DECD) unit within the Benefit Delivery Modernization (BDM) Programme. Its purpose is to have a test site that provides an opportunity to engage Canadians in the design and continuous improvement of their experience with Service Canada. On SC Labs, DECD will recruit users for testing, and demonstrate, test and iterate new digital capabilities and new designs to better the clients digital experience.  

## Context
Our MVP requires four mechanisms:  
* A way to gather anonymous user web analytics data 
* A way to gather anonymous user feedback for prototypes 
* A way to register users as participants in user research activities and usability testing for the various prototypes available on the site 
* A way to gather anonymous feedback on the website via a Report a Problem widget. 

## Data Governance Policy and Directives 


SC Labs and DECD will follow the Government of Canada data privacy and data security policies and directives for the data space: 

[Policy on Service and Digital](https://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=32603) 

[Policy on Privacy Protection](https://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=12510) 

[Standard on Privacy and Web Analytics](https://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=26761) 

[Directive on Privacy Practices](https://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=18309) 


## Existing Solution  

There is no existing solution. This is a new website being launched by DECD. 

## Milestones

Start Date: June 2021

Milestone 1 -  Launch  [July 30, 2021]

Milestone 2 -  Report a Problem Widget  [July 30, 2021]

Milestone 3 -  Adobe Analytics  [July 30, 2021] 

Milestone 4 -  Feedback Widget  [TBD]

End Date: [ TBD ]

## Data Flow & Access  


![Service Canada Labs MVP Data Flow & Access diagram ](file:///C:/Users/yael.berger/Downloads/Data%20Flow.png)
 

## Web Analytics  

To accomplish our MVP goals we require a mechanism to gather anonymous user web analytics data 

The web analytics use for the SC Labs context is the standard, anonymous (no IP address storage) use of Adobe Analytics that is found on all canada.ca websites.  

Access to Adobe Workspace, the tool used to access web analytics data for SC Labs, is limited to members of the Client Data team and Product owners. 

 

## Anonymous Feedback  

To accomplish our MVP goals we require a mechanism to gather anonymous user feedback for prototypes.  

Anonymous feedback is gathered from users through a widget on alpha prototypes when users click on the various experiments. This open-ended input is sent via GC Notify to an Outlook GD inbox with limited access. The feedback will be then transferred via CSV to a SharePoint spreadsheet. 

Users who give feedback are warned that: 

* They will not receive a reply 

* They must not include any personal, medical or financial details such as name, SIN, phone number, and addresses 

* Their feedback is confidential and anonymous 

 

## Qualitative Feedback Flow 

Grab qualitative data from Inbox data store (TBD) and store in central repository on DECD SharePoint 

Inbox: experience@servicecanada.gc.ca 

Who has access to this inbox? 

Data store options 

CSV in SharePoint (ideal but need to determine feasibility) 

CSV in Azure data storage container (definitely feasible) 

Central repository: (link TBD) 

 

PROCESS: Options for getting feedback from InboxData store > Spreadsheet: 

Power Automate (which would work with Excel spreadsheet in SharePoint) 

VBA Script in Excel – essentially, script would say “go to inbox, get emails with X subject line, use Regex to find the part of the body with feedback, and save to row in Excel” 

Less desirable option – unsure if VBA can be run directly to Excel in SharePoint space. Otherwise, this may need to be done offline then the Excel spreadsheet is updated/uploaded to SharePoint daily/as needed 
 

## Clean and organize data 

CLEAN: Clean to ensure there’s no PII (names, phone, email, etc.), threats or vulgar language.

ORANIZE: Each prototype will have a sheet for prototype-specific feedback. An additional sheet will contain feedback from all prototypes. 

Feedback will be organized by: 

Date 

Language 

Comment 

Sentiment (scale or/and descriptor) 

Key phrases/themes 

If a comment is in a language other than English or French, omit any personal information, translate the comment in English and French using an unofficial tool (e.g. DeepL), add to the repository, and make a note stating the comment’s original language. 

TERMS OF REFERENCE: TOR for data access (how are we collecting this data (unfiltered open text), what kind of data is it, who has access, how it being used, don’t share this with the public, etc.) 

SHARING: Who should have permission to this data? 

FREQUENCY: How often should this be updated? How often should this be shared? 

Analyzing data 

WHO: Product Owners, researchers + Ashley can provide key themes and make sense of qualitative data and web data 

WHEN: As required (around launch, start with daily then figure out cadence) 

NOTES: 

When volume gets too big: use NLP / Azure text analysis to identify any PII, sentiment analysis, key themes, etc. 

Fine with researchers also seeing PII; need to make sure this kind of detail is in the TOR 

Need multiple versions (one master list) 

2 CSVs sent to inbox per day? What kind of data is in this? 

 

 

## User Signup  

To accomplish our MVP goals we require a mechanism for users to voluntarily provide their information to register as a potential participants for facilitated sessions. Researchers will have access to be able to view these submissions to be able to filter to their needs. 

We plan on implementing this using [Azure's CosmosDB](https://azure.microsoft.com/en-ca/services/cosmos-db) NoSQL database (basically an MS-branded managed MongoDB database), and build the form itself using a [Next.JS web app](https://nextjs.org/).  

The signup form is hosted [here](https://alpha.service.canada.ca/signup). 

We will be using GC Notify to send the user a confirmation email after they sign up. To view the data, we plan on deploying a script that will run once a day to generate a CSV file and push to an Azure Storage Account, access-controlled by the corporate Active Directory and resource group Identity and Access Management (IAM) rules. The CSV will contain only the records of users who have confirmed their email by clicking a unique link in their confirmation email.  

Users can delete their data by filling out a form with their email and clicking a unique link in a deletion confirmation email sent using GC Notify. 

The unsubscribe form is hosted [here ](https://alpha.service.canada.ca/unsubscribe).

## Report a Problem 

[Design Doc 002 Report a Problem](https://github.com/DTS-STN/Alpha-Site/wiki/Design-Doc-002-Report-A-Problem)

 
## User Signup Data Dictionary 

![Service Canada Labs User Signup Data Dictionary](file:///C:/Users/yael.berger/Downloads/Data%20Dictionary.png)

While it's definitely possible to use a traditional SQL DB here, a NoSQL database does not require a schema. Thus, we can modify, add, or delete fields on any user record without having to perform database migrations, which saves us some admin overhead. Our data is not relational in any way, (i.e. not more than one normalized table) thus we will ourselves time by not strictly defining a schema or worrying about data migrations. 

 

## Researcher Data Access 

 

![architecture and flow diagram of how a researcher can access user data](./images/design-doc-004/userresearch.png) 

 

So now comes the question of how a researcher is supposed to access user records. We need a secure way to do it such that only those that have authority to access the data are able to do so. To solve this we will use our Azure cloud's integration with Active Directory as well as IAM rules on our resource group to only allow researchers read only access to a CSV extract generated once 24 hours via a serverless azure function. 

 

## Delete My Data 

 

![user delete my data architecture and flow](./images/design-doc-004/deletemydata.png) 

 

Users have a right to delete their data. How do we do this in a secure way such that we are sure that it is the actual user that wants to delete their data?  

 

The first step is for a user to fill and submit a form with their email. If this user exists in the database (their email matches that of a record), then the record is retrieved and a JavaScript Web Token (JWT) token with an expiry of 10 minutes and the user's CUID is generated and included in a unique link (eg, `https://alpha.service.canada.ca/users/delete?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyLCJjdWlkIjoiY2RzZnNkZmRzZmRzZmRGUyJ9.nZEHRqlNw8CCGBUL18XZkDWaFYeC7cxq1y_mzq93Vhg`). This will be emailed to the user in their language of choice. Once a user clicks on this link an HTTP GET request will be sent to the Next.JS application. If the JWT is valid (meaning that it hasn't been altered and the token is not expired) then the CUID is extracted and if the record exists in the database with the CUID, the record is deleted. 

 

 

## MVP Data Mapping & Stewardship 


![Service Canada Labs MVP Data Mapping & Stewardship](file:///C:/Users/yael.berger/Downloads/Data%20Map.png)
 

## Future Release 


## Testability, Monitoring and Alerting
How will this solution be tested, once in production how will things be supported and how alerts will be sent out when things go wrong

## Additional Impacts

## Open Questions

