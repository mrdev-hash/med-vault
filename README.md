# MedVault

**A private, offline-first Android app that keeps a family's medical profiles, reports and medicine alarms in one place.**

Built with React Native and Expo. Available in English and Malayalam.

![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)
![Expo SDK](https://img.shields.io/badge/Expo-SDK%2058-000020?logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-61DAFB?logo=react&logoColor=black)
![Storage](https://img.shields.io/badge/data-stays%20on%20device-0F766E)

---

## Why MedVault

Keeping track of prescriptions, lab results and daily medicines for several family members usually means a messy gallery, scattered paper and missed doses. MedVault puts it all in one app that works without an account or an internet connection, and keeps the data on the phone.

## Screenshots

| Alarms | People | Reports | Medicine scan |
| :---: | :---: | :---: | :---: |
| ![Alarms](docs/screenshots/alarms.jpg) | ![People](docs/screenshots/people.jpg) | ![Reports](docs/screenshots/reports.jpg) | ![Scan](docs/screenshots/scan.jpg) |

## Features

### Medicine alarms
- Set one or more times per medicine, on any days of the week.
- Alarms ring even when the app is closed.
- Home screen shows the next dose with a live countdown and today's progress.
- Tick off each dose as taken; missed doses are flagged.
- 7-day chart of how consistently doses were taken.
- Choose the alarm tone per medicine: built-in tones, the phone's default sound, or your own song through three "My music" slots.

### Family profiles
- One profile per person with photo, phone, date of birth, blood group, allergies, doctor and emergency contact.
- Health details: gender, diabetes type, blood pressure and common conditions, shown as quick tags.
- One-tap call, emergency call and a shareable medical card.
- Search across profiles.

### Medical reports
- Attach photos or PDFs, sorted into folders: one per person, plus an "All" view.
- Reports are grouped by month and filtered by type: lab, prescription, imaging, vaccine, other.
- Open PDFs in the phone's own viewer, view images full screen, edit or delete with a long press.

### Medicine scan
- Photograph a prescription, strip or box and get a list of the medicines found, what each is generally used for, how to take it and suggested times.
- Turn any result into an alarm in one tap.
- Reading is automatic and can be wrong, so every result carries a reminder to confirm with a doctor or pharmacist.

### Everything else
- Full English and Malayalam interface, switchable at any time.
- App lock with fingerprint or screen lock.
- Welcome screen on first launch.
- Delete-all-data option that also cancels every scheduled alarm.

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | React Native, Expo SDK 58 |
| Navigation | React Navigation (native stack and bottom tabs) |
| Storage | AsyncStorage for data, app document folder for photos and PDFs |
| Alarms | expo-notifications with per-tone Android channels |
| Media | expo-image-picker, expo-document-picker, expo-audio |
| Security | expo-local-authentication |
| UI | expo-linear-gradient, Ionicons, React Native Animated |
| Scan | Gemini API (free tier) |
| Build | EAS Build (Android APK) |

## Project structure

```
App.js                      Navigation, welcome screen, app lock
src/
  store.js                  App data and settings, saved to the device
  i18n.js                   English and Malayalam text
  notifications.js          Alarm scheduling and Android channels
  tones.js                  Alarm tones and "My music" slots
  scanner.js                Medicine photo reading
  health.js, dates.js       Health options, report types, date helpers
  files.js                  Saving and opening PDFs and images
  lock.js                   Fingerprint and screen-lock handling
  ui.js, theme.js, kb.js    Shared components, colours, keyboard handling
  screens/
    AlarmsScreen.js         Home: next dose, today's schedule, weekly chart
    ProfilesScreen.js       People list and search
    ProfileFormScreen.js    Add or edit a person
    ProfileDetailScreen.js  Profile, reports and medicines for one person
    ReportsScreen.js        Folders, month groups and filters
    ReportFormScreen.js     Add or edit a report
    ReminderFormScreen.js   Create or edit an alarm
    ScanScreen.js           Medicine photo scan
    SettingsScreen.js       Language, tones, scan key, lock, data
assets/                     App icons and alarm tones
```

## Getting started

### Requirements
- Node.js 18 or newer
- An Android phone with the Expo Go app, or an Android emulator

### Run locally

```bash
git clone https://github.com/<your-username>/medvault.git
cd medvault
npm install
npx expo start --tunnel
```

Scan the QR code with Expo Go. In Expo Go the phone's default sound is used for alarms; the custom tones play in an installed build.

### Enable the medicine scan

1. Create a free key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey).
2. In the app, open **Settings** and paste it into **Scan API key**.

The key is stored only on the phone and is never part of the source code.

### Build an installable APK

```bash
npm install -g eas-cli
eas login
eas build:configure
eas build -p android --profile preview
```

Alarm tones are registered in `app.json` through the `expo-notifications` plugin:

```json
"plugins": [
  ["expo-notifications", {
    "sounds": [
      "./assets/sounds/chime.wav",
      "./assets/sounds/alarm.wav",
      "./assets/sounds/melody.wav",
      "./assets/sounds/soft.wav"
    ]
  }]
]
```

## Privacy

- No account, no backend, no analytics.
- Profiles, reports and alarms are stored on the device only.
- The only data that leaves the phone is a photo you choose to scan, which is sent to the reading service to be processed.
- You can wipe everything from **Settings > Delete all data**.

## Disclaimer

MedVault is a record-keeping and reminder tool. It does not give medical advice and does not replace a doctor or pharmacist. Always check medicine names, doses and timings with a qualified professional.
