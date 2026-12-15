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

- **FR-001**: - **FR-001**: Long audio is streamed from the engine with a ring buffer instead of fully decoded.
- **FR-002**: - **FR-002**: Stretched buffers are keyed by (source, original BPM, project BPM) and cached on disk.
- **FR-003**: - **FR-003**: The offline render reuses the live graph's nodes rather than building a parallel one.
- **FR-004**: - **FR-004**: A diagnostics panel reports buffer size, voice count, memory and last render time.
- **FR-005**: - **FR-005**: A performance budget is tested in CI (render 60 seconds of a synthetic project under N seconds).

## Out of scope

- Features owned by other milestones; cross-references only.
- A rewrite of the Vue interface or the engine.

## Success criteria

- The stories above are demonstrated in the running app, with a screenshot or a test for each.
- The milestone is marked done in `specs/ROADMAP.md` with the version it shipped in.
