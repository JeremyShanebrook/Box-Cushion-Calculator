# Box Cushion Calculator

Auto upholstery app for box cushions (material-backed) and board cushions
(wood/plastic-backed). Enter final cushion dimensions and seam allowance;
the app returns yardage requirements and individual panel dimensions.

Features:

- Draw the cushion shape (squares, lines, curves), dimension it, and apply
  edge features: welt, zipper, waterfall edge
- Split face panels, each with its own color/material
- Camera flow: photograph the cushion or board, select a known edge and
  enter its dimension to scale the outline and estimate radius parts
  (optional second known edge + known angle for camera-angle compensation).
  The corrected outline is drawn true to scale with edge lengths and corner
  angles on it, and the Draw/Edges/Panels drawings carry dimensions and
  angles too
- Multiple cushions per job: cut list, materials tally (yardage, foam board
  feet, zippers, welt cord, boards), and roll layout combine every cushion,
  with each panel labelled by the cushion it belongs to
- Saved jobs and an in-progress draft, kept on the phone
- Roll layout with 1/4" minimum spacing, foam in board feet

## Layout

- `android/` — Android app (WebView shell)
- `android/app/src/main/assets/index.html` — the whole app UI and logic,
  one self-contained file, no network dependencies

## Updates

The app checks this repo's latest GitHub release on launch and offers the
new APK when one is published. Releases are signed with the same key every
time so they install over the previous version. Each release APK gets a
distinct filename including its versionCode
(e.g. `BoxCushionCalculator-v1.0.1-code2.apk`).

## Branches

- `main` — official channel, released versions
- `develop` — testing / prerelease work
