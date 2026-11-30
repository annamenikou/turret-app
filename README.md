# Turret Training — Field Reference App

> **Simple things, done well, save lives.**

A mobile-first, offline-capable web app (PWA) for [Turret Training Ltd](https://www.turretmedtraining.com), a UK security and pre-hospital trauma training company.

**Intended purpose:** a memory aid summarising Turret Training's C-ABCDE course content for trained responders. It does not process patient information or make recommendations.

Live (pre-release): https://turrettraining.netlify.app
Planned address: `app.turretmedtraining.com`

---

## Why it's built this way

When someone is injured, a responder needs the right protocol in seconds, often with poor or no signal. Three rules guide every decision:

- **Offline-first.** Every page, image and font is saved on the phone on first visit.
- **Fast and legible.** Large text and touch targets, high contrast, no clutter.
- **Simple.** Plain HTML, CSS and a little JavaScript. No framework, no build step, no server, nothing to break in the field.

---

## Features

- **C-ABCDE emergency guides:** six guide pages, each with its own accent colour and a shared layout.
- **Navigation spine:** a `C · A · B · C · D · E` bar on every guide, highlighting the current step by position, so the two Cs never clash.
- **Scene & safety panel:** shown at the top of the emergency guide menu, before C-ABCDE.
- **Installable:** add to the home screen on iPhone and Android; opens full screen with the Turret icon.
- **Works offline:** via a service worker (`sw.js`).
- **Safety messaging:** a first-launch notice that must be acknowledged, plus a safety and version footer on every guide page.
- **In-app contact page:** works offline, with a pre-filled "Report an error" email for content corrections.
- **No data collected:** no accounts, analytics, cookies or third-party requests.

---

## File structure

```
index.html                 Home page, first-launch notice
manifest.json              App name, icons and colours (makes it installable)
sw.js                      Service worker (offline support)
full_emergency_guide.pdf   Full guide, saved for offline use
fonts/
  fonts.css                @font-face rules for Jura
  jura-400.woff2 … jura-700.woff2
Images/                    Logos, page images and app icons
Pages/
  emergency.html           C-ABCDE menu + scene & safety panel
  aboutus.html
  d13resources.html
  contact.html             In-app contact and error reporting
  guides/
    catastrophic_bleeding.html
    airway.html
    breathing.html
    circulation.html
    disability.html
    exposure.html
```

Each HTML page is self-contained: its styles are inside the page. A change that applies to every page (for example the head tags) is made on each page.

---

## The C-ABCDE guides

| Step | Page | Focus | Accent |
|------|------|-------|--------|
| **C** | `Pages/guides/catastrophic_bleeding.html` | Catastrophic bleeding | Red `#d92d20` |
| **A** | `Pages/guides/airway.html` | Airway | Amber `#b45309` |
| **B** | `Pages/guides/breathing.html` | Breathing | Blue `#175cd3` |
| **C** | `Pages/guides/circulation.html` | Circulation | Crimson `#9f1239` |
| **D** | `Pages/guides/disability.html` | Disability | Purple `#6941c6` |
| **E** | `Pages/guides/exposure.html` | Exposure / evacuation | Green `#067647` |

---

## Design system

- **Typeface:** Jura (400–700), self-hosted in `fonts/`. Licensed under the SIL Open Font License.
- **Core colours:** navy `#14263d` (text, top bar), background `#f5f6f8`, surface `#ffffff`, muted `#5b6672`, lines `#e4e7ec`.
- **Layout:** content column max 640px, 16px side padding, 14px corner radius, 17px base text.

---

## How offline works

`sw.js` does three things:

1. **Install:** downloads every file in `FILES_TO_CACHE` and saves it in a cache called `turret-cache`.
2. **Activate:** deletes any older caches.
3. **Fetch:** serves the saved copy instantly, and if there's signal, fetches the latest version in the background and replaces the saved copy. Updates show the next time a page is opened.

**Rules for changes:**

- **Editing an existing page or image:** just push. No change to `sw.js` needed.
- **Adding, renaming or deleting a file:** update the `FILES_TO_CACHE` list in `sw.js`. If a path in the list is wrong, the whole install fails and nothing is saved offline.
- **The cache name never needs to change.**
- **Urgent clinical corrections:** phones show the old version once more, then the new one. Ask users to open the app twice.

> **iPhone note:** an app added to the home screen has its own storage, separate from Safari. It saves its files the first time it's opened from the home screen **with signal**.

---

## Local development

1. Clone the repo and open the folder in VS Code.
2. Install the **Live Server** extension (Ritwick Dey), right-click `index.html` → **Open with Live Server**.
3. In Chrome DevTools → **Application → Service workers**, tick **Update on reload** so the service worker doesn't serve stale files while you edit.
4. To test offline: tick **Offline** in the same panel and click through every page.

The browser console will show a WebSocket error when offline on Live Server. That comes from Live Server's auto-refresh and can be ignored.

---

## Deployment

- Hosted on **Netlify**, deployed automatically from the `main` branch on GitHub.
- **Pretty URLs must stay OFF** (Site configuration → Build & deploy → Post processing). If it's on, Netlify rewrites links to remove `.html`, and the offline cache stops matching.
- To check a deploy before it's live, use the deploy's own preview link from the Netlify **Deploys** page.

### Release checklist

- [ ] Every page opens in airplane mode on a real iPhone and Android phone
- [ ] All links and the C·A·B·C·D·E bar go to the right pages
- [ ] `FILES_TO_CACHE` in `sw.js` matches the files in the repo
- [ ] Clinical lead has approved any content changes
- [ ] Version and review date in the guide footers are updated

---

## Roadmap

- [x] Installable (manifest + icons)
- [x] Self-hosted font
- [x] Offline support (service worker), tested on iPhone
- [x] First-launch safety notice and guide footers
- [x] In-app contact page
- [ ] Move to `app.turretmedtraining.com`
- [ ] Fill all clinical content from the D13 course materials
- [ ] Clinical lead review and sign-off (version 1.0)
- [ ] Full disclaimer page (once wording is approved by Turret)
- [ ] Pilot with Turret students
- [ ] Optional: App Store and Google Play versions

---

## ⚠️ Medical disclaimer

This app is a **memory aid for trained responders**, built from Turret Training course materials. It is **not** a substitute for training, clinical judgement or professional medical direction. Only carry out interventions you are trained and competent to perform. **In an emergency, call 999.**

---

## Licence & ownership

Content and branding © Turret Training Ltd. All rights reserved unless stated otherwise.
Jura font © The Jura Project Authors, SIL Open Font License 1.1.
