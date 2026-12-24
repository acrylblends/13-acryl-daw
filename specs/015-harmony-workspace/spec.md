# 015 — Harmony workspace (ACRYL Composer parity, our own implementation)

## Why

ACRYL Composer brought a harmony workstation; ACRYLDAW took the harmony engine, the hook lab, charts, the sampled piano, the unity panels, backing styles, the scratchpad, transpose and the roll. The pieces Composer still had and the DAW did not are the ones a songwriter uses to start a song from harmony: a library of chords and progressions to audition, a progression editor, moods, "which key is this progression in?", the numbers of any MIDI file, and the agent tools that wrap them. All of it is re-implemented here from the MIT harmony engine (`plugins/harmony/engine.ts`, shared with ACRYL Composer) — no licensed chord pack is copied, bundled or required.

## Requirements

- **FR-001 (pack, 0.18.0)**: our own generated chord & progression pack: every one of the 22 chord qualities on each of the 12 roots; for each of the seven modes of the major family (Ionian … Locrian) every 3- and 4-chord progression built from the mode's seven triads (7³ from the tonic, 7⁴ in all), each with Roman numerals and chord names; searchable, playable with the studio's piano, in a curated order (cadences first).
- **FR-002 (progression editor, 0.18.1)**: move, duplicate and remove chords; borrowed chords iv, bVI, bVII, bIII, bII; "add a bass"; tempo 50–150 %; a looped backing-track player with a metronome; export MIDI (many tracks).
- **FR-003 (moods, open)**: Happy / Sad / Dark / Epic / Dreamy buttons that set mode, tempo and progression; a Surprise me (random key/mood).
- **FR-004 (identify paste, open)**: paste a progression (chords separated by spaces, commas or pipes) and see the keys it fits.
- **FR-005 (MIDI numbers, open)**: drop a `.mid`/`.midi` file and see its pitch-class numbers, the scales and keys that contain them.
- **FR-006 (agent tools, 0.18.3)**: `daw_identify`, `daw_scales_for`, `daw_chord`, `daw_keys`, `daw_mood`, `daw_progression`, `daw_pack` — original wrappers around the same engine.
- **FR-007 (Harmony page, 0.18.0 →)**: a `Harmony` section in the DAW's navigation with the pack, and later the progression editor, moods, identify and MIDI numbers.

## Status

- 0.18.0: FR-001 and the page shell (FR-007) shipped — `utils/harmonyPack.ts`, `views/harmony/HarmonyPage.vue`, `/harmony` route and nav section, docs and screenshot.
- 0.18.1: FR-002 shipped — move/duplicate/remove, borrowed chords, add a bass, drums (four backing styles), tempo 50–150 %, looped player with metronome, MIDI export with channel-10 drums (also `projectToMidi` now honours a note's channel), Open in the editor (`utils/harmonyScore.ts`, `createProject`).
- 0.18.2: FR-003, FR-004 and FR-005 shipped — moods (Happy/Sad/Dark/Epic/Dreamy with mode, tempo and progression) and Surprise me (`utils/harmonyMoods.ts`); Identify a pasted progression → keys with Roman numerals, Use puts the chords in the tray (`utils/harmonyIdentify.ts`); a dropped MIDI file → pitch-class numbers with counts, keys and scales (`utils/midiNumbers.ts`).
- 0.18.3: FR-006 shipped — the seven harmony tools (`plugins/daw-tools/harmonyTools.ts` + `index.ts`, 31 tools in all): `daw_chord`, `daw_identify`, `daw_scales_for`, `daw_keys`, `daw_mood`, `daw_pack` (pure, engine-free) and `daw_progression` (writes Chords/Bass/Drums lanes into a project, optional tempo).
- All seven requirements are shipped. 0.18.4: final verification — 132 tests, `tsc` clean, dev-host check 121 rows, archive smoke test PASS. **Done.**
