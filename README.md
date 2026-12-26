# Outreach — Passenger App

An Android app for passengers with disabilities who use a free accessible transportation service. Passengers see their weekly trip schedule, confirm attendance, and follow their driver on the map. It works together with the [Driver app](https://github.com/TaghreedLouz/Driver).

Built for the InterPal Outreach Project, 2023, as a team project.

![Android](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Language-Java-ED8B00?logo=openjdk&logoColor=white)
![Firebase](https://img.shields.io/badge/Backend-Firebase-FFCA28?logo=firebase&logoColor=black)
![Pattern](https://img.shields.io/badge/Pattern-MVP-5D9175)

## Features

- **Phone number login** with SMS verification code (Firebase Auth).
- **Home:** today's trip and the driver's live location on Google Maps.
- **Attendance:** confirm attendance for a trip and the pickup location, so the driver knows who to pick up.
- **Trip history** (archived journeys).
- **Notifications.**
- **Profile** with editing, plus settings, contact us, about us and onboarding.

## How the two apps work together

Both apps share one Firebase project (Cloud Firestore). The driver app publishes the driver's location and the trip schedule; this app reads them and writes the passenger's attendance back.

## Tech stack

| Library | Purpose |
|---|---|
| Firebase Auth | Phone login |
| Cloud Firestore, Realtime Database, Storage | Data, trips and profile images |
| Firebase Crashlytics, Analytics | Crash reports and analytics |
| Google Maps, Play Services Location, GeoFire | Maps and live location |
| Glide | Images |
| `pinview` | Verification code input |

## Architecture

Model-View-Presenter (MVP): each screen has an Activity or Fragment (view), a View interface and a Presenter that talks to Firebase.

```text
app/src/main/java/com/example/client/
├── Model/                 # data models
├── Ui/Activities/         # login, verification, main, history, profile, settings...
├── Ui/Fragments/          # home, attendance, notifications, profile
├── Ui/base_classes/       # base activity, fragment, presenter
└── adpters/
```

## Getting started

Open the project in Android Studio and run it on a device. To use your own Firebase project, replace `app/google-services.json`.
