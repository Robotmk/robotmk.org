---
draft: false
title: "Chromium, Firefox, WebKit: the Browsers of the Library"
# --- Italic subheading
lead: "The key questions about Playwright's browsers"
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

Anyone installing and using the Browser Library for the first time may be surprised by two things:  
The installation takes quite a while, and it downloads no fewer than **three browsers**.

In my workshops, the same questions come up again and again: *"I already have Chrome installed – why all this?"* and a little later: *"Can I test Safari with it, too?"*

Both questions have the same root cause: when we think of a "browser", we think of a **program** installed on the machine. Playwright, which does the work underneath the Browser Library, thinks of something entirely different.

In this article, you'll learn why the Browser Library brings its own browsers, which ones they are, and how to choose between them.

<!--more-->

## The browser is a dependency, not a program

Robot Framework's [Browser Library](https://robotframework-browser.org) doesn't actually control the browser itself.  
That job belongs to [Playwright](https://playwright.dev), which can rightly be called the successor of Selenium.  
(I described this architecture in more detail in the article [Browser Batteries]({{< ref "/browser-batteries/" >}}).)

Playwright, in turn, talks to the browser via an **automation protocol**, and that protocol has to match the browser version exactly.  
To make this work reliably, every Playwright version ships exactly the browser versions ("builds") it was tested against.

> **Info:** An automation protocol is a browser's "remote control" interface. Chromium has one built in out of the box: the *Chrome DevTools Protocol* (CDP). For Firefox and WebKit, Playwright developed its own extensions – which is exactly why only the patched builds of these browsers work.

**The consequence** is this: with the Browser Library, the browser is **not part of the system but a dependency** – just like a Python package.  
It is installed in one specific version, regardless of what else is already present on the host.

This splits the seemingly simple question "*Which browser?*" into **three questions** that you should keep clearly apart:

1. **Which engine?** – Chromium, Firefox or WebKit
2. **Which build?** – Playwright's own or the installed one
3. **Which version?** – and who decides it

## Question 1: Which engine?

The `New Browser` keyword accepts exactly three values for its `browser` argument:

| Value      | Engine | represents                      |
| ---------- | ------ | ------------------------------- |
| `chromium` | Blink  | Chrome, Edge, Opera, Brave, ... |
| `firefox`  | Gecko  | Firefox                         |
| `webkit`   | WebKit | Safari                          |

> **Info:** The engine is the part of the browser that actually processes HTML, CSS and JavaScript. Chrome, Edge and Opera look different, but they all render web pages with Blink, the engine of the Chromium project.

These three engines cover **85–90 % of real-world users**.  
Playwright doesn't test "Chrome" or "Safari", but the engine behind them.

A test that runs through all three browser engines one after another is correspondingly short:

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

> **Note:** In practice, cross-browser testing is often unnecessary. In most projects, testing the application in `chromium` is enough. Reasons include the browsers' market shares, the complexity of cross-browser tests, and the fact that the engines have become more and more alike in recent years.

### Is this the Firefox I know?

No. Playwright uses a **patched Firefox build**.  
A regularly installed Firefox can't be used with Playwright at all, because it lacks the necessary extensions to the automation protocol.

For Robot Framework tests, this hardly matters in practice: rendering and JavaScript engine are the same as in the regular Firefox of the same version.

### Can I test Safari with it?

The answer is a clear **"yes and no"**.

The value `webkit` starts a browser built by Playwright from the current WebKit source code.  
WebKit is the same engine that powers Safari.  
**But it still isn't Safari itself**, and Playwright cannot control the regular Safari.

The **consequences**:

- WebKit also runs on **Windows and Linux**. So on a Windows host, you can find problems that Safari users would have – without any Mac.
- According to the Playwright docs, however, you get **closest to Safari on macOS**, because some features depend on the operating system.
- The WebKit build is often *newer* than the Safari your users are currently running.

➡️ For rendering questions, `webkit` is quite a good fit. For functional tests, only with reservations.

### And mobile browsers?

Mobile browsers, too, are a question of the engine, not of the device. The Browser Library can **emulate** them:

```robot
*** Test Cases ***
As iPhone
    ${device}=    Get Device    iPhone 13
    New Browser    webkit
    New Context    &{device}
    New Page    https://robotmk.org
```

`Get Device` returns the device's screen size, user agent, pixel density and touch support; `New Context` applies these values.

It should be clear, though: this is still the desktop browser – just with different settings.  
That's very useful for responsive layouts and mobile navigation; it does not, of course, replace a real browser on a real smartphone.

## Question 2: Which build?

For Firefox and WebKit, there is exactly one build: Playwright's.  
For `chromium`, however, the same value hides **three different builds** – and which one starts is decided by two inconspicuous arguments:

```mermaid
flowchart TD
    NB["New Browser    chromium"] --> CH{"channel set?"}
    CH -- "no" --> HL{"headless?"}
    HL -- "True (default)" --> SHELL["chromium-headless-shell<br/>(from Playwright)"]
    HL -- "False" --> CFT["Chrome for Testing<br/>(from Playwright)"]
    CH -- "chrome / msedge" --> SYS["installed Chrome / Edge<br/>(from the system)"]
```

### Is "chromium" the same as my Chrome?

Almost – but only almost.

Since Playwright 1.57, `chromium` strictly speaking isn't Chromium anymore, but a **Chrome for Testing** build.  
This is an official Google variant of Chrome intended specifically for **automated testing**, i.e. without frills such as auto-update, Google account integration, etc.  
In any case, it is **not** identical to the Chrome installed on your machine.

Your installed Google Chrome, on the other hand, updates itself, may be subject to your company's group policies, and follows its own release cycle.

> **Remember:** Chromium is the open-source project that Chrome, Edge, Opera and many others are built on.  
> "Chrome for Testing" is a Chrome build by Google that is suited for automation because it doesn't update itself.

### The headless shell – your actual test browser

By default, `New Browser` starts with `headless=True`, i.e. without a visible window.  
In this case, Playwright doesn't use the full browser at all, but the **`chromium-headless-shell`** – a slimmed-down variant without a user interface that starts faster and needs fewer resources.

In other words, **most test runs never use a "real" Chrome.**  
Locally with `headless=False`, **Chrome for Testing** runs; in pipeline or monitoring operation, it's the **headless shell**.

Incidentally, this explains why `rfbrowser init` downloads not three but actually four browser packages.

Only in rare cases does the headless shell behave differently from the "real" browser.  
But if a test behaves differently headless than with a window, the shell is the first place to start troubleshooting.  
With `channel=chromium`, you can then force the full browser in headless mode.

### The installed browser via `channel`

With `channel`, you leave Playwright's world and use the system's browser:

```robot
*** Test Cases ***
Test Microsoft Edge
    New Browser    chromium    channel=msedge    headless=False
    New Page    https://robotmk.org
```

Possible values for `channel` include `chrome`, `chrome-beta`, `msedge`, `msedge-beta` and `msedge-dev`.  
Playwright then looks for the browser in the operating system's default installation location.

Links to the docs:

- [Playwright: Browser Channels](https://playwright.dev/docs/browsers#browser-channels)
- Browser Library: [New Browser](https://robotframework-browser.org/keywords/new-browser.html)

There are two things to keep in mind:

- `channel` **only works together with `chromium`**. Combining `firefox` with a `channel` makes the library fail with an error.
- The browser then no longer "belongs" to you alone, but is subject to updates, company policies and the system's extensions. What that means depends on what you actually want to find out – more on that below.

If you work exclusively with `channel`, you can skip downloading Playwright's browsers altogether: `rfbrowser init --skip-browsers`.

## Question 3: Which version?

With Playwright, the browser version is not a parameter of its own.  
Every Playwright version pins exactly which browser builds belong to it, and the Browser Library, in turn, is tied to one Playwright version:

```mermaid
flowchart LR
    BL["Browser Library 21.1.0"] --> PW["Playwright 1.65.1"]
    PW --> CR["Chromium 159"]
    PW --> FF["Firefox 159"]
    PW --> WK["WebKit 27.2"]
```

(As of December 2026.)

It follows that **the browser version is determined by the version of the Browser Library.**  
So a newer Chrome doesn't arrive through a browser update, but through a library update (and running `rfbrowser init` or `install` again).

### Where do the browsers live?

The Browser Library sets the environment variable `PLAYWRIGHT_BROWSERS_PATH` so that the browsers end up **inside the library package**, typically under:

```
<site-packages>/Browser/wrapper/node_modules/playwright-core/.local-browsers
```

This applies both to `rfbrowser init` and to `rfbrowser install` from the Batteries package.

- ⊕ The advantage: every Python environment has its own browsers in exactly the matching version. Two projects with different library versions don't get in each other's way.
- ⊖ The downside: every environment also brings its own few hundred megabytes.

## What this means for monitoring

This is where it becomes clear why Playwright's approach is a good fit for Robotmk.

In **monitoring**, a CRIT check must make a clear statement: "*The application has a problem.*"  
Not: "*The browser updated itself last night.*"

That is exactly what the version coupling from question 3 provides. With Robotmk, [RCC]({{< ref "/rcc-ultimate-tool/" >}}) builds the environment from `conda.yaml`, and `rfbrowser init` puts the browsers into exactly this environment.  
**The Browser Library version in `conda.yaml` therefore also determines the browser version**.

This leads to three practical rules:

### Rule 1: Install only the engine you need

For functional tests of a web application, one engine is almost always enough – and that's usually `chromium`, because most users browse with a Chromium-based browser.

You can install selectively:

```bash
rfbrowser init chromium
```

or, with [Browser Batteries]({{< ref "/browser-batteries/" >}}):

```bash
rfbrowser install chromium
```

> With **Robotmk**, I would even make this a rule.  
> Otherwise, every engine you don't need gets downloaded on every monitored host and with every rebuild of the environment.  
> That's why in `conda.yaml` I always put a specific browser after the command.

### Rule 2: On Linux, think of the system libraries

On Linux, the browsers need quite a few system libraries (fonts, graphics, audio). If they are missing, the browser simply won't start.

Playwright can install the dependencies through the distribution's package manager:

```bash
rfbrowser init --with-deps chromium
```

This requires root privileges.  
On production systems, you will therefore more likely handle this once via your configuration management than with every installation.

### Rule 3: `channel` only as a deliberate exception

There is one situation in which you deliberately give up reproducibility: when the actual question is *"Does our application work in the Edge our employees really use?"*

Then `channel=msedge` is exactly right – and a CRIT check after an Edge update is not a false alarm, but an **early warning**: the users' ticket would have come anyway.

All that matters is that you make this decision consciously and know whether a check is testing your application or your users' browser.

## Conclusion

At first glance, the Browser Library's browsers are a bit confusing: they carry the names of well-known browsers, but aren't quite them.  
At second glance, there is a very deliberate decision by Playwright behind this: **reproducibility over realism.**

If you keep the three questions apart, you have the topic under control:

| Question        | Setting                      | Default                   |
| --------------- | ---------------------------- | ------------------------- |
| Which engine?   | `browser=`                   | `chromium`                |
| Which build?    | `headless=`, `channel=`      | `chromium-headless-shell` |
| Which version?  | Version of the Browser Library | –                       |

For most cases, a simple rule of thumb is enough:

- **`chromium`** as the default – it covers the majority of real users.
- **`channel=chrome`** or **`channel=msedge`** when you specifically want to check the browser your users actually use.
- **`firefox`** and **`webkit`** when engine-specific issues really matter.

---

That's it – I hope this article helped you understand the Browser Library a little better.  
Do you have any questions I haven't answered here? Then feel free to send me a message or leave a comment.
