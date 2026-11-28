# Visual Tutorial — layout skill

A skill for building **self-contained, single-file HTML tutorials** — no build step, no
external CSS, JS, or fonts. Each layout teaches the same topic (the application layer,
OSI Layer 7) a different way, with built-in light and dark themes.

[![The 13 layout style references](docs/preview.png)](docs/preview.png)

> 13 layouts, one topic — [browse every specimen »](references)

## Layouts

| Layout | Approach | Guide | Specimen |
| --- | --- | --- | --- |
| Journal | Narrative exposition | [guide](styles/journal.md) | [html](references/1-journal.html) |
| Docs Reader | Expository reference | [guide](styles/docs-reader.md) | [html](references/2-docs-reader.html) |
| Roadmap Hub | Spiral / mastery | [guide](styles/roadmap-hub.md) | [html](references/4-roadmap-hub.html) |
| Roadmap Minimal | Concept-first, progressive | [guide](styles/roadmap-minimal.md) | [html](references/18-roadmap-minimal.html) |
| Slide Deck | Expository, beat by beat | [guide](styles/slide-deck.md) | [html](references/5-slide-deck.html) |
| Course Path | Spiral / mastery | [guide](styles/course-path.md) | [html](references/6-course-path.html) |
| Field Guide | Case / decision-based | [guide](styles/field-guide.md) | [html](references/7-field-guide.html) |
| Notebook | Discovery / explorable | [guide](styles/notebook.md) | [html](references/9-notebook.html) |
| Concept Map | Discovery / exploratory | [guide](styles/concept-map.md) | [html](references/10-concept-map.html) |
| Cinematic Lesson | Narrative + discovery | [guide](styles/cinematic-lesson.md) | [html](references/12-cinematic-lesson.html) |
| Margin Notes | Worked example + Socratic asides | [guide](styles/margin-notes.md) | [html](references/15-margin-notes.html) |
| PBL Studio | Problem-based learning | [guide](styles/pbl-studio.md) | [html](references/17-pbl-studio.html) |
| Guided Practice | Worked example → faded practice | [guide](styles/guided-practice.md) | [html](references/19-guided-practice.html) |

## What's inside

- **[SKILL.md](SKILL.md)** — when to reach for each layout and how to build one
- **[scaffold.md](scaffold.md)** — a copy-paste HTML/CSS scaffold (theme system, tokens, controls)
- **[styles/](styles)** — a one-page design guide per layout
- **[references/](references)** — a finished, self-contained specimen per layout

Every specimen is a single `.html` file: open it in any browser. Append `?theme=light`
or `?theme=dark` to force a theme, or use the toggle on the page.
