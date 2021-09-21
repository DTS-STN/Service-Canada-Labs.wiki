# Feedback from prototypes

Status of Design Doc:
![draft status](https://img.shields.io/badge/Status-Draft-red)

Authors: Paul Craig, Jordan Willis, Doug Logan

Reviewers: [Name of who reviewed this Design Doc and when]

## Overview

In order to receive feedback from [the prototypes listed on Service Canada Labs](https://alpha.service.canada.ca/projects), we will provide a feedback API (a POST route) for prototypes to send user feedback to. Our feedback endpoint will accept a text string (this should be user feedback typed into a textarea), a variable that identifies the submitting application, and the URL of the page the user was on when they submitted the feedback. Successful feedback submissions will then go to Jira's API to create issues which can be securely sanitized of PII, managed and triaged. Jira is managed and monitored by the SCLabs team.

## Context

Service Canada Labs provides a catalogue of new and in-development services for users to click through. We want to make sure there is an easy way for them to provide feedback. However, once they leave SC Labs, they are on a new application on a new domain. We need to provide teams a standardized approach for user feedback, including a mechanism to send feedback.

## Goals and Non-Goals

### Goals

* Clear guidance on how to accept feedback for prototype teams
* A widget that teams can adopt directly if they use the same templating language (React)
* A clearly defined API for accepting feedback

### Non-Goals

* Providing an implementable feedback widget to all other projects
* Coding feedback widgets for prototypes

## Existing Solution

We receive user feedback the same way that we receive “Report a Problem” submissions ([Design Doc for Report a Problem](https://github.com/DTS-STN/Alpha-Site/wiki/Design-Doc-002-Report-A-Problem)): a user-facing form submits to an API route for data validation, and valid submissions will be emailed to a monitored ESDC email via GC Notify. The primary difference between user feedback and Report a Problem is that prototypes will be expected to send user feedback to SC Labs’ feedback API route.

<a href="https://user-images.githubusercontent.com/2454380/129123953-53fced35-42f1-41c3-a05c-8ef3593454f6.png" target="_blank"><img width="1000" src="https://user-images.githubusercontent.com/2454380/129123953-53fced35-42f1-41c3-a05c-8ef3593454f6.png" alt="Diagram of submitting feedback on SC Labs" /></a>


### API route

[Next JS provides a mechanism to build API routes](https://nextjs.org/docs/api-routes/introduction) using the underlying node HTTP server. This involves building a route under `/pages/api/` that would take data from the form submission (a POST request) and then call [the GC Notify API](https://documentation.notification.canada.ca/en/send.html) with the specific template and data in the form submission.

### HTML form

On the react/client side of things a form would be set up with the `action` attribute set to the path of the API route, so that when the submit button is clicked the browser sends a POST request to our API with the form data.

```html
<!-- code is for illustrative purposes only -->
<form id="feedback-form" action="/api/feedback" method="POST">
    <!--hidden input to denote the application name -->
    <input type="hidden" id="project" value="service-canada-labs">
    <label for="feedback">How can we do better?</label>
    <textarea id="feedback" name="feedback" ></textarea>
    <button type="submit">
</form>
```

On a successful submission, the form would show a thank you message in the language of the user (english/french). The data would then be sent to GC Notify, to be emailed to a monitored Service Canada inbox.

#### Feedback widget designs

The following proposed designs can be found in [the Figma diagrams for SC Labs](https://www.figma.com/file/t5uDkPa86nsS3ssFESX2Em/BDM-DECD-Alpha-Site?node-id=3348%3A44).

| feedback widget: closed | feedback widget: open | feedback widget: after submission |
|-------------------------|-----------------------|-----------------------------------|
|   a bolded callout in the site banner        |   a section opens underneath containing a textarea                    |         after submitting, the user gets a thank you message               |
|    <a href="https://user-images.githubusercontent.com/2454380/129204613-ca8e3de1-191a-4b87-ab5e-528c0bbe1630.png" target="_blank"><img src="https://user-images.githubusercontent.com/2454380/129204613-ca8e3de1-191a-4b87-ab5e-528c0bbe1630.png" /></a>       |         <a href="https://user-images.githubusercontent.com/2454380/129204618-f8b469b0-74cc-4210-adc8-85caacf9b78a.png" target="_blank"><img alt="Screen Shot 2021-08-12 at 09 16 29" src="https://user-images.githubusercontent.com/2454380/129204618-f8b469b0-74cc-4210-adc8-85caacf9b78a.png"></a>      |     <a href="https://user-images.githubusercontent.com/2454380/129204621-613944e2-b67d-4629-a954-fbc6c4374996.png" target="_blank"><img alt="Screen Shot 2021-08-12 at 09 16 39" src="https://user-images.githubusercontent.com/2454380/129204621-613944e2-b67d-4629-a954-fbc6c4374996.png"></a> |

(Click the images for full-screen previews.)

### GC Notify

GC Notify is a SaaS service that allows you to send traditional emails to a specific address. Data captured by the user feedback widget will be sent to Notify, which will email the feedback an ESDC inbox.

Notify is currently being used for the Report a Problem widget, so we can create a new template for the user feedback submission.

An email template will need to be created that contains the user’s feedback, as well as the submitting application (that is, a string identifying the prototype, most likely populated via a hidden field).

### Feedback from prototypes

Prototypes can also implement the HTML form and point the form “action” attribute towards the feedback API endpoint. An unsuccessful form submission will return an error message, to be handled by local validation. A successful form submission will return some kind of “thank you” confirmation message, either on a separate page or as an on-page update, and an email will be sent to the SC Labs inbox via Notify.

The prototype team will not receive user feedback data.

```html
<!-- code is for illustrative purposes only -->
<!-- the “action” attribute is pointed at the full URL path of the feedback endpoint -->
<form id="feedback-form" action="https://alpha.service.canada.ca/api/feedback" method="POST"> 
    <!--hidden input with local application name -->
    <input type="hidden" id="project" value="life-journeys">
    <label for="feedback">How can we do better?</label>
    <textarea id="feedback" name="feedback" ></textarea>
    <button type="submit">
</form>
```

<a href="https://user-images.githubusercontent.com/2454380/129123622-3b7569b0-5591-4146-b44d-1417e737ce02.png" target="_blank"><img width="1000" src="https://user-images.githubusercontent.com/2454380/129123622-3b7569b0-5591-4146-b44d-1417e737ce02.png" alt="Diagram of submitting feedback from a prototype" /></a>

### Security

To prevent just anyone from spamming the feedback endpoint, we implement the [same-origin policy](https://en.wikipedia.org/wiki/Same-origin_policy), however, that also means that by default projects won't be able to submit feedback to our endpoint, unless it's being hosted by SC Labs. To fix this, we are adding CORS headers to whitelist projects. We will whitelist anything from `alpha.service.canada.ca`, but there currently isn't a procedure for requesting to be whitelisted from anywhere else. You can [open an issue in GitHub](https://github.com/DTS-STN/Alpha-Site/issues) to get that conversation started.

## Proposed Solutions

A number of possible enhancements have been identified to help ease the workload on those who need to monitor the inbox where the feedback is sent. The current implementation has the possibility of overwhelming employees if feedback is submitted frequently as they need to handle each email as they come in. Below are a couple of solutions that are being considered. Both implementations would not change how the client side will behave, other than maybe adding a new field to submit to the feedback endpoint, but even that is unlikely.

### Qualtrics

EA has approved Qualtrics and so this is likely the direction SC Labs will be heading, however we are still unsure how this application is supposed to work and how it will integrate with SC Labs. There will be more info to come as we learn more about it. In the meantime, we will continue with the current implementation.

### Jira

On the client side, our proposed solution would work similarly. Clients would use the same feedback component to provide feedback through an open text field. This feedback would then, instead of being sent to a GC inbox through the GCNotify email service, be sent to Jira as an "issue" using Jira's API for creating them. The benefits of this compared to email are numerous and permit us a robust out-of-the-box workflow for managing feedback.

With understanding Jira's capabilities, we propose a workflow as follows:

- Capture data from the web forms into manageable data records

- Make data available to a controlled group of Internal Users

- Triage data for Personally Identifiable Information, Unacceptable Content, Irrelevant Content, Spam or other data that is not useful for analysis and reporting

  * Redact / Delete PII

  * Quarantine or Delete Unacceptable Content, Spam

  * Delete or Forward Irrelevant Content to the right stakeholder

- Verify classification and re-classify as needed

  * Reported Problem is a Problem

  * Feedback is relevant to SC Labs

  * Feedback is mapped to the correct Project

- Assign records to DECD users for action

- Ability to move a record through a workflow

  * New

  * Reviewed

  * To-Do

  * Assigned

  * Done

  * Closed

- Report on data received

  * Feedback

    * All feedback

    * By Project

      * Number per day

      * Number per week

      * Number per month

      * Number per year

- Problems

  * All problems

    * Number per day

    * Number per week

    * Number per month

    * Number per year


## Testability, Monitoring and Alerting

The API route should be tested via unit tests to make sure that validation is working as intended. Since the API endpoint is the one place that all feedback comes through, it is important that the API be unit tested thoroughly.

The feedback form component will be unit tested using Jest.

## Additional Impacts

We can provide an example of the feedback widget, and we can provide an implementation that works in React, but other prototype teams will need to be able to implement the user-facing aspect of this feedback widget themselves.

## Open Questions

- Is there a danger of getting spammed at the API endpoint?  (Probably not because the Report a Problem API endpoint has exactly the same implementation)

... Others?

 