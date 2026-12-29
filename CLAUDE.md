# Family Zoo — Current (Chord edition) — Claude Project Memory

> Project-specific context for Claude Code sessions in this folder. Shared context
> (toolchain, commands, testing standard, conventions) comes from the workspace
> `CLAUDE.md` one level up, which Claude Code loads automatically. Do not restate
> it here; link to it.

<!-- workspace: ../CLAUDE.md -->

## Project Identity

**Name:** Family Zoo — Current (the finished zoo)
**Purpose:** The master story for a sixteen-step tutorial for Chord, the Sharpee
authoring language, and the hub's **Current** entry.
**Engine:** Sharpee / Chord. The exact version is pinned in `package.json`, held across
the whole `@sharpee/*` scope by an `overrides` block.
**Repository:** https://github.com/Johnesco/familyzoo
**Live:** https://johnesco.github.io/familyzoo/

## Project Context

Family Zoo builds one game across sixteen steps, v01 (one room, about fifty lines) to
v16 (the whole zoo, about eight hundred). Each step is published as its own repo,
`familyzoo-v01` … `familyzoo-v16`, so the hub can show the whole trail; the model is
[`multi-version-guide.md`](https://github.com/Johnesco/ifhub/blob/main/reference/multi-version-guide.md).

## Key Design Decisions (do not change without discussion)

- **One master, sixteen cumulative steps.** `familyzoo.story` is the finished zoo. Each step
  repo holds its own `.story`: the step before it plus one idea. There is no slicing tool
  or step map; the steps are edited in place, and a change that belongs to every step from
  vN on is made in vN … v16 and the master. v16's body must stay identical to the
  master's (only the header differs); check with a diff after any change.
- **A step's title lives in six places.** Its `.story` header, its opening test card,
  `ifhub.conf`, its README, and here in `README.md` and `landing.json`. A rename touches all
  six, then a rebuild and `ship.py --refresh-pages`.
- **Chord, not TypeScript.** Reworked from the 0.9.x TypeScript edition on 2026-09-10; the
  old edition is kept in `legacy/`. Chord 4.0 removed the TypeScript
  hatches (`define text … from`, ADR-361 D1), so the story must be pure Chord.
- **Built output is the artifact.** `play.html`, `game.js`, `tests.html` and the walkthrough
  files are committed and served by GitHub Pages. IF Hub does not build or test: build in
  the workspace first, then ship.

## File Structure Overview

```
familyzoo/
├── CLAUDE.md              THIS FILE
├── README.md              public documentation, including the step table
├── ifhub.conf             the IF Hub card (versionPrimary = yes)
├── landing.json           prose for the GROUP landing page; build_landing.py renders it
├── index.html             into index.html for the whole trail
├── familyzoo.story        the master story
├── familyzoo.tests/       the master's tests document (segmented, one file per line)
├── play.html, game.js     the built player
├── tests.html             the test report
├── walkthrough*.txt       walkthrough, its output, and the guide
├── src/                   browser entry plus generated story-ir.ts / version.ts
└── legacy/                the 0.9.x TypeScript edition
```

## Working in this project

**SDLC profile:** core

Shared rules live in the workspace `../CLAUDE.md` (loaded automatically). Build and ship:

```bash
python ../tools/build.py familyzoo --force        # rebuild the master
python ../tools/build.py familyzoo-vNN --force    # rebuild one step: game.js, tests.html, walkthrough
python C:/code/ifhub/tools/ship.py familyzoo-vNN  # publish one step + register it on the hub
python C:/code/ifhub/tools/build_landing.py familyzoo --force   # regenerate index.html
```

`ship.py` takes one game per run. Use `--refresh-pages` when a title changes, so the
step's own `index.html` is rewritten. Building and testing tools exist only in the local
workspace; a cloud session can run `npx sharpee test` but cannot produce `tests.html`.

This project uses the [sdlc-baseline](https://github.com/Johnesco/sdlc-baseline) universal
workflow. Claude must follow these canonical docs:

- [Workflow (7 steps)](https://github.com/Johnesco/sdlc-baseline/blob/main/docs/workflow.md)
- [Roles & hat-switch protocol](https://github.com/Johnesco/sdlc-baseline/blob/main/docs/roles.md)
- [Definition of Done](https://github.com/Johnesco/sdlc-baseline/blob/main/docs/definition-of-done.md)
- [Severity & priority matrix](https://github.com/Johnesco/sdlc-baseline/blob/main/docs/severity-matrix.md)
- [Commit, PR, and branch conventions](https://github.com/Johnesco/sdlc-baseline/blob/main/docs/commit-conventions.md)
- [Release management](https://github.com/Johnesco/sdlc-baseline/blob/main/docs/release-management.md)
- [Testing](https://github.com/Johnesco/sdlc-baseline/blob/main/docs/testing.md)
- [Backlog hygiene](https://github.com/Johnesco/sdlc-baseline/blob/main/docs/backlog-hygiene.md)
- [ADR protocol](https://github.com/Johnesco/sdlc-baseline/blob/main/docs/adrs.md)
- [Profiles](https://github.com/Johnesco/sdlc-baseline/blob/main/docs/profiles.md)

**Three non-negotiables:**

1. **No code without a ticket.** An Issue, or an ADR stub for a decision.
2. **Decide before you build.** Anything above a tuning tweak gets a six-line ADR stub first.
3. **Claude cannot QA its own work.** The Verify column is always human-owned.

## Project History

### Recent Changes
- 2026-12-28 (#20): the master and all sixteen steps moved to the current engine (syllabus E6). No story, test or README change; every repo compiles and passes its tests. Every walkthrough was replayed: v01-v15 match line for line, and v16 and the master differ only in the parrot's random after-hours lines. Merged and shipped 2026-12-29.
- 2026-12-19 (#19): the master and all sixteen steps moved to the then-current engine (syllabus E5). The release reads a bracket in prose as styling and a header prologue as a phrase; the zoo has neither, so no story changes. Every repo compiles and passes its tests, and each walkthrough's output is byte-for-byte the same. Merged and shipped 2026-12-19.
- 2026-12-14 (#18): the master and all sixteen steps moved to the then-current engine (syllabus E4). Chord stays at 4.3.0 and no story changes. The release only changes what VERSION prints, the wording of the advisory noun check in `sharpee test`, and data the editor reads. The walkthrough's output is byte-for-byte the same. Merged and shipped 2026-12-14.
- 2026-12-02 (#17): the master and all sixteen steps moved to the current engine (syllabus E3–E3c). The new Chord refuses a separate `aka` line, so the words join the `create` line (upstream ADR-410), and every thing says `singular` or `plural` (ADR-409), with five names spelling their other form: `plural of rope perch`, `metal shelf`, `bush baby`, and `singular of radios`, `bags of animal feed`. The player gains the other number of a thing's name (EXAMINE BOOTHS); the 197-command walkthrough is otherwise unchanged. v01's README now names `singular`, v03's `plural` and `plural of`, v10's `singular of`; v02, v03 and `landing.json` show `aka` on the `create` line. Merged and shipped 2026-12-03.
- 2026-11-20 (#16): the master and all sixteen steps moved to the current engine. The opening is no longer turn 1 (upstream ADR-404): each tests tree's `boot` card is folded into its `opening` card, and the `at turn` numbers in v14–v16 and the master drop by one (syllabus E2a) so the announcements land on the same commands as before. 5.7.1 makes an `emit` print nothing (#724, ADR-405), which needed no change here. Merged and shipped 2026-11-20.
- 2026-11-18 (#15): the master and all sixteen steps moved to the current engine (syllabus E1). No story change; the release only changes how the browser page restores after a reload. Merged and shipped 2026-11-19. The next move, to 5.7.0 (the opening stops being a turn), is #16.
- 2026-11-14: The master and all sixteen steps moved to the current engine (#14).
  Chord now refuses a story action that repeats standard grammar, and *stroke* is
  standard touching grammar, so v13–v16 and the master add `remove from action touching`
  / `stroke the thing` above `define action petting`: STROKE stays a petting verb. `emit petted` and `emit fed`
  were deleted: nothing listened, and they printed a generic line before each animal's own
  reply (write-up: `docs/stroke-fix.md`). In the lit Supply Room the
  flashlight now says "You switch on the flashlight." (upstream #667 fixed the old text).
- 2026-10-28: v16 renamed "After Hours & Story States"; the master moved to the Chord 4
  engine with the steps and shipped (#12).
- 2026-10-27: All sixteen steps moved to Chord 4 and rebuilt. v16's TypeScript hatch
  (`chord-extras.ts`) was replaced by `define phrase flavor, cycling` and
  `define phrase aside, first-time`; the after-hours confessions now wait for the keeper
  to leave and for the player to be with the animal.
- 2026-09-17: All sixteen steps and this master shipped on the previous engine.
- 2026-09-10: Chord edition replaced the 0.9.x TypeScript edition (kept in `legacy/`).
