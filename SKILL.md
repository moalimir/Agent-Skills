---
name: visual-tutorial
description: Use only when the user explicitly asks for this skill by name. Create visual explainers, interactive tutorials, and learning guides as one self-contained HTML file with built-in light and dark themes. Use the requested layout or choose one for the subject; each layout carries a visual identity and a default teaching approach (expository, worked-example, PBL, discovery, and more), with the structure, visuals, and interactions designed around that approach for the material.
---

# Visual Tutorial

## Before creating

Ask the user first, in one short batch, before drafting anything. Never start building while these choices are open.

- **Level:** what the reader already knows. Offer beginner, intermediate, or advanced when those choices fit.
- **Coverage:** an overview, a detailed tutorial, or a comprehensive reference.
- **Layout:** name the layout you recommend and briefly say why, and let the user pick another.

Offer **Use the defaults (Recommended)** as a single answer. The default is a **comprehensive tutorial focused on foundational concepts and topics**: start from the foundations, explain prerequisites where they matter, and teach the core concepts and their practical applications in depth, in the recommended layout. Give specialist or unusually complex topics a brief introduction when relevant. Reserve expert-level depth for requests that call for it.

Skip any question the request already answers. Apply the defaults only to choices the user leaves open or delegates, and state the assumptions in one line. If nobody can answer (a non-interactive run), use the defaults the same way. If the purpose is still unclear and would change the lesson, also ask what the reader should be able to do by the end.

## Build the tutorial

When the user brings only a topic, create the teaching material yourself. Develop a progression, explanations, and examples suited to the agreed level and coverage. Check substantive claims against reliable sources when needed. When the user supplies material, build from it and preserve the explanations, examples, and caveats that matter for learning.

Read the chosen layout's short style guide, then open its linked HTML specimen once and read the CSS and scripts. The guide says what the layout is; the specimen shows what good looks like: how it sizes type, spaces content, and handles navigation. Match that visual identity and level of polish. Do not copy its text, its example content, or its fixed dimensions.

Design from the subject. Choose the section order, page structure, spacing, and size to suit the content. Put a visual wherever it makes the explanation clearer. Use a diagram for a relationship, a worked example for a procedure, or an interaction when changing an input, stepping through state, or comparing outcomes teaches something. Decide which visuals belong in the reading flow and which need more room. Let a useful interaction carry part of the explanation.

For a new standalone web tutorial, the default deliverable is one portable HTML file with light and dark themes. Follow the requested format or the host project's conventions when supplied. Choose implementation and visual techniques appropriate to the deliverable. The [theme snippets](scaffold.md) are available if useful.

## Teaching approach

A layout is not just a look; it carries a way of teaching. Every layout's style guide names a **default teaching approach**, listed in the Layouts table below. Build the page *around* that approach — it shapes the order of the content and what the interactions do — not only its visual style. Keep the default unless the material or the user calls for another; then pick from the menu and say which you used and why.

The menu (each is a known way to structure a lesson):

- **Expository (concept-first).** Explain the idea, show it, then apply it. The safe general default; works for almost any topic.
- **Worked-example → faded practice.** Show a fully worked example with every step, then a partially worked "your turn" with one step left to the reader, then an independent attempt. Lowers cognitive load; strong for procedures and calculations.
- **Problem-based learning (PBL).** Open with one authentic problem the reader wants to solve; introduce each concept *just-in-time*, only when the problem needs it; end by assembling the solution and naming the general principle. Strong for diagnosis, debugging, design decisions.
- **Socratic / dialogic.** Lead with questions; the reader reasons to the idea, with each answer steering the next step. Good for surfacing and correcting misconceptions.
- **Discovery / explorable.** Give the reader a model to manipulate and have them induce the rule from what they observe. Strong when a relationship is easier felt than told (parameters, trade-offs, state machines).
- **Narrative / case study.** Frame the learning inside a concrete story or a real incident, and draw the concepts out of it. Good for motivation and memorability.
- **Spiral / mastery.** Revisit the same ideas at increasing depth, with checkpoints that gate progress and a visible sense of completion. Good for multi-lesson courses.
- **5E inquiry cycle.** Engage, Explore, Explain, Elaborate, Evaluate — a full inquiry loop per concept. Good for science-style conceptual topics.

Retrieval practice (frequent low-stakes recall) is a useful *supplement* to any of these, but keep it collapsed and secondary (see Checkpoints), not the spine of the lesson.

## Motion and math

**Animation.** Add an animation when motion explains something a still image cannot: change over time (a packet crossing a network, an algorithm stepping, a state transition, convergence), cause and effect, or before and after. Never animate for decoration. Make it controllable (play, pause, step, replay or a scrubber), keep the first and last frames meaningful as still images, keep it short or step-based, and label what is happening. Honour reduced motion by offering a stepper or static alternative, and a visible motion toggle is welcome. Prefer CSS transitions, SVG or `requestAnimationFrame`; use canvas for many objects. Reach for an animation library only when authored sequences justify it.

**Equations and formulas.** Typeset every non-trivial equation in LaTeX with a math library, not hand-built HTML, images or Unicode approximations. Use **KaTeX** by default (fast and small); use MathJax only when you need features KaTeX lacks. Load a pinned version, for example from jsDelivr:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.css">
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.js"></script>
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/contrib/auto-render.min.js"
  onload="renderMathInElement(document.body,{delimiters:[{left:'$$',right:'$$',display:true},{left:'\\(',right:'\\)',display:false}]})"></script>
