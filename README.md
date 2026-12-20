# Salah Window

Android app for the five daily prayers — **deadline defense**, honest On Time / Late / Missed / Qada logging, offline-first, no ads.

**Package:** `com.salahtracker` · **Needs:** Android 8.0 or newer  
**This repository** hosts public **release binaries** and a short project description only. Application source is maintained privately.

## Download

Get the latest signed APK from **[Releases](https://github.com/m-d-nabeel/SalahWindow/releases)**.

Install notes:
- Allow install from the browser/file manager when prompted.
- Save a backup (Settings → Backup & Data) before upgrading across major changes.
- Exact alarms / OEM battery settings may need a one-time allow so deadline alerts fire.

**Updates:** the app has no internet access, so it cannot tell you when a new version is out. Watch this repository's releases on GitHub, or add it to [Obtainium](https://github.com/ImranR98/Obtainium), which checks GitHub releases and installs updates for you.

**Check a download:** every release is signed with the same key. Its certificate SHA-256 is  
`2A:09:A6:D1:D7:DF:B4:06:10:D0:35:84:7A:EC:9B:CB:BC:DA:5F:8D:35:A0:6F:CF:0B:D9:76:84:AC:9B:AA:A2`  
(`apksigner verify --print-certs <file>.apk`). Android only installs an update over the app when the key matches.

## What it does

- **Ends In** — counts down to the *end* of the current prayer's time, not only to the next one's start.
- **Deadline defense** — alerts when a prayer's time starts, 20 and 10 minutes before it ends (the last one a ringing alarm), and when it has ended. Mark **Prayed** or **In Jama'ah** straight from the notification.
- **Honest log** — On Time / Late / Missed / Qada, Jama'ah and Rawatib, on a Hijri month grid; optional day notes and Muḥāsabah reflection; weekly and monthly reports. No scores, points or streaks.
- **Prayer Times** — the day's timetable under a sky that follows the sun (or a deeper sky, in Settings), with Qibla, sunrise and Qiyam times. Share today's timetable, or Ramadan's Suhoor and Iftar times as an image.
- **Places** — detect your location with one tap, or search 170,000+ towns built into the app. Save places and switch between them in one tap; keep a list of your mosques with their jama'ah and Jumu'ah times.
- **Fridays** — Jumu'ah or Dhuhr, your choice. The day's sunnahs on the Tracker, each in its time: ghusl, Sūrat al-Kahf, coming early to Jumu'ah, salawāt, du'ā' in the last hour. Tap one when it's done; nothing is counted. Reminders to leave for Jumu'ah, for al-Kahf and for the last hour (silence them in Android's notification settings).
- **Prayer times only** — turn tracking off and the app is a timetable with reminders: no marks, no Missed, and an optional short beep when a prayer's time is nearly over. Turn it back on and the days in between stay blank.
- **Travel mode** (Qasr), **exemption** (pauses alarms for menstruation / postpartum), and an optional **night prayer** reminder.
- **Widgets** — Ends In, Today's five prayers, and Prayer Times in two sizes.
- **Alarm sounds** — recorded sounds (birdsong, rooster, alarm clock, digital beep), vibrate, silent, a phone alarm sound or your own file. No musical Adhan.
- **Hadith** — short Sahih / Hasan narrations and Qur'an verses with their sources, matched to the moment.
- **Backups** — to a folder you choose, by hand or automatically once a day; restore with one-tap undo. Automatic backups keep a history (every day of the last week, then one a week, a month and a year); backups you save by name are never removed.
- Geometric UI only (no animate beings in icons).

## Privacy

Everything works offline: the app has no internet permission, no ads and no trackers, reads your location only when you tap Detect or open the app, never in the background (kept to about 1 km, never sent anywhere), and finds places from a list built into the app. Your records stay on your phone unless you save a backup elsewhere. See [Privacy Policy](PRIVACY.md).

## License

See [LICENSE](LICENSE). The repository text is MIT-licensed.  
**Release APKs** are provided for personal use; redistribution of modified binaries is not granted unless a later notice says otherwise.

Place names: [GeoNames](https://www.geonames.org), CC BY 4.0.
