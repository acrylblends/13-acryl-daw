# Feature Specification: Export and interchange

**Feature Directory**: `specs/009-export-and-interchange/`  
**Status**: Planned  
**Milestone**: 009

## Objective

Export gives a WAV or MP3 of the mix, stems, or a DAWproject. It blocks the editor while it renders, has no loudness target, no metadata, no batch mode, and no per-section export. A person who wants to finish elsewhere has to work around it.

This milestone makes export a first-class step: fast, non-blocking, loudness-aware, and honest about what other tools will get.

## Who benefits and why

- **Composers** get a studio that behaves like the tool they already know.
- **The maintainer** gets a slice small enough to finish and prove.
- **Agents** get a surface whose state is legible and whose actions are reversible.

## User stories

### User story 1 — Export without waiting (Priority: P1)

Rendering runs off the main thread with progress and cancel; the editor stays usable.

**Independent test**: With the bar, a 5-minute project renders while the transport still plays.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 2 — Deliver to a target (Priority: P1)

Loudness normalisation to -14 LUFS (streaming) or -9 (club), true-peak limiting, and metadata.

**Independent test**: With the bar, the exported mix reports its integrated loudness and does not clip.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 3 — Hand it to another DAW (Priority: P2)

DAWproject, MIDI and stems in one action, with a README that names the tempo and files.

**Independent test**: With the bar, the archive opens in another DAW with lanes named and aligned.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

## Requirements

- **FR-001**: Offline render runs in a worker (or an OfflineAudioContext in a worker-owned page) so the UI stays responsive.
- **FR-002**: A render job has progress, cancel and a result in the library.
- **FR-003**: Loudness normalisation with true-peak limiting is an export option, off by default.
- **FR-004**: Batch export: all sections, all stems, all selected tracks.
- **FR-005**: Every export writes metadata (title, artist, BPM, key, engine and model used).

## Out of scope

- Features owned by other milestones; cross-references only.
- A rewrite of the Vue interface or the engine.

## Success criteria

- The stories above are demonstrated in the running app, with a screenshot or a test for each.
- The milestone is marked done in `specs/ROADMAP.md` with the version it shipped in.

## Status (0.11.x)

**Shipped:** loudness targets (−14 LUFS streaming / −9 club) with a soft ceiling, *Sections (one WAV each, ZIP)* batch export, *MIDI (notes)* export, stems and DAWproject via the existing exporters, WAV/MP3 encoding in slices, and reusing the last render for a repeat export. **Shipped since:** metadata in both formats (WAV LIST/INFO and MP3 ID3v2.4: title, artist, date, tempo, key when read, software — FR-005, verified with ffprobe); section markers in the MIDI export; MusicXML (score-partwise 4.0) from an editor project (FR-003); export scope — whole project, the loop region, the selected clip's range, a section, or a lane — for every format; render progress (percentage) and cancel, via OfflineAudioContext suspend points (FR-002) — the render is already asynchronous and does not block the page, so the worker page in FR-001 is not needed. **Open:** running the encode itself off the main thread (today it yields between slices).