```

This is the one place a tutorial may use an external dependency. Tell the user that math needs the network (or inline the library files if the file must work offline). Let equations inherit the text colour so they work in both themes. For values the reader changes, re-render with `katex.render(latex, element, {throwOnError:false})`. Define every symbol, follow a formula with a worked numeric example, and check that nothing rendered as an error.

## Checkpoints

Give each major section or lesson a short checkpoint, and finish the tutorial with a brief mixed review. The goal is that working through them teaches something new, not that it tests recall.

**Keep checks collapsed and secondary.** Do not fill the page with large always-open quiz grids. A checkpoint is a quiet, collapsed element the reader opens when ready — a `<details>`, an accordion, or a "Check yourself" panel — not the centrepiece of the layout. One to three items per checkpoint is plenty. Reveal the answer only after the reader commits (picks or types), then explain the reasoning. Some approaches (PBL, Socratic, discovery) fold the checking into the main flow instead of adding a separate quiz; that is better than bolting a quiz on.

- **Make the reader apply the idea.** Prefer predicting an outcome, tracing a small example by hand, spotting the bug or wrong assumption, a calculation with real numbers, "what changes if…", or choosing between plausible options for a realistic scenario. Avoid definitions and trivia.
- **Aim at real misconceptions.** Build wrong options from mistakes learners actually make, so a wrong answer is informative.
- **Every answer teaches.** Give the correct answer, the reasoning or worked steps, why the tempting wrong options fail, and a one-line takeaway. Add a hint before the full solution for harder problems. Reveal the answer only after the reader commits.
- **Ramp the difficulty.** Start with a direct application, end with a problem that combines ideas from the section or from earlier ones. At least one problem should build on a demo the reader just used.
- **Make them work in the medium.** In a web tutorial they are interactive: choose or type, check, then see the explanation. Never show answers before the attempt, and keep the reader's choice visible next to the right one.
- **Get them right.** Verify every answer, including calculations and example outputs, before delivery.

## Layouts

Each layout names a default teaching approach (see Teaching approach above); override it only when the material or the user calls for another.

| Layout | Default approach | Choose it for |
| --- | --- | --- |
| [Journal](styles/journal.md) | Narrative exposition | Narrative explanations and essays read in sequence |
| [Docs Reader](styles/docs-reader.md) | Expository reference | Documentation and handbooks that readers skim or search |
| [Roadmap Hub](styles/roadmap-hub.md) | Spiral / mastery | A bold overview that leads into several lessons or tracks |
| [Roadmap Minimal](styles/roadmap-minimal.md) | Concept-first, progressive | A calm, minimal path through lessons in order |
| [Slide Deck](styles/slide-deck.md) | Expository, beat by beat | A presentation or a concise sequence of ideas |
| [Course Path](styles/course-path.md) | Spiral / mastery | Short lessons in sequence with a clear sense of progress |
| [Field Guide](styles/field-guide.md) | Case / decision-based | Technical guides, field references, and decisions with trade-offs |
| [Notebook](styles/notebook.md) | Discovery / explorable | Experiments with inputs, code, or changing results |
| [Concept Map](styles/concept-map.md) | Discovery / exploratory | Systems, architectures, and related ideas explored as a map |
| [Cinematic Lesson](styles/cinematic-lesson.md) | Narrative + discovery | An immersive introduction with big visuals and animated labs |
| [Margin Notes](styles/margin-notes.md) | Worked example + Socratic asides | A scholarly explanation with sidenotes, formulas and exercises |
| [PBL Studio](styles/pbl-studio.md) | Problem-based learning | Diagnosis and troubleshooting driven by one authentic problem |
| [Guided Practice](styles/guided-practice.md) | Worked example → faded practice | Procedures learned by worked examples that fade to independent practice |

## Quality floor (every tutorial, every layout)

- **One self-contained file.** No build step, no external CSS/JS/font files, no images, no libraries — system font stacks and inline SVG only. The single exception is KaTeX from a pinned CDN when the topic genuinely needs typeset math (say so).
- **Light and dark, built in.** Use the theme pattern in [scaffold.md](scaffold.md): tokens on `:root`, dark overrides under both the `prefers-color-scheme` media query and `:root[data-theme=dark]`, a `?theme=light|dark` override, and a toggle stored in `localStorage`. Everything you draw (SVG, code, meters) reads the tokens. Check both themes.
- **Desktop only.** Design and verify at a typical desktop width; do not spend effort on mobile or responsive layouts.
- **Dense but breathable.** When a layout is information-dense, get density from smaller type with comfortable line-height — never from cramped spacing.
- **Accessible.** Headings in order, landmarks, `:focus-visible` outlines, keyboard-usable controls, `aria-label` or `<title>` on meaningful SVG, and `prefers-reduced-motion` honoured.
- **No dead UI, no filler.** Every control, tab and link does something real; no placeholder or lorem content.
- **Checks collapsed and secondary** (see Checkpoints), with answers revealed only after the reader commits.
- **Correct and honest.** Interactions produce the right output for every input; checkpoint answers are verified; facts are accurate (say so when you simplify); simulated output is labelled.

## Before delivery

Verify at a typical desktop width in both themes (load with `?theme=light` and `?theme=dark`): the page loads with no console errors, has no horizontal overflow, every interaction produces the correct output, and navigation and controls work by keyboard. Look at it in both themes, not just the markup. Report what you checked and any limits to verification.
