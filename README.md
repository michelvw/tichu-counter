# Tichu Counter

Score keeper for the Tichu card game, as a web app (PWA) and a native Android
app that share one Firebase backend, so players can follow each other's live
sessions across both.

| Part | Location | Stack | Docs |
| --- | --- | --- | --- |
| Progressive Web App | [`pwa/`](pwa/) | HTML, JavaScript, Vite (Firebase module) | [pwa/README.md](pwa/README.md) |
| Android app | repository root (`app/`, `gradle/`, `*.gradle.kts`) | Kotlin, Jetpack Compose | Android Studio or Google AI Studio |
| Firebase rules and config | repository root (`firestore.rules`, `firebase.json`, `firestore.test.js`) | Firestore | [DATA_MODEL.md](DATA_MODEL.md) |

**Try the PWA:** [michelvw.github.io/tichu-counter](https://michelvw.github.io/tichu-counter/)

## Layout

The Android project and the Firebase files stay at the repository root because
Google AI Studio expects them there. The PWA lives in `pwa/`, and its GitHub
Pages workflow (`.github/workflows/pages.yml`) builds from that folder and runs
only when `pwa/` changes.

## Keeping both apps in sync

Behaviour and data that both apps must follow are described in
[DATA_MODEL.md](DATA_MODEL.md). When changing one of them, check that document
and update the other app in the same pull request where possible.
