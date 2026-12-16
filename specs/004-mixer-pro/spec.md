# Feature Specification: Mixer pro

**Feature Directory**: `specs/004-mixer-pro/`  
**Status**: Planned  
**Milestone**: 004

## Objective

The mixer has nine effect blocks, a volume slider and two letters. It has no meters, no gain staging, no sends and no presets — so a person cannot see clipping before they hear it, cannot reuse a good chain, and cannot tell whether the master is too loud.

This milestone makes mixing a feedback loop: meters everywhere, a preset system, real sends, and a master section that reports loudness.

## Who benefits and why

- **Composers** get a studio that behaves like the tool they already know.
- **The maintainer** gets a slice small enough to finish and prove.
- **Agents** get a surface whose state is legible and whose actions are reversible.

## User stories

### User story 1 — See the level (Priority: P1)

Peak and RMS meters on every channel and on the master, with a clip indicator that holds.

**Independent test**: With the bar, a channel driven 6 dB too hot shows it before the render.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 2 — Reuse a chain (Priority: P1)

Save the chain of one channel as a preset and apply it to another project.

**Independent test**: With the bar, a 'warm pad' preset saved in one project loads in another.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 3 — Send, not stack (Priority: P2)

A reverb and a delay bus that channels send to, with a return channel.

**Independent test**: With the bar, two channels share one reverb and the CPU cost is one reverb.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

## Requirements

- **FR-001**: Meters are page-side, fed from the playing graph and from the offline render.
- **FR-002**: A preset is a JSON of the channel chain with a name and a category, stored by the engine.
- **FR-003**: Two sends (A: reverb, B: delay) with per-channel amounts and return channels in the mixer.
- **FR-004**: The master reports integrated LUFS and true peak for the last render.
- **FR-005**: Bypass per effect, A/B compare, and a mono check button.

## Out of scope

- Features owned by other milestones; cross-references only.
- A rewrite of the Vue interface or the engine.

## Success criteria

- The stories above are demonstrated in the running app, with a screenshot or a test for each.
- The milestone is marked done in `specs/ROADMAP.md` with the version it shipped in.

## Status (0.11.x)

**Done in 0.5–0.8.** Per-lane and master meters (analyser), channel presets (Warm pad, Tight drums, Bright vocal + browser-saved chains), shared reverb and delay buses with per-channel sends in playback and in the stems export, and the section-level volume/mute overrides. Not built: a true-peak meter and gain-staging aids.
