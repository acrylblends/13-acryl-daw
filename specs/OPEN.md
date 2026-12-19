# What is open

The honest list as of **0.17.1**. Every shipped feature has its version in `CHANGELOG.md` and its status in its milestone spec; this file is the one place to read what is left and why.

## Blocked or deliberately deferred

- **Beat-anchored tempo map (003, FR-003)** — the tempo map at bar boundaries (0.17.1) moves the grid, the ruler, the sections and the MIDI export, and writes tempo events; clips, notes and sections still store seconds, so a change moves the bars over them rather than stretching the clips. A beat-anchored migration and ramped tempo points remain (design note in `specs/003`).
- **Installers, signing, auto-update, desktop menus (013, FR-002…005)** — the desktop is the ACRYL frame's `@acryldev/desktop-shell`; these belong to the shell, not this repository. The release workflow and CI are here.
- **Agent result cards (008)** — the chat renderer is the frame's; the tools already return `{ id, name, open }`.

## App-side work not yet done

- **Window-by-window playback (010, FR-001)** — a long recording now decodes only the range its clips use, for WAV (0.14.2) and any other format via the engine's ffmpeg excerpt (0.15.0; 5.1 MB instead of the whole 180 s file in the tests); a clip that itself uses many minutes still decodes that range whole (excerpts cap at 10 minutes) and playback is not windowed while the playhead advances — design in `specs/010`; Diagnostics reports decoded memory and warns past 512 MB (0.13.9).

## Known limits that are not on a roadmap

- The prompt history and folders live in the engine's SQLite database; the warp cache and user templates live in this browser.
- The registry entry is assembled manually with `scripts/entry.sh` (it removes `.gitignore`s, copies `frontend/dist`, `docs/` and the screenshots) and published by pushing the site repo; CI on the app repo runs typecheck + tests + the interface build and the tag publishes a GitHub release.
- The tour video's audio is the project's exported mix muxed at the Play click; UI-only changes do not affect it, audio-affecting changes need a re-record (see `docs/demo.mp4` and `0.12.2`).
