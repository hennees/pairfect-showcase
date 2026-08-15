# Pairfect

An app for two people: a shared memory album, a map of the places you have
been, plans, and small daily rituals. Own project, built alongside a full-time
master's degree and a job, since October 2025.

**Description only.** It is a commercial product with subscription
infrastructure, so the repository stays private. One component has been
extracted and open-sourced, see below.

<p align="center">
  <img src="docs/screenshots/01.png" width="150">
  <img src="docs/screenshots/02.png" width="150">
  <img src="docs/screenshots/03.png" width="150">
  <img src="docs/screenshots/04.png" width="150">
  <img src="docs/screenshots/05.png" width="150">
</p>
<p align="center">
  <img src="docs/screenshots/06.png" width="150">
  <img src="docs/screenshots/07.png" width="150">
  <img src="docs/screenshots/08.png" width="150">
  <img src="docs/screenshots/09.png" width="150">
</p>

<p align="center"><sub>Onboarding · the shared dashboard · a memory with video and place · the daily question · plans and dreams · calendar with quick actions · the 3D map of places visited · pairing in dark theme · the invite screen</sub></p>

<p align="center"><sub><i>Names, addresses and pairing codes are redacted in these screenshots.</i></sub></p>

## Scale

Measured from the repository, not estimated.

| | |
|---|---|
| Dart files in `lib/` | 266 |
| Lines of Dart | approx. 78,200 |
| Feature modules | 11 |
| Cloud Functions (TypeScript) | 24 files, approx. 3,450 lines |
| Test files | 22 |
| Commits | 493 |
| Period | October 2025 to July 2026, nine months |

Built solo, from architecture through interface and backend to an automated
release pipeline.

## Architecture

Clean architecture per feature, each module split into `data`, `domain` and
`presentation`. Dependencies point inwards, so a feature's business rules do
not know that Firestore exists.

```
lib/
├── core/       theme, i18n, navigation, notifications, security,
│               privacy, subscription, location, moderation
└── features/   auth, memories, map, plans, calendar, dashboard,
                profile, onboarding, events, bucket_list, legal
```

**Backend** is serverless on Firebase: Auth, Firestore, Storage, Messaging,
App Check, and Cloud Functions on Node with TypeScript.

**Platform features** include iOS home-screen widgets via WidgetKit, offline
map downloads and a journey player on Mapbox, and subscriptions through
RevenueCat with the entitlement shared across the pair.

## Two decisions worth explaining

**Photos are stripped of metadata before upload, always.** A photo carries
EXIF GPS, which for most people means their home address. Both partners share
the album, so the coordinates are not secret between them, but the file header
would outlive the app and leak through every download URL. Stripping happens
unconditionally on upload, independently of whether the user accepted the
in-app suggestion to tag a location.

That component is extracted and open source:
**[exif_scrubber](https://github.com/hennees/exif_scrubber)**.

**The app lock is a UI gate, and the documentation says so.** It swaps the
widget tree for a lock screen and requires biometric verification to return.
It does not encrypt anything. Confidentiality of locally persisted data rests
on OS disk encryption, which means the lock is no defence against a rooted or
jailbroken device or forensic access. Writing that limitation into the code
comment mattered more to me than the feature looking stronger than it is.

## Privacy and data protection

GDPR data export and atomic account deletion as Cloud Functions, EXIF
scrubbing on upload, biometric app lock, App Check, server-validated
single-use pairing tokens, rate limiting, and storage quotas.

## Stack

Flutter, Dart, Firebase, TypeScript Cloud Functions, RevenueCat, Mapbox,
WidgetKit, GitHub Actions.

## Access

The source is private. I am happy to walk through it on a call, or to give
read access to a specific reviewer on request.
