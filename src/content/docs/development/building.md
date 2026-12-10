---
title: Building from Source
description: Build Vapourkit locally from the GitHub repository.
---

## Prerequisites

- Node.js and npm (CI builds with Node.js 24)
- A checkout of the Vapourkit repository
- For Linux builds: an x86_64 glibc-based host with a working Vulkan runtime and GPU driver, plus a C++20 compiler, Meson, and Ninja to build the Linux API 3 bridge (Debian/Ubuntu: `apt install meson ninja-build g++`; Arch: `pacman -S meson ninja gcc`)

## Setup

```bash
# Install dependencies
npm install

# Run in development mode
npm run dev

# Build the application
npm run build

# Build the Windows installer
npm run build:setup

# Build the Windows portable archive
npm run build:7z

# Build the Linux x86_64 AppImage (run this on Linux)
npm run build:linux

# Run the unit tests
npm test
npm run test:electron
```

Build artifacts are written to `release/`.

The Linux AppImage bundles the Electron application. First-run setup downloads its own Python and FFmpeg, and uses the host's Vulkan driver. `npm run build:linux` builds the API 3 bridge first; without it the app still runs, but Linux removes API 3 plugins instead of bridging them. If FUSE is unavailable, smoke-test the result with:

```bash
chmod +x release/Vapourkit-*.AppImage
APPIMAGE_EXTRACT_AND_RUN=1 ./release/Vapourkit-*.AppImage --version
```

## Project layout

- `src/` - React/TypeScript renderer
- `electron/` - Electron main process
- `include/` - bundled models, plugins, scripts, and filter templates
- `scripts/` - build and maintenance scripts

Documentation is maintained in the separate [vapourkit-site repository](https://github.com/Kim2091/vapourkit-site).
