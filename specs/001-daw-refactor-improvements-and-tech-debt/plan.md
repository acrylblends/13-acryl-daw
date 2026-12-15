# Implementation Plan: Refactor, improvements and tech debt

**Directory**: `specs/001-daw-refactor-improvements-and-tech-debt/` | **Spec**: [spec.md](./spec.md)
**Status**: Active | **Surface**: the Blend (`plugins/`, `src/`), the engine (`backend/`), the interface (`frontend/`)

## Summary

Four tracks, deliberately ordered. **A — the ledger** is bookkeeping and can start at once. **B — the seams** are the places where the page and the engine disagree about who owns what; they are small and unblock everything else. **C — the interface** is this round's design review, worked from `design/` down. **D — the build** makes releases cheap, because the rest is worthless if shipping hurts.

## Track A — the ledger (continuous)

- `tasks.md` is the source of truth; every item has an id, an area, a severity, an evidence line and an acceptance line.
- New debt goes in the same session it is found. A closed item keeps its proof.
- `ROADMAP.md` carries status only.

## Track B — the seams (P0, one at a time)

1. **The page says what the engine is doing.** The studio currently discovers the engine by failing a request. Add `GET /api/health` to the backend and have the page poll it (and surface "engine offline" once, in the header, not in every panel).
2. **Uploads and renders stop buffering in Node.** `plugins/daw` forwards `/api/*` by reading the whole body; large stems and project renders should stream (or at least stream downloads), and the page needs a progress state.
3. **One owner for settings.** The CPU sampler's model and the Stable Audio directory come from `.env` and from `PUT /api/sfx-cpu` — two homes. Settings that the UI can change must live in the engine's DB; `.env` keeps machine paths only.
4. **The entry is a build artifact, not a copy.** The registry entry (35 MB) is a snapshot of the tree; make a script that produces it (`scripts/entry.sh`) so a release cannot ship a stale `dist/`.

## Track C — the interface (this round's design)

The design artifact is `design/ux-review.html`: the screens as they are (screenshots of 0.3.0), the proposed screens (wireframes with annotations), and the reasoning. Its P0/P1 proposals become tasks here and, where they are large, a milestone of their own:

- Home: a first action that works with no engine (template / sketch), engine setup demoted to a card with one button.
- Editor: a sections bar (arrangement) — milestone 002; selection-scoped action chips; a "Write / Mix" switch that hides the mixer until wanted.
- Mixer: meters and presets before more knobs — milestone 004.
- Agent: tool results render as project cards with Open and Play — milestone 008; the composer gets `/sketch`, `/tempo`, `/play` commands.
- Onboarding: a 60-second first run — milestone 011.
- Language: no engine jargon in the main path ("GPU is free 38/64 GB" means nothing to a composer).

## Track D — the build

- A release workflow: tag → test → build interface → build entry → publish. Manual today; one script after this milestone.
- Desktop packaging lands in milestone 013, but the entry's `desktop/` removal must be explained there (the ACRYL frame provides the shell).

## Ordering

1. Track B first (a dishonest engine state poisons every UX measurement).
2. C's home-page and language work next: it is the first minute.
3. C's editor/mixer items become milestones 002 and 004; the ledger keeps the list.
4. D last, once the surface stops moving.

## Risks

- **The entry size** grows with `frontend/dist`; a per-release script and an explicit file list are the mitigation.
- **Two owners of the mixer state** (page store + engine project blob). The engine stays canonical; the page saves the whole blob, which is fine at current sizes and is revisited in milestone 010.
