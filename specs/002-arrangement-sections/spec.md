# Feature Specification: Arrangement sections

**Feature Directory**: `specs/002-arrangement-sections/`  
**Status**: Planned  
**Milestone**: 002

## Objective

A song is more than a row of clips: it has an intro, verses, a chorus, a bridge. Today the editor has one long set of lanes and no name for any part of it, so "the second chorus" can only be found by eye, looped by dragging a range, and sent to the agent by describing pixels.

Sections give a project a structure a person and an agent can both talk about: a named range that owns its bars, can be looped, moved, duplicated and soloed, and can carry its own mix overrides.

## Who benefits and why

- **Composers** get a studio that behaves like the tool they already know.
- **The maintainer** gets a slice small enough to finish and prove.
- **Agents** get a surface whose state is legible and whose actions are reversible.

## User stories

### User story 1 — Name and shape a song (Priority: P1)

A person adds Intro / Verse / Chorus, drags their edges, and the ruler shows the parts instead of bare bars.

**Independent test**: With the bar, a project goes from 24 seconds of clips to four named parts, and playback/loop follow the selected part.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 2 — Work on one part at a time (Priority: P1)

Clicking a section scopes everything: loop, the agent's target, the mixer's overrides, export.

**Independent test**: With the bar, selecting Chorus and pressing play loops exactly those bars, and a mix override on it changes only that part.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 3 — Reorder without fear (Priority: P2)

Duplicating or moving a section moves the clips it owns and keeps the song playable.

**Independent test**: With the bar, duplicating Verse twice yields a song whose third verse is identical and whose clips still line up.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

## Requirements

- **FR-001**: A section is a named range in bars with an id and an optional colour.
- **FR-002**: Sections never overlap; the end of one is the start of the next, except gaps a person leaves.
- **FR-003**: Duplicate / move / delete operate on a section and every clip that starts inside it.
- **FR-004**: A section can override lane volume and mute for its range only (rendered on export).
- **FR-005**: The agent gets `daw_sections`, `daw_add_section`, `daw_set_section` tools, and `daw_sketch` writes sections, not one flat block.

## Out of scope

- Features owned by other milestones; cross-references only.
- A rewrite of the Vue interface or the engine.

## Success criteria

- The stories above are demonstrated in the running app, with a screenshot or a test for each.
- The milestone is marked done in `specs/ROADMAP.md` with the version it shipped in.

## Status (0.11.x)

**Done.** The sections bar (click to loop the part, double-click to rename, `+` adds four bars, `⧉` duplicates with its clips and overrides, `M` mutes every lane for the section, `×` removes), per-section **volume** overrides written at every boundary in playback and in the export, and the agent's section tools (`daw_sections`, `daw_add_section`, `daw_set_section`, `daw_move_section`, `daw_duplicate_section`, `daw_section_mix`).

Design note: sections name a span; clips stay global, so moving a section moves the clips that start inside it.

**Shipped since (0.15.5):** paste a lead-sheet chart — the harmony engine's `/chart` parser (from ACRYL Composer) plus `utils/chartTimeline.ts` turns it into timeline sections in seconds and one 'Chart chords' MIDI lane in a single undo step; a `%` or empty bar repeats the bar before; at most 512 bars.

**Shipped since (0.15.8):** backing styles from ACRYL Composer — `utils/backingStyles.ts` (block/pop/ballad/drive with fills every fourth bar), `daw_sketch { style }`, and a Backing menu in the chart dialog that adds comping, bass and a drum lane (channel 10, synthesized kit in playback and export).
