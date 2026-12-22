# Universe Creator Studio — module integration status

Last updated: 2026-12-22

This file distinguishes source import from a tested, runnable release. A file being present in GitHub does not mean the module has been built or tested.

| Module | Source imported | Known gaps | Verification |
|---|---|---|---|
| Universe Motion | Existing agent skill, HTML/SVG starters and scripts | Translate `references/opener-konsep.md` and `references/techniques.md`; complete final branding/licence audit | Not run in this repository |
| Universe Film | Skill, MIT licence, changelog, core references, templates and prompt checker | Binary demonstration assets and some sample-project files not imported; reference docs still need English localisation | Python checker not run |
| Universe Story | Electron main/preload code, React renderer, shared TypeScript, package files and technical docs | Fonts, Whisper executable/DLL/model assets, voice previews, style thumbnails, screenshots and app icons missing; docs still in Bahasa Indonesia | Typecheck/build not run |
| Universe UGC Maker | Express server, SQLite database, routes, services, EJS views, client scripts and CSS | Binary UI images missing; no local install or runtime validation | npm install/start not run |
| Universe StreamFlow | Node server, models, services, utilities, views, Docker configuration and workflow | Binary image assets missing; no install, FFmpeg or Docker validation | npm install/container validation not run |

## Required completion work

### Universe Motion
1. Translate the remaining two reference documents without dropping technical details or examples.
2. Recheck every tracked file for product-facing source branding.
3. Verify starter scripts and asset paths.

### Universe Film
1. Complete the sample assets and example project import where required.
2. Localise the skill and references into English while preserving prompts and technical constraints.
3. Run `python assets/tools/check_prompts.py` against a representative sample project.

### Universe Story
1. Restore all required binary assets and third-party licence files from the source project.
2. Audit application display strings, storage paths and installer metadata for Universe Story branding.
3. Run `npm ci`, `npm run typecheck`, `npm run build`; then test the desktop workflow on a supported OS.

### Universe UGC Maker
1. Restore the required images and icons.
2. Audit API-key storage and upload/download paths.
3. Run `npm ci`, then test `npm start` and the generation queue with a valid BytePlus account.

### Universe StreamFlow
1. Restore the missing binary images and confirm all persistent volume paths.
2. Review secrets, account setup, storage-provider credentials and reverse-proxy configuration.
3. Run `npm ci`, validate Docker build, FFmpeg/ffprobe availability and a safe local streaming workflow.

### Monorepo
1. Add a shared dashboard only after the module boundaries and launch requirements are stable.
2. Add consistent English-first and Bahasa Melayu localisation where each module supports it.
3. Keep each original licence and third-party notice with the relevant code and assets.
4. Do not mark a module complete until its required assets are present and its documented checks pass.
