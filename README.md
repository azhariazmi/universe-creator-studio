# Universe Creator Studio

An integrated creative workspace for filmmaking, storytelling, motion graphics, UGC video production, and live-stream management.

**Product owner:** Azhari Universe  
**Default language:** English  
**Additional language:** Bahasa Melayu

## Modules

| Module | Purpose | Source project | Runtime / delivery model |
|---|---|---|---|
| **Universe Motion** | Motion graphics, animated explainers, openers, and visual storytelling workflows | [Bang Motion](https://github.com/bangtutorial/bang-motion) | Agent skill, HTML/SVG assets, and supporting scripts |
| **Universe Film** | Plan AI films, microdramas, character sheets, locations, scripts, and video-generation prompts | [Bang Film](https://github.com/bangtutorial/bang-film) | Agent skill and production-document toolkit |
| **Universe Story** | Turn story ideas into narrated videos with AI visuals, timeline editing, captions, and MP4 export | [Bang Story](https://github.com/bangtutorial/bang-story) | Electron desktop application |
| **Universe UGC Maker** | Create affiliate-style UGC videos using product, creator, and background references | [UGC Video Maker](https://github.com/bangtutorial/ugcmaker) | Node.js / Express web application |
| **Universe StreamFlow** | Manage and schedule multi-platform live streams, video assets, and streaming operations | [StreamFlow](https://github.com/bangtutorial/streamflow) | Node.js server application; requires FFmpeg and a suitable server |

## Repository structure

Each module lives under `apps/` and keeps its own dependencies, documentation, configuration, and runtime boundary.

```text
universe-creator-studio/
├── README.md
└── apps/
    ├── universe-motion/
    ├── universe-film/
    ├── universe-story/
    ├── universe-ugc-maker/
    └── universe-streamflow/
```

The modules are grouped in one Git repository, but they are **not forced into one runtime**. The main dashboard will provide a consistent Universe-branded entry point and link to or launch each module according to its supported deployment model.

## Development principles

1. Preserve each source project's required MIT copyright and licence notices.
2. Remove third-party branding from the user-facing Universe product experience while retaining legal attribution.
3. Keep each module independently buildable and testable.
4. Use English as the default interface and documentation language; add Bahasa Melayu localisation.
5. Review dependencies, API requirements, environment variables, storage, and deployment constraints before adapting a module.
6. Do not publish secrets, local databases, generated private media, or user uploads.

## Important deployment notes

- Universe Motion and Universe Film are primarily agent-skill / production-toolkit modules, not standalone hosted web applications.
- Universe Story is an Electron desktop application. A browser-based companion would be a separate deliverable, not a direct deployment of the desktop app.
- Universe UGC Maker is a Node.js web application with local SQLite/media storage and requires a compatible Node.js runtime.
- Universe StreamFlow is a Node.js streaming server that depends on FFmpeg and server resources. Shared PHP-only hosting is not an appropriate target for its full backend.
- The dashboard and modules may therefore need separate hosting targets while remaining in this monorepo.

## Current progress

- [x] Universe Motion source material is present under `apps/universe-motion/`.
- [x] Universe Motion branding audit and multiple reference translations completed.
- [ ] Finish `opener-konsep.md` and `techniques.md` localisation and final Motion audit.
- [x] Universe Film skill, MIT licence, core references, templates and prompt checker imported.
- [ ] Complete Universe Film asset import, English localisation and validation.
- [x] Universe Story Electron/React/TypeScript source, package metadata and technical docs imported.
- [ ] Restore Universe Story binary resources and pass typecheck/build/runtime checks.
- [x] Universe UGC Maker server, database, routes, services, views and client code imported.
- [ ] Restore UGC Maker binary images and validate the Node.js application.
- [x] Universe StreamFlow server, models, services, utilities, views and Docker configuration imported.
- [ ] Restore StreamFlow binary image assets and validate server/FFmpeg/Docker operation.
- [ ] Build the Universe Creator Studio dashboard.
- [ ] Complete cross-module branding, licence, dependency and deployment audits.

**Important:** an imported source tree is not the same as a tested release. Modules marked as imported above still have outstanding binary assets and/or runtime verification. See each module's README for its exact status.

## Source and attribution

This repository contains or will contain adaptations of the source projects linked in the module table. Each module must retain its applicable original MIT licence and copyright notice. See the module-level `LICENSE` and `THIRD_PARTY_NOTICES.md` files for the attribution applicable to that module.
