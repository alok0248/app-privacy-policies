# App Privacy Policies & Public Assets

This repository hosts **public-facing** privacy policies, store-listing copy, and promotional assets for apps published by `alok0248`. It contains no application source code and no secrets.

Each app has its own folder:

- [`screen-recorder/`](./screen-recorder/) — Screen Recorder (Android, package `com.screenrecorder.pro`)
- [`cinestream/`](./cinestream/) — CineStream (Android, package `com.aldeveloler.cinestream`)

## Per-app folder contents

- `privacy-policy.md` / `privacy-policy.html` — privacy policy (the HTML file is the one to use as the Play Console privacy policy URL).
- `store-listing.md` — draft Play Store listing copy and asset checklist.
- `assets/` — 512×512 store icon and 1024×500 feature graphic.
- `video/` — promotional video (upload to YouTube and paste the link into the Play listing).

## Adding a new app

Create a new folder named after the app (kebab-case) and copy the structure above. Keep secrets, keystores, and source code out of this repository.