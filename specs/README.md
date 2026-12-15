# ACRYLDAW specs

Spec Kit lives in `.specify/` (templates, scripts, this project's constitution). Every milestone is a folder here:

```
specs/
  001-daw-refactor-improvements-and-tech-debt/   the standing ledger + this round's design
    spec.md        what it is for, user stories, acceptance
    plan.md        how it will be built, in tracks
    tasks.md       the actionable list
    design/        mockups and UX notes (acrylaxi)
  002-.../         the next milestone, same shape
```

## Rules

- A milestone folder is named `<nnn>-<slug>`, numbered in the order it will ship. Numbers are never reused.
- `spec.md` is written before code and is the contract: user stories with priorities, requirements, acceptance scenarios. `plan.md` names the seams and the order. `tasks.md` is the list that gets ticked.
- The standing ledger for debt and refactors is `001-…`; new debt is appended to its `tasks.md`, never scattered in comments.
- A design decision that changes the interface gets an artifact in that milestone's `design/` (an `acrylaxi` page is the default: it opens in the browser and takes annotations).
- Status lives in `specs/ROADMAP.md` — one row per milestone, with the state (`planned`, `active`, `done`) and the version it shipped in.

## Working a milestone

1. Read `spec.md` and the constitution (`.specify/memory/constitution.md`).
2. Make `design/` when the milestone touches what a person sees.
3. Work `tasks.md` from the top; each task ends with its proof (a test, a screenshot, a scenario).
4. Ship to `main`; update `ROADMAP.md` and the version in `blend.yaml` + `package.json`.
