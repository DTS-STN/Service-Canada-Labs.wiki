# Internationalization

status of design doc:
![draft status](https://img.shields.io/badge/Status-Draft-red)
![review status](https://img.shields.io/badge/Status-Being%20Reviewed-yellow)
![finalized status](https://img.shields.io/badge/Status-Finalized-green)
![archived](https://img.shields.io/badge/Status-Archived-lightgrey)

Authors: Jordan Willis, Omar Nasr

Reviewers: Paul Craig, Ephraim Assi, Kevin Ngheim, Benoit Cloutier

## Overview  

To develop and build the Alpha Site, we are using NextJS which supports [Internationalized Routing](https://nextjs.org/docs/advanced-features/i18n-routing). This automatically handles routing to a sub-path that reflects the currently selected locale for a given page while ensuring the application is aware of that locale and switches if needed. 

When integrated with a package like [next-rosetta](https://github.com/flayyer/next-rosetta), you can additionally translate the content of a page or the content of props passed into child components whenever the locale is switched by using an import of local JSON or alternatively fetching from an API in the `getStaticProps` for a given page. For the Alpha Site we have chosen to use local JSON as a starting point for our implementation of i18n.


## Context

One of the requirements for federal government websites is that they are available fully in both English and French along with URLs that reflect the locale be it FR or EN. We need a solution that allows us to relatively easily manage the translation of content as well as reflecting the current locale in the URL. Currently we have one page, our homepage, whose URL is the root domain of the website. How do we specify the locale in the URL and how do we translate content for this page?


## Goals and Non-Goals 

### Goals 

* Users should be able to switch between French and English on the page and see both the content of the page along with the URL reflect the language selected.

### Non-Goals 

* This solution does not address the implementation of i18n for additional pages on the website which will likely require dynamic routing and dynamic page generation using `getStaticPaths` to ensure multiple locale-specific URLs for each page.


## Milestones 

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

There is no existing solution within the gov for our toolchain.

## Proposed Solution 

The proposed solution here only pertains to implementing i18n for the index.js, root, or homepage of the Alpha Site. As previously mentioned, NextJS supports [Internationalized Routing](https://nextjs.org/docs/advanced-features/i18n-routing). This piece gives us a way for the website to automatically detect the locale of the user using the `Accept-Language-Headers` and navigate to the appropriate locale-specific route, while ensuring that the entire application is aware of the current locale through context. [Locale can be switched using a next/link component and passing in the desired locale as a prop.](https://nextjs.org/docs/advanced-features/i18n-routing#transition-between-locales) This is a good start but does not address how to translate content on the page.

Because the index page is not dynamically generated based on data we will be getting from Strapi, we can use [next-rosetta](https://github.com/flayyer/next-rosetta) to load the translations locally, or from an API (be it Strapi or something else). In this case, the proposal is to use local files for the time being until we have an API to get that content remotely. As can be seen in the documentation for [next-rosetta](https://github.com/flayyer/next-rosetta); when the pages are generated, `getStaticProps` goes through the locales declared in `next.config`, imports the appropriate JSON for the locale and the page is built using the locale-specific values from that JSON.

## Testability, Monitoring and Alerting 

Unit tests that check for locale and content changes.

e2e tests that ensure that when changing locales, navigation to locale sub-routes is reflected in the URL as well as page content.

## Open Questions 

A question might be is how we plan to build the project structure of the application when we start building out the remaining pages, that is, if we are planning on generating the majority of pages dynamically purely based on data received from Strapi. 


 