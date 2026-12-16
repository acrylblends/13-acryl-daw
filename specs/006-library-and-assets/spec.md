# Feature Specification: Library and assets

**Feature Directory**: `specs/006-library-and-assets/`  
**Status**: Planned  
**Milestone**: 006

## Objective

The library lists everything, but it does not behave like a rack: no drag to a lane, no waveform preview in the list, no folders beyond collections, no dedupe, no "regenerate this sample", no way to see where a track is used.

This milestone makes the library the place a session starts: a rack you drag from, and a catalogue that knows its own contents.

## Who benefits and why

- **Composers** get a studio that behaves like the tool they already know.
- **The maintainer** gets a slice small enough to finish and prove.
- **Agents** get a surface whose state is legible and whose actions are reversible.

## User stories

### User story 1 — Drag audio into a session (Priority: P1)

Drag a library card onto a lane and it lands aligned to the grid, with the right tempo treatment.

**Independent test**: With the bar, a 4-bar loop dragged from the library lands on the bar and on the project tempo.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 2 — Know what is used where (Priority: P1)

Each track shows the projects that use it, and deleting is refused while it is in use.

**Independent test**: With the bar, deleting a track used by a project warns and offers to open that project.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 3 — Find it again (Priority: P2)

Search by waveform similarity, tags, engine, favourites, and a folder tree that scales to thousands of files.

**Independent test**: With the bar, a 2,000-track library answers a search in under 200 ms.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

## Requirements

- **FR-001**: Every asset has an id, a type, a duration and a source (upload, generation, sample, stem, editor render).
- **FR-002**: Drag and drop from the library to a lane or to the timeline creates a clip; drop position snaps.
- **FR-003**: Reverse usage lookup (asset → projects) is served by the engine.
- **FR-004**: A folder tree exists beside collections; a track can live in both.
- **FR-005**: Regenerate takes the original job's prompt and parameters and submits a new candidate.

## Out of scope

- Features owned by other milestones; cross-references only.
- A rewrite of the Vue interface or the engine.

## Success criteria

- The stories above are demonstrated in the running app, with a screenshot or a test for each.
- The milestone is marked done in `specs/ROADMAP.md` with the version it shipped in.

## Status (0.11.x)

**Done in 0.9.** Drawer in the editor (click to place, drag onto a lane), used-by projects with a guarded delete, folders (one level beside collections), collections, tags, favourites, trash, search and filters, uploads, stems, covers, MIDI/notes indicators. Not built: dedupe by content (identical files are kept as separate tracks).
