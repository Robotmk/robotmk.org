---
draft: true
title: "Chromium, Firefox, WebKit: Welche Browser stecken in der Browser Library?"
# --- Italic subheading
lead: "Warum die Frage nach dem Browser eigentlich drei Fragen sind – und weshalb Dein installiertes Chrome nicht automatisch dazugehört"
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

Zwei Fragen höre ich in Workshops zur Browser Library mit großer Regelmäßigkeit.

Die erste kommt beim Setup: *"Warum lädt `rfbrowser init` drei Browser herunter? Ich habe doch längst Chrome installiert."*  
Die zweite etwas später: *"Kann ich damit auch Safari testen?"*

Beide Fragen klingen unterschiedlich, haben aber dieselbe Ursache: Wir denken bei "Browser" an ein **Programm**, das auf dem Rechner installiert ist. Playwright, das unter der Browser Library arbeitet, denkt an etwas ganz anderes.

Wer diesen Unterschied einmal verstanden hat, kann die meisten Fragen rund um die Browser der Library selbst beantworten.

<!--more-->

## Der Browser ist eine Abhängigkeit, kein Programm

Die [Browser Library](https://robotframework-browser.org) steuert den Browser nicht selbst, sondern über [Playwright](https://playwright.dev). (Wie diese Architektur aussieht, habe ich im Artikel [Browser Batteries]({{< ref "/browser-batteries/" >}}) beschrieben.)

Playwright spricht mit dem Browser über ein **Automatisierungsprotokoll**, und das muss exakt zur Browser-Version passen.

> **Info:** Ein Automatisierungsprotokoll ist die "Fernsteuerungs-Schnittstelle" eines Browsers. Chromium bringt mit dem *Chrome DevTools Protocol* (CDP) von Haus aus eine mit. Für Firefox und WebKit hat Playwright eigene Erweiterungen entwickelt, die nur in eigens gepatchten Builds funktionieren.

Playwright löst das radikal: Jede Playwright-Version bringt **genau die Browser-Builds mit, gegen die sie getestet wurde**. Der Browser wird damit zu einer Abhängigkeit, so wie ein Python-Paket – mit fester Version und unabhängig davon, was sonst auf dem Rechner installiert ist.

Damit zerfällt die scheinbar einfache Frage "Welcher Browser?" in **drei Fragen**, die man sauber auseinanderhalten sollte:

1. **Welche Engine?** – Chromium, Firefox oder WebKit
2. **Welcher Build?** – Playwrights eigener oder der installierte
3. **Welche Version?** – und wer darüber entscheidet

Fast jede Verwirrung, die mir begegnet, entsteht dadurch, dass diese drei Ebenen vermischt werden.

## Frage 1: Welche Engine?

Das Keyword `New Browser` kennt im Argument `browser` genau drei Werte. Der Default ist `chromium`.

| Wert       | Engine | steht stellvertretend für       |
| ---------- | ------ | ------------------------------- |
| `chromium` | Blink  | Chrome, Edge, Opera, Brave, ... |
| `firefox`  | Gecko  | Firefox                         |
| `webkit`   | WebKit | Safari                          |

> **Info:** Die Engine ist der Teil des Browsers, der HTML, CSS und JavaScript tatsächlich verarbeitet. Chrome, Edge und Opera sehen unterschiedlich aus, rendern Webseiten aber alle mit Blink, der Engine des Chromium-Projekts.

Playwright testet also nicht "den Chrome" oder "den Safari", sondern die Engine dahinter. Für die Fragen, die uns in Tests meistens interessieren – *Wird der Button angezeigt? Funktioniert das Formular?* – ist das genau die richtige Ebene.

Ein Test über alle drei Engines bleibt entsprechend kurz:

```robot
*** Settings ***
Library    Browser

*** Test Cases ***
Startseite In Allen Engines
    FOR    ${engine}    IN    chromium    firefox    webkit
        New Browser    ${engine}
        New Page    https://robotmk.org
        Get Title    *=    Robotmk
        Close Browser
    END
```

### Die Safari-Frage

Auf dieser Ebene erledigt sich auch die Safari-Frage: `webkit` startet einen von Playwright gebauten Browser aus dem aktuellen WebKit-Quellcode. Das ist die Engine von Safari, **aber nicht Safari selbst**. Den regulären Safari kann Playwright nicht steuern.

Das bringt einen unerwarteten Vorteil mit sich: WebKit läuft auch unter **Windows und Linux**. Du kannst also auf einem Windows-Host Darstellungsprobleme finden, die Safari-Nutzer hätten – ganz ohne Mac.

<!-- BILD: img/webkit-windows.png — Playwright-WebKit-Fenster (headless=False) mit robotmk.org auf einem Windows-Desktop. Title: "WebKit unter Windows: die Safari-Engine, aber nicht Safari" -->

Zwei Einschränkungen gibt es allerdings: Am nächsten an Safari ist WebKit laut Playwright-Doku **auf macOS**, weil einzelne Features vom Betriebssystem abhängen. Und der WebKit-Build ist oft *neuer* als der Safari, den Deine Nutzer gerade verwenden.

Für Firefox gilt dasselbe in abgeschwächter Form: Playwright verwendet einen **gepatchten Firefox-Build**, Rendering und JavaScript-Engine entsprechen aber dem regulären Firefox gleicher Version.

### Mobil heißt: emuliert

Auch mobile Geräte sind eine Frage der Engine, nicht des Geräts. Die Browser Library kann sie **emulieren**:

```robot
*** Test Cases ***
Als iPhone
    ${device}=    Get Device    iPhone 13
    New Browser    webkit
    New Context    &{device}
    New Page    https://robotmk.org
```

`Get Device` liefert Bildschirmgröße, User-Agent, Pixeldichte und Touch-Unterstützung; `New Context` übernimmt diese Werte. Darunter läuft aber weiterhin der Desktop-Browser. Für responsives Layout reicht das völlig – einen Browser auf einem echten Smartphone ersetzt es nicht.

<!-- BILD: img/device-emulation.png — robotmk.org im emulierten iPhone-Viewport (headless=False), ggf. nebeneinander mit der Desktop-Ansicht. Title: "Gleiche Engine, anderes Gerät: Emulation per Get Device" -->

## Frage 2: Welcher Build?

Bei Firefox und WebKit gibt es genau einen Build: den von Playwright. Bei `chromium` dagegen stecken hinter demselben Wert **drei verschiedene Builds** – und welcher davon startet, entscheiden zwei unscheinbare Argumente:

```mermaid
flowchart TD
    NB["New Browser    chromium"] --> CH{"channel gesetzt?"}
    CH -- "nein" --> HL{"headless?"}
    HL -- "True (Default)" --> SHELL["chromium-headless-shell<br/>(von Playwright)"]
    HL -- "False" --> CFT["Chrome for Testing<br/>(von Playwright)"]
    CH -- "chrome / msedge" --> SYS["installiertes Chrome / Edge<br/>(vom System)"]
```

### Chrome for Testing

Seit Playwright 1.57 steckt hinter `chromium` streng genommen gar kein Chromium mehr, sondern ein **Chrome for Testing**-Build: eine offizielle Chrome-Variante von Google, gedacht für Automatisierung. Sie aktualisiert sich nicht selbst, kennt kein Google-Konto und hat eine feste Versionsnummer.

<!-- BILD: img/chrome-for-testing.png — Chrome-for-Testing-Fenster mit der Infoleiste "Chrome for Testing ... is only for automated testing" bzw. chrome://version. Title: "Kein gewöhnliches Chrome: der Build, den Playwright mitbringt" -->

### Die Headless Shell – Dein eigentlicher Testbrowser

Hier liegt ein Punkt, den viele übersehen: `New Browser` startet standardmäßig mit `headless=True`. In diesem Fall verwendet Playwright gar nicht den vollen Browser, sondern die **`chromium-headless-shell`** – eine abgespeckte Variante ohne Oberfläche, die schneller startet und weniger Ressourcen braucht.

Das heißt: **Die meisten Testläufe sehen nie einen "richtigen" Chrome.** Lokal mit `headless=False` debuggst Du in Chrome for Testing, im Pipeline- oder Monitoring-Betrieb läuft die Headless Shell.

In aller Regel ist das kein Problem. Verhält sich ein Test headless aber anders als mit Fenster, ist das der erste Verdächtige. Mit `channel=chromium` erzwingst Du dann den vollen Browser im Headless-Modus.

Nebenbei relativiert das die Frage vom Anfang: `rfbrowser init` lädt nicht drei, sondern eigentlich **vier** Browser-Pakete herunter.

### Der installierte Browser per `channel`

Mit `channel` verlässt Du Playwrights Welt und verwendest den Browser des Systems:

```robot
*** Test Cases ***
Mit Microsoft Edge
    New Browser    chromium    channel=msedge
    New Page    https://robotmk.org
```

Mögliche Werte sind u. a. `chrome`, `chrome-beta`, `msedge`, `msedge-beta` und `msedge-dev`. `channel` funktioniert **nur zusammen mit `chromium`**, mit `firefox` oder `webkit` bricht die Library mit einem Fehler ab.

Damit gehört der Browser aber nicht mehr Dir allein: Auto-Updates, Gruppenrichtlinien und Erweiterungen des Systems wirken mit. Was das bedeutet, hängt davon ab, was Du eigentlich wissen willst – dazu gleich mehr.

## Frage 3: Welche Version – und wer entscheidet sie?

Die Browser-Version ist bei Playwright kein eigener Parameter. Sie ergibt sich aus einer Kette:

```mermaid
flowchart LR
    BL["Browser Library 21.1.0"] --> PW["Playwright 1.65.1"]
    PW --> CR["Chromium 159"]
    PW --> FF["Firefox 159"]
    PW --> WK["WebKit 27.2"]
```

(Stand Dezember 2026.)

Daraus folgt: **Die Browser-Version wählst Du über die Version der Browser Library.** Ein neuerer Chrome kommt nicht durch ein Browser-Update, sondern durch ein Library-Update und ein erneutes `rfbrowser init`.

Konsequenterweise liegen die Browser auch nicht in einem globalen Verzeichnis, sondern **im Library-Paket selbst**. Die Browser Library setzt `PLAYWRIGHT_BROWSERS_PATH` so, dass die Binaries hier landen:

```
<site-packages>/Browser/wrapper/node_modules/playwright-core/.local-browsers
```

<!-- BILD: img/local-browsers.png — Explorer/Finder-Ansicht des Ordners .local-browsers mit den Unterordnern chromium-*, chromium_headless_shell-*, firefox-*, webkit-*. Title: "Vier Browser im Library-Paket" -->

Das gilt für `rfbrowser init` ebenso wie für `rfbrowser install` aus dem Batteries-Paket. Jede Python-Umgebung hat damit ihre eigenen Browser in genau der passenden Version. Der Preis: ein paar hundert Megabyte pro Umgebung.

## Was das für das Monitoring bedeutet

An dieser Stelle laufen die drei Fragen zusammen – und es wird klar, warum Playwrights Ansatz für Robotmk so gut passt.

Im **Monitoring** muss ein roter Check eine klare Aussage haben: *Die Anwendung hat ein Problem.* Nicht: *Der Browser hat sich heute Nacht aktualisiert.*

Genau das liefert die Kette aus Frage 3. Bei Robotmk baut [RCC]({{< ref "/rcc-ultimate-tool/" >}}) das Environment aus der `conda.yaml`, und `rfbrowser init` legt die Browser in genau dieses Environment. **Die Version der Browser Library in der `conda.yaml` legt damit auch die Browser-Version fest** – auf jedem Host gleich, bis Du sie bewusst änderst.

Daraus ergeben sich drei praktische Regeln:

- **Nur die Engine installieren, die Du brauchst.** `rfbrowser init chromium` statt `rfbrowser init` spart auf jedem überwachten Host und bei jedem Neubau des Environments drei unnötige Downloads.
- **`chromium` als Default.** Der Großteil der Anwender ist mit einem Chromium-basierten Browser unterwegs; für funktionales Monitoring reicht eine Engine fast immer.
- **Unter Linux an die Systembibliotheken denken.** Fehlen Fonts oder Grafikbibliotheken, startet der Browser schlicht nicht. `rfbrowser init --with-deps chromium` installiert sie nach, braucht dafür aber Root-Rechte – auf Produktionssystemen also eher ein Fall fürs Konfigurationsmanagement.

### Die bewusste Ausnahme: `channel`

Es gibt eine Situation, in der Du die Reproduzierbarkeit absichtlich aufgibst: wenn die eigentliche Frage lautet *"Funktioniert unsere Anwendung in dem Edge, den unsere Mitarbeitenden wirklich benutzen?"*

Dann ist `channel=msedge` genau richtig – und ein roter Check nach einem Edge-Update ist kein Fehlalarm, sondern eine **Frühwarnung**: Das nächste Ticket der Anwender wäre ohnehin gekommen.

Wichtig ist nur, dass Du diese Entscheidung bewusst triffst und weißt, welche der beiden Fragen ein Check beantwortet.

## Fazit

Die Browser der Browser Library wirken auf den ersten Blick verwirrend: Sie tragen die Namen bekannter Browser, sind es aber nicht ganz. Dahinter steht eine klare Entscheidung von Playwright: **Reproduzierbarkeit vor Realismus.**

Wer die drei Fragen auseinanderhält, hat das Thema im Griff:

| Frage         | Stellschraube                 | Default                   |
| ------------- | ----------------------------- | ------------------------- |
| Welche Engine? | `browser=`                   | `chromium`                |
| Welcher Build? | `headless=`, `channel=`      | `chromium-headless-shell` |
| Welche Version? | Version der Browser Library | –                         |

Mich würde interessieren: Testest bzw. überwachst Du gegen mehrere Engines – oder hat sich `chromium` bei Dir als einziger Browser durchgesetzt? Und hast Du `channel` schon bewusst als Frühwarnsystem eingesetzt? Schreib es gern in die Kommentare.
