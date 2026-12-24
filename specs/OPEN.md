# What is open

The honest list as of **0.18.2**. Every shipped feature has its version in `CHANGELOG.md` and its status in its milestone spec; this file is the one place to read what is left and why.

## Blocked or deliberately deferred

- **Installers, signing, auto-update, desktop menus (013, FR-002…005)** — the desktop is the ACRYL frame's `@acryldev/desktop-shell`; these belong to the shell, not this repository. The release workflow and CI are here.
- **Agent result cards (008)** — the chat renderer is the frame's; the tools already return `{ id, name, open }`.

## App-side work not yet done

- **Harmony workspace (015, in progress, 0.18.x)** — 0.18.0–0.18.1 ship the Harmony page with our own generated chord & progression pack and the progression editor (move/duplicate/remove, borrowed chords, bass, drums, tempo, loop + metronome, MIDI export, open in editor); 0.18.2 adds the moods + Surprise me, Identify paste and MIDI numbers; the agent tools follow (see `specs/015-harmony-workspace/spec.md`).

## Known limits that are not on a roadmap

- Windowed playback fetches a window about 20 s ahead of the playhead, so a slow fetch can leave a brief seam; used ranges of 60 s or less still decode whole (Diagnostics reports the decoded memory and warns past 512 MB, 0.13.9).
- The prompt history and folders live in the engine's SQLite database; the warp cache and user templates live in this browser.
- The registry entry is assembled manually with `scripts/entry.sh` (it removes `.gitignore`s, copies `frontend/dist`, `docs/` and the screenshots) and published by pushing the site repo; CI on the app repo runs typecheck + tests + the interface build and the tag publishes a GitHub release.
- The tour video's audio is the project's exported mix muxed at the Play click; UI-only changes do not affect it, audio-affecting changes need a re-record (see `docs/demo.mp4` and `0.12.2`).
