---
name: site-verify
description: The check loop after any change to the SZL website - lint and build, render and LOOK at the page at phone, tablet and desktop widths, keyboard and reduced-motion pass, accessibility scan, media and loading checks, and a report of what was actually seen. Use after every UI, content, media or config change and before saying a change is done or pushing. Triggered by "check it", "does it look right", "verify", "test the site", "is it done", "before I push", or self-triggered at the end of any site-build / site-media / site-security task.
---

# site-verify: done means looked at

A passing build proves the code compiles. It does not prove the page looks
right, works on a phone or loads fast. Every change gets this loop, scaled
to its size, and the report says what was actually checked.

## 1. Static checks (always)

```sh
npm run lint
npm run build
```

Both clean. Then: `git diff --stat` shows no unexpected `package.json` /
lockfile change; no secret, token or private client detail in the diff.
Read build output for new warnings, and for any route that
became dynamic (`ƒ`) when it should be static (`○`): a marketing page going
dynamic is a regression.

## 2. Render and look (any visible change)

Start `npm run dev` (with `SITE_PASSWORD` set, enter through `/preview`).
Then capture the changed page at three widths: **390, 768, 1440**.

Tools, whichever is available: `playwright-cli screenshot --full-page`,
Chrome DevTools MCP, or Claude-in-Chrome. Read the screenshots yourself.
Check against `docs/srs-v1-visual-language.md`:

- nothing overflows horizontally at 390 (document `scrollWidth` equals the
  viewport width);
- red reads as light, not paint; black dominates;
- type sizes and spacing hold at all three widths;
- empty states (missing poster, no link) look intentional;
- nothing invented appeared (placeholder names, fake links).

## 3. Interaction pass

- Tab through the changed section: every control reachable, focus visible,
  hover-only behaviour also works on focus.
- Emulate `prefers-reduced-motion: reduce`: marquees, previews, smooth
  scroll stop or become instant.
- On a touch emulation: no hover-dependent content is lost.

## 4. Accessibility scan

Run axe on the page (`@axe-core/playwright` if set up, or the axe check in
Chrome DevTools MCP / a Lighthouse accessibility run). Zero serious or
critical issues. Contrast failures on the dark palette are the usual ones.

## 5. Media and loading (pages with video or large images)

With the network throttled (Fast 4G) and the cache disabled:

- the poster or first content paints quickly; LCP element is a still, not a
  video waiting to load;
- no video bytes are requested before hover or click (Network tab, filter
  media);
- the mobile width loads no hover previews;
- no layout shift when media arrives (boxes have `aspect-ratio`);
- a Lighthouse performance run: note LCP, CLS, total JS. Targets: LCP
  under 2.5 s, CLS under 0.1.

## 6. Security-relevant changes

If headers, CSP, forms or embeds changed: no CSP errors in the console on
the affected pages; `curl -sI` shows the expected headers; a form rejects
an empty submit, an over-long field and a filled honeypot.

## 7. Report

State, briefly: which checks ran, at which widths you looked, what you saw,
what failed and what you fixed. If a check could not run (no browser, dev
server would not start), say so plainly; do not report it as passed.

Optional depth when installed: `/impeccable critique` or the
`web-design-guidelines` review on the changed components.
