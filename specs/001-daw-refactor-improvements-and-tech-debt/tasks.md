# Tasks: Refactor, improvements and tech debt

**Updated**: 2026-12-15 · **Legend**: `[ ]` open · `[x]` done · severity **P0** blocks a release, **P1** slows a person, **P2** polish.

## Engine and seams

| | Id | Sev | Task | Evidence | Acceptance |
|---|---|---|---|---|---|
| [ ] | ENG-01 | P1 | `GET /api/health` on the engine; the page polls it instead of discovering outages by failing | `backend/app/main.py` has no health route | Header shows "Engine offline" once; `curl /api/health` → `{ok:true}` |
| [ ] | ENG-02 | P1 | Stream proxied bodies instead of buffering whole requests in `plugins/daw` | `plugins/daw/index.ts` `arrayBuffer()` | A 200 MB stem import does not grow the Node process by 200 MB |
| [ ] | ENG-03 | P2 | Upload and export progress in the page | export blocks the editor today | A long render shows progress and can be cancelled |
| [ ] | ENG-04 | P1 | Machine paths only in `.env`; everything a person can change lives in the engine DB | `STABLE_AUDIO_DIR` in `.env`, sampler model in DB | Restarting with the same DB keeps the sampler settings |
| [ ] | ENG-05 | P2 | `backend/data` and `.venv` excluded from the entry by construction, not by rsync flags | registry entry is 35 MB | `scripts/entry.sh` produces the entry reproducibly |

## The page

| | Id | Sev | Task | Evidence | Acceptance |
|---|---|---|---|---|---|
| [x] | UI-01 | P0 | Remove the old agent panel and its routes | 0.3.0 | No `Ask the agent`; frame chat only |
| [ ] | UI-02 | P1 | The home page's first action works with no engine (template/sketch); setup becomes a card | `home.png`: "Nothing can write it: start ACE-Step…" | First run reaches a playing sketch in ≤2 min with nothing installed |
| [ ] | UI-03 | P1 | Plain language in the header: "Engine idle" / "Generating · 42%" instead of "GPU is free 38/64 GB" | `home.png` header | No memory figure in the header without a tooltip that explains it |
| [ ] | UI-04 | P1 | Selection-scoped action chips in the editor (Split, Duplicate, AI here, Set loop) | selection works, actions are in the toolbar | Selecting a clip shows its actions within 24 px of it |
| [ ] | UI-05 | P2 | A "Write / Mix" switch: the mixer panel only exists in Mix | mixer is always reachable and takes half the screen | Editor opens in Write with one lane row more visible |
| [ ] | UI-06 | P2 | Empty states that teach: library, projects, samples | `library.png` empty right pane | Each empty state names the one action that fills it |
| [ ] | UI-07 | P2 | In-app link to `/docs` from the help button | the portal exists, nothing points at it | Help menu opens the docs |
| [ ] | UI-08 | P1 | Write mode holds at most seven controls at rest (transport, tempo, sections, lanes, selection actions, mode switch, export) | editor toolbar has ~14 | A screenshot of Write mode counts seven |
| [ ] | UI-09 | P1 | "Show me": the tour plays in place (the 40 s tour), then offers "do this with your project" | the tour lives only in the docs | First run can watch and then act |

## The agent

| | Id | Sev | Task | Evidence | Acceptance |
|---|---|---|---|---|---|
| [x] | AG-01 | P0 | Eleven `defineTool` tools on DSH's registry | 0.3.0 | Frame chat lists them; tests read the definitions |
| [ ] | AG-02 | P1 | Tool results render as project cards (Open, Play) in the chat | results are raw JSON text today | A `daw_sketch` call shows a card that opens the project |
| [ ] | AG-03 | P1 | Playback and loop through tools (`daw_play`, `daw_stop`, `daw_loop`) via the door | only `daw_open_editor` navigates | "Play the chorus" starts the transport |
| [ ] | AG-04 | P2 | Composer commands `/sketch`, `/tempo`, `/play` in the frame chat | tools must be named by the model | A command invokes its tool deterministically |
| [ ] | AG-05 | P2 | Agent actions are undoable as one step | project blob is saved whole | One undo reverses an agent edit |

## Build, docs, process

| | Id | Sev | Task | Evidence | Acceptance |
|---|---|---|---|---|---|
| [ ] | BLD-01 | P1 | `scripts/entry.sh`: build dist, assemble the registry entry, print its size | manual rsync today | One command reproduces the entry |
| [ ] | BLD-02 | P1 | Release workflow: tag → tests → build → GitHub release with demo | releases are manual | `git tag` + push publishes an installer-less release |
| [ ] | BLD-03 | P2 | Screenshot pipeline as a script (`scripts/shots.mjs`) | screenshots are taken ad hoc | One command refreshes `docs/screenshots` |
| [x] | DOC-01 | P1 | Docs portal, README and the registry entry describe the frame | 0.3.0 | No page mentions the old panel |
| [ ] | DOC-02 | P2 | `docs/` links into the specs for the roadmap | specs are new | Docs "Roadmap" section lists the milestones |

## Closed

| | Id | What proved it |
|---|---|---|
| [x] | UI-01 | Frame screenshot, `test/app.test.ts` asserts no `/ask`, `/tasks`, `/extensions` |
| [x] | AG-01 | `test/daw.test.ts` reads eleven definitions |
| [x] | DOC-01 | Live docs page has no "Ask the agent"; gallery shows the frame |
