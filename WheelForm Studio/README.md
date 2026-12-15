# WheelForm Studio

Official Windows update channel for WheelForm Studio. This folder follows the same structure as Carform Studio and Husk.

- `WheelForm Studio Setup <version>.exe`: versioned full installer.
- `WheelForm Studio Web Setup.exe`: optional installer that downloads the current verified full installer.
- `latest.json`: stable release metadata (`version`, `sha256`, `url`, `notes`, optional `size`). The app checks this feed at startup and periodically; users approve installation. Never publish a manifest before its matching installer has been uploaded and verified.

The first release is being prepared; this folder is not yet an active update feed. Windows runtime and upgrade testing are required before broader distribution.
