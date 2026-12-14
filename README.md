# Forge workout log

Offline workout logger for iPhone (Push / Pull / Shoulders / Legs).
Data is stored only on the phone (browser storage). Export as .xlsx or a .json backup from the home screen.

Files: index.html (the app), sw.js (offline cache), manifest.json + icons (home screen icon), xlsx.full.min.js (SheetJS, for Excel export).

To update the app: replace the changed files in this repo and bump the version in sw.js (forge-v1 -> forge-v2).
Your logged data is not in this repo and is not affected by updates.
