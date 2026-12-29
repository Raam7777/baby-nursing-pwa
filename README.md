# Baby Nursing Tracker

A Hebrew, right-to-left progressive web app for logging breastfeeding sessions and a baby's wet and dirty diapers. It runs in the browser, works offline after the first visit, and can be installed on a phone home screen.

The interface is in Hebrew. All data stays on the device in `localStorage`. There is no account, server, or cloud sync.

## What it does

### Log a feeding

Each session records:

- Date and time
- Duration on the right breast and the left breast
- Pause time between sides
- Which side was used last
- Whether the baby peed and/or pooped
- A short note (up to 200 characters)

Timers run for one side at a time. Start the right or left timer, stop it when that side is done, then start the other side if needed. A session can be saved after one side only. Reset clears a timer that was started by mistake. Saving is blocked while a timer is still running, and at least one side must have a recorded duration.

An in-progress session is saved as a draft, so closing or refreshing the page does not lose the timers.

### Review the week

The home screen shows today's date, how many feedings happened today, how long it has been since the last feeding, and which side was used last.

You can move between weeks. For the selected week the app shows:

- A daily summary with feeding counts and a bar of right vs. left duration
- A table of every session: date, time, right duration, left duration, pause, last side, pee, poop, and notes

Entries can be edited or deleted from the weekly table. The daily summary and weekly table can be collapsed.

### Backup

Export downloads a JSON file of all saved sessions. Import replaces the current log with the sessions from a backup file.

### Install and offline use

The app is a PWA with a web manifest and a service worker. After the first load it can work offline. On supported browsers it can be installed to the home screen. On iPhone, add it from Safari with Share → Add to Home Screen.

Light and dark appearance follow the device setting.

## Run locally

No build step or dependencies are required. Serve the folder over HTTP so the service worker can register:

```bash
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080).

Opening `index.html` directly from the filesystem will show the tracker, but offline caching may not work.

## Project files

| File | Role |
| --- | --- |
| `index.html` | App UI, timers, storage, and backup |
| `sw.js` | Service worker for offline caching |
| `manifest.webmanifest` | PWA name, icons, and display mode |
| `icons/` | Home-screen and app icons |

## Privacy

Feeding history is stored only in the browser on that device. Clearing site data removes it unless you have exported a backup.
