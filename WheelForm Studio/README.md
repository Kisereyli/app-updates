# WheelForm Studio

Official Windows update channel for WheelForm Studio. This folder follows the same structure as Carform Studio and Husk.

- `WheelForm Studio Setup <version>.exe`: versioned full installer.
- `WheelForm Studio Web Setup.exe`: optional installer that downloads the current verified full installer.
- `latest.json`: stable release metadata (`version`, `sha256`, `url`, `notes`, optional `size`). The app checks this feed at startup and periodically; users approve installation. Never publish a manifest before its matching installer has been uploaded and verified.

Publishing is **manual only**. There is deliberately no GitHub Actions workflow in this repo that reacts to a push here — an earlier automated workflow (`wheelform-update.yml`) that republished `latest.json` the instant any `WheelForm Studio Setup *.exe` landed on `main` was removed on 2026-12-15, because it had no gate requiring the installer to actually be tested on Windows first. Releases are now published with `tools/publish_release.sh` from `Kisereyli/wheelform`, which only runs when a human explicitly invokes it after confirming the exact build installs and updates correctly on real Windows hardware.

The first release is being prepared; this folder is not yet an active update feed. Windows runtime and upgrade testing are required before broader distribution.
