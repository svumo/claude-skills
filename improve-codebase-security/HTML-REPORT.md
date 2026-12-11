# HTML Report Format

One HTML file in the OS temp directory. Tailwind and Mermaid come from CDNs (build choice: same look as `improve-codebase-architecture`). Mermaid handles graph-shaped diagrams (source to sink flows, call paths); hand-built divs and inline SVG handle the editorial visuals (scatter maps, wall diagrams). Mix the two so every card does not look the same.

## Scaffold

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Security review for {{repo name}}</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script type="module">
      import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs";
      mermaid.initialize({ startOnLoad: true, theme: "neutral", securityLevel: "strict" });
    </script>
    <style>
      .boundary { stroke-dasharray: 6 4; }
      .bypass { stroke: #dc2626; }
      .chokepoint { background: linear-gradient(135deg, #064e3b, #065f46); color: #ecfdf5; }
    </style>
  </head>
  <body class="bg-stone-50 text-slate-900 font-sans">
    <main class="max-w-5xl mx-auto px-6 py-12 space-y-12">
      <header>...</header>
      <section id="candidates" class="space-y-10">...</section>
      <section id="defects">...</section>
      <section id="top-recommendation">...</section>
    </main>
  </body>
</html>
```

`securityLevel: "strict"`: labels come from file names and code; never let them render as HTML. Escape every code-derived string you put into the page.

## Header

Repo name, commit, date, whether a threat model was used (path and its commit) or a light boundary map instead. A compact legend: dashed line = trust boundary, red arrow = bypass path, dark green box = chokepoint, red dot = sink. No introduction paragraph.

## Candidate card

Diagrams carry the weight. Prose is sparse and uses the vocabulary from `SKILL.md`.

Each candidate is one `<article id="c-<n>">`:

- **Title**: names the hardening ("Scope every file read through one user-bound repo").
- **Badge row**: strength (`Strong` = emerald, `Worth exploring` = amber, `Speculative` = slate), blast radius (`critical`/`high`/`medium`/`low`), scatter count (`7 sites`), and threat model ids (`C4 · T1 T3`) if any.
- **Files**: `font-mono text-sm` list.
- **Before / After diagram**: the centrepiece, two columns side by side.
- **Rule**: one sentence.
- **Bypass**: one sentence plus the file:line of the path that skips the check.
- **Hardening**: one sentence: where the chokepoint goes; say "unrepresentable" if the unsafe state stops type-checking.
- **Wins**: bullets of 6 words or fewer ("Scatter count 7 → 1", "Raw DB handle leaves handlers", "One test guards every route").
- **ADR callout** if applicable, amber box, one line.

If the diagram needs a paragraph to be understood, redraw the diagram.

## Diagram patterns

### Source to sink flow (Mermaid, the workhorse)

Before: several sources reach the sink, some through a check, one around it (red). After: every path funnels through the chokepoint.

```html
<div class="rounded-lg border border-slate-200 bg-white p-4">
  <pre class="mermaid">
    flowchart LR
      R1[GET /files/:id] --> CHK[ownerCheck] --> DB[(files table)]
      R2[GET /share/:id] --> DB
      classDef bypass stroke:#dc2626,stroke-width:2px;
      class R2 bypass
  </pre>
</div>
```

### Scatter map

A grid of small boxes, one per call site; each is green (check present) or red (missing), labelled with file:line in `text-xs font-mono`. After: one dark green chokepoint box with the call sites faded inside it.

### Wall diagram (trust boundaries)

Vertical dashed lines as boundaries between zones (internet, app, data, CI secrets). Before: arrows cross the wall at many points. After: one gate in the wall.

### Authority shrink

Two bars per module: what it *can* do (its handle's power) vs what it *needs*. Before: wide authority bar, narrow need. After: bars match.

### Type funnel

Before: `string` flows straight into the sink. After: only `SafeX` reaches the sink, and the sole constructor of `SafeX` is the chokepoint.

## Defects section

A table: location (file:line), what an attacker gets, severity, one-line fix idea. Red tint for critical. No diagrams.

## Top recommendation

One larger card: candidate name, one sentence on why (blast radius vs scatter count vs hotness), anchor link to its card.

## Tone

Plain, concise, concrete. Use exactly: trust boundary, source, sink, rule, scattered, scatter count, chokepoint, bypass, unrepresentable, ambient authority, blast radius, defect; and module, interface, seam, depth, leverage, locality from `/codebase-design`.

Name the attack, not the category: "another tenant's invoices load by changing the id", with the CWE in brackets if one fits. Wins name the gain in the vocabulary ("bypass path deleted", "scatter count 5 → 1"), not "more secure" or "best practice".
