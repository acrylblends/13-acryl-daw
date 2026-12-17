# Feature Specification: Generation workflows

**Feature Directory**: `specs/005-generation-workflows/`  
**Status**: Planned  
**Milestone**: 005

## Objective

Generation works: a prompt becomes takes in the library. What it lacks is the workflow around it — no candidates to compare, no prompt history, no style reuse, no way to feed a good result back as a reference, and LoRA is a separate laboratory with its own vocabulary.

This milestone treats generation as part of composing: candidates, takes, history, styles, references and LoRA, in one place.

## Who benefits and why

- **Composers** get a studio that behaves like the tool they already know.
- **The maintainer** gets a slice small enough to finish and prove.
- **Agents** get a surface whose state is legible and whose actions are reversible.

## User stories

### User story 1 — Compare candidates (Priority: P1)

Four candidates of one prompt, side by side, auditioned in place, one promoted to a track.

**Independent test**: With the bar, a four-candidate set is compared without leaving the page and one is kept.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 2 — Keep the prompt that worked (Priority: P1)

Every generation records its prompt, engine, model and seed; a past prompt is one click away.

**Independent test**: With the bar, a prompt from yesterday is re-run with one click and a new seed.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 3 — Style from what I already have (Priority: P2)

Train a LoRA on selected tracks, and see its progress as part of the create flow.

**Independent test**: With the bar, a style trained on five tracks appears as a choice next to the engines.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

## Requirements

- **FR-001**: A generation request stores engine, model, seed, prompt, lyrics and reference in the job, and the library keeps them.
- **FR-002**: Candidates are takes of one job; promoting one keeps the others reachable.
- **FR-003**: Prompt history is searchable by text and filterable by engine.
- **FR-004**: A reference (audio to audio) can be a library track, a lane, or a selection of the timeline.
- **FR-005**: LoRA training is a job with progress, logs and a resulting style usable from Create.

## Out of scope

- Features owned by other milestones; cross-references only.
- A rewrite of the Vue interface or the engine.

## Success criteria

- The stories above are demonstrated in the running app, with a screenshot or a test for each.
- The milestone is marked done in `specs/ROADMAP.md` with the version it shipped in.

## Status (0.11.x)

**Largely shipped before the Blend conversion** — takes of a job with compare/promote (`TakeMenu`, `TakeRow`, `TakeCompare`), prompt styles, and LoRA training (`LoraTrainingPage`, `stores/loraTraining`). **Shipped since:** prompt history — every prompt is recorded per engine (`prompts` table, `/api/prompts`), and the Create page's History dialog searches it by text, filters by engine, and puts a prompt back into its engine's form (0.12.5). **Shipped since:** a take's ⓘ dialog shows the stored request fields (0.13.4). **Shipped since:** a reference from a timeline clip — Reference in the editor hands its audio to ACE-Step, Stable Audio or ACE Music (0.13.5); a timeline *selection* beyond one clip is not offered.

**Done** (0.13.5): takes, styles, LoRA training, prompt history, reference from a timeline clip. A time selection beyond one clip is not offered — recorded in OPEN.md.
