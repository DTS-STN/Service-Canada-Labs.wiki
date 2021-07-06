# 008 Unsubscribe

![draft status](https://img.shields.io/badge/Status-Draft-red)

<!-- ![review status](https://img.shields.io/badge/Status-Being%20Reviewed-yellow) -->
<!-- ![finalized status](https://img.shields.io/badge/Status-Finalized-green) -->
<!-- ![archived](https://img.shields.io/badge/Status-Archived-lightgrey) -->

Authors: Kyle Meelker

Reviewers: Yael Berger, Product Owner

## Overview

The purpose of the Alpha Site is to allow Service Canada employees and clients the opportunity to participate in testing prototypes and user research sessions to help improve Service Canada's digital services. In order to do this, we are recruiting participants into a user research pool so we can contact them to participate in research sessions. We need to collect some information about the user in order to be able to contact them and to tailor which research they are invited to. An important feature is the ability to unsubscribe from these invites when the user no longer wants to participate or be contacted again.

## Context

When a user signs up with the Alpha Site, a record is saved in a Mongo database containing some non-identifiable information, and adding them to a research pool. There are the only 4 required fields when a user signs up, but there are more optional fields which help with refining which sessions the user is invited to. So what happens when a user no longer wishes to participate in experiments or they feel that we are sending them too many emails? This document will explain how we are going to handle removing users from the research pool.

## Goals and Non-Goals

### Goals

- Users have the option to unsubscribe (leave the research pool)
- Users don't have to worry about others accidentally unsubscribing them
- When a user unsubscribes, any additional information they've provided (questionnaires, feedback, etc) will be kept
- Users can re-join the research pool at any time they feel like

### Non-Goals

- This will not provide a method for users to retract information and feedback provided during research sessions

## Milestones

What are the high level checkpoints and when do we want to achieve them

`Start Date: June 2021`

```
Milestone 1 - Unsubscribe endpooint created [July 2021]
Milestone 2 - Emails contain an unsubscribe link [July 2021]
Milestone 3 - Unsubscribe page creates [July 2021]
```

`End Date: [ some date ]`

## Existing Solution

There is no existing solution.

## Proposed Solution

### Signup

When a user signs up, four pieces of information are required:

- an email address,
- year of birth,
- language preference
- the users consent

![user signup flow](./images/design-doc-008/user-signup.png)

There are more optional fields that can help us tailor the invites to users, but we only need these four fields for the user to participate. A unique ID is generated for each user that signs up which is next to impossible to guess. More information can be found in [Design Doc 004](./Design-Doc-004-Screener-Intake-Process.md). The essential piece here is that when a user signs up, we bind any additional information to a unique ID. When a user has feedback about an experiment, we can tie it to that unique ID, which in turn can maybe help us tailor the invites that user will receive.

### Unsubscribing

An important feature is to allow users to remove themselves from the research pool if they no longer wish to participate. There are two ways to get unsubscribed

1. Any email communication received will have an unsubscribe link
2. There is an unsubscribe page where a user can enter their email address to initiate the process

In the case of number 2, after a user enters their email address, an email will be sent to that address where the user will have to follow a link to complete the unsubscribe process.

![unsubscribe flow](./images/design-doc-008/unsubscribe-process.png)

### What is this "additional information" and why are we keeping it?

When a user signs up to be a participant, they may receive invites to participate in research sessions where they will be encouraged to share feedback about their experience with government services, and answer some questions about the prototype. This information is important for the researchers so we don't want to delete any of it regardless of if the person who submitted it has unsubscribed from the research pool. We do this by tying the submitted information to the unique ID generated when a user signs up and not to the email address they used. This way, when the user unsubscribes and the information they provided while signing up is removed, we still have the unique ID and can track what this person thought of certain experiments without know anything about that person.

### What if a user that unsubscribes wants to participate again?

There is good news! Any user that has previously unsubscribed (as long as they complete the unsubscription process) can just sign up again. It's as simple as that. A new record is stored in the database and the user essentially has a fresh start.

## Testability, Monitoring and Alerting

During the development process, unit testing with Jest and end to end testing with Cypress are performed. These tests help us add functionality or change existing functionality without changing expected behaviours. Once in production, Microsoft Azure provides many monitoring and alerting features in their products which we will take advantage of.

## Additional Impacts

- There will be a manual process of taking users from the research pool and updating a separate list of participants. This process should be automated in the future.

## Open Questions

- We currently remove all information provided by a user when they sign up. Perhaps researchers would like to keep some demographic data? We would have to look into whether that's feasible.
