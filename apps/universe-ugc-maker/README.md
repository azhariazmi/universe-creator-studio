# Universe UGC Maker

**Local-first AI UGC video creation web app.**

Universe UGC Maker adapts the UGC Video Maker project into Universe Creator Studio. It provides a workflow for creators and product marketers to upload product/creator/background references, prepare prompts, queue Seedance 2.0 video generations, and review or download generated videos.

## Features

- Product, creator and background reference uploads.
- Seedance 2.0 and Seedance 2.0 Fast model selection.
- UGC presets: product demo, unboxing, testimonial, ASMR and affiliate selling.
- Configurable language, voice tone, music, resolution, aspect ratio and duration.
- Editable advanced prompts and visual-reference mentions.
- Queue-based batch generation and generation history.
- Local SQLite persistence and local media storage.

## Stack and requirements

- Node.js 18+
- Express 4 and EJS
- SQLite via better-sqlite3
- Multer and Sharp for uploads and image preprocessing
- Vanilla JavaScript and CSS
- BytePlus ModelArk API access for Seedance 2.0

## Run locally

```bash
npm install
npm start
```

Open http://localhost:3000.

For development:

```bash
npm run dev
```

Configure the BytePlus API key, API base URL and default generation options in the Settings page. The default API base URL is `https://ark.ap-southeast.bytepluses.com/api/v3`.

## Data and security

The app stores settings, API credentials, uploads, generated videos and thumbnails locally. Do not commit the runtime database or user media. Treat API keys and reference images as private. Review BytePlus pricing and model availability before generating large batches.

## Integration status

The server, database, route handlers, Seedance service, client scripts, styles and EJS views have been copied into this module. Original binary image assets have not yet been copied, and the module has not yet been installed or runtime-tested inside this repository. Treat the import as source integration in progress, not a verified production release.

## Attribution

The source project is [UGC Video Maker](https://github.com/bangtutorial/ugcmaker) by Bang Tutorial, licensed under MIT. The original licence is retained in [LICENSE](LICENSE); see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
