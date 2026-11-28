# Scaffold

Optional implementation reference for a standalone HTML tutorial. Use the pieces that fit your page and choose its structure, styles, and controls for the material.

## Head script (runs before paint, prevents a theme flash)

```html
<script>(function(){try{var q=location.search.match(/theme=(light|dark)/),t=q?q[1]:localStorage.getItem('theme');if(t)document.documentElement.dataset.theme=t}catch(e){}})()</script>
```

## Tokens

Define every colour the page uses as a variable. Dark values appear twice: once for the system preference, once for the explicit override.

```css
:root{color-scheme:light dark;
 --sans:-apple-system,BlinkMacSystemFont,"Segoe UI",Inter,Helvetica,Arial,sans-serif;
 --serif:"Iowan Old Style","Palatino Linotype",Palatino,Georgia,serif;
 --mono:"SF Mono",ui-monospace,Menlo,Consolas,monospace;--r:10px;
 --bg:#…;--surface:#…;--ink:#…;--muted:#…;--line:#…;--accent:#…;--ok:#…}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#…;--surface:#…;--ink:#…;--muted:#…;--line:#…;--accent:#…;--ok:#…}}
:root[data-theme=light]{color-scheme:light}
:root[data-theme=dark]{color-scheme:dark;--bg:#…;--surface:#…;--ink:#…;--muted:#…;--line:#…;--accent:#…;--ok:#…}
```

Add layout-specific tokens (second accent, raised surface, glow, board colour, category colours) the same way. Use `color-mix(in srgb, var(--accent) 12%, transparent)` for tints instead of new hex values.

## Reset and base

```css
*{box-sizing:border-box;margin:0}html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--ink);font:16px/1.65 var(--sans);-webkit-font-smoothing:antialiased}
:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
code{font:.86em var(--mono);background:color-mix(in srgb,var(--ink) 8%,transparent);padding:.1em .35em;border-radius:4px}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important;scroll-behavior:auto!important}}
```

## Theme toggle

```html
<button class="tgl" id="tgl" aria-label="Toggle light and dark theme" title="Toggle theme">◐</button>
```

```js
document.getElementById('tgl').onclick=function(){var d=document.documentElement,c=d.dataset.theme||(matchMedia('(prefers-color-scheme:dark)').matches?'dark':'light'),n=c==='dark'?'light':'dark';d.dataset.theme=n;try{localStorage.setItem('theme',n)}catch(e){}};
```

Layouts with a sidebar may render the toggle as a labelled switch; the logic is the same.

## Drawing with tokens

Inside inline SVG use CSS classes that read the variables, never hard-coded colours:

```css
.node rect{fill:var(--surface);stroke:var(--line);stroke-width:1.5}
.node.on rect{stroke:var(--accent);fill:color-mix(in srgb,var(--accent) 12%,var(--surface))}
.node text{fill:var(--ink);font:600 12px var(--sans);text-anchor:middle}
.edge{stroke:var(--muted);stroke-opacity:.5;fill:none}
```

Use `viewBox` and `width:100%;height:auto` so diagrams scale. Give the `<svg>` `role="img"` and an `aria-label` that states what it shows.

## Fake terminals and code

Terminal and code panes may stay dark in both themes if they use their own tokens (`--term`, `--termink`). Everything else follows the page theme.
