# Feature Specification: Onboarding and templates

**Feature Directory**: `specs/011-onboarding-and-templates/`  
**Status**: Planned  
**Milestone**: 011

## Objective

A new person meets a prompt box, a warning about models, and four engines. Nothing teaches, nothing is pre-filled, and the empty states are blank panels. The only route to a first song is reading the docs.

This milestone is the first sixty seconds: templates that play, a tour that is three clicks, and empty states that name the one action that fills them.

**The rule it is held to (GarageBand's):** a person emerges into the studio by example, not by learning controls. The first screen shows one path forward, the template *is* the tutorial, and everything else waits behind "More" until it is asked for.

## Who benefits and why

- **Composers** get a studio that behaves like the tool they already know.
- **The maintainer** gets a slice small enough to finish and prove.
- **Agents** get a surface whose state is legible and whose actions are reversible.

## User stories

### User story 1 — First run makes music (Priority: P1)

A three-step first run: choose a template, hear it, change the tempo.

**Independent test**: With the bar, a fresh install reaches a playing project in under 60 seconds, no model needed.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 2 — Templates that teach (Priority: P1)

Templates ship as projects with named lanes, a tempo, a progression and notes on why.

**Independent test**: With the bar, 'Lo-fi' opens with four lanes and a comment per lane.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 3 — Empty states that help (Priority: P2)

Projects, library and samples empty states name the action and offer it.

**Independent test**: With the bar, an empty library offers upload and generate, in place.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

## Requirements

- **FR-001**: A template is a project JSON with a name, a description, a BPM, lanes and clips, shipped with the app.
- **FR-002**: The first run can be skipped and is never shown again.
- **FR-003**: Every empty state has a primary action and one sentence of why.
- **FR-004**: The docs page is reachable from the help button and from every empty state.
- **FR-005**: Onboarding works with no engine and no model.
- **FR-006**: "Show me" plays the 40-second tour in place and then offers to do the same thing on the person's own project.
- **FR-007**: Write mode shows at most seven controls at rest; the count is checked in the onboarding test.

## Out of scope

- Features owned by other milestones; cross-references only.
- A rewrite of the Vue interface or the engine.

## Success criteria

- The stories above are demonstrated in the running app, with a screenshot or a test for each.
- The milestone is marked done in `specs/ROADMAP.md` with the version it shipped in.

## Status (0.11.x)

**Shipped:** three built-in templates, *Save template* / *Your templates*, a first-run card (three steps, skippable, remembered), empty states with actions and a docs link, a 25-second tour in the docs and the home page. **Shipped since:** Show me plays the tour in place and offers to open the Lo-fi template and try it (FR-006, 0.12.7). **Shipped since:** Write/Mix modes; Write holds seven controls at rest, the rest behind More or in Mix; the budget is `WRITE_PRIMARY_CONTROLS` in `utils/editorModes.ts` and a node test checks it (0.13.6).

**Done** (0.13.6): first-run card, built-in and user templates, empty states, tour with a template handoff, and the seven-control Write mode. **Piano starters (0.21.0):** the three starters (Lo-fi, Cinematic, Club) play the sampled Salamander Grand Piano on every lane; their · synth twins keep the original triangle/sine/square instruments (same notes).
