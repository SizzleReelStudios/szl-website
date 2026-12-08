---
name: site-build
description: House rules for writing any code in the SZL website (Next.js 16 App Router, React 19, Tailwind 4) - where things go, server vs client components, content as typed data, design tokens, accessibility and motion baselines, and the definition of done. Use before adding or changing a page, section, component, style or content file in this repo. Triggered by "build a section", "add a page", "new component", "change the homepage", "restyle", "add work to the site", or any edit under app/, components/, content/, lib/.
---

# site-build: how code is written in this repo

Read first, every time: `README.md` (what is canonical), `AGENTS.md`,
`docs/srs-v1-visual-language.md` (the look). For framework APIs read the
bundled docs in `node_modules/next/dist/docs/`, never memory: this Next
version differs from training data.

## 1. Where things go

| Kind of change | Goes in | Never in |
|---|---|---|
| Words, names, credits, years, links | `content/srs/*.ts` (typed, `readonly`) | JSX string literals |
| Shapes of content | `lib/srs/types.ts` | inline `type` in a component, unless private to it |
| A page | `app/(site)/<route>/page.tsx` | `app/home`, legacy routes (not canonical) |
| A reusable piece of UI | `components/` (site-wide: `components/site/`) | the page file, once it is used twice |
| Colours, fonts, glows | `app/globals.css` tokens (`--szl-*`) | raw hex in components |
| Pure helpers (sorting, filtering, formatting) | `lib/srs/` | components |

Content rule: nothing invented. No placeholder artists, footage, links or
client relationships. A missing image renders the existing "coming soon"
state; it is not faked. Artist credits are not client credits. No private
evidence, DMs, emails or money in this repo.

## 2. Server first, client at the leaf

- Components are Server Components by default. Add `"use client"` only to
  the smallest component that needs state, effects, refs or browser APIs
  (hover, carousels, players, forms with live validation).
- Pass plain serialisable data into client components; never import a
  whole content module into a client file when a prop will do.
- Data-fetching or heavy logic stays on the server. A client component
  should mostly be interaction.
- One client island per interaction. If a section needs one hover effect,
  wrap that card, not the section.

## 3. Styling

- Tokens: use the `--szl-*` variables. If a value is needed in Tailwind
  utilities, map it in the `@theme inline` block in `globals.css` once
  (e.g. `--color-szl-red: var(--szl-red);`) rather than repeating hex.
- Red is light, not paint (visual-language doc): glows, rules, edges,
  hover energy. About 80% black, 15% white/grey, 5% red.
- Existing sections use named classes in `globals.css` (`.project-panel`,
  `.szl-red-rule`). Follow the convention of the file you are in; do not
  mix both styles inside one component.
- Mobile first: design at 390 px wide, then widen. Every layout must work
  at 390, 768 and 1440.
- Reserve space for media with `aspect-ratio` so nothing shifts on load.

## 4. Accessibility baseline: WCAG 2.2 AA (not optional)

- Real elements: `<button>` for actions, `<a href>` for navigation,
  headings in order, one `<h1>` per page, `<main>`, `<nav>`, `<footer>`.
- Everything hover can do, keyboard focus can do (see
  `components/ProjectAccordion.tsx`: hover and focus share state). Visible
  focus outline on every interactive element.
- Text contrast at least 4.5:1 on black (`--szl-grey` #777 on black is
  about 4.7:1; do not go darker for body text).
- `alt` on every meaningful image; empty `alt=""` on decorative ones.
- Icon-only buttons get `aria-label`.

## 5. Motion

- Every animation, marquee, smooth scroll and autoplay respects
  `prefers-reduced-motion: reduce` (stop it or make it instant).
- UI transitions: CSS first; Motion (`motion/react` with `LazyMotion` +
  `m`) when CSS cannot do it. GSAP only inside lazy-loaded set pieces
  (enter screen, cinema, game), never on the business path, never on the
  same element as Motion.
- Animate `transform` and `opacity` only.

## 6. Images, fonts, metadata

- `next/image` for every still, with `sizes` set to the real rendered
  width. The above-the-fold poster gets `preload` and
  `fetchPriority="high"` (`priority` is deprecated in Next 16).
- Fonts only through `next/font` (already set in `app/layout.tsx`).
- Each page exports `metadata` (title, description). Set `metadataBase`
  in the layout once the production domain is confirmed.

## 7. Video

Anything with video follows the `site-media` skill. Anything with a form,
header, secret or dependency follows `site-security`.

## 8. Definition of done

A change is done when the `site-verify` skill has run on it and you have
LOOKED at the rendered page at 390 and 1440 px. A passing build proves it
compiles, not that it looks or works right. Report what you looked at.

## Companion tools (installed 08.12.2026)

- `frontend-design` plugin (Anthropic), enabled for this repo in
  `.claude/settings.json`: use it when designing a new section.
- `web-design-guidelines` (Vercel, user-level): review changed components.
- Vendored Next.js team skills in `.claude/skills/`: `next-dev-loop`
  (needs Next 16.3+ and the `agent-browser` CLI), `next-performance`,
  `next-bundle-optimizer` (needs 16.4+). They refuse on 16.2.4 until the
  upgrade lands.
- MCP servers in `.mcp.json`, pinned: `next-devtools` (0.4.2) and
  `chrome-devtools` (1.15.0, `--isolated`, a throwaway browser profile).
- Not installed, held for the owner: Impeccable. Its plugin hooks download
  and run a compiled binary after every edit and at every turn end.
  Research and sources: `docs/2026-12-08-ai-website-tooling-research.md`.
