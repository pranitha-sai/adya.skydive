# Adya Karma

[![CI](https://github.com/pranitha-sai/adya.skydive/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/pranitha-sai/adya.skydive/actions/workflows/ci.yml)

Adya Karma is a desktop assistant for controlling your computer by voice or
text. It can help find controls, type, scroll, and perform other desktop tasks
with review and confirmation built into the workflow.

The interface uses the Adya logo and Karma branding. The MIT license and
upstream copyright notice are retained in [LICENSE](LICENSE). This repository
is a fork based on the Opensky project; inherited documentation and technical
identifiers may retain the upstream name where changing them would break
compatibility or obscure provenance.

## Run from source

Requirements: Node.js 22.13 or newer and npm.

```powershell
npm ci --ignore-scripts
node node_modules/electron/install.js
npm start
```

For voice recognition on Windows, the bundled Whisper server must be permitted
by Windows Application Control. If your organization blocks unsigned
executables, ask your administrator to approve a trusted, signed build. Typing
remains available when local speech recognition cannot start.

## Checks

```powershell
node scripts/check-lockfile.js
npm run check
```

## Build

`npm run pack` creates an unpacked development build. `npm run dist` creates
release packages and requires Git, CMake, and the platform's C++ build tools.
Release signing, update feeds, and publisher identity must be configured for
Adya Karma before distributing production installers. In-app updates are
disabled until signed Adya Karma releases are configured.

The upstream project's inherited technical and language documentation is in
[`docs/`](docs/). It is retained with the attribution and license required by
the upstream MIT license.
