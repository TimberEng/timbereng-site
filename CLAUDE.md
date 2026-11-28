# CLAUDE.md — timbereng-site

Code, file layout, build and deploy rules for www.timbereng.top.
Content, copy, visual design and publishing decisions live in the
claude.ai Project "Personal Website_TimberEng" — do not duplicate them here.

## Stack

- Astro 7, `output: 'static'`, `trailingSlash: 'always'`
- No UI framework. No React, no Vue, no Svelte. Ship zero JS by default.
- Hand-written CSS with custom properties. No Tailwind, no CSS framework.
- Node 24 (`.nvmrc`). Astro 7 needs >=22.23.4; the build image preinstalls
  22.23.4 and 24.22.1, so 24 keeps clear of the floor and matches the local
  machine.
- Hosted on **Cloudflare Workers static assets**, not Pages — Cloudflare's
  own guidance is to start new projects on Workers, and new features land
  there only. Config is `wrangler.jsonc`; there is no Worker script, just
  `dist/` served from the edge. Workers Builds deploys on push to `main`:
  build `npm run build`, deploy `npx wrangler deploy`.

## Response headers

`public/_headers` is copied verbatim into `dist/` by Astro and read by
Workers. Limits: 100 rules, 2,000 characters a line. Repeated headers across
matching rules are joined with commas, so never set the same header in two
rules that both match a path. Read the notes in that file before tightening
the CSP — the demos under `/demos/` rely on inline script and style.

If a page genuinely needs interactivity, write plain `<script>` in the
`.astro` file and keep it under ~50 lines. Anything larger is a demo and
belongs in `public/demos/`.

## Layout

```
src/styles/tokens.css    single source of truth for colour, type, space, grid
src/styles/base.css      reset, typography, paper background
src/styles/print.css     print rules — CV and diagrams must print cleanly
src/layouts/             BaseLayout only; page-specific shells go in pages/
src/components/          small, presentational, no data fetching
src/pages/               routes; directory format, so /tools/ not /tools.html
public/demos/<slug>/     standalone single-file HTML tools, served as-is
public/fonts/            self-hosted woff2, latin subset
diagrams/<slug>/         diagram source HTML; exported SVG is inlined on pages
```

## Design system — non-negotiable

Every colour, size and space value comes from `tokens.css`. Never hard-code
a hex, px font size or arbitrary margin in a component or page.

- Two accent colours, and only two. `--accent` (engineering blue) carries
  links, headings and all diagram linework. `--mark` (drafting red) is
  reserved for revision and status marks — margin labels, a `NEW` chip,
  the block-5 number, the active nav underline — and stays under 5% of
  any page. `--mark` never carries links, body text, headings, diagram
  connectors or flow dots, and is not available for error states.
  Never introduce a third. Decided 28 Nov 2026; see the Project doc
  `claude/palette-decision.md`.
- Square corners. `border-radius` is banned.
- No `box-shadow`. No `gradient`. Depth is expressed with hairline rules.
- Rules are `1px solid var(--hairline)`, nothing heavier.
- Uppercase monospace micro-labels use the `<MicroLabel>` component, not
  ad-hoc spans.
- Body copy is capped at `--measure`. English needs air — do not tighten
  `line-height` below the token value to fit more in.

## Page template

Every tool page and every workflow page follows the same five blocks, in
this order:

1. The problem — in lab or operational terms
2. What I built — with the live demo link or the diagram
3. How it works — the diagram, then two or three real technical decisions
4. Built with — the actual stack
5. Outcome — a number where one exists

Block 5 carries a number when there is a real one. For a tool that has not
been deployed yet there is none, and inventing one breaches the rule against
claiming what has not been demonstrated: write the honest status instead, or
leave the block out. Do not block the page on it and do not keep asking.

## Demos

Standalone HTML tools are copied into `public/demos/<slug>/index.html` and
linked full-page. Do not port them into `.astro`, do not iframe them, and do
not restyle them to match the site. They are separate artefacts with their
own CSS; that isolation is deliberate.

Three kinds of change to a demo are allowed, each only with Alan's
confirmation on that specific change:

- **Sanitisation** — taking out anything the rules below forbid publishing.
- **Fitting this site's context** — where the demo contradicts a decision the
  site has already made: an external font request the CSP blocks, a dark mode
  on a light-only site, a second language on an English-only site.
- **Fixing a defect** in the demo itself.

Nothing else. Name every such change in the commit message, so a published
demo can always be diffed back against the original it came from.

## Diagrams

- Source HTML lives in `diagrams/<slug>/`. Export SVG and inline it.
- Motion is added by `<FlowDiagram>`, never hand-edited into the SVG.
- Dots fire in sequence, not simultaneously. 4–6 s cycle, 3–4 px dot,
  one dot per data path.
- `prefers-reduced-motion: reduce` hides the dots. Never ship motion that
  ignores it.
- Animate data flows only. Never animate structural or containment
  diagrams.
- Keep a static export — animation is lost in PDF and print.

## Sanitisation — check before every commit

This repo is public and the underlying work was done on an employer's
systems. Before committing anything derived from real work:

- No Griffith logos or letterhead
- No internal URLs, SharePoint UniqueId strings, tenant IDs
- No staff names, email addresses, room numbers
- All real data replaced with plausible dummy data
- GeoComp LoadTrac-II / FlowTrac-II menu trees and the CMT ELECT-MX panel
  are PRIVATE. They never enter this repo. The public equivalent is a
  generic "universal load frame, demo firmware" trainer.
- The lab induction checklist ships as a generic blank template
- Every page carries the footer disclaimer from `BaseLayout`

If a change would breach any of the above, stop and flag it. Do not commit
and mention it afterwards.

## Conventions

- Files: `kebab-case` for routes and demo slugs, `PascalCase.astro` for
  components.
- Commits: imperative, lower case, scoped — `tools: add deflected shapes page`.
- Australian spelling in all prose.
