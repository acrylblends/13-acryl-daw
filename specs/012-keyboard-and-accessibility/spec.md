# Feature Specification: Keyboard and accessibility

**Feature Directory**: `specs/012-keyboard-and-accessibility/`  
**Status**: Planned  
**Milestone**: 012

## Objective

Transport, editing and navigation are mouse-first. A few shortcuts exist, undocumented. Controls have no consistent focus ring, sliders are not labelled, the timeline is not reachable by keyboard, and RTL languages mirror the layout but not the timeline.

This milestone makes the studio operable without a mouse and legible to a screen reader, and finishes the right-to-left story.

## Who benefits and why

- **Composers** get a studio that behaves like the tool they already know.
- **The maintainer** gets a slice small enough to finish and prove.
- **Agents** get a surface whose state is legible and whose actions are reversible.

## User stories

### User story 1 — Everything on a key (Priority: P1)

Space plays, J/K/L scrub, S splits, and every menu action has a shortcut shown next to it.

**Independent test**: With the bar, a full edit (split, trim, duplicate, export) is possible with the keyboard.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 2 — Reachable and labelled (Priority: P1)

Focus order follows the screen, every control has a name, and the timeline announces the playhead.

**Independent test**: With the bar, a screen reader reads a project's lanes and the current selection.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 3 — Right-to-left that works (Priority: P2)

Timeline, mixer and header mirror correctly; nothing overlaps at 200% zoom.

**Independent test**: With the bar, Arabic and Hebrew layouts have no clipped labels and the timeline still reads left-to-right musically.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

## Requirements

- **FR-001**: A shortcut registry with a help sheet (press `?`) and per-action entries.
- **FR-002**: Visible focus rings on every interactive element, including custom sliders and the timeline.
- **FR-003**: ARIA roles for the transport, the lane list and the mixer; the playhead is an `aria-live` status.
- **FR-004**: 200% zoom and 1440×900 both work; no horizontal scroll at 1280 wide.
- **FR-005**: RTL is tested on one Arabic and one Hebrew session.

## Out of scope

- Features owned by other milestones; cross-references only.
- A rewrite of the Vue interface or the engine.

## Success criteria

- The stories above are demonstrated in the running app, with a screenshot or a test for each.
- The milestone is marked done in `specs/ROADMAP.md` with the version it shipped in.

## Status (0.11.x)

**Shipped:** one amber focus ring on every control, a *Skip to the studio* link, the shortcut sheet (`?`) including Q (quantize), Ctrl+C/Ctrl+V (copy/paste), a named timeline region, the playhead exposed as a slider (`aria-valuenow`), RTL-aware chrome with the timeline pinned left-to-right, and reduced-motion. **Verified:** 1280×720 and 720×450 (200% of a 1440 window equivalent) show no horizontal scroll on home, Create, library, editor and models (0.12.7); an Arabic and a Hebrew session of all five pages show `dir=rtl`/`lang` set, no horizontal overflow, and the editor's timeline pinned `dir=ltr` (0.13.7). The playhead is a slider by design (an `aria-live` readout would announce many times a second), noted as the one deviation from FR-003. **Done.**
