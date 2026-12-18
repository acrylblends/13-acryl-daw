# Feature Specification: Music theory and Tonal

**Feature Directory**: `specs/014-tonal-theory/`  
**Status**: Planned  
**Milestone**: 014

## Objective

ACRYLDAW writes notes by hand: scales and chords in `plugins/daw-tools/sketch.ts` and the templates are a handful of arrays, not a theory model. ACRYL Composer (the other Blend) uses Tonal for exactly this; the DAW does not — so it has no key detection, no chord naming, no scale suggestions, no roman-numeral analysis and no MIDI export of harmony.

Adopt Tonal (MIT) as the studio's theory library and build the theory features that make a DAW helpful: detect the key of a MIDI clip, name the chords it plays, suggest scales, and let the agent reason about harmony without hand-rolled interval arithmetic.

## Who benefits and why

- **Composers**: an imported MIDI file gets a key and a chord chart; a sketch's harmony is named in roman numerals.
- **The agent**: `daw_analyse` already measures loudness; theory lets it describe harmony ("the chorus is i–VI–III–VII in A minor") and act on it.
- **The maintainer**: one library (Tonal, MIT, already used in the composer) instead of private interval math.

## User stories

### User story 1 — the key of a clip (Priority: P1)

A person imports a MIDI or records a part; the studio names the likely key and shows the notes that fit.

**Independent test**: a four-bar MIDI progression in A minor is detected as A minor without the person stating it.

### User story 2 — chords by name (Priority: P2)

A chord clip shows its symbol (Am7, Fmaj7) in the clip header and the inspector, with numbers for the agent.

### User story 3 — the agent speaks harmony (Priority: P2)

`daw_harmony` returns the key, the chords per bar and roman numerals, so the agent can say what a section is doing.

## Requirements

- **FR-001**: Tonal is a frontend dependency (MIT); `plugins/daw-tools` may import it too (Node ESM).
- **FR-002**: The hand-rolled interval math in `sketch.ts` is replaced by Tonal calls, with the existing tests kept as the specification.
- **FR-003**: Key detection works on MIDI notes (pitch classes weighted by duration) and returns a tonic + mode + confidence.
- **FR-004**: Chord naming for a set of pitch classes uses Tonal's chord detection, with the fallback parser for unknown shapes.
- **FR-005**: The agent gets `daw_harmony {project}` → key per section, chord per bar, roman numerals.
- **FR-006**: No feature requires the engine; theory works offline in the page.

## Out of scope

- Audio-to-chords (a separate stack; milestone 005/010).
- Notation engraving (milestone 007).

## Success criteria

- Imported MIDI shows a key and a chord chart; the sketch tests pass through Tonal; the docs describe the theory panel with a screenshot.

## Status (0.11.x)

**Done in 0.9–0.10.** The harmony engine from ACRYL Composer (scales, chords, keys, Roman numerals, circle of fifths, intervals) at `plugins/harmony`, served at `/api/harmony`, `ctx.harmony`, the editor's **Theory** drawer (key + chord + Roman numeral per bar), `daw_harmony`, and scale-aware `daw_sketch` with chord symbols per bar.

**Shipped since (0.15.7):** the Theory drawer's panels from ACRYL Composer — circle of fifths (key, scale, triads, sevenths, modes), Identify (notes or a chord symbol → chord, keys, scales) — over the existing `/api/harmony` endpoints.
