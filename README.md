# Music Player

A native mobile music-player project built with Expo and React Native inside a pnpm TypeScript workspace.

## Features documented in the project

- Scan on-device audio using Expo Media Library.
- Playback controls: play, pause, next and previous.
- Shuffle and repeat modes.
- Favorites and playlists persisted with AsyncStorage.
- Recently played tracking, search and sorting.
- Folder-based browsing and a sleep timer.
- Dark and light themes.

Supported formats depend on Android/iOS media-library and decoder support; verify behavior on target devices.

## Tech stack

- Expo / React Native
- TypeScript
- pnpm workspaces
- `expo-av` for audio playback
- `expo-media-library` for device media access
- React Context and AsyncStorage for local state

## Requirements

- Node.js 24 (workspace configuration)
- pnpm
- Expo-compatible Android or iOS development environment

## Install and verify

From the repository root:

```bash
pnpm install
pnpm run typecheck
pnpm run build
```

The root build script runs type-checking and available workspace build scripts. Use the Expo package's own scripts to launch the mobile app after locating the relevant workspace package.

## Notes

- The app requires media-library permission to scan local audio.
- Background playback and device-specific audio behavior should be tested on physical devices.
- No build or device test is claimed by this README; run the commands above before publishing a release.

## Roadmap

- Add screenshots and a short screen recording.
- Document exact Android/iOS permission behavior.
- Add automated tests for queue, playlist and sleep-timer state.
- Publish signed release builds with installation instructions.