# Feature Specification: Release and desktop

**Feature Directory**: `specs/013-release-and-desktop/`  
**Status**: Planned  
**Milestone**: 013

## Objective

Shipping is manual: a tag, a build, an entry, a release, a demo. The desktop build is an Electron shell around the same server, unsigned, without auto-update. A person who wants the app on their laptop has to clone a repository.

This milestone makes ACRYLDAW installable and updatable: signed builds, a release workflow, auto-update, and a desktop app that is more than a browser tab.

## Who benefits and why

- **Composers** get a studio that behaves like the tool they already know.
- **The maintainer** gets a slice small enough to finish and prove.
- **Agents** get a surface whose state is legible and whose actions are reversible.

## User stories

### User story 1 — Install it like an app (Priority: P1)

A signed macOS/Windows/Linux build from a release page, with the engine bundled or fetched on first run.

**Independent test**: With the bar, a person installs the app, opens it, and reaches a playing template without a terminal.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 2 — Ship without rituals (Priority: P1)

One command (or a tag) runs tests, builds the interface and the entry, publishes the release, and attaches the demo.

**Independent test**: With the bar, a release from a clean clone takes under 15 minutes and nothing is manual.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 3 — Update itself (Priority: P2)

The desktop build checks for a new release and updates with the user's consent.

**Independent test**: With the bar, a version behind offers the update in-app.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

## Requirements

- **FR-001**: The release workflow builds the interface, the registry entry and the installers from the same commit.
- **FR-002**: The desktop shell bundles the engine's Python environment or provisions it on first run with a visible progress state.
- **FR-003**: Builds are signed (macOS notarised, Windows signed) and the process is documented.
- **FR-004**: Auto-update is opt-in and never interrupts a session.
- **FR-005**: The desktop menus expose the app's real actions (new project, export, open docs).

## Out of scope

- Features owned by other milestones; cross-references only.
- A rewrite of the Vue interface or the engine.

## Success criteria

- The stories above are demonstrated in the running app, with a screenshot or a test for each.
- The milestone is marked done in `specs/ROADMAP.md` with the version it shipped in.

## What replaced the old desktop app

Removed in 0.11.0: the `desktop/` Electron wrapper from before the Blend conversion. The ACRYL frame provides the desktop shell (`npm run desktop` runs `@acryldev/desktop-shell`), its window and menu are visible to the door (`acryl window list`, `acryl menu list`), and the frontend's `window.acryldaw` bridge is optional — absent in the frame and in a browser, so nothing depends on it.

## Status (0.11.x)

**Shipped:** a tag `v*` runs typecheck, tests and the interface build and publishes a GitHub release with notes from `CHANGELOG.md` and `docs/demo.mp4`; CI runs on `main`; the pre-Blend `desktop/` wrapper is removed — the ACRYL frame's `desktop-shell` is the desktop (see below). **Open (shell-owned):** signed installers, bundling the engine's Python environment, opt-in auto-update, and desktop menu items for the app's own actions (FR-002…005).
