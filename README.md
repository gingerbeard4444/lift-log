# Lift Log — iPhone Gym Tracker

A phone-first, installable Progressive Web App (PWA) for logging strength workouts.

## Included
- Large touch-friendly set entry (reps, weight, done toggle)
- Add sets one at a time or preload a full exercise from a workout template
- Program templates A/B/C based on the strength plan:
  - A: Back squat, bench press, row, Romanian deadlift, lateral raise, hanging knee raise
  - B: Deadlift, overhead press, pull-up, Bulgarian split squat, incline DB press, Pallof press
  - C: Front squat, incline barbell bench, chest-supported row, hip thrust, face pulls, farmer carry, plank
- Custom exercise library
- Previous exercise performance prefilled when logging a returning exercise, with last-session summary\n- Centered numeric entry boxes (horizontal and vertical), Enter-key flow from reps → weight → next set, and one-tap copy-last-set\n- Built-in 60 / 90 / 120-second rest timer\n- Automatic workout duration tracking
- Workout history, notes, CSV export, JSON backup/restore
- Local browser storage and offline caching after first successful load

## Important iPhone / iCloud note
This PWA stores data locally in the browser on the iPhone. A PWA cannot silently sync its database to iCloud Drive. The Share CSV button opens the iOS share sheet when supported, where you can save the CSV to Files / iCloud Drive. The JSON backup can also be saved to iCloud Drive and restored later.
For true automatic cross-device sync, add a hosted sync backend or build a native iOS app using CloudKit.

## Publish it so the iPhone can install it
A PWA needs to be served over HTTPS for Home Screen installation and offline service-worker support. Easiest no-cost route:
1. Create a private GitHub repository named `lift-log`.
2. Upload all files in this folder to the repository root.
3. In GitHub: Settings → Pages → Deploy from a branch → `main` / root.
4. Wait for the Pages URL, typically `https://YOUR-USERNAME.github.io/lift-log/`.
5. Open that URL in Safari on the iPhone.
6. Tap Share → Add to Home Screen → Add.
7. Launch Lift Log from the new Home Screen icon.

You can also host these static files on any HTTPS static web host.

## Data format
`Training_Log.csv` exports one row per set, with stable headers:
Date, Workout, Exercise, Set, Reps, Weight, WeightUnit, SetCompleted, ExerciseNotes, SetNotes, WorkoutNotes, WorkoutID

In Excel Power Query, point your importer at the CSV file saved to iCloud Drive or another synced folder. Replace the file on each export to refresh the query. The JSON backup is a full-fidelity restore file.

## Data safety
The app does not send workout data to a server. Browser data can be lost if Safari website data is cleared or the app is removed. Export CSVs and keep periodic JSON backups.


## Visual theme
This edition uses a deep navy background, blue and gold accents, cream text, translucent glass-style panels, and a large white ship watermark. The ship watermark is loaded from the athletics website while online; it may not appear when offline.


### Offline ship watermark
The white ship watermark is bundled locally as `ship-watermark.svg` and cached by the service worker. It does not require an external website or internet connection after the app files have been loaded once. Upload this SVG along with the other app files.


## Local ship watermark
The white sailing-ship watermark is bundled as `ship-watermark.svg` and loaded locally by the app. It does not depend on an external website and is included in the service-worker offline cache.


Version 1.8: refined the ship watermark as a clean, crisp vector and enlarged/repositioned it for narrow phone screens. The watermark is locally bundled and remains available offline.


Version 1.9 adds CSV workout-template import from Data & Settings. It validates the nine-column Workout_List.csv format, groups and orders workouts/exercises/sets, previews changes before replacing imported templates, preserves app-created templates and workout history, and preloads prescribed reps and weights as editable starting values. Unknown exercise names are added to the local exercise library.
