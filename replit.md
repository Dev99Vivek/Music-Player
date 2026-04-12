# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Contains a mobile music player app built with Expo/React Native.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Mobile framework**: Expo (React Native)
- **Audio playback**: expo-av
- **Media scanning**: expo-media-library
- **State management**: React Context + AsyncStorage
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Music Player App

The main artifact is a native mobile music player (`artifacts/music-player`) with:

### Features
- Offline music scanning (MP3, WAV, M4A, AAC via expo-media-library)
- Audio playback with background support (expo-av)
- Play/Pause/Next/Previous controls
- Shuffle and Repeat modes (off/one/all)
- Favorites system with AsyncStorage persistence
- Playlist creation and management
- Sleep timer
- Search and sort (by name, date, size)
- Folder view for browsing by directory
- Recently played tracking
- Volume control
- Dark/Light theme toggle (defaults to dark)

### Architecture
- **ThemeContext**: Manages dark/light mode with AsyncStorage persistence
- **MusicPlayerContext**: Central state for playback, queue, favorites, playlists
- **useColors hook**: Reads theme from ThemeContext, returns color palette
- **Screens**: Home, Songs, Favorites, Settings, Full Player (modal)
- **Components**: MiniPlayer, SongItem, SortModal, PlaylistModal, SleepTimerModal

### Color Palette
- Dark mode: Black (#000000) background, white (#ffffff) foreground
- Light mode: White (#ffffff) background, black (#000000) foreground

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
