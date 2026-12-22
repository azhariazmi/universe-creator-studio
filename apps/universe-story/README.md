# Universe Story

**Desktop story-to-video production studio.**

Universe Story is the Universe Creator Studio adaptation of the Bang Story desktop application. The source project uses Electron, React, TypeScript, SQLite, FFmpeg, Whisper and external AI services to turn a story idea into a script, storyboard, generated media, narrated clips, editable timeline and MP4 export.

## Original project

- Source: https://github.com/bangtutorial/bang-story
- Original author: Bang Tutorial
- Original licence: MIT
- Original target: Windows 10/11 desktop (macOS development is documented but not fully tested)

## Architecture

- Electron main process: local database, project files, AI service requests, FFmpeg and Whisper.
- Preload bridge: restricted typed API between main and renderer.
- React renderer: project workflow, storyboard and timeline editor.
- SQLite: local project metadata and settings.
- FFmpeg: local MP4 rendering.
- Whisper.cpp: optional local word-level caption alignment.
- BYOK: users provide their own provider API keys; external AI usage can incur charges.

## Development requirements

The upstream project documents Node.js 22+, npm, and Windows 10/11 64-bit as the supported end-user platform. Main upstream commands:

```bash
npm install
npm run dev
npm run typecheck
npm run build
npm run dist
```

## Integration status

This module currently contains the upstream MIT licence, changelog, package manifest and technical documentation. The full Electron source tree and binary resources (fonts, Whisper executables/models, screenshots, voice previews and other media) have **not yet been copied into this repository**. Therefore this folder is not currently a runnable application, and the commands above cannot yet be verified here.

The upstream documentation is retained in its original language pending English localisation. Do not treat this documentation import as a completed source-code port.

## Attribution

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [LICENSE](LICENSE). Original copyright and third-party asset licences must remain intact.
