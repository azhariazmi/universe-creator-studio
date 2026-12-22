# Universe Story

**Desktop story-to-video production studio.**

Universe Story is the Universe Creator Studio adaptation of the Bang Story Electron application. It turns a story idea into a script, visual plan, generated image/video assets, narration, editable timeline and MP4 export.

## Technology

- Electron 44, electron-vite 5 and Vite 7
- React 19, TypeScript 5.9, Tailwind CSS 4 and Zustand
- SQLite via better-sqlite3
- FFmpeg for local media rendering
- whisper.cpp for local speech recognition and caption alignment
- Higgsfield, Google Gemini, OpenRouter, Groq and ElevenLabs integrations
- Bring-your-own-API-key model; provider usage may incur charges

## Development commands

Node.js 22+ is required by the upstream project.

```bash
npm install
npm run dev
npm run typecheck
npm run build
npm run dist
```

## Supported platform

The upstream README identifies Windows 10/11 64-bit as the supported end-user platform. macOS is documented for source development but is not fully tested. This is a desktop Electron application, not a PHP shared-hosting website.

## Integration status

The TypeScript application source, renderer, Electron main/preload code, shared modules, package manifest, lockfile and technical documentation have been copied. The binary resource directories are not yet complete: fonts, Whisper executables/DLLs and model assets, voice previews, style thumbnails, screenshots and application icons still need to be copied. Consequently, the build and runtime have **not** been verified in this repository. This module must not be described as ready to launch until those assets are restored and `npm run typecheck` plus `npm run build` pass.

The original documentation remains in Bahasa Indonesia pending English localisation.

## Attribution

The source project is [Bang Story](https://github.com/bangtutorial/bang-story) by Bang Tutorial, licensed under MIT. The original licence is retained in [LICENSE](LICENSE). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the upstream third-party licence inventory.
