# Universe Film

**AI film planning and production-prompt toolkit.**

Universe Film adapts the Bang Film Agent Skill into the Universe Creator Studio collection. It helps plan AI live-action films, vertical microdrama series, short movies, individual scenes, trailers, and 3D fruit-cartoon stories. It produces structured text deliverables; it does not generate image or video media by itself.

## What it provides

- A seven-gate production workflow: brief, concept, cast/set bible, script and shot list, asset prompts, video prompts, and verification.
- Character, location, and recurring-prop continuity rules.
- Character-sheet, set-plate, and prop-plate prompt guidance.
- Eleven-section video prompts with timed dialogue and shot breakdowns.
- Live-action and 3D fruit-cartoon style guidance.
- Reusable project templates under `assets/template/`.
- A Python prompt checker at `assets/tools/check_prompts.py`.

## Quick start

1. Read [SKILL.md](SKILL.md) before starting a project.
2. Read the relevant production references under [references/](references/).
3. Copy the templates in `assets/template/` into a new project folder.
4. Complete the workflow gates in order; obtain user approval at the specified checkpoints.
5. Generate images and video in the external tools selected by the user.
6. Run the checker:

```bash
python assets/tools/check_prompts.py <project-folder>
```

Python 3 is required. The checker has no third-party package dependencies.

## Runtime and deployment

Universe Film is an agent skill and production-document toolkit, not a standalone web application. It can be used by a compatible coding/agent environment that can read Markdown instructions and run Python. Image and video generation requires separate user-selected services and may incur costs.

## Source and attribution

This module is adapted from [Bang Film](https://github.com/bangtutorial/bang-film), originally published by Bang Tutorial under the MIT License. The original MIT licence and copyright notice are retained in [LICENSE](LICENSE). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Current scope

- Core skill instructions and production references are included.
- Reusable Markdown templates and the Python checker are included.
- Binary demonstration media and some original visual assets are not copied into this module yet; any README or example requiring those files must not be treated as a complete local demo.
- The reference documents are currently retained in their original language where not yet translated. English localisation is a follow-up integration task.

## License

This module is distributed under the MIT License. Preserve the original copyright and licence notice when redistributing covered source portions.
