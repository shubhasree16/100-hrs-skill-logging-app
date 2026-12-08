# 100 Hours

A simple, premium-looking Android app for logging up to 100 hours of focused learning on any skill you choose. It runs entirely on your phone: no accounts, no logins, no network access, and your data never leaves the device.

## Features

- **Skills with a target.** Each skill has a goal of 100 hours by default, and you can edit the target at any time from the Home screen or the Library.
- **Quick logging.** Tap **+ Log** on a skill, pick a duration (+5, +15, +30, +60 minutes), and save. Times are in 5-minute steps and sessions are recorded as ending "now".
- **Undo.** After each log, an Undo message appears. Swipe it away to dismiss it.
- **Progress at a glance.** Each active skill shows a progress ring, hours done, hours to go, and a 7-day activity chart. Today and last-7-days totals sit at the top.
- **Focus by design.** Up to 3 skills can be Active at once. Everything else waits in **Parked**, and finished skills move to **Learnt**.
- **Library.** Three tabs (Active, Parked, Learnt). Edit targets, park or start skills, and see finish dates.
- **Automatic completion.** When a skill reaches its target it moves to Learnt right away, with a celebration card: **Start next skill** or **Keep going (+50h)**.
- **Milestones.** A short message at 10, 25, 50, and 75 hours.
- **Light and dark themes.** Switch with the sun/moon button in the top bar. Your choice is remembered.
- **Offline and private.** The network permission is removed in the build, and the Outfit font is bundled with the app.

## Design

- Warm neutral background with a teal accent.
- Outfit typeface.
- Outlined teal "+ Log" button, filled teal primary buttons, soft outward card shadows, rounded cards.
- App icon: a teal tile with a progress ring and "100" in Outfit.

## Tech

- A single-page web app (HTML, CSS, JavaScript) in `www/index.html`.
- Wrapped as an Android app with [Capacitor](https://capacitorjs.com/) 6.
- Data is stored as JSON in the app's local storage on the phone.
- Designed for Android 8 or newer.

## Project structure

```
www/
  index.html            the whole app: UI, logic, local storage
  fonts/                Outfit font files (400, 500, 600)
assets/                 app icon sources (icon-only, icon-foreground, icon-background)
docs/
  prototype.html        original clickable prototype
  screens/              prototype screenshots
.github/workflows/
  build-apk.yml         builds the APK on every push to main
capacitor.config.json   app id com.hundredhours.app, name "100 Hours"
package.json            Capacitor dependencies
```

The `android/` folder is generated during the build and is not committed.

## Get the APK

1. Push this repo to GitHub (branch `main`).
2. Open the **Actions** tab and the **Build APK** run. Use **Run workflow** to start it manually.
3. When it finishes, download the `100-hours-apk` artifact, unzip it, and copy `app-debug.apk` to your phone.
4. Allow installs from your browser or file manager when Android asks, then install.

The build is a debug APK signed with a debug key, which is fine for personal use. Installing a newer APK over the old one keeps your data. Uninstalling the app deletes its data.

## Try it in a browser

Open `www/index.html` in a desktop browser to try the app. Data is saved in that browser's local storage.

## Rules and defaults

- Default target: 100 hours per skill, editable.
- Maximum 3 active skills. Adding a skill beyond that puts it in Parked.
- "Keep going" returns the skill to Active and raises its target by 50 hours.
- Changing a target never deletes logged time. Lowering it to the hours already logged completes the skill.
- An hour means focused learning time.

## Not built yet

- Timer, with a notification and stop button
- Home-screen widget and daily reminder
- Editing or deleting past entries
- Changing the date and time of a session
- Renaming a skill
- Export and import backup
- Laptop sync (planned design: one append-only file per device, moved by a file-sync tool)

## Contributing workflow

Each change is delivered as its own branch (for example `feature/...` or `fix/...`) with one commit, so it can be reviewed in a pull request and merged into `main`.
