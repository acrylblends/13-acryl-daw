# 016 — MusicXML sheet viewer and piano player

## Why

A MusicXML score from a notation app (or from ACRYL DAW's own MusicXML export) should be readable and audible in the
studio the way a sheet-music web app does it: the staff with its chords, the section marks, and a playback cursor on
the sampled piano. The editor's score import turns a MusicXML into a score for a MIDI clip; the Sheet page is the
read-and-listen view.

## Requirements

- **FR-001**: a **Sheet** page (`/sheet`, header section) accepts a MusicXML score-partwise `.musicxml` / `.xml`, or a
  packed `.mxl` (unzip via `DecompressionStream`), by file picker or drag and drop.
- **FR-002**: the sheet is drawn with abcjs: staff notation, chord symbols above the bars, the rehearsal marks as
  section annotations, bar numbers at the start of each system.
- **FR-003**: **Play** sounds the score on the sampled Salamander piano (a Synth switch), with an orange cursor and a
  highlight of the sounding notes, a position clock, click-to-seek and a 50–150 % tempo.
- **FR-004**: **Open in the editor** creates a project with the notes on a piano lane and the sections from the
  rehearsal marks.
- **FR-005**: the parser reads MusicXML `<rehearsal>` marks (sections) and the score mapping uses them (line breaks).

## Status (0.22.0)

All five shipped: `views/sheet/SheetPage.vue`, `utils/mxl.ts`, `utils/sheetMusicXml.ts`; `parseMusicXml` sections;
`musicXmlToScore` sections. Tests: `test/sheetMusicXml.test.ts`. Docs section "Sheet music (MusicXML)" + screenshot.
**Done.**
