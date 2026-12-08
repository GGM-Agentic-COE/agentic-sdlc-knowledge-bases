# Design system KBs

One generic design system, used by default, and a folder per product that has its own. Each has two parts, kept in
two places on purpose:

| File | Read by |
| --- | --- |
| `<name>/design-system.md` | The wireframe agent and its evaluator: DS1 tokens, DS2 icons, DS3 components (`CMP-` ids, classes, when to use), DS4 patterns, DS5 layout shells, DS6 content, DS7 accessibility |
| `stylesheets/<name>/design-system.css` | Only `tool-L0-wireframe-tab-merger`, which adds it to every prototype and checks it is unchanged |

The agents read their folder with a recursive GitHub folder reader, and AAVA's system guardrail blocks CSS in tool
output. So the stylesheet must stay outside `<name>/`, and `<name>/` holds only `design-system.md`.

| Design system | Status |
| --- | --- |
| `generic/` | **Generic, version 1.0.** Product-neutral: tokens, ten components (`CMP-02` to `CMP-14`), patterns, a web shell, content and accessibility rules. The default for any product without its own design system |
| `<product>/` | A product with its own design system: copy `generic/` and `stylesheets/generic/` and adapt both |

A product design system keeps the DS1 to DS7 section codes and the `CMP-` ids of the generic one. Any need the design
system does not cover (an icon, a mobile shell, a skeleton) becomes a `DSG-` gap in the wireframes, never improvised
markup.

Inputs for both wireframe agents (the tab merger derives the stylesheet path from the folder):

```
design_system_repo:   GGM-Agentic-COE/agentic-sdlc-knowledge-bases
design_system_branch: architecture-kb
design_system_folder: 3. design-and-architecture/design-system/generic
```
