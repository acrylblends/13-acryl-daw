# Feature Specification: Notes and score

**Feature Directory**: `specs/007-notes-and-score/`  
**Status**: Planned  
**Milestone**: 007

## Objective

YuE2 and ACE Music sing notes the studio can show; ACE Music can export a score. But the staff is read-only, MIDI import is limited to clips, and MIDI export is per-lane. A person who writes in notation cannot use the studio as a notation tool.

This milestone makes the staff an editor: write, quantize, transpose, print, and move both ways between notes and MIDI.

## Who benefits and why

- **Composers** get a studio that behaves like the tool they already know.
- **The maintainer** gets a slice small enough to finish and prove.
- **Agents** get a surface whose state is legible and whose actions are reversible.

## User stories

### User story 1 — Edit on the staff (Priority: P1)

Click to add a note, drag to change pitch and length, hear it on each change.

**Independent test**: With the bar, a four-bar melody can be written by mouse and exported as MIDI.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 2 — Round-trip MIDI (Priority: P1)

Import a MIDI file as lanes and clips; export lanes, a selection or a section.

**Independent test**: With the bar, a MIDI file imported and exported keeps its tempo and notes.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 3 — Print the score (Priority: P2)

A printable staff and a MusicXML file with the lyrics attached.

**Independent test**: With the bar, the browser's print dialog produces a readable lead sheet.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

## Requirements

- **FR-001**: The staff and the piano roll edit the same note data; a change in one shows in the other.
- **FR-002**: MIDI import maps tracks to lanes and keeps tempo changes as a tempo map (milestone 003).
- **FR-003**: MIDI and MusicXML export support selection, lane, section and whole project.
- **FR-004**: Lyrics are attached to notes and survive both exports.
- **FR-005**: A score theme (paper-like) exists for print.

## Out of scope

- Features owned by other milestones; cross-references only.
- A rewrite of the Vue interface or the engine.

## Success criteria

- The stories above are demonstrated in the running app, with a screenshot or a test for each.
- The milestone is marked done in `specs/ROADMAP.md` with the version it shipped in.

## Status (0.11.x)

**Shipped:** the piano-roll note editor on MIDI clips (0.12.1: Notes → grid; add, move, resize, remove), dropping a `.mid` on a lane, MIDI export of the project's notes, and the score workspace for library note tracks (staff editing, chords, lyrics, MIDI/MusicXML import and export, a paper print theme). **Shipped since:** MusicXML export of an editor project (score-partwise, a part per MIDI lane). **Shipped since:** the editor's Score button opens a MIDI clip in the full score editor and applies the edited notes back (audio/score/bridge.ts converts seconds ↔ ticks, 0.12.3). **Shipped since:** a multi-track `.mid` becomes a lane per track (named after its track; 0.12.8); an empty project takes the file's starting tempo (0.13.3) while note times are read with the file's tempo map. **Open:** editing a tempo map inside the timeline (needs milestone 003); export scope is whole/loop/section/lane, not an arbitrary selection.

**Done** (0.13.8): piano roll, clip ↔ staff editing, MIDI drop (multi-track → lanes, tempo taken by an empty project) and export, MusicXML export; MusicXML **import** into the score editor (0.15.3) — first part with notes, voice 1 Vocal / others Instrument, key, tempo, meter changes, chords, ties; pickup moved to bar end, grace notes skipped. Editing a tempo map inside the timeline belongs to 003.

**Shipped since (0.15.6):** a MIDI clip's sound can be chosen in the piano roll — triangle/sine/square/sawtooth or the sampled Salamander piano (30 samples, CC BY 3.0); playback and export use the chosen instrument.

**Shipped since (0.16.0):** the piano roll's **Scratch** switch — a melody scratchpad recording A S D F G H J K (C major, one key per degree) on the 1/8 grid at the playhead, quantised, auditioned through the piano.

**Shipped since (0.16.1):** the falling-note roll (`utils/roll.ts`, `RollView`, under More) — the next 4 s of the project's MIDI notes onto the twelve pitch classes toward the playhead.
