# Universe StreamFlow

**Self-hosted media library, playlist and streaming management.**

Universe StreamFlow is the Universe Creator Studio adaptation of the StreamFlow Node.js application. It provides account management, media storage integrations, playlists, stream scheduling/rotations, video and audio handling, and a browser-based administration dashboard.

## Stack

- Node.js and Express
- SQLite
- EJS, CSS and browser JavaScript
- FFmpeg for audio/video processing
- Docker and Docker Compose support
- Storage integrations for local storage and supported cloud providers

## Run with Docker

Review `docker-compose.yml`, `Dockerfile`, and `.env.example` before deployment. Set secure environment values and persistent volumes before exposing the service.

## Runtime requirements

This is a server application, not a static frontend. It requires a Node.js runtime, writable persistent storage, SQLite support, and FFmpeg. Some streaming and media workflows need substantial CPU, memory, disk and network bandwidth. It is not suitable for a PHP-only shared hosting plan without Node.js and FFmpeg support.

## Security

- Use a strong, unique application secret.
- Keep `.env`, SQLite databases, uploaded media and generated files private.
- Use HTTPS behind a properly configured reverse proxy.
- Review storage provider credentials and permissions.
- Do not expose the application publicly until account setup and access controls have been reviewed.

## Integration status

The main server, database, models, services, utilities, routes embedded in the main app, EJS views, client scripts, styles, Docker files and workflow configuration have been copied. Some binary image assets (such as JPEG/PNG logos and thumbnails) are not yet copied. The module has not yet been installed, built or runtime-tested in this repository. Do not treat this import as a verified deployment.

## Attribution

The original source is [StreamFlow](https://github.com/bangtutorial/streamflow) by Bang Tutorial, licensed under MIT. The original licence is retained in [LICENSE](LICENSE). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
