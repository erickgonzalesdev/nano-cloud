# nano-cloud

Minimal Plan 9 / 9front-based system for structured text, data work, and reports.

An Org-mode analogue in capability (structured notes, data, calculation, and reports in one environment), implemented natively for Acme and Plan 9 rather than as a clone of Org-mode. Structure comes from the filesystem and Acme selections; interaction comes from plumbing and the tag; distribution comes from 9P.

The goal is a small, coherent environment you can actually deploy as your own networked cloud: documents, data files, and generated reports live as ordinary files, manipulated through Acme and short tools, then exported over 9P so any authorized client can mount and use them as if they were local.

Code and conventions follow suckless, 9front, and OpenBSD-adjacent principles: small clear programs, text as the universal interface, Acme-native interaction, no unnecessary dependencies, and resistance to feature creep.

## Concept

Plan 9 already provides the hard parts:
- Everything is a file
- 9P makes the network transparent
- Acme is a text-centric interface that treats the editor, shell, and tools as one system

Nano-cloud adds a thin set of conventions and helpers on top of that so the same machine can serve as a personal (or small-group) environment for notes, structured data, calculation, and reports—without a conventional web stack, database server, container layer, or Org-style markup parser.

## Relationship to pico-cloud

- **pico-cloud**: extreme minimalism. Forth + 1 KB blocks. Targets CollapseOS / Dusk OS / bare metal. Highest density, freestanding.
- **nano-cloud**: next step up. Plan 9 / 9front + files + Acme + 9P. Still small, but a real networked system you can deploy and mount from elsewhere.

Both avoid conventional GUI office software and keep the environment itself as the primary tool. Both deliver Org-mode-like capabilities without cloning Org-mode.

## Minimum viable prototype

1. File and directory conventions for mixed document + data projects (filesystem as structure).
2. A small set of Acme plumbing rules or helper commands (`scan`, `sum`, `report`, etc.) that operate on selections.
3. Example project tree that demonstrates notes, a simple data file, and a generated report.
4. Clear instructions for running on 9front (or a 9front VM) and exporting the tree over 9P.
5. Optional host-side notes for people developing from a non-Plan 9 machine via drawterm or 9P mounts.

## Status

Design starting point. No implementation yet.

See `CONTEXT.md` for fuller design notes and coding constraints.
