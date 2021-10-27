## [Age bands for sign up form] [September 24, 2021]

* Changed year of birth field on signup form to a dropdown of year ranges 

## [Search bar] [June 23, 2021] 

* The team determined that until we have more content on the Alpha Site we will not implement a search bar for first release and will rely on site navigation and breadcrumbs to guide users to the appropriate pages. Digital Transformation Office provided guidance.

## [Feedback Widget] [June 23, 2021] 

* The team determined that Report a Problem widget and Did you find what you were looking for widget do not meet the needs for prototypes being tested on the Alpha Site and so the team is building a custom feedback widget for prototypes that for first release will ask one question "How can we do better?" Digital Transformation Office provided guidance.

## [Custom user intake form] [May 7, 2021] 

* The Alpha Site was assessed as Unclassified and so the PO and Tech Leads determined that a custom intake form and cloud database would be the best solution https://github.com/DTS-STN/Alpha-Site/wiki/Design-Doc-004-Screener-Intake-Process

## [MS Forms for user intake] [April 30, 2021]

* For MVP we will use MS Forms and O365 Sharepoint excel to manage user intake form and to collect PII from user research and testing participants.
* Waiting on confirmation from IT Security if MS Forms is approved for protected information [May 6, 2021]
* The PO and Tech Lead decided **against** MS Forms because it doesn't have a mechanism for spam prevention [May 18, 2021]
* The team decided **against** using MS Forms because it is not approved for protected information

## [Terms and conditions] [April 21, 2021]

* Product Owner did research and found that Canada.ca terms and conditions https://www.canada.ca/en/transparency/terms.html would be appropriate for use on the Alpha Site, similarly to the COVID-19 benefits finder https://covid-benefits.alpha.canada.ca/en/start. 

## [Report a Problem Widget] [April 19, 2021]

* Product Owner, Designs and Tech Leads decided to use free-text fields for the Report a Problem widget in line with Canada.ca standard to allow users to identify their issue from a series of check boxes, and to add more details about the issue to give the product team more information to help resolve the problem. 
https://design.canada.ca/common-design-patterns/report-problem.html

## [Personal Information Disposal] [April 19, 2021]

* Product Owner, Tech Leads and Design Lead decided to use a database in the Cloud for collection of personal information for the user pool, and an automated self-serve approach to disposal of personal information if a user wishes to withdraw their participation and data from the user pool. 
1) user signs up creates row in DB ( probably the best thing to use here is a nosql db like mongo )
2) user wants to delete their data. Goes to page and enters their email
3) If they have an email with us a JWT token is generated including expiry in body and stored in the DB and is signed so that no tampering is possible
4) email is sent out with link user can click with jwt in query params
5) validate jwt and delete row if valid

## [Site Navigation] [April 14, 2021]

* We got the go ahead from the Digital transformation Office (DTO) to drop the mega menu with themes and topics in favour of our local navigation menu. The justification for this is that we're an Alpha site and not a full service offering. We will share back with DTO any user research insights about local nav as they are reviewing their guidance on this element in the future. 

