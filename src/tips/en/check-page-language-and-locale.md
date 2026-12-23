---
date: 2026-12-09
authors: Zuch Huang
title: Check the page language, browser language preferences and date formatting locale
tags: ["tip", "console", "testing", "browser:chrome", "browser:edge"]
see-also: ["use-another-language.md", "simulate-geolocation.md"]
---

When testing translated content or formatted dates, the language shown by DevTools, the language declared by the page, and the default locale in JavaScript are not necessarily the same.

Open the **Console** tool on your test page and enter this expression:

```js
({
  pageLanguage: document.documentElement.lang,
  preferredLanguages: navigator.languages,
  locale: Intl.DateTimeFormat().resolvedOptions().locale,
  timeZone: Intl.DateTimeFormat().resolvedOptions().timeZone
})
```

Expand the returned object to see its values.

- **pageLanguage** is the language declared in the HTML; an empty string means it was not declared on the root element.
- **preferredLanguages** is the JavaScript-visible preference list. Expand the array to inspect its order.
- **locale** and **timeZone** are the default values that this page's date formatter resolved without explicit options.

For example, a French page can report `fr` as its language while the browser defaults to `en-US` for date formatting.

These values tell you what the page can see, not necessarily what the server received or which language DevTools itself displays. A time zone is also not proof of the user's physical location.

![A Chrome DevTools Console result showing an HTML language of en, date locale en-US, and time zone UTC.](../../assets/img/check-page-language-and-locale.png)
