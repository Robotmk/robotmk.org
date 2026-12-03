---
draft: true
title: "Chromium, Firefox, WebKit: Which Browsers Come With the Browser Library?"
# --- Italic subheading
lead: "The most common questions about Playwright's browsers – and why your installed Chrome isn't automatically part of the picture"
# -- giscus id to match comments
commentid: browser-engines
# -- predefined URL
# slug:
# -- for posts in menubar, use this (shorter) title
# menutitle:
#description:
date: "2026-12-03T09:00:00+01:00"
categories:
  - background
tags:
  - robot-framework
  - browser-library
  - playwright
  - chromium
  - firefox
  - webkit
  - web-testing
authorbox: true
sidebar: true
pager: false
#menu: main
#weight: 10
# --- must be in the leaf bundle folder or static
# thumbnail: "img/title.jpg"
translationKey: "browser-engines"
---

Anyone running `rfbrowser init` for the first time is usually surprised by two things: it takes a while, and it downloads no fewer than **three browsers**. *I already have Chrome installed – why all this?*

I hear exactly this question in workshops again and again, usually followed by: *"And can I test Safari with it, too?"*

In this article, I answer the questions you are probably asking yourself when you start out with the Browser Library.

<!--more-->

## Why does the Browser Library bring its own browsers?

