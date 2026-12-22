# What is open

The honest list as of **0.17.5**. Every shipped feature has its version in `CHANGELOG.md` and its status in its milestone spec; this file is the one place to read what is left and why.

## Blocked or deliberately deferred

- **Ramped tempo points (003, FR-003)** — the tempo map at bar boundaries (0.17.1) moves the grid, the ruler, the sections and the MIDI export, and with **Keep the arrangement on its bars** (0.17.5) re-times clips, MIDI notes (start and length), sections and the loop onto the new bars; audio clips keep their length and a warped clip stretches by the project BPM. Ramped tempo changes inside a bar remain a design note in `specs/003`.
- **Installers, signing, auto-update, desktop menus (013, FR-002…005)** — the desktop is the ACRYL frame's `@acryldev/desktop-shell`; these belong to the shell, not this repository. The release workflow and CI are here.
- **Agent result cards (008)** — the chat renderer is the frame's; the tools already return `{ id, name, open }`.

## App-side work not yet done

Nothing on the app side of the list above. (Beat-anchored tempo-map migration is the one app-side piece still open, above.)

## Known limits that are not on a roadmap

- Windowed playback fetches a window about 20 s ahead of the playhead, so a slow fetch can leave a brief seam; used ranges of 60 s or less still decode whole (Diagnostics reports the decoded memory and warns past 512 MB, 0.13.9).
- The prompt history and folders live in the engine's SQLite database; the warp cache and user templates live in this browser.
- The registry entry is assembled manually with `scripts/entry.sh` (it removes `.gitignore`s, copies `frontend/dist`, `docs/` and the screenshots) and published by pushing the site repo; CI on the app repo runs typecheck + tests + the interface build and the tag publishes a GitHub release.
- The tour video's audio is the project's exported mix muxed at the Play click; UI-only changes do not affect it, audio-affecting changes need a re-record (see `docs/demo.mp4` and `0.12.2`).
