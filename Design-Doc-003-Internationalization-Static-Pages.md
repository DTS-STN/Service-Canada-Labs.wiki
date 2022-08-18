# Internationalization Static Pages

status of design doc:

![review status](https://img.shields.io/badge/Status-Being%20Reviewed-yellow)

Authors: Jordan Willis, Xuan Zhang, Omar Nasr

Reviewers: Paul Craig, Ephraim Assi, Kevin Ngheim, Benoit Cloutier

## Overview  

To develop and build the Alpha Site, we are using NextJS which supports [Internationalized Routing](https://nextjs.org/docs/advanced-features/i18n-routing). This automatically handles routing to a [sub-path](https://nextjs.org/docs/advanced-features/i18n-routing#sub-path-routing) that reflects the currently selected locale for a given page while ensuring the application is aware of that locale. 

When integrated with a package like [next-i18next](https://github.com/isaachinman/next-i18next), you can additionally translate the content of a page or the content of props passed into child components whenever the locale is switched by using an import of local JS/JSON file in the `getStaticProps` for a given page. For the Alpha Site we have chosen to use local JS files as a starting point for our implementation of i18n on the homepage.


## Context

One of the requirements for federal government websites is that they are available fully in both English and French along with URLs that reflect the locale, be it FR or EN. We need a solution that allows us to relatively easily manage the translation of content as well as reflecting the current locale in the URL. Currently we have one page, our homepage, whose URL is the root domain of the website. How do we specify the locale in the URL and how do we translate content for this page?


## Goals and Non-Goals 

### Goals 

* Users should be able to switch between French and English on the page and see both the content of the page along with the URL reflect the language selected.

### Non-Goals 

* This solution does not address the implementation of i18n for additional pages on the website which will likely require dynamic routing and dynamic page generation using `getStaticPaths` to ensure multiple locale-specific URLs for each page.

## Existing Solution 

There is no existing solution.

## Proposed Solution 

The proposed solution here only pertains to implementing i18n for the index.js, root, or homepage of the Alpha Site. As previously mentioned, NextJS supports [Internationalized Routing](https://nextjs.org/docs/advanced-features/i18n-routing). This piece gives us a way for the website to automatically detect the locale of the user using the `Accept-Language-Headers` and navigate to the appropriate locale-specific route, while ensuring that the entire application is aware of the current locale through context. [Locale can be switched using a next/link component and passing in the desired locale as a prop.](https://nextjs.org/docs/advanced-features/i18n-routing#transition-between-locales) This is a good start but does not address how to translate content on the page.

Because the index page is not dynamically generated based on data we will be getting from Strapi, we can use [next-i18next](https://github.com/isaachinman/next-i18next) to load the translations locally. In this case, the proposal is to use local files for the time being until we have an API to get that content remotely. As can be seen in the documentation for [next-i18next](https://github.com/isaachinman/next-i18next); when the pages are generated, `getStaticProps` goes through the locales declared in `next.config`, imports the appropriate JS/JSON for the locale and the page is built using the locale-specific values from that JS/JSON.

## Sub-path translation

Next.js offers built-in support to handle internationalized routing since version 10.0. As previously mentioned, we use the `next-i18next` package to handle the translation of page contents. The language of the page is indicated by the locale prefix in the URL. For example, the English content for home page is `/home`, and the French content for home page is `/fr/home`. `/en` is not shown in the URL because English was configured as default language. However, when you go to the [canada.ca](https://www.canada.ca/en.html) site, and switch the language to French, the sub-path after the locale prefix gets translated to French. We would like to implement this feature to the Alpha Site as well.

Next.js has a file-based routing system, which treats every file under the page directory as a route. Because of this, we cannot programmatically modify the name of the routes since the routes will be configured automatically by Next.js. One simple solution would be duplicating the same file for multiple languages. In this case, we need to make a copy of the file with the French name for every page that lives in the Alpha Site.  However, this is not the best approach, the page directory will become messy with many files named in different languages. 

Fortunately, Next.js has a method named `rewrites` which can be used to solve our problem instead of duplicating all the files under the page directory. 

### What is rewrites?

[Next.js rewrites](https://nextjs.org/docs/api-reference/next.config.js/rewrites) allows you to rewrite an incoming path to a specific page. In this case, we can use `rewrites` to configure the French path in `next.config` without the need to duplicate the page files, Next.js will handle the locale automatically. 

To use `rewrites` in `next.config`:

```
module.exports = {
  async rewrites() {
    return [
      {
        source: '/accueil', // homepage in French as the incomming request path
        destination: '/home', // the original home path that we want to route to
      },
    ]
  },
}
```
The method `rewrites` is an async function that returns an array that holds the `source` and `destination` properties. `source` holds a string as the incomming path, in this case, the French path. `destination' holds a string as the path we want to route to, which is the English path in our case.

`rewrites` handles the locale automatically, if you want to turn off the locale check, you can add the `locale` property to the array and set it to false. 

```
module.exports = {
  async rewrites() {
    return [
      {
        source: '/fr/accueil', // homepage in French as the incomming request path
        destination: '/fr/home', // the original home path that we want to route to
        locale: false,
      },
    ]
  },
}
```
Now if you navigate to `/accueil`, you will be able to access the home page content. 

### Use rewrites with Next.js Link component

In real life, we want to toggle language of the page through a link or button. Once we configure the routes with `rewrites` in `next.config`, we can now access the French path with the Next.js `Link` the component. 

A simple link example: 

```
<Link href="/accueil">
  <a>Français</a>
</Link>
```
For the Alpha Site, the link for language toggle would be like this:

```
<Link 
  href={t("homePagePath")}
  locale={props.locale}
>
  <a>
    {props.locale === "en" : "Français" ? "English"}
  </a>
</Link>
```

Instead of hard code the path to the `href` attribute, we can add the sub-path string in the JSON files in the `locale` folder, and get the string with the `t` function from `useTranslation`. 

You now have a translated URL when switching language for page contents. To learn more about `rewrites`, you can take a look at the Next.js documentation [here](https://nextjs.org/docs/api-reference/next.config.js/rewrites).

## Testability, Monitoring and Alerting 

e2e tests that ensure that when changing locales, navigation to locale sub-routes is reflected in the URL as well as page content.

## Open Questions 

A question might be is how we plan to build the project structure of the application when we start building out the remaining pages, that is, if we are planning on generating the majority of pages dynamically purely based on data received from Strapi. 


 