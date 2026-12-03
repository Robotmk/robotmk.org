---
draft: true
title: "Chromium, Firefox, WebKit: Welche Browser stecken in der Browser Library?"
# --- Italic subheading
lead: "Die wichtigsten Fragen zu den Browsern von Playwright – und warum Dein installiertes Chrome nicht automatisch dabei ist"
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

Wer zum ersten Mal `rfbrowser init` aufruft, wundert sich meistens über zwei Dinge: Es dauert lange, und es werden gleich **drei Browser** heruntergeladen. *Ich habe doch längst Chrome installiert – wozu das Ganze?*

Genau diese Frage höre ich in Workshops immer wieder, meist gefolgt von: *"Und kann ich damit auch Safari testen?"*

In diesem Artikel beantworte ich die Fragen, die Du Dir wahrscheinlich stellst, wenn Du mit der Browser Library anfängst.

<!--more-->

## Warum bringt die Browser Library eigene Browser mit?

Die [Browser Library](https://robotframework-browser.org) steuert den Browser nicht selbst, sondern über [Playwright](https://playwright.dev). (Wie diese Architektur aussieht, habe ich im Artikel [Browser Batteries]({{< ref "/browser-batteries/" >}}) beschrieben.)

Playwright wiederum spricht mit dem Browser über ein **Automatisierungsprotokoll**. Damit das zuverlässig funktioniert, liefert Playwright zu jeder Version genau die Browser-Builds mit, gegen die diese Version getestet wurde.

> **Info:** Ein Automatisierungsprotokoll ist die "Fernsteuerungs-Schnittstelle" eines Browsers. Chromium bringt mit dem *Chrome DevTools Protocol* (CDP) von Haus aus eine mit. Für Firefox und WebKit hat Playwright eigene Erweiterungen entwickelt – und genau deshalb funktionieren dort nur die gepatchten Builds.

Die Konsequenz: Der Browser ist bei der Browser Library **kein Systembestandteil, sondern eine Abhängigkeit** – so wie ein Python-Paket. Er wird mit einer bestimmten Version installiert, unabhängig davon, was sonst auf dem Rechner liegt.

## Drei Engines, nicht drei Browser

Das Keyword `New Browser` kennt im Argument `browser` genau drei Werte:

| Wert       | Engine         | steht stellvertretend für       |
| ---------- | -------------- | ------------------------------- |
| `chromium` | Blink          | Chrome, Edge, Opera, Brave, ... |
| `firefox`  | Gecko          | Firefox                         |
| `webkit`   | WebKit         | Safari                          |

Der Default ist `chromium`.

Wichtig ist das Wort **Engine**: Playwright testet nicht "den Chrome" oder "den Safari", sondern die Rendering-Engine dahinter. Für die meisten Fragen ("Wird der Button angezeigt? Funktioniert das Formular?") ist das genau die richtige Ebene.

Ein Test, der alle drei Engines nacheinander durchläuft, ist entsprechend kurz:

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

## Ist "chromium" dasselbe wie mein Chrome?

Fast – aber eben nur fast.

Seit Playwright 1.57 ist hinter `chromium` streng genommen gar kein Chromium mehr, sondern ein **Chrome for Testing**-Build. Das ist eine offizielle Google-Variante von Chrome, die speziell für automatisierte Tests gedacht ist: ohne Auto-Update, ohne Google-Konto-Integration, mit fester Versionsnummer.

Dein installiertes Google Chrome dagegen aktualisiert sich selbst, unterliegt ggf. Gruppenrichtlinien Deines Unternehmens und hat einen eigenen Release-Zyklus.

> **Info:** Chromium ist das Open-Source-Projekt, auf dem Chrome, Edge, Opera und viele andere aufbauen. "Chrome for Testing" ist ein Chrome-Build von Google, der sich für Automatisierung eignet, weil er sich nicht selbst aktualisiert.

### Und was ist mit "headless"?

`New Browser` startet standardmäßig mit `headless=True`, also ohne sichtbares Fenster. In diesem Fall verwendet Playwright gar nicht den vollen Browser, sondern die **`chromium-headless-shell`** – eine abgespeckte Variante ohne Benutzeroberfläche, die schneller startet und weniger Ressourcen braucht.

Das erklärt übrigens, warum `rfbrowser init` nicht nur drei, sondern eigentlich vier Browser-Pakete herunterlädt.

In seltenen Fällen verhält sich die Headless Shell anders als der "echte" Browser. Wenn Du so einen Fall hast, kannst Du mit `channel=chromium` den vollen Browser im Headless-Modus erzwingen.

## Kann ich mein installiertes Chrome oder Edge verwenden?

Ja – dafür gibt es das Argument `channel`:

```robot
*** Test Cases ***
Mit Microsoft Edge
    New Browser    chromium    channel=msedge    headless=False
    New Page    https://robotmk.org
```

Mögliche Werte sind u. a. `chrome`, `chrome-beta`, `msedge`, `msedge-beta` und `msedge-dev`. Playwright sucht den Browser dann am Standard-Installationsort des Betriebssystems.

Zwei Dinge solltest Du dabei wissen:

- `channel` funktioniert **nur zusammen mit `chromium`**. Ein `firefox` mit `channel` lässt die Library mit einem Fehler abbrechen.
- Der Browser gehört dann nicht mehr Dir allein: Updates, Unternehmensrichtlinien und Erweiterungen des Systems wirken mit. Das kann gewollt sein ("Funktioniert unsere Anwendung im Edge, den die Mitarbeitenden wirklich benutzen?") – oder eine Quelle schwer reproduzierbarer Fehler.

Wenn Du ausschließlich mit `channel` arbeitest, kannst Du Dir den Download der Playwright-Browser übrigens sparen: `rfbrowser init --skip-browsers`.

## Ist das der Firefox, den ich kenne?

Nein. Playwright verwendet einen **gepatchten Firefox-Build**. Ein regulär installierter Firefox lässt sich nicht verwenden, weil die nötigen Erweiterungen am Automatisierungsprotokoll fehlen.

Für Deine Tests spielt das in der Praxis kaum eine Rolle: Rendering und JavaScript-Engine sind dieselben wie im regulären Firefox gleicher Version.

## Und kann ich damit Safari testen?

Das ist die Frage, die am häufigsten kommt – und die Antwort ist ein **"jein"**.

Der Wert `webkit` startet einen von Playwright gebauten Browser auf Basis des aktuellen WebKit-Quellcodes. Das ist dieselbe Engine, die auch in Safari steckt. **Safari selbst ist es aber nicht**, und den regulären Safari kann Playwright nicht steuern.

Das hat ein paar Konsequenzen:

- WebKit läuft auch unter **Windows und Linux**. Du kannst also auf einem Windows-Host Probleme finden, die Safari-Nutzer hätten – ohne einen Mac.
- Am nächsten an Safari bist Du laut Playwright-Doku aber **auf macOS**, weil einzelne Features vom Betriebssystem abhängen.
- Der WebKit-Build ist oft *neuer* als der Safari, den Deine Nutzer gerade verwenden.

➡️ Für "Rendert unsere Seite in der Safari-Engine korrekt?" ist `webkit` gut geeignet. Für "Funktioniert unsere Seite im Safari auf dem iPhone von Frau Müller?" nicht.

## Welche Browser-Version habe ich eigentlich?

Jede Playwright-Version legt exakt fest, welche Browser-Builds dazu gehören. Die Browser Library wiederum ist an eine Playwright-Version gekoppelt.

Stand Dezember 2026 sieht das so aus:

- **Browser Library 21.1.0** wurde mit **Playwright 1.65.1** getestet.
- Playwright 1.65.1 bringt **Chromium 159**, **Firefox 159** und **WebKit 27.2** mit.

Daraus folgt: **Die Browser-Version wählst Du über die Version der Browser Library.** Ein neuerer Chrome kommt nicht durch ein Browser-Update, sondern durch ein Library-Update (und ein erneutes `rfbrowser init`).

Das klingt zunächst unflexibel. In der Praxis ist es aber genau das, was man im Monitoring haben will: Ein Test, der heute grün ist, wird morgen nicht rot, nur weil sich nachts der Browser aktualisiert hat.

## Wo liegen die Browser?

Nicht dort, wo Du sie vielleicht suchst. Die Browser Library setzt die Umgebungsvariable `PLAYWRIGHT_BROWSERS_PATH` so, dass die Browser **innerhalb des Library-Pakets** landen, typischerweise unter:

```
<site-packages>/Browser/wrapper/node_modules/playwright-core/.local-browsers
```

Das gilt sowohl für `rfbrowser init` als auch für `rfbrowser install` aus dem Batteries-Paket.

Der Vorteil: Jede Python-Umgebung hat ihre eigenen Browser in genau der passenden Version. Zwei Projekte mit unterschiedlichen Library-Versionen kommen sich nicht in die Quere.

Der Nachteil: Jede Umgebung bringt eben auch ihre eigenen paar hundert Megabyte mit.

## Brauche ich alle drei?

In den allermeisten Fällen: **nein.**

Für funktionale Tests einer Webanwendung reicht fast immer eine Engine – und das ist dann in der Regel `chromium`, weil der Großteil der Anwender in einem Chromium-basierten Browser unterwegs ist.

Installieren kannst Du gezielt:

```bash
rfbrowser init chromium
```

bzw. mit Browser Batteries:

```bash
rfbrowser install chromium
```

Bei **Robotmk** würde ich das sogar zur Regel machen. Jede Engine, die Du nicht brauchst, wird sonst auf jedem überwachten Host und bei jedem Neubau des Environments mitgeladen. In der `conda.yaml` gehört deshalb immer ein konkreter Browser hinter den Befehl.

## Was ist mit Linux und fehlenden Bibliotheken?

Unter Linux brauchen die Browser eine ganze Reihe von Systembibliotheken (Fonts, Grafik, Audio). Fehlen diese, startet der Browser schlicht nicht.

Playwright kann die Abhängigkeiten über den Paketmanager der Distribution nachinstallieren:

```bash
rfbrowser init --with-deps chromium
```

Dafür sind Root-Rechte nötig. Auf Produktionssystemen wirst Du das deshalb eher einmalig über Dein Konfigurationsmanagement erledigen als bei jeder Installation.

## Und mobile Browser?

Die Browser Library kann mobile Geräte **emulieren**:

```robot
*** Test Cases ***
Als iPhone
    ${device}=    Get Device    iPhone 13
    New Browser    webkit
    New Context    &{device}
    New Page    https://robotmk.org
```

`Get Device` liefert Bildschirmgröße, User-Agent, Pixeldichte und Touch-Unterstützung des Geräts; `New Context` übernimmt diese Werte.

Dabei läuft aber weiterhin der Desktop-Browser – nur mit anderen Rahmenbedingungen. Für responsives Layout und mobile Navigation ist das sehr brauchbar. Einen echten Browser auf einem echten Smartphone ersetzt es nicht.

## Fazit

Die Browser der Browser Library sind auf den ersten Blick etwas verwirrend: Sie heißen wie bekannte Browser, sind es aber nicht ganz. Auf den zweiten Blick steckt dahinter eine sehr bewusste Entscheidung von Playwright: **Reproduzierbarkeit vor Realismus.**

Für die meisten Fälle reicht dabei eine einfache Faustregel:

- **`chromium`** als Standard – das deckt den Großteil der realen Nutzer ab.
- **`channel=chrome`** oder **`channel=msedge`**, wenn Du gezielt den Browser prüfen willst, den Deine Anwender tatsächlich verwenden.
- **`firefox`** und **`webkit`**, wenn Engine-spezifische Probleme eine echte Rolle spielen.

Mich würde interessieren: Testest Du in Deinen Projekten gegen mehrere Engines – oder hat sich `chromium` bei Dir als einziger Browser durchgesetzt? Schreib es gern in die Kommentare.
