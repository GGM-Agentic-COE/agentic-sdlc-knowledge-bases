# Design system KBs

One generic design system, used by default, and a folder per product that has its own. Each has two parts, kept in
two places on purpose:

| File | Read by |
| --- | --- |
| `<name>/design-system.md` | The wireframe agent and its evaluator: DS1 tokens, DS2 icons, DS3 components (`CMP-` ids, classes, when to use), DS4 patterns, DS5 layout shells, DS6 content, DS7 accessibility |
| `stylesheets/<name>/design-system.css` | No agent or tool. It is the master copy pasted into the wireframe agent instructions (PAGE FRAME) |

The agents read their folder with a recursive GitHub folder reader, and AAVA's system guardrail blocks CSS in tool
output. So the stylesheet stays outside `<name>/`, and `<name>/` holds only `design-system.md`. A change to a
stylesheet takes effect only once it is pasted into the wireframe agent instructions.

| Design system | Status |
| --- | --- |
| `generic/` | **Generic, version 1.0.** Product-neutral: tokens, ten components (`CMP-02` to `CMP-14`), patterns, a web shell, content and accessibility rules. The default for any product without its own design system |
| `<product>/` | A product with its own design system: copy `generic/` and `stylesheets/generic/`, adapt both, and paste the stylesheet into the wireframe agent PAGE FRAME |

A product design system keeps the DS1 to DS7 section codes and the `CMP-` ids of the generic one. Any need the design
system does not cover (an icon, a mobile shell, a skeleton) becomes a `DSG-` gap in the wireframes, never improvised
markup.

Not an input: both wireframe agents read design-system.md from a fixed location written in their prompts:

```
repo:   aava-skills
branch: main
folder: L0-ux-wireframe/design-system/generic
```

That folder must hold only Markdown. The GitHub reader is recursive and the system guardrail blocks HTML and CSS.
