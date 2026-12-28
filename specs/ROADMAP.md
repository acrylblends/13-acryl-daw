# Roadmap

One row per milestone. A milestone is a folder in `specs/`; `001` is the standing ledger and is never closed.

| # | Milestone | State | Ships in | Why |
|---|---|---|---|---|
| 001 | [Refactor, improvements and tech debt](./001-daw-refactor-improvements-and-tech-debt/spec.md) | **active** | continuous | The ledger: the agent-era cleanup, engine seams, and this round's UX review. |
| 002 | [Arrangement sections](./002-arrangement-sections/spec.md) | **done** | 0.7: bar, loop, rename, move, duplicate, per-section volume and mute | Intro/verse/chorus blocks, so a song is more than a row of clips. |
| 003 | [Timeline editing power](./003-timeline-editing-power/spec.md) | **done** | 0.10–0.17: quantize, copy/paste, ripple, volume automation, takes + comping, tempo map (steps and ramps, re-timing) | Comping, quantize, tempo map, automation lanes, ripple edits. |
| 004 | [Mixer pro](./004-mixer-pro/spec.md) | **done** | 0.5–0.8: meters, presets, shared reverb/delay sends | Presets, meters, sends, gain staging — a mixer that can be trusted. |
| 005 | [Generation workflows](./005-generation-workflows/spec.md) | **done** | takes, styles, LoRA, prompt history (0.12.5), reference from a timeline clip (0.13.5) | Candidates, takes, prompt history, styles, LoRA without the wall of knobs. |
| 006 | [Library and assets](./006-library-and-assets/spec.md) | **done** | 0.9: drawer, drag onto a lane, used-by, guarded delete, folders | Samples, folders, dedupe, drag to timeline, regenerate. |
| 007 | [Notes and score](./007-notes-and-score/spec.md) | **done** | 0.9–0.13: MIDI drop/export (multi-track → lanes, tempo), piano roll, clip ↔ staff, MusicXML | Edit the staff, not only the piano roll; MIDI in and out. |
| 008 | [Agent actions and playback](./008-agent-actions-and-playback/spec.md) | **active** | 0.11 ✓ analyse, play/stop, sections, harmony, mix + section mix; cards are frame-side | The agent plays, loops and arranges through tools — not only reads. |
| 009 | [Export and interchange](./009-export-and-interchange/spec.md) | **done** | 0.9–0.13: loudness, scopes, tags, MusicXML, render reuse, progress + cancel, worker encode | Stems, DAWproject, MIDI, MusicXML, loudness-normalised mixes. |
| 010 | [Audio engine performance](./010-audio-engine-performance/spec.md) | **done** | 0.9–0.17: diagnostics, warp cache, non-blocking encode, render reuse, used-range decode, windowed playback, render budget in CI | Big projects stay real-time; renders stop blocking the page. |
| 011 | [Onboarding and templates](./011-onboarding-and-templates/spec.md) | **done** | 0.11–0.13: first-run card, templates, your templates, empty states, tour handoff, seven-control Write mode | A first run that makes a song in a minute, and templates that teach. |
| 012 | [Keyboard and accessibility](./012-keyboard-and-accessibility/spec.md) | **done** | 0.9–0.13 ✓ focus ring, skip link, shortcut sheet, slider playhead, Write mode, RTL rehearsed, zoom/overflow audit | Every action on a key, every control labelled, RTL that holds. |
| 013 | [Release and desktop](./013-release-and-desktop/spec.md) | **active** | 0.9–0.11 ✓ tag → release, desktop wrapper removed; installers/menus next | Signed installers, auto-update, a desktop build that is not a browser tab. |
| 014 | [Music theory and Tonal](./014-tonal-theory/spec.md) | **done** | 0.10: harmony engine, `/api/harmony`, Theory drawer, `daw_harmony`, scale-aware sketches |
| 016 | [MusicXML sheet viewer](./016-musicxml-viewer/spec.md) | **done** | 0.22.0: the Sheet page — MusicXML drawn with chords/sections/bar numbers, piano playback with cursor, tempo, open in the editor |
| 015 | [Harmony workspace](./015-harmony-workspace/spec.md) | **done** | 0.18–0.19: our own chord & progression pack, progression editing, moods + Surprise me, Identify paste, MIDI numbers (+ play), the seven harmony agent tools, voicings (every inversion), common progressions + next-chord ideas, final verification |

The consolidated list of what is open, and why: [OPEN.md](./OPEN.md).
