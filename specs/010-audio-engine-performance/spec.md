# Feature Specification: Audio engine performance

**Feature Directory**: `specs/010-audio-engine-performance/`  
**Status**: Planned  
**Milestone**: 010

## Objective

Projects stay in memory as decoded buffers, the offline render duplicates the whole graph, and every warp re-renders a clip. A 30-lane, 10-minute project will not play on a laptop, and the page has no idea why.

This milestone makes the engine scale: streaming for long files, caching for stretched buffers, a render that does not double memory, and diagnostics a person can read.

## Who benefits and why

- **Composers** get a studio that behaves like the tool they already know.
- **The maintainer** gets a slice small enough to finish and prove.
- **Agents** get a surface whose state is legible and whose actions are reversible.

## User stories

### User story 1 — Play a big project (Priority: P1)

A 20-lane, 8-minute project plays at buffer sizes that do not crackle on a laptop.

**Independent test**: With the bar, the meter shows the audio thread load and the project plays without dropouts.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 2 — Warp once (Priority: P1)

A stretched buffer is cached per tempo and reused across sessions.

**Independent test**: With the bar, a warped clip plays instantly on the second open.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 3 — Say why it stutters (Priority: P2)

A diagnostics panel: voices, buffers, memory, render time, the audio device.

**Independent test**: With the bar, a dropout names the cause instead of being silent.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

## Requirements

- **FR-001**: Long audio is streamed from the engine with a ring buffer instead of fully decoded.
- **FR-002**: Stretched buffers are keyed by (source, original BPM, project BPM) and cached on disk.
- **FR-003**: The offline render reuses the live graph's nodes rather than building a parallel one.
- **FR-004**: A diagnostics panel reports buffer size, voice count, memory and last render time.
- **FR-005**: A performance budget is tested in CI (render 60 seconds of a synthetic project under N seconds).

## Out of scope

- Features owned by other milestones; cross-references only.
- A rewrite of the Vue interface or the engine.

## Success criteria

- The stories above are demonstrated in the running app, with a screenshot or a test for each.
- The milestone is marked done in `specs/ROADMAP.md` with the version it shipped in.

## Shipped so far

- **0.9.14** Diagnostics drawer: audio context state, sample rate, base latency, lanes, clips, MIDI notes, sections, duration, last render time.
- **0.9.15** Warp cache: stretched buffers keyed by (source, original BPM, project BPM) in IndexedDB.
- **0.10.2** Non-blocking encode: WAV/MP3 written in slices with yields.
- **0.11.5** Render reuse: the last offline render is kept with a signature of the project, so a repeat export of an unchanged project does not render again.

## Design note on FR-003

A Web Audio node belongs to exactly one `BaseAudioContext`; an `OfflineAudioContext` cannot share the live graph's nodes. What the render does share is the **graph builder** (`buildTimelineGraph` + `applyChannelSettings`) and the **decoded buffers** (passed by reference, never copied). "Reuse" at the application level is the last render kept by signature (0.11.5): settings/notes/sections/tempo changes change the signature; loudness and format are applied after the render and so do not.

**Shipped since:** FR-005 as a CI budget — a node test schedules a 60 s, 30-lane, 3000-note project (×10) and encodes its 60 s stereo WAV, asserted under 20 s (measured 69 ms, 0.13.8); `audio/scheduleClips.ts` is the scheduler, import-free. The Web Audio render runs on the audio thread and is not measurable in node.

## Design note on FR-001 (streaming long audio) — partly shipped

**Windowed playback (0.17.2):** a used range over 60 s is decoded in 30 s windows — the first at load, the next fetched ~20 s ahead of the playhead while playing, all of them before an export; `scheduleClips` emits one piece per decoded window and `clipBuffer` picks the window covering the clip's start for the drawing.

**Shipped (0.14.2, 0.15.0):** a long recording (≥ 60 s) is decoded only for the range its clips use — a WAV with two range requests (RIFF header, then the sample bytes plus a 2 s margin, a fresh 44-byte header in front); any other format through the engine's `GET /api/tracks/:id/excerpt?start&end`, which decodes the range with ffmpeg and answers a WAV (204 under 60 s or an unknown duration that is short, 501 without ffmpeg, 422 over 10 minutes — all fall back to the whole decode). The buffer is stored under `<url>#<fromSec>` and clip resolution/trimming/drawing/export subtract the offset (`clipBuffer`, `scheduleClips`, `TimelineClip`, `TimelineLane`, `aiParts`; a warp request fetches the full source). Measured: a 180 s WAV and a 180 s MP3, each with a 10 s clip, decoded 5.1 MB · 14 s instead of 71 MB · 194 s (MP3 whole would be ~69 MB); export and playback verified. Fallbacks: warped, short or mostly-used files decode whole. Diagnostics (0.13.9) reports decoded memory and warns past 512 MB.

**Still planned:** window-by-window playback when a clip itself uses many minutes (a ring of ~10 s windows fetched and decoded as the playhead advances); today the used range decodes whole (at most the 10-minute excerpt, then the whole decode).

Below is the original design note for the rest; every clip's audio is still fetched and decoded whole when these steps do not apply (float32; a 10-minute stereo 48 kHz file is about 230 MB).

The streaming design, when it is built:

1. **Decode only the range a clip uses** — `trimStart..trimEnd` plus a crossfade margin, not the whole file. For WAV the engine's `FileResponse` already supports range requests: fetch the header, read the `data` offset, fetch the byte range and patch a 44-byte header onto it before `decodeAudioData`. For MP3 the range must start on a frame boundary (`0xFFE` sync) and be decoded as a standalone stream; if that proves unreliable the fallback is a media element.
2. **Windows while playing** — a ring of ~10 s windows around the playhead, the next one fetched and decoded ahead of time and scheduled as an `AudioBufferSourceNode` when the current one ends; seeks and loops drop the ring and start from the playhead's window.
3. **Export stays whole** — `OfflineAudioContext` needs whole buffers; the render already runs off the audio thread, and the decode for an export can be chunked and concatenated at the seam (sample-accurate because the PCM is exact).

It is not attempted yet because it touches the scheduling loop in `useTimelineEngine` and the warp cache; the guard and diagnostics are the safe first step.

## Open

- FR-001 streaming for long files (see the design note above).

**Done (0.17.2):** all five requirements — diagnostics, warp cache, worker encode, render reuse, windowed playback (used ranges over 60 s in 30 s windows; export loads all).
