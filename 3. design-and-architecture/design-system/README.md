# Design system KBs

One generic design system, used by default, and a folder per product that has its own. Each folder holds both parts:

| File | Read by |
| --- | --- |
| `<name>/design-system.md` | The wireframe agent and its evaluator: DS1 tokens, DS2 icons, DS3 components (`CMP-` ids, classes, when to use), DS4 patterns, DS5 layout shells, DS6 content, DS7 accessibility |
| `<name>/design-system.css` | The wireframe agent copies it verbatim into the prototype's stylesheet (first feature only); the evaluator checks every class in a tab against DS3 and the classes this file defines |

| Design system | Status |
| --- | --- |
| `generic/` | **Generic, version 1.0.** Product-neutral: tokens, ten components (`CMP-02` to `CMP-14`), patterns, a web shell, content and accessibility rules. The default for any product without its own design system |
| `<product>/` | A product with its own design system: copy `generic/`, adapt both files, and keep them in step (a class used in DS3 must be defined in the stylesheet) |

A product design system keeps the DS1 to DS7 section codes and the `CMP-` ids of the generic one. Any need the design
system does not cover (an icon, a mobile shell, a skeleton) becomes a `DSG-` gap in the wireframes, never improvised
markup.

Not an input: both wireframe agents read the folder from a fixed location written in their prompts:

```
repo:   aava-skills
branch: main
folder: L0-ux-wireframe/design-system/generic
```

A change to `design-system.css` reaches new prototypes only: a product file keeps the stylesheet it was created with.
