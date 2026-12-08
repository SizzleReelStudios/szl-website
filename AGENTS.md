# Current website baseline

Read `README.md` first. The SRS V1 website is the canonical version on `main`, promoted from `srs-v1` on 18 September 2026. Preserve current owner-approved content and design; older planning documents and legacy routes are not the current homepage. Password protection stays unchanged unless explicitly requested.

How code is written here lives in four skills under `.claude/skills/` (Codex and other agents: read the SKILL.md files directly): `site-build` (structure, tokens, accessibility, motion, definition of done), `site-media` (posters, previews, streams, YouTube, CSP per host), `site-security` (headers, forms, secrets, upgrades), `site-verify` (the check loop after every change).

<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->
