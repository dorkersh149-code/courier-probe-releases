# courier-probe releases

Test builds of **בודק שליחים** (courier-probe), the field probe for the courier helper app. The source code lives in a private repository; this repository only carries the APK files, so the app on the phone can find and install its own updates.

Each release holds:

- `app-debug.apk` — the build, signed with the project's fixed debug key, so it installs over the previous one.
- `latest.json` — `{ "versionCode", "versionName", "url", "notes" }`, read by the app's updater.

The app fetches `https://github.com/dorkersh149-code/courier-probe-releases/releases/latest/download/latest.json`.
