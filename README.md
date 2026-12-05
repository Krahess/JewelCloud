# JewelCloud

Cloud config for Jewel Launcher and Jewel Music — UI values only.

- `launcher-config.json` — values read by Jewel Launcher (Lawnchair).
- `jewelmusic-config.json` — values read by Jewel Music.

No source code, no APK, nothing sensitive. The apps fetch these files
(no auth) and apply the values at runtime; if the fetch fails they use
their built-in defaults, so they never break.
