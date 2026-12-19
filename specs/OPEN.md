# What is open

The honest list as of **0.17.2**. Every shipped feature has its version in `CHANGELOG.md` and its status in its milestone spec; this file is the one place to read what is left and why.

## Blocked or deliberately deferred

- **Beat-anchored tempo map (003, FR-003)** — the tempo map at bar boundaries (0.17.1) moves the grid, the ruler, the sections and the MIDI export, and writes tempo events; clips, notes and sections still store seconds, so a change moves the bars over them rather than stretching the clips. A beat-anchored migration and ramped tempo points remain (design note in `specs/003`).
- **Installers, signing, auto-update, desktop menus (013, FR-002…005)** — the desktop is the ACRYL frame's `@acryldev/desktop-shell`; these belong to the shell, not this repository. The release workflow and CI are here.
- **Agent result cards (008)** — the chat renderer is the frame's; the tools already return `{ id, name, open }`.

## App-side work not yet done

- **Windowed playback — first limits (010, FR-001)** — a used range over 60 s is decoded in 30 s windows while playing (0.17.2), all of them before an export; a window is fetched ~20 s ahead, so a slow fetch can leave a brief seam, and used ranges of 60 s or less still decode whole. Diagnostics reports decoded memory and warns past 512 MB (0.13.9).

## Known limits that are not on a roadmap

- The prompt history and folders live in the engine's SQLite database; the warp cache and user templates live in this browser.
- The registry entry is assembled manually with `scripts/entry.sh` (it removes `.gitignore`s, copies `frontend/dist`, `docs/` and the screenshots) and published by pushing the site repo; CI on the app repo runs typecheck + tests + the interface build and the tag publishes a GitHub release.
- The tour video's audio is the project's exported mix muxed at the Play click; UI-only changes do not affect it, audio-affecting changes need a re-record (see `docs/demo.mp4` and `0.12.2`).