The [Browser Library](https://robotframework-browser.org) does not control the browser itself; it does so through [Playwright](https://playwright.dev). (I described this architecture in the article [Browser Batteries]({{< ref "/browser-batteries/" >}}).)

Playwright, in turn, talks to the browser via an **automation protocol**. To make this work reliably, every Playwright version ships exactly the browser builds it was tested against.

> **Info:** An automation protocol is a browser's "remote control" interface. Chromium comes with one out of the box: the *Chrome DevTools Protocol* (CDP). For Firefox and WebKit, Playwright developed its own extensions – which is exactly why only the patched builds work there.

The consequence: with the Browser Library, the browser is **not part of the system but a dependency** – just like a Python package. It is installed in a specific version, regardless of what else is on the machine.

## Three engines, not three browsers

The `New Browser` keyword accepts exactly three values for its `browser` argument:

| Value      | Engine         | represents                      |
| ---------- | -------------- | ------------------------------- |
| `chromium` | Blink          | Chrome, Edge, Opera, Brave, ... |
| `firefox`  | Gecko          | Firefox                         |
| `webkit`   | WebKit         | Safari                          |

The default is `chromium`.

The key word here is **engine**: Playwright does not test "Chrome" or "Safari", but the rendering engine behind them. For most questions ("Is the button displayed? Does the form work?"), that is exactly the right level.

A test that runs through all three engines one after another is correspondingly short:

```robot
*** Settings ***
Library    Browser

*** Test Cases ***
Home Page In All Engines
    FOR    ${engine}    IN    chromium    firefox    webkit
        New Browser    ${engine}
        New Page    https://robotmk.org
        Get Title    *=    Robotmk
        Close Browser
    END
```

## Is "chromium" the same as my Chrome?

Almost – but only almost.

Since Playwright 1.57, `chromium` strictly speaking isn't Chromium anymore, but a **Chrome for Testing** build. This is an official Google variant of Chrome intended specifically for automated testing: no auto-update, no Google account integration, a fixed version number.

Your installed Google Chrome, on the other hand, updates itself, may be subject to your company's group policies, and follows its own release cycle.

> **Info:** Chromium is the open-source project that Chrome, Edge, Opera and many others are built on. "Chrome for Testing" is a Chrome build by Google that is suited for automation because it does not update itself.

### And what about "headless"?

By default, `New Browser` starts with `headless=True`, i.e. without a visible window. In this case, Playwright doesn't use the full browser at all, but the **`chromium-headless-shell`** – a slimmed-down variant without a user interface that starts faster and needs fewer resources.

Incidentally, this explains why `rfbrowser init` actually downloads four browser packages, not three.

In rare cases, the headless shell behaves differently from the "real" browser. If you run into such a case, you can force the full browser in headless mode with `channel=chromium`.

## Can I use my installed Chrome or Edge?

Yes – that's what the `channel` argument is for:

```robot
*** Test Cases ***
With Microsoft Edge
    New Browser    chromium    channel=msedge    headless=False
    New Page    https://robotmk.org
```

Possible values include `chrome`, `chrome-beta`, `msedge`, `msedge-beta` and `msedge-dev`. Playwright then looks for the browser in the operating system's default installation location.

There are two things you should know:

- `channel` **only works together with `chromium`**. Combining `firefox` with a `channel` makes the library fail with an error.
- The browser is then no longer yours alone: updates, company policies and system-wide extensions all come into play. That can be intended ("Does our application work in the Edge our employees actually use?") – or a source of errors that are hard to reproduce.

If you work exclusively with `channel`, you can skip downloading Playwright's browsers altogether: `rfbrowser init --skip-browsers`.

## Is this the Firefox I know?

No. Playwright uses a **patched Firefox build**. A regularly installed Firefox cannot be used, because it lacks the necessary extensions to the automation protocol.

In practice, this hardly matters for your tests: rendering and the JavaScript engine are the same as in the regular Firefox of the same version.

## So can I test Safari with it?

This is the question that comes up most often – and the answer is **"yes and no"**.

The value `webkit` starts a browser built by Playwright from the current WebKit source code. It's the same engine that powers Safari. **But it isn't Safari itself**, and Playwright cannot control the regular Safari.

This has a few consequences:

- WebKit also runs on **Windows and Linux**. So on a Windows host, you can find problems that Safari users would have – without a Mac.
- According to the Playwright docs, however, you get **closest to Safari on macOS**, because some features depend on the operating system.
- The WebKit build is often *newer* than the Safari your users are currently running.

➡️ For "Does our page render correctly in the Safari engine?", `webkit` is a good fit. For "Does our page work in Safari on Mrs. Miller's iPhone?", it isn't.

## Which browser version do I actually have?

Every Playwright version pins exactly which browser builds belong to it. The Browser Library, in turn, is tied to a Playwright version.

As of December 2026, it looks like this:

- **Browser Library 21.1.0** was tested with **Playwright 1.65.1**.
- Playwright 1.65.1 ships **Chromium 159**, **Firefox 159** and **WebKit 27.2**.

It follows that **you choose the browser version by choosing the Browser Library version.** A newer Chrome doesn't arrive through a browser update, but through a library update (and running `rfbrowser init` again).

That sounds inflexible at first. In practice, though, it is exactly what you want in monitoring: a test that is green today won't turn red tomorrow just because the browser updated itself overnight.

## Where do the browsers live?

Not where you might be looking for them. The Browser Library sets the environment variable `PLAYWRIGHT_BROWSERS_PATH` so that the browsers end up **inside the library package**, typically under:

```
<site-packages>/Browser/wrapper/node_modules/playwright-core/.local-browsers
```

This applies both to `rfbrowser init` and to `rfbrowser install` from the Batteries package.

The advantage: every Python environment has its own browsers in exactly the matching version. Two projects with different library versions don't get in each other's way.

The downside: every environment also brings its own few hundred megabytes.

## Do I need all three?

In the vast majority of cases: **no.**

For functional tests of a web application, one engine is almost always enough – and that's usually `chromium`, because most users browse with a Chromium-based browser.

You can install selectively:

```bash
rfbrowser init chromium
```

or, with Browser Batteries:

```bash
rfbrowser install chromium
```

With **Robotmk**, I would even make this a rule. Otherwise, every engine you don't need gets downloaded on every monitored host and with every rebuild of the environment. That's why the command in `conda.yaml` should always name a specific browser.

## What about Linux and missing libraries?

On Linux, the browsers need quite a few system libraries (fonts, graphics, audio). If they are missing, the browser simply won't start.

Playwright can install the dependencies through the distribution's package manager:

```bash
rfbrowser init --with-deps chromium
```

This requires root privileges. On production systems, you will therefore more likely handle this once via your configuration management than with every installation.

## And mobile browsers?

The Browser Library can **emulate** mobile devices:

```robot
*** Test Cases ***
As iPhone
    ${device}=    Get Device    iPhone 13
    New Browser    webkit
    New Context    &{device}
    New Page    https://robotmk.org
```

`Get Device` returns the device's screen size, user agent, pixel density and touch support; `New Context` applies these values.

Under the hood, though, it is still the desktop browser – just with different settings. That's very useful for responsive layouts and mobile navigation. It does not replace a real browser on a real smartphone.

## Conclusion

At first glance, the Browser Library's browsers are a bit confusing: they carry the names of well-known browsers, but aren't quite them. At second glance, there is a very deliberate decision by Playwright behind this: **reproducibility over realism.**

For most cases, a simple rule of thumb is enough:

- **`chromium`** as the default – it covers the majority of real users.
- **`channel=chrome`** or **`channel=msedge`** when you specifically want to check the browser your users actually use.
- **`firefox`** and **`webkit`** when engine-specific issues really matter.

I'd be interested to hear: do you test against multiple engines in your projects – or has `chromium` become your only browser? Feel free to share in the comments.
