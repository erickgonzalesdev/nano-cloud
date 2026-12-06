# nano-cloud — Design Context

## Intent

A small system for structured text, data analysis, and reports that can be deployed as a real, networked personal cloud. Implementation target is Plan 9 / 9front so that networking, authentication, and remote access come from 9P rather than from additional software layers.

It is an Org-mode analogue in capability (structured notes, embedded computation, tables/data, outlines, and report generation in one environment), but it is not an Org-mode clone. Structure, interaction, and extension follow Acme and Plan 9 conventions instead of Emacs outline markup and Babel.

## Coding style and philosophy

Code and design follow the intersection of suckless, 9front, and OpenBSD-adjacent values:

- **Small and clear.** Prefer the smallest program that does the job. Reject features that can be composed from existing tools.
- **Do one thing well.** Each helper is a short, focused program or plumbing rule. No frameworks, no plugin systems, no configuration languages unless absolutely required.
- **Text as the interface.** Prefer plain text, rc, and simple C. Avoid binary formats, complex serialization, and hidden state.
- **No unnecessary dependencies.** Stay within the Plan 9 / 9front base system (rc, C, Acme, 9P tools). Do not pull in external libraries or runtimes.
- **Explicit over magic.** Behavior should be obvious from reading the code and the file layout. Avoid clever indirection.
- **Correct and restrained.** OpenBSD-style caution: simple, auditable, and resistant to feature creep. Suckless-style refusal to add options “just in case.”
- **Composable.** Tools should work in pipelines and with Acme selections. Output should be usable as input to other tools.
- **Acme-native interaction.** Prefer selections, plumbing, and the tag over new UI or markup parsers. The editor is already the interface.

These constraints apply to both the tools themselves and to the conventions they rely on.

## Why Plan 9 / 9front

- Network transparency is native: export a directory with `exportfs` and any client with credentials can mount it.
- Acme already unifies editing, shell interaction, and tool invocation around text selections and plumbing.
- The system is small enough that a single 9front machine (or a tiny cluster) can be the entire cloud.
- No need to re-implement file serving, auth, or remote access.

## Core model

- Projects are directories containing notes, data files, and generated output. Hierarchy is the filesystem, not an outline parser.
- Data is plain text or simple structured text (fixed records, delimited tables, etc.).
- Operations (scan, aggregate, format, report) are short programs or rc scripts invoked via Acme plumbing, the tag, or direct execution on selections.
- “Sections,” outlines, and literate interleaving emerge from file naming, directory structure, and Acme’s ability to operate on any text, not from special markup.
- The interface is Acme. There is no separate GUI application and no requirement to parse Org-style syntax.
- Persistence and distribution are just the filesystem + 9P.

## Relationship to pico-cloud

Nano-cloud is the slightly larger, networked sibling of pico-cloud:
- pico-cloud stays inside Forth blocks and targets freestanding / CollapseOS / Dusk environments.
- nano-cloud uses ordinary files and Plan 9’s network model so it can be mounted and used remotely with almost no extra code.

Both aim for high power-per-line and avoid conventional office suites. Both provide Org-mode-like capabilities without cloning Org-mode’s implementation.

## Minimum viable features

- Directory and file naming conventions that support mixed notes + data + generated output.
- A few helper commands or Acme plumbing rules for common data and reporting tasks (usable on selections).
- Example project tree that demonstrates a note, a small data file, a calculation or aggregation, and a report.
- Documentation for exporting the project over 9P and mounting it from another machine (9front, drawterm, or other 9P client).

## Non-goals (prototype)

- Full office-suite feature parity.
- Org-mode syntax compatibility or an outline markup parser.
- Web front-end.
- Complex database or indexing beyond what short text tools can do.
- Anything that requires a large external runtime on the 9front host.
- Configuration files, plugin systems, or optional features that expand the surface area.

## Next steps

1. Define the project directory and file conventions (no special markup required).
2. Write the first small rc or C helpers (or pure Acme plumbing), keeping each under a few dozen lines and operable on selections.
3. Document a minimal 9front setup and 9P export/mount workflow.
4. Test the round-trip: edit on one machine, mount and view/report on another.
