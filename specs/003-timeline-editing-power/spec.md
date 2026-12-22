# Feature Specification: Timeline editing power

**Feature Directory**: `specs/003-timeline-editing-power/`  
**Status**: Planned  
**Milestone**: 003

## Objective

The editor can cut, trim, duplicate and erase. It cannot comp a take, quantize audio, follow a tempo map or draw automation. Those are the moves a person makes on the third pass, and their absence is what sends work to another DAW.

This milestone makes the timeline trustworthy for real editing: takes and comping, quantize, a tempo map, automation lanes and ripple edits.

## Who benefits and why

- **Composers** get a studio that behaves like the tool they already know.
- **The maintainer** gets a slice small enough to finish and prove.
- **Agents** get a surface whose state is legible and whose actions are reversible.

## User stories

### User story 1 — Comp two takes (Priority: P1)

Two audio takes on one lane, cut and crossfaded, auditioned together.

**Independent test**: With the bar, a comp of two takes plays as one lane and exports identically.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 2 — Quantize what is already there (Priority: P1)

Audio and MIDI snap to the grid with strength and swing, previewed before applying.

**Independent test**: With the bar, a sloppy drum loop quantized at 80% stays human but lands on the beat.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 3 — Automate a parameter (Priority: P2)

A lane for volume, pan, filter or send, drawn with the mouse, heard immediately.

**Independent test**: With the bar, a volume ride is visible, editable and rendered in the export.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

## Requirements

- **FR-001**: A take is a clip variant on a lane; comping cuts between them with equal-power crossfades.
- **FR-002**: Quantize is non-destructive (a clip-level offset, not a rewrite of the source) and undoable.
- **FR-003** (0.17.1, 0.17.5, 0.17.6): a tempo map at bar boundaries replaces the single BPM for the grid, the ruler, the sections and the MIDI export; a change can be a step or a linear ramp (sampled per beat in the MIDI export); **Keep the arrangement on its bars** re-times clips, MIDI notes, sections and the loop to their bars when the map is applied. **Done.**
- **FR-004**: Automation lanes are per-parameter, sample-accurate in the offline render, and visible in the mixer.
- **FR-005**: Ripple edit (delete time) is available on a section or a selection.
- **FR-006**: Write mode holds at most seven controls at rest; the rest live in Mix or behind one "More" per area, remembered per person.

## Out of scope

- Features owned by other milestones; cross-references only.
- A rewrite of the Vue interface or the engine.

## Success criteria

- The stories above are demonstrated in the running app, with a screenshot or a test for each.
- The milestone is marked done in `specs/ROADMAP.md` with the version it shipped in.

## Shipped so far

- **0.10.1** Quantize (Q): a pure `quantizeNotes` snaps a MIDI clip's starts and lengths to sixteenths, with a strength; the clip offset is non-destructive because the notes are copied, never the source audio.
- **0.10.2** Non-blocking encode (slices for WAV/MP3).
- **0.10.3** Copy/paste of a clip (Ctrl+C / Ctrl+V).
- **0.10.4** Ripple edit: a toggle; deleting a clip closes the gap for the later clips on the lane.
- **0.10.5** Volume automation lanes: per-lane points, linear between them, stepped at section boundaries; drawn as a strip under each lane and heard in playback and the render.

## Design note: the tempo map is a separate build

The project stores **seconds** (`timelineStart`, `trimStart`, note `startSec`) and one `bpm`; the grid and the section boundaries are derived from that bpm. A tempo map (tempo points, constant or ramped, with the grid following) therefore cannot be added as a field: every clip start, note start and section edge would have to be anchored in **beats** with a conversion on load and on save, and the engine would have to schedule per tempo segment (`barSec` is a single number in `scheduleTimeline`, `timelineEngine.ts`).

That is a migration, not a slice: old projects would need `beats = seconds * bpm / 240` per clip/note/section, and round-tripping would be lossy for audio that was placed by ear. Until a person needs a mid-song tempo change, the single tempo stays; quantize, automation and ripple are already in place on top of it.

Comping (FR-001) shipped in 0.17.0: the Record panel takes a microphone take (WAV, saved to the library, placed on a lane where the playhead was) and Comp keeps the selected take inside the loop region, cutting every other clip on the lane out of that range.

## Open

- **Comping** (FR-001): blocked on recording — the studio has no take recorder for a lane, so there are no takes to cut between.
- **Tempo map** (FR-003): the bar-boundary map shipped in 0.17.1 (grid, ruler, sections, MIDI tempo events; `utils/tempoMap.ts`); the beat-anchored migration and ramped points in the design note above remain.
- **Quantize** (FR-002): it rewrites the selected clip's note starts/lengths (undoable) instead of a non-destructive clip offset; the notes are copied, the source audio is never touched.
