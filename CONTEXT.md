# nano-cloud — Design Context

## Intent

A small system for structured text, data analysis, and reports that can be deployed as a real, networked personal cloud. Implementation target is Plan 9 / 9front so that networking, authentication, and remote access come from 9P rather than from additional software layers.

## Why Plan 9 / 9front

- Network transparency is native: export a directory with `exportfs` and any client with credentials can mount it.
- Acme already unifies editing, shell interaction, and tool invocation around text selections and plumbing.
- The system is small enough that a single 9front machine (or a tiny cluster) can be the entire cloud.
- No need to re-implement file serving, auth, or remote access.

## Core model

- Projects are directories containing notes, data files, and generated output.
- Data is plain text or simple structured text (fixed records, delimited tables, etc.).
- Operations (scan, aggregate, format, report) are short programs or rc scripts invoked via Acme plumbing or direct execution.
- The “interface” is Acme (or Acme-style interaction). There is no separate GUI application.
- Persistence and distribution are just the filesystem + 9P.

## Relationship to pico-cloud

Nano-cloud is the slightly larger, networked sibling of pico-cloud:
- pico-cloud stays inside Forth blocks and targets freestanding / CollapseOS / Dusk environments.
- nano-cloud uses ordinary files and Plan 9’s network model so it can be mounted and used remotely with almost no extra code.

Both aim for high power-per-line and avoid conventional office suites.

## Minimum viable features

- Directory layout convention for a project.
- A few helper commands or plumbing rules for common data and reporting tasks.
- Example that shows creating a note, adding a small data file, running a calculation or aggregation, and producing a report.
- Documentation for exporting the project over 9P and mounting it from another machine (9front, drawterm, or other 9P client).

## Non-goals (prototype)

- Full office-suite feature parity.
- Web front-end.
- Complex database or indexing beyond what short text tools can do.
- Anything that requires a large external runtime on the 9front host.

## Next steps

1. Define the project directory layout and a couple of example files.
2. Write the first small rc or C helpers (or pure Acme plumbing).
3. Document a minimal 9front setup and 9P export/mount workflow.
4. Test the round-trip: edit on one machine, mount and view/report on another.
