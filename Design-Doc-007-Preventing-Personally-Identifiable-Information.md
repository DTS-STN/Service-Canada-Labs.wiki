# Preventing Personally Identifiable Information

status of design doc:
![draft status](https://img.shields.io/badge/Status-Draft-red)
<!--- ![review status](https://img.shields.io/badge/Status-Being%20Reviewed-yellow)
![finalized status](https://img.shields.io/badge/Status-Finalized-green)
![archived](https://img.shields.io/badge/Status-Archived-lightgrey) --->

Authors: Yael Berger, Jordan Willis

Reviewers: [Name of who reviewed this Design Doc and when]

## Overview  

As we have an unclassified designation, we must do the utmost to ensure we are not receiving or storing personally identifiable information (PII) through our feedback forms or other contact methods.


## Context

A description of the problem trying to be solved. This is a good place to include the related user story and explain why this solution is necessary

## Goals and Non-Goals 

### Goals 

* Prevent users from entering PII into fields. PII includes name, address, SIN and financial information.
* If users do manage to enter PII into a form or field that is sent to us, we have a system in place to log that PII information was received, removed, and by whom.
* We are successful when the majority of PII is prevented programmatically (regex etc.) and any PII that is not prevented in this way is handled quickly and the incident logged in some detail.

### Non-Goals 

* Creating a fool-proof method of preventing PII from ever being entered or received

## Existing Solution 

The C19 Benefits Finder is an example of an application that has dealt with this problem. Their recommendations are any number of programmatic prevention techniques including regex to detect and prevent users from submitting PII while also having a system in place for monitoring for PII that has gotten passed the guards written in code. They constantly monitor for the PII and if it is received, have a system for logging the incident with details of when it was received, who detected it, and who deleted it and how they deleted it.

## Proposed Solution 

I propose the existing solution. Regex is fairly straightforward to implement and we can develop a system for taking care of the cases in which PII needs to be manually taken care of.

## Testability, Monitoring and Alerting 

NA

## Additional Impacts

NA

## Open Questions 

NA


 