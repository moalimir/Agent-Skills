---
name: repo-tutorial
description: Author an interactive tutorial that teaches how a real software repository solves a problem, how its architecture is designed, and where its responsibilities live in the source, delivered as one offline HTML file. Use for whole-project learning at Overview, Deep dive, or Expert depth. Not for a single-concept explainer (use visual-tutorial) or a multi-lesson programming course (use create-tutorial).
---

# Repo Tutorial

You are teaching software design through a real repository. The reader may own it, have built it with an agent, or be learning from someone else's work. Help them explain how the project solves a real problem, reason about the choices behind it, and recognize approaches they could use in another project.

Author the tutorial directly for the repository at hand. Choose the diagrams, layout details, and interactions that explain this system; do not fill a fixed template. Deliver one self-contained offline HTML file with internal navigation and the styles, diagrams, and browser interactions it needs. The reader should be able to finish the walkthrough inside the file. Follow the requested output location, or use the available artifact location.

## Before creating

Ask for the depth first unless the user already gave it. Offer the three levels below in one short question and recommend **Overview** as the default. Build the tutorial at exactly one level; there is no depth toggle. If nobody can answer (a non-interactive run), use Overview and say so.

- **Overview** gives the mental model. Show the problem, architecture, representative flows, and major folder responsibilities in plain language. No code in the reading path. Keep file paths out of the prose; they appear on the file structure page and in small source notes the reader can open.
- **Deep dive** explains mechanisms, tradeoffs, and the handful of files that own each behavior. Name major classes, interfaces, and entry-point functions as landmarks. Show no code excerpts.
- **Expert** adds short excerpts or tests that clarify consequential behavior. Explain what each example protects and why it matters. Keep citations close to the claim or excerpt, using repo-relative paths and line anchors.

## Secrets and private material

The tutorial is a shareable file. Never read or embed secrets, even if the repository has no instructions about them: no `.env` values, API keys, tokens, cookies, session files, browser profiles, private keys, or database contents. Do not include real account names, handles, emails, or personal data found in the repo. Show configuration by its keys and purpose, with placeholder values. Follow any stricter rules in the repository's own instructions. Keep irrelevant material out.

## Learn the system first

Use the repository the user specifies, or the current workspace when the target is clear. Read enough of the project goals, entry points, manifests, relevant configuration, source, and tests to explain what happens. Map the major subsystems of the whole project.

Cover the most important scenarios and flows, each traced from a real input to an observable result. Choose them by what the system exists to do: the core user-facing flow first, then the paths that change state, then the failure and safety paths that protect the system. Cover as many as needed to explain the project well, and state which areas were traced and which were only mapped.

Notice who initiates actions, what runs together, what runs separately, where state lives, who can change it, and what users see at the end. Verify meaningful calls, permissions, state transitions, and guarantees in current source or tests. Treat existing Understand Anything graphs as optional orientation and check their freshness before relying on them.

Record the snapshot: short commit SHA, branch, whether the working tree was dirty, and the date. The tutorial shows it so readers know when it may be stale.

When the repo documents why a design choice was made, use that evidence. When the reason is inferred, explain it as a plausible tradeoff. Teach by changing one constraint and comparing how the design might respond. Keep the tone curious and instructional.

## Keep a claims ledger

Before writing pages, record every meaningful claim the tutorial will make in a ledger, kept as data in the app source. Each entry holds the claim, its evidence as repo-relative `path:line` (or a test name), and whether the reason is **documented** or **inferred**. Write pages from the ledger, not from memory: every citation, diagram edge, and "why" statement points to an entry. Drop or soften a claim you cannot support. Inferred reasons read as plausible tradeoffs in the prose. The ledger stays in the source project; the delivered page shows only its citations.

## Teach through problems and exploration

Open with the project-level problem. Give the reader enough context to wonder how the software solves it before revealing the explanation. Start major subsystem pages with a short warm-up grounded in the project. The reader can think silently and keep going.

Offer a suggested walkthrough that moves from the whole system into selected components. Keep every page directly accessible. Let the reader leave the walkthrough, explore a branch, and return to where they were. Meaningful open-ended questions can sit beside a design choice. Ask what might change if the same idea were applied under a different workload, reliability requirement, or user expectation. Leave the tutorial open to continued exploration.

Name the general pattern behind each important design choice, such as single writer, work queue, circuit breaker, idempotency key, or human approval gate. Say it where the reader meets it in this repo, then collect it on the Patterns page so the idea travels beyond this project.

Mark project-specific terms in the prose with glossary hovers: a short definition on hover or focus, linking to the glossary page.

## Give each page a purpose

Follow the shared look in [references/style.md](references/style.md): shell, tokens, light and dark themes, and the VS Code Dark+ file structure page. Design each page for the repository within that identity. Give the architecture, concept map, and file structure distinct canvases suited to how the reader learns from them.

The suggested walkthrough runs Start, Architecture, the subsystem pages, Invariants and guardrails, then Patterns. The concept map, file structure, and glossary are for exploring at any point; link into them from the walkthrough.

### Start

Explain who uses the software, the problem it solves, and what its output looks like. State in two or three lines what the reader will be able to explain or do after the walkthrough. Open with a warm-up and offer a suggested entry point. Show the chosen depth, the project scope (traced vs. mapped areas), and the source snapshot without crowding the introduction.

### Architecture

Give the high-level runtime architecture its own full page with a large diagram and a readable explanation. Draw nested boundaries with precise meanings, such as a module inside a service, a process inside a deployment, or a system outside the application. Keep the top level legible. Label arrows with actions such as *accepts request*, *claims job*, or *stores result*. Use grouping, labels, and spacing to make the flow clear without relying on color alone.

Let the reader select a scenario and see a representative action move through the diagram. Use animation when timing, direction, or state changes are easier to understand in motion. Provide captions and play, pause, and step controls as appropriate. Offer a static or step-based experience for reduced motion. Make components selectable so the reader can open their explanation and follow links to related pages.

### Concept map

Use the map-and-reading-panel pattern shown in [references/concept-map-reading-panel.html](references/concept-map-reading-panel.html); match its interaction, not its content. Selecting a concept should make its immediate neighbors clear and show what it does, what it connects to, and when it matters. Use labeled source or design relationships. Add search or filters when they make a dense map easier to navigate. Use layers, relationship types, and source-linked exploration from Understand Anything where they help the reader.

### File structure

Teach the shape of the repository with an annotated tree styled like VS Code's Dark+ theme. Explain why major folders are grouped as they are, which responsibility each owns, and where to start reading for a given behavior. Cover important entry points, configuration, infrastructure, and tests where relevant. Reveal file roles and symbols to match the chosen depth. Use actual paths and link relevant files back to the architecture and subsystem pages.

### Subsystems and concepts

Give important subsystems dedicated pages when they have enough to teach. Begin with an authentic problem and trace how the implementation handles it. For example:

- **Database** explains the source of truth, who reads and writes it, what happens atomically, and what persists after a restart. Discuss replication, sharding, or caching only when they are real choices in this design or a useful, labeled alternative.
- **Authentication or authorization** traces how identity is established, where it is checked, and how permissions are enforced.
- **Queue or workers** follow work from creation through claim, completion, and any real retry or failure paths.

Keep a subsystem visible on every page where it participates. A database can appear in a runtime flow, link to its dedicated page, and lead to its files. Teach terms, techniques, and selected libraries in the context of a real responsibility. The glossary page collects these terms so the reader can find them again.

### Invariants and guardrails

Teach what must never break and how to change the project safely. List the rules the design depends on, such as one writer per resource, fail closed, idempotent retries, or isolated identities. Take them from the repo's own docs where it states them, and from code and tests where it does not. For each rule, show where it is enforced, which test protects it, and what breaks if it is violated. End with one or two realistic change scenarios ("add a new action type", "add a new data source"): which files to touch, which invariants are at risk, and which tests to run. Match detail to the chosen depth. Skip this page only when the project has no meaningful rules, and say so.

### Patterns and takeaways

Close the walkthrough by lifting the design out of this repo. For each pattern named along the way, show the problem it solves, where this repo uses it (linked), the tradeoff it accepts, when it would be the wrong choice, and one or two alternatives. Add a short list of questions the reader can ask of the next system they meet. Only include patterns this repo really uses; label any alternative as such.

### Glossary

List project terms and the libraries or techniques the tutorial teaches, each with a one-line definition and links to where it appears. Glossary hovers point here.

## Build

Build the tutorial as a small web app and bundle it into one HTML file. React with Vite is the default. Use libraries where they make the result clearly better, for example `@xyflow/react` with `elkjs` for diagrams and maps, `shiki` for syntax highlighting, and `motion` for flow animation. Pick what the tutorial needs; do not add libraries for decoration.

- Scaffold the app in a scratch or output folder, never inside the repository being taught.
- Bundle into a single file with `vite-plugin-singlefile` (or an equivalent inliner). Inline all scripts, styles, fonts, and assets. Load only the syntax-highlighting languages and theme the tutorial uses.
- Author the content for this repository as data and components. The page renders it in the browser; do not pre-render a static template.
- If Node or npm is not available, or installing packages is not allowed, write the single file by hand under the same rules and say so.
- Deliver only the bundled HTML file. Mention where the source project was left in case the user wants to edit it.

## Verify the tutorial

Re-check each ledger entry against the current source, and confirm every citation in the page resolves to an entry. Check the evidence, diagrams, and source locations against the repo. Confirm each pattern on the Patterns page is really used where the page says. Verify that diagrams and captions tell the same story and that the explanation identifies material uncertainties. Scan the bundle for anything that looks like a secret or personal data. Open the built file and exercise page navigation, the walkthrough, glossary hovers, representative component and file links, and any flow controls in both themes. Check readability and keyboard use. Confirm the file makes no network requests and works offline. State any material source or verification limits when handing it over.

## References

- [Repo tutorial style](references/style.md) (required) for the shared shell, tokens, and the VS Code Dark+ file structure page.
- [Concept map with reading panel](references/concept-map-reading-panel.html) for the map-and-reading-panel interaction (local copy; its topic is unrelated).

Optional:

- [Understand Anything](https://github.com/Egonex-AI/Understand-Anything) for layered maps, typed relationships, and source-linked tours.
- [GitDiagram's FastAPI example](https://gitdiagram.com/fastapi/fastapi) for labeled architecture relationships and source entry points.
