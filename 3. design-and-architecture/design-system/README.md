# Design system KBs

One folder per product. The wireframe agent (`L0-design-ux-wireframe`) and its evaluator read the two files in the
folder named by `design_system_folder`, with the GitHub reader:

| File | Read as |
| --- | --- |
| `design-system.md` | DS1 tokens, DS2 icons, DS3 components (`CMP-` ids, classes, when to use), DS4 patterns, DS5 layout shells, DS6 content, DS7 accessibility |
| `design-system.css` | The stylesheet pasted verbatim into every prototype |

Keep only these two files in a product folder: the reader returns every file in it.

| Folder | Status |
| --- | --- |
| `harvestlink-sample/` | **Illustrative, version 0.1-sample.** HarvestLink has no approved design system. Extracted from the HarvestLink wireframe examples so the agents run end to end; it shows the structure a real design system KB must have |

Replace a sample with the client design system before any real run, keeping the DS1 to DS7 section codes and the
`CMP-` ids. Any need the design system does not cover (an icon, a mobile shell, a skeleton) becomes a `DSG-` gap in
the wireframes, never improvised markup.

Example inputs:

```
design_system_repo:   GGM-Agentic-COE/agentic-sdlc-knowledge-bases
design_system_branch: architecture-kb
design_system_folder: 3. design-and-architecture/design-system/harvestlink-sample
```
