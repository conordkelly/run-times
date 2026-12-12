# Run times

A phone app for personal bests and race results, organised by distance. It is a
web app that installs to your home screen, works offline, and keeps your results
on your device. Use Backup in the app to export or import them.

Files are served straight from the repo root (GitHub Pages, deploy from branch `main`, folder `/`).
After changing any file, bump `CACHE` in `sw.js` so phones pick up the update.

## Workout plan

A second app lives in `workouts/` (served at `/run-times/workouts/`). It holds the workout plan
and lift history by day and exercise, installs to the home screen, works offline, and has its own
Backup button. Starting data is in `workouts/seed.js`; after the first launch your changes are
stored on the device. Bump `CACHE` in `workouts/sw.js` after changing any file in that folder.
