# Repo Tutorial Style

A general look for every repo tutorial. This is a direction, not a template: design each page for the repository at hand, and keep only the shared identity below.

## Shell

- **Layout:** a fixed left rail with the page list and the suggested walkthrough, a slim top bar, and a wide content area. Desktop only.
- **Top bar:** project name, the chosen depth as a quiet badge (for example *Deep dive*), the snapshot stamp, and the theme toggle.
- **Snapshot stamp:** short commit SHA, branch, `dirty` when the tree had uncommitted changes, and the capture date. Show it compact in the top bar and in full on the Start page.
- **Walkthrough:** a "Next in walkthrough" link at the end of each page, and a way back to the last walkthrough step when the reader leaves it.
- **Themes:** light and dark built in, using CSS tokens. Default to `prefers-color-scheme`, apply the selected theme via `data-theme`, support `?theme=light` and `?theme=dark`, and save toggle changes in `localStorage`. Every SVG, node, and edge reads the tokens.

## Tokens

- Calm neutral canvas, one accent for selection and the active flow, and a small set of category colors for real boundaries (process, store, external system, human).
- Never rely on color alone: pair each category with a shape, border style, or label.
- Sans for prose, mono for paths, symbols, and code. Paths always render in mono so readers spot them.

## Pages

- **Architecture:** a large canvas. Nested boundaries are drawn as labeled containers. Edges carry action labels. The active scenario highlights in the accent; everything else dims, never disappears.
- **Concept map:** map plus reading panel, as in [concept-map-reading-panel.html](concept-map-reading-panel.html). Selecting a node dims non-neighbors and fills the panel.
- **File structure:** looks like VS Code with the Dark+ theme, in both page themes, so readers feel they are inside an editor (see below).
- **Subsystem pages:** reading column with a diagram that has room to breathe. Citations sit next to the claim they support.

## File structure page: VS Code Dark+

Keep this page dark even when the rest of the tutorial is light. Use its own tokens, separate from the page tokens.

| Token | Value | Use |
| --- | --- | --- |
| `--vs-bg` | `#1e1e1e` | editor / detail pane |
| `--vs-side` | `#252526` | explorer sidebar |
| `--vs-activity` | `#333333` | activity bar strip |
| `--vs-tab` | `#2d2d2d` | inactive tab |
| `--vs-ink` | `#cccccc` | default text |
| `--vs-muted` | `#858585` | line numbers, hints |
| `--vs-select` | `#04395e` | selected row |
| `--vs-hover` | `#2a2d2e` | hovered row |
| `--vs-focus` | `#007fd4` | focus outline |
| `--vs-keyword` | `#569cd6` | keywords |
| `--vs-string` | `#ce9178` | strings |
| `--vs-comment` | `#6a9955` | comments |
| `--vs-func` | `#dcdcaa` | functions |
| `--vs-type` | `#4ec9b0` | classes, types |

- **Explorer:** collapsible tree with chevrons, indent guides, and small file-type glyphs. Folders open on click and with arrow keys (tree role, roving focus).
- **Annotations:** a muted one-line role next to important folders and files, like a CodeLens hint. Unannotated files stay quiet.
- **Detail pane:** selecting a file opens a tab with a breadcrumb path, its responsibility, where to start reading, and links to the architecture node and subsystem page. At Expert depth it may show a short excerpt with line numbers and Dark+ syntax colors.
- **Filters:** optional chips such as *entry points*, *config*, *tests*, *infra* that highlight matching rows.

## Glossary

Mark project terms in prose with a dotted underline. Hover or focus shows a short tooltip definition and a link to the glossary page. Tooltips must work by keyboard and close on `Escape`.
