# Design system KBs

One generic design system, used by default, and a folder per product that has its own. The wireframe agent (`L0-design-ux-wireframe`) and its evaluator read the two files in the
folder named by `design_system_folder`, with the GitHub reader:

| File | Read as |
| --- | --- |
| `design-system.md` | DS1 tokens, DS2 icons, DS3 components (`CMP-` ids, classes, when to use), DS4 patterns, DS5 layout shells, DS6 content, DS7 accessibility |
| `design-system.css` | The stylesheet pasted verbatim into every prototype |

Keep only these two files in a design system folder: the reader returns every file in it.

| Folder | Status |
| --- | --- |
| `generic/` | **Generic, version 1.0.** Product-neutral: tokens, ten components (`CMP-02` to `CMP-14`), patterns, a web shell, content and accessibility rules. The default for any product without its own design system |
| `<product>/` | A product with its own design system: copy `generic/` and adapt it |

A product design system keeps the DS1 to DS7 section codes and the `CMP-` ids of the generic one. Any need the design system does not cover (an icon, a mobile shell, a skeleton) becomes a `DSG-` gap in
the wireframes, never improvised markup.

Example inputs:

```
design_system_repo:   GGM-Agentic-COE/agentic-sdlc-knowledge-bases
design_system_branch: architecture-kb
design_system_folder: 3. design-and-architecture/design-system/generic
```
