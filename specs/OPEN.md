# What is open

The honest list as of **0.12.6**. Every shipped feature has its version in `CHANGELOG.md` and its status in its milestone spec; this file is the one place to read what is left and why.

## Blocked or deliberately deferred

- **Comping (003, FR-001)** — the studio has no take recorder for a lane, so there are no takes to cut between. Needs a recording feature first.
- **Tempo map (003, FR-003)** — the project stores seconds and one BPM; a tempo map needs beat-anchored positions, a load/save migration and per-segment scheduling. Design note in `specs/003-timeline-editing-power/spec.md`.
- **Installers, signing, auto-update, desktop menus (013, FR-002…005)** — the desktop is the ACRYL frame's `@acryldev/desktop-shell`; these belong to the shell, not this repository. The release workflow and CI are here.
- **Agent result cards (008)** — the chat renderer is the frame's; the tools already return `{ id, name, open }`.

## App-side work not yet done

- **Long-audio streaming (010, FR-001)** — clips are fully decoded with `decodeAudioData`; a media-element ring buffer is the next engine change.
- **Render budget in CI (010, FR-005)** — a browser render cannot run in the node test runner; a local Playwright bench would be the place.
- **Encode off the main thread (009)** — WAV/MP3 encoding yields between slices but still runs on the main thread.
- **Reference from a timeline lane/selection (005, FR-004)** — a reference can be a library track or a file; not yet a lane or a selection.
- **MIDI import mapping and tempo map (007, FR-002)** — a dropped `.mid` becomes one clip with its notes on one lane; tracks are not split one per lane and tempo changes are ignored.
- **MusicXML/MIDI scope (007 FR-003 / 009)** — exports cover whole project, loop region, section, lane; not an arbitrary time selection.
- **Tour follow-on (011, FR-006)** — "Show me" plays the tour; it does not yet offer the same actions on the person's own project.
- **Seven-control count test (011, FR-007)** — the budget is a design rule in `DESIGN.md`, not a test.
- **Zoom and locale rehearsals (012, FR-005)** — 200 % zoom and an Arabic/Hebrew session are not in the test set; the playhead is a slider by design (an `aria-live` moving readout would announce many times a second).
- **Job request fields (005, FR-001)** — the jobs list shows status and results; the stored request fields are not shown in the UI.

## Known limits that are not on a roadmap

- The prompt history and folders live in the engine's SQLite database; the warp cache and user templates live in this browser.
- The registry entry is assembled manually with `scripts/entry.sh` (it removes `.gitignore`s, copies `frontend/dist`, `docs/` and the screenshots) and published by pushing the site repo; CI on the app repo runs typecheck + tests + the interface build and the tag publishes a GitHub release.
- The tour video's audio is the project's exported mix muxed at the Play click; UI-only changes do not affect it, audio-affecting changes need a re-record (see `docs/demo.mp4` and `0.12.2`).
