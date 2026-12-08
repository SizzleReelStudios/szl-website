# AI tooling, security, flow and video research for szl.au

Researched 08.12.2026. Facts about external tools, prices and versions are
point-in-time: re-check the linked source before relying on one. Items
marked UNVERIFIED could not be confirmed from a primary source.

**Status of this doc:** all sections done: 0 local probes, 1 actions,
2 design and build tooling, 3 security / performance / flow, 4 video,
5 the deep-research pass (client platforms, CMS, studios, commerce, game,
Australian rules, market pricing).
Each research section was re-checked against npm, the repo or live probes
where it could be; the rest carries its source link.

This complements `docs/srs-web-media-delivery.md` (poster first, hover MP4,
adaptive stream, Resolve presets), which still stands.

## 0. Measured on 08.12.2026 (local probes)

| Check | Result |
|---|---|
| Installed versions | next 16.2.4, react 19.2.4, tailwind 4.2.2. `npm outdated` reports latest next 16.5.1, react 19.3.1, tailwind 4.3.5. `package.json` pins next exactly. |
| `npm audit --omit=dev` | 6 vulnerabilities: 1 critical (next, advisory range up to 16.4.4), 4 high (sharp/libvips, nanoid, source-map-js and others), 1 moderate. Several next advisories are Proxy bypasses (GHSA-267c-6grr-h53f, GHSA-492v-c6pp-mqqv), and `proxy.ts` is the password gate. |
| Password gate | `proxy.ts` checks for a cookie whose value is `"1"`. It is unsigned, so anyone can set it by hand. Fine as a soft curtain, not as protection. |
| Live headers (`curl -I`) | szl.au -> 308 to www.szl.au -> 307 to /preview. Only HSTS is sent. No CSP, X-Content-Type-Options, Referrer-Policy or Permissions-Policy. |
| Repo visibility | `SizzleReelStudios/szl-website` is PUBLIC (`gh repo view`). Already queued in frank-ai `docs/ROADMAP.md` (security list item 3, "Website repo private"). |
| Email DNS (`dig`) | SPF `v=spf1 a mx include:_spf.mlsend.com ?all`: no Google include, neutral `?all`. No DMARC record. Already queued in frank-ai ROADMAP (item 2, email spoofing). Matters as soon as a site form sends mail. |
| Claude Code setup | `frontend-design` plugin is installed at project scope in frank-ai only, not in this repo. The Vercel plugin is user-scope, so available here, and includes Toolbar-comment tools. |
| Encoding on this Mac | Apple M1. ffmpeg has `libsvtav1` (software AV1), `h264_videotoolbox`, `hevc_videotoolbox`. M1 has no hardware AV1 encode or decode. |

## 1. Actions, in order

1. **Upgrade next and react**, then `npm audit fix`. The critical advisory
   and the Proxy-bypass ones sit in the installed range. From 16.3, `next
   dev` maintains the `AGENTS.md` block pointing at the bundled docs.
   Upgrade path per the Next docs: `npx next@canary upgrade --agent=latest`
   (https://nextjs.org/docs/app/guides/ai-agents); read the bundled upgrade
   guide first.
2. **Set up Claude Code in this repo** (section 2).
3. **Before launch:** replace or accept the cookie gate (3b), static
   security headers (3c).
4. **Before any form goes live:** zod + bot check + rate limit, the SPF and
   DMARC fix, Spam Act consent on the interest list (3d, 3f).
5. **Take the 15.12.2026 Next security release** once on 16.5.x.
6. **Video:** build the one media card the media spec calls for, previews
   on R2, a Video.js v10 player over Cloudflare Stream (or Mux), YouTube
   through self-hosted `lite-youtube-embed` (section 4).

Still the owner's calls: making the repo private and moving Frank's app off
szl.au before launch (both already in frank-ai ROADMAP); the Vercel plan
(the SZL team is on Hobby, which Vercel's terms limit to personal or
non-commercial use, section 3b); a content editor for the site (Sanity
recommended, section 5b); installing Impeccable (section 2).

## 2. AI tooling for design, UI and build

**Installed 08.12.2026:** `frontend-design` (project scope, this repo);
`web-design-guidelines` (user level, checksum matched its pinned upstream
snapshot); `next-dev-loop`, `next-performance`, `next-bundle-optimizer`
vendored into `.claude/skills/` from vercel/next.js at commit
`a2f43747c48de4711b1f232c5fa8bbf2b72d4b4f`; MCP servers `next-devtools-mcp@0.4.2`
and `chrome-devtools-mcp@1.15.0 --isolated` in `.mcp.json`. **Held for the
owner:** Impeccable (its hooks download and run a binary on every edit),
`agent-browser` and `@playwright/cli` global installs.

### Claude Code skills and plugins

| Item | What it does | Install | Verdict |
|---|---|---|---|
| frontend-design (Anthropic) | Steers Claude toward a deliberate visual direction instead of generic styling. | `/plugin install frontend-design@claude-plugins-official`, project scope in this repo | Adopt |
| Impeccable (pbakaus/impeccable) | Design skill built on frontend-design: 24 commands incl. `critique`, `audit`, `polish`, `typeset`, `animate`, `harden`, `init`. Apache 2.0, very active. | `/plugin marketplace add pbakaus/impeccable`, install from `/plugin`, then `/impeccable init` | Adopt: `critique` + `polish` are the repeatable design-QA step |
| vercel-labs/agent-skills | `web-design-guidelines` (100+ a11y, perf and UX rules), `react-best-practices`, `react-view-transitions`, `composition-patterns`. | `npx skills add vercel-labs/agent-skills --skill <name>` | Adopt `web-design-guidelines`; react-best-practices is already in the Vercel plugin, do not install twice; Try `react-view-transitions` for cinema/episode navigation |
| Next.js skills (vercel/next.js) | `next-dev-loop` (verify after every edit via the dev server's MCP); `next-bundle-optimizer` (needs 16.4+). | `npx skills add vercel/next.js --skill next-dev-loop` | Adopt next-dev-loop; Try the bundle optimiser after upgrading |
| anthropics/skills (example skills) | `webapp-testing`, `theme-factory`, `brand-guidelines`, `web-artifacts-builder`; the repo calls them demonstrations. | `/plugin marketplace add anthropics/skills` | Skip as a bundle; playwright-cli covers testing better |
| skills.sh / `npx skills` | Cross-agent skill directory and installer. | `npx skills add <owner/repo>` | Use for discovery; skip `ui-ux-pro-max`, `ui-taste` and similar (conflicting style opinions) |

Sources: https://claude.com/marketplace/plugins/frontend-design ·
https://github.com/pbakaus/impeccable · https://github.com/vercel-labs/agent-skills ·
https://nextjs.org/docs/app/guides/ai-agents · https://github.com/anthropics/skills ·
https://skills.sh

### MCP servers and CLIs

| Item | Use | Install | Verdict |
|---|---|---|---|
| next-devtools-mcp | Claude reads the running dev server (`get_errors`, `get_logs`, `get_routes`, `get_page_metadata`). Some tools may need a newer Next (UNVERIFIED on 16.2.4). | `claude mcp add next-devtools npx next-devtools-mcp@latest` | Adopt |
| Chrome DevTools MCP | Performance traces with insights, network, console, an `a11y-debugging` skill. Real LCP/INP traces, which Claude-in-Chrome does not give. | `/plugin marketplace add ChromeDevTools/chrome-devtools-mcp`, then `/plugin install chrome-devtools-mcp@chrome-devtools-plugins` | Adopt for performance work |
| Playwright CLI | Microsoft now recommends `@playwright/cli` + skills over the Playwright MCP for coding agents (fewer tokens). | `npm i -g @playwright/cli@latest`, then `playwright-cli install --skills` | Adopt the CLI, skip the MCP |
| shadcn MCP | Search and install from shadcn-compatible registries (incl. Magic UI, Aceternity). | `npx shadcn@latest mcp init --client claude` | Adopt if shadcn is used |
| Motion AI Kit | Free `/motion` skill (MIT) + docs MCP; paid Motion+ adds more. | `npx motion-ai` | Adopt the free part |
| Context7 | Current library docs (GSAP, Lenis, Motion). Next docs already ship bundled. | `npx ctx7 setup --claude` | Try |
| Figma MCP | Reads and writes Figma. | `claude plugin install figma@claude-plugins-official` | Skip unless someone designs in Figma |

Sources: https://nextjs.org/docs/app/guides/mcp ·
https://github.com/ChromeDevTools/chrome-devtools-mcp ·
https://github.com/microsoft/playwright-cli · https://ui.shadcn.com/docs/mcp ·
https://motion.dev/docs/ai-kit-install · https://github.com/upstash/context7 ·
https://developers.figma.com/docs/figma-mcp-server/remote-server-installation

### Components and motion (Tailwind 4 + React 19)

- **shadcn/ui**: Adopt for plumbing (enquiry form, video lightbox, mobile
  nav). New projects default to Base UI since July 2026; Radix still via
  `-b radix`. You own the code, so restyling dark is cheap. Hero and
  showcase stay bespoke. https://ui.shadcn.com/docs/changelog/2026-07-base-ui-default
- **Motion**: Adopt, with `LazyMotion` + `m` from day one (about 5 kb
  against about 43 kb for the full component).
  https://motion.dev/docs/react-reduce-bundle-size
- **GSAP**: free since 30.04.2025 including the former paid plugins; own
  licence (bars competing visual builders). Try for set pieces only (enter
  screen, cinema, game), never on the same elements as Motion.
  https://gsap.com/pricing/
- **Lenis**: Try; respects prefers-reduced-motion since 1.3.26. Test it
  with the video players and the game's input.
  https://github.com/darkroomengineering/lenis
- **Magic UI, Aceternity, React Bits**: single effects only, through the
  shadcn MCP; check weight and licence each time (licences UNVERIFIED).
  Heavy effects on top of autoplay video hurt LCP.

### AI design generators

- **Claude Design** (Anthropic Labs, research preview since 17.04.2026, in
  Pro/Max/Team): Try for moodboards and page explorations; exports a handoff
  bundle to Claude Code, so it stays in one toolchain.
  https://www.anthropic.com/news/claude-design-anthropic-labs
- **v0**: Skip as a builder (it now opens PRs against repos, a second agent
  in the repo adds churn); throwaway section prototypes at most.
- **Figma Make, Google Stitch, Lovable**: Skip.

### Design QA and accessibility

- Screenshot loop: `playwright-cli screenshot --full-page` at 390, 768 and
  1440 widths after a UI change, then Impeccable `critique` or the
  `web-design-guidelines` review. Adopt.
- Visual regression: `expect(page).toHaveScreenshot()`, baselines generated
  in CI (they are OS- and browser-specific), video paused or hidden before
  capture. Adopt for key pages. https://playwright.dev/docs/test-snapshots
- `@axe-core/playwright` in the Playwright tests. Adopt: dark themes fail
  contrast often. https://playwright.dev/docs/accessibility-testing
- Lighthouse CI on Vercel preview URLs, budgets on LCP and total JS. Try.
  https://web.dev/articles/lighthouse-ci
- Frank's `design-route` skill and `docs/design/checks/` in frank-ai already
  run a build-render-check loop; reuse them rather than a new checklist.

### Workflow patterns

- AGENTS.md pointing at `node_modules/next/dist/docs/` (Vercel's evals:
  always-loaded AGENTS.md context reached 100% pass against up to 79% for
  skill lookup). Present on 16.2 by hand; maintained by `next dev` from 16.3.
- One tokens source: a Tailwind 4 `@theme` block (colour, type scale, motion
  durations, easing); CLAUDE.md says tokens only, no raw hex. Convention, no
  published measurement.
- `claude --worktree` for parallel design variants.
  https://code.claude.com/docs/en/worktrees
- Preview deployments + Vercel Toolbar comments; "Copy for Agents" (since
  03.02.2026) or the Vercel MCP toolbar tools let Claude read the team's
  comments directly. Adopt. https://vercel.com/changelog/copy-visual-context-to-agents
- Keep content edits in typed data (`content/srs/*.ts`), not JSX.

## 3. Security, performance and flow

From the second research pass (08.12.2026). Re-checked here: next 16.5.1
and react 19.3.1 are latest on npm; the last 16.2.x is 16.2.12; a pattern
grep of the full git history (`git log --all -p`) found no committed
password, API key or `.env` file (a grep, not a full secret scanner).

### 3a. Advisories

- Fixes now go to the current minor only (plus 15.5 maintenance); the 16.2
  line ended at 16.2.12. https://nextjs.org/blog/next-security-release-program
- Published since the installed 16.2.4, among others: May 2026 (13
  advisories incl. four Proxy bypasses and an RSC DoS); July 2026 (Server
  Action DoS, a Proxy bypass, SSRF via rewrites); 22.09.2026 critical RCE in
  `next/og` (no 16.2 fix); 14.10.2026 critical RCEs (`use cache`, Image
  Optimization via SVG/sharp); 03.11.2026 seven cache, cookie and SVG
  issues. The research pass's throwaway audit: 16.2.4 + 19.2.4 shows 38 next
  advisories; 16.5.1 + 19.3.1 shows 0.
  https://vercel.com/changelog/next-js-may-2026-security-release ·
  https://nextjs.org/blog/july-2026-security-release ·
  https://nextjs.org/blog/nextjs-security-update-september-22-2026 ·
  https://nextjs.org/blog/nextjs-security-update-october-14-2026 ·
  https://nextjs.org/blog/november-2026-security-release
- Announced: a security release on 15.12.2026 (16.5.x only).
  https://nextjs.org/blog/upcoming-nextjs-security-release-december-2026
- React2Shell (CVE-2025-55182, December 2025) is fixed in the installed
  react; the 2026 fixes are not.

### 3b. The password gate

- The gate runs only where `proxy.ts`'s matcher matches, has been bypassed
  repeatedly in 2026, and checks an unsigned cookie.
- Vercel Deployment Protection runs before any of the site's code.
  Password Protection: USD 20/month per project on Pro, not on Hobby; pick
  the "All Deployments" scope or production stays public. Free option:
  Vercel Authentication (team members only) with Shareable Links for
  reviewers.
  https://vercel.com/docs/deployment-protection/methods-to-protect-deployments/password-protection
- **Hobby is non-commercial (confirmed 08.12.2026).** Vercel Terms of
  Service, Section 4 "Hobby Plan" (updated 19.10.2026): "You shall only use
  the Services under a Hobby plan for your personal or non-commercial use."
  The SZL Vercel team (`sizzlereelstudios-projects`) is on Hobby, with both
  `szl-website` and `frank-ai` on it (`vercel api /v2/teams`, 08.12.2026).
  Moving to Pro is the owner's billing decision.
  https://vercel.com/legal/terms

### 3c. Headers and CSP

- Use a static CSP in `next.config.ts` `headers()`. A nonce CSP makes every
  page dynamic, which loses static generation and CDN caching.
  https://nextjs.org/docs/app/guides/content-security-policy
- Starting directives, to confirm in the browser console:
  `default-src 'self'`; `frame-src https://www.youtube-nocookie.com
  https://*.cloudflarestream.com` (plus Mux if chosen, host UNVERIFIED);
  `media-src 'self' blob:` plus the video hosts; `img-src 'self' data:` plus
  thumbnail hosts; `worker-src blob:` (hls.js); `frame-ancestors 'none';
  object-src 'none'; base-uri 'self'; form-action 'self'`.
  https://developers.cloudflare.com/stream/faq ·
  https://www.mux.com/docs/core/content-security-policy
- Plus `X-Content-Type-Options: nosniff`, `Referrer-Policy:
  strict-origin-when-cross-origin`, `Permissions-Policy`.

### 3d. Forms and email

- A Server Action is a public POST endpoint: validate with zod inside it.
  https://nextjs.org/docs/app/guides/data-security
- Bot check: Vercel BotID (Basic free on all plans) or Cloudflare Turnstile
  (free). Honeypot field as a free first layer. WAF rate limit on the form
  path (Hobby 1 rule, Pro 40), e.g. 5 POSTs per 60 s per IP.
  https://vercel.com/docs/botid · https://developers.cloudflare.com/turnstile/plans/ ·
  https://vercel.com/docs/vercel-firewall/vercel-waf/rate-limiting
- Sending: Resend from a subdomain (`send.szl.au`), enquirer in Reply-To.
  Root SPF should include Google (`include:_spf.google.com`, end `~all`);
  DMARC starting `p=none` with a report address, then quarantine, then
  reject. These are the ROADMAP email-spoofing item.
  https://resend.com/docs/dashboard/domains/introduction ·
  https://support.google.com/a/answer/33786
- Enquiry form shape (research recommendation): single column, labels above,
  name, email or IG handle, event/brand, date, venue/city, what you need,
  optional budget range, message; stated reply time on the confirmation; no
  public pricing (26.11.2026 decision).
  https://www.nngroup.com/articles/web-form-design/

### 3e. Supply chain and the public repo

- `.npmrc`: `min-release-age=7` and `ignore-scripts=true` (the 2025-2026
  Shai-Hulud worms spread through install scripts). Dependabot security
  updates; `npm audit` in CI. https://docs.npmjs.com/cli/v11/using-npm/config
- Private-repo trade-off for the ROADMAP item: GitHub secret scanning and
  push protection are free on public repos only; private repos need paid
  Secret Protection.
  https://docs.github.com/en/code-security/concepts/secret-security/push-protection

### 3f. Privacy (Australia)

- Businesses at or under AUD 3m turnover are generally exempt from the
  Privacy Act; the 31.08.2026 Tranche 2 draft keeps that. A short privacy
  notice is still cheap and supports a later store.
- The Spam Act applies to a "register your interest" list at any size:
  unticked consent checkbox, sender identified, unsubscribe honoured within
  5 working days. https://www.acma.gov.au/avoid-sending-spam
- youtube-nocookie still writes browser storage before play (single test):
  use a click-to-load facade. Vercel Web Analytics sets no third-party
  cookies. https://vercel.com/docs/analytics/privacy-policy

### 3g. Performance

- Core Web Vitals (unchanged 2026): LCP 2.5 s, INP 200 ms, CLS 0.1 at the
  75th percentile. https://web.dev/articles/vitals
- For a video, LCP is the poster or first frame, whichever is first: small
  poster `<Image>` with `preload` + `fetchPriority="high"` (`priority` is
  deprecated in Next 16), video `preload="none"`, previews on hover or in
  view, aspect ratio reserved.
  https://nextjs.org/docs/app/api-reference/components/image
- Measure: Speed Insights (free tier 10,000 events per 30 days), Lighthouse
  CI on previews (protected previews need the bypass header), `next
  experimental-analyze` for bundles.
- Image Optimization on Hobby includes 5,000 transformations a month; keep
  `remotePatterns` tight (an SSRF advisory in September 2026).
  https://vercel.com/docs/image-optimization/limits-and-pricing

### 3h. Flow

- Production companies checked (Somesuch, Sweetshop; Prettybird
  incomplete) keep work first and Contact one click away. No small event
  studio example was found. For a visitor from the Instagram bio on a phone,
  the research recommends (unsourced): reel or poster on the first screen,
  an "Enquire" button that stays visible, the form one tap away. The
  planned enter screen costs that visitor a tap; worth weighing.
- Dev flow: preview deployment per branch; Toolbar comments free on all
  plans (each commenter needs a Vercel account; outside commenters need
  Pro). https://vercel.com/docs/comments

## 4. Video: formats, YouTube, Drive, hosting

From the third research pass (08.12.2026). Re-checked here: npm has
`lite-youtube-embed` 0.4.0, `@videojs/react` 10.8.0, `@mux/mux-player-react`
3.14.1, `@cloudflare/stream-react` 1.9.3; the `@next/third-parties` tarball
loads `cdn.jsdelivr.net/gh/paulirish/lite-youtube-embed@master/...` at
runtime. `docs/srs-web-media-delivery.md` still stands; this updates two of
its choices (player, YouTube embed) and confirms the rest.

### Decision table

| For | Use | Because |
|---|---|---|
| Hover previews (5-8 s, 720p) | H.264 MP4 only, served from Cloudflare R2 | R2 egress is free and its free tier covers this load. AV1/HEVC support is still partial and Resolve has no Mac AV1 encoder. |
| Full videos and DJ sets | Cloudflare Stream (as planned); Mux pay-as-you-go the cheaper alternative | A few USD a month either way; Mux sits under its USD 20 monthly credit. |
| Web player | Video.js v10 (`@videojs/react`), or media-chrome + hls.js | Mux Player is now in maintenance mode; v10 is the merged successor (Video.js, Plyr, Vidstack, Media Chrome, Mux Player teams) and re-skins fully. |
| YouTube embeds | `lite-youtube-embed` from npm, self-hosted | `@next/third-parties` `YouTubeEmbed` pulls an unpinned `@master` script from jsDelivr. |
| YouTube as a background hero | Do not; own muted MP4 or HLS loop | Forbidden by YouTube's policies, ads may play, branding cannot be hidden. |
| Google Drive | Private client review links and as an upload source only | Google: Drive "should not be used as a replacement for a content distribution network". |
| HDR | Deliver SDR Rec.709 | Stream and Mux convert HDR to SDR anyway. |

### 4a. Formats

- H.264 plays everywhere. AV1: full in Chrome, Firefox, Samsung Internet;
  Safari only on hardware-decode devices (M3+ Macs, iPhone 15 Pro, iPhone
  16+). HEVC: Safari full, Chrome/Edge/Firefox partial. VP9/WebM 97%.
  https://caniuse.com/av1 · https://caniuse.com/hevc ·
  https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Formats/Video_codecs
- No AV1 or HEVC previews for now: 3 MB clips save little, AV1 misses most
  Apple devices. If added later: AV1 `<source>` first, H.264 last. This Mac
  (M1) could make AV1 through ffmpeg `libsvtav1` outside Resolve.
- HDR: Cloudflare Stream re-encodes HDR to SDR; Mux converts HDR10 to SDR
  BT.709. A self-graded SDR master is predictable on strobe and haze.
  https://developers.cloudflare.com/stream/faq/
- Vertical: 1080x1920 for full playback, 720x1280 for previews. The 4:5
  version is a feed crop: on the site at most a still or thumbnail, not a
  third set of streams. On desktop, never pillarbox 9:16 inside 16:9: use
  `aspect-ratio: 9/16; max-height: 85vh` centred, or several in a row.
  (Instagram sizes are from third-party guides, UNVERIFIED.)

### 4b. YouTube

- `youtube-nocookie.com` means less tracking, not none: tests show browser
  storage written before play. Google's own wording: views do not influence
  the viewer's YouTube experience; ads shown are non-personalised.
  https://support.google.com/youtube/answer/171780
- Facade: `lite-youtube-embed` 0.4.0 (nocookie by default, `params`,
  `playlabel`, `js-api`; pre-creates the iframe on iOS Safari).
  https://github.com/paulirish/lite-youtube-embed
- Parameters: `rel=0` only limits related videos to your channel;
  `modestbranding` does nothing since 15.08.2023; `playsinline=1`;
  `start`/`end` in seconds; loop with `?playlist=ID&loop=1`; autoplayed
  embeds do not count views.
  https://developers.google.com/youtube/player_parameters
- Terms: player at least 200x200 px, no overlays on it, no background
  player, no hiding attribution, no interfering with ads; YouTube may run
  ads on non-Partner videos.
  https://developers.google.com/youtube/terms/required-minimum-functionality ·
  https://developers.google.com/youtube/terms/developer-policies
- Unlisted videos are reachable by link and out of search (embedding them
  is common practice, not confirmed on Google's page). Shorts embed with
  `/embed/ID` in a 9:16 box (UNVERIFIED, no official doc).
- CSP: `frame-src https://www.youtube-nocookie.com https://www.youtube.com`,
  `img-src https://i.ytimg.com`, `script-src https://www.youtube.com` only
  with `js-api`.
- Vimeo: domain-level embed privacy from the Core plan; `background=1`
  needs a paid plan; prices UNVERIFIED.

### 4c. Google Drive

- `/preview` iframe: needs "anyone with the link", caps at 1920x1080, may
  still be processing for others after upload, no bitrate control, Google's
  player chrome. https://support.google.com/drive/answer/2423694
- "Too many users have viewed or downloaded" blocks a file, thresholds
  unpublished. Direct `uc?export=download` links over 100 MB return a
  virus-scan page, so they fail as `<video src>`.
  https://support.google.com/drive/answer/141702
- Policy: not a CDN; Google restricts large-scale public streaming.
  https://support.google.com/docs/answer/148505
- As a pipeline source: Cloudflare advises against Drive share links for
  upload-by-link. Download through the Drive API (gws on the Mac), then use
  the provider's direct or resumable upload. Frank's `render-to-drive`
  skill already covers Resolve -> Drive; a Drive -> Stream step would extend
  it. https://developers.cloudflare.com/stream/uploading-videos/upload-via-link/

### 4d. Hosting cost (USD, as the pricing pages show it)

Load assumed: 40 previews of 3 MB, about 10 loaded per visit, 2,000 visits a
month (60 GB); 20 videos of about 4 min plus 5 DJ sets of 90 min (530 min
stored); about 2,500 min delivered (about 3,000 with buffering).

| Option | Previews | Full videos | Total a month |
|---|---|---|---|
| R2 + Cloudflare Stream | 0 | 5 storage + 2.50-3.00 delivery | about 7.50-8 |
| R2 + Mux pay-as-you-go | 0 | 1.59 storage at 1080p, delivery inside 100,000 free minutes | about 1.60, inside the 20 credit |
| R2 + Bunny Stream | 0 | about 0.40 + 2.80 (assumes about 5 Mb/s average) | about 3-4 |
| Vercel Blob (Sydney, Pro) for previews | 3.18 (60 GB) to 12.72 (240 GB) | n/a | plus the Pro fee |
| YouTube | n/a | 0 | 0, with ads, branding, no control |

- Cloudflare Stream: USD 5 per 1,000 min stored (prepaid), USD 1 per 1,000
  delivered, counted per 4 s segment including buffered ones; 30 GB upload
  limit. https://developers.cloudflare.com/stream/pricing/
- Mux: 100,000 delivery minutes free a month; storage USD 0.003/min at
  1080p; the Free plan caps at 10 assets (2026 status UNVERIFIED), so 25
  assets need pay-as-you-go. https://www.mux.com/docs/pricing/video
- R2: USD 0.015/GB-month, 10 GB free, no egress charge. Cloudflare's terms
  allow video served from R2 (2023 change); the 28.09.2026 terms page names
  Stream and the Developer Platform but not R2 by name. Low risk, flagged.
  https://developers.cloudflare.com/r2/pricing/ · https://blog.cloudflare.com/updated-tos/
- Hobby Blob: 10 GB transfer, then Blob is blocked for 30 days.

### 4e. Players

- Video.js v10 general availability 01.10.2026; Mux Player in maintenance
  mode (supported at least 18 months). `HlsVideo`, `HlsJsVideo`,
  `NativeHlsVideo`; open bug: relative `src` fails silently, use absolute
  URLs. https://www.mux.com/blog/video-js-v10-is-ready-for-your-mux-videos ·
  https://github.com/videojs/v10/issues/3207
- Native HLS: Safari yes, Chrome desktop from 142, Firefox no. hls.js still
  needed for Firefox and for control over bitrate switching.
  https://caniuse.com/http-live-streaming
- `@cloudflare/stream-react` (1.9.3) is not actively updated; for SZL
  styling, point a v10 or media-chrome player at Stream's HLS manifest.
- This replaces the spec's "Mux as alternative player" thinking: keep the
  provider-agnostic data model, choose v10 as the player.

### 4f. Resolve

- No built-in AV1 encode on a Mac (Resolve 21 adds it via Intel QuickSync,
  earlier via Nvidia/AMD); the 21.1 readme adds none. Options: the
  third-party InterX plugin or ffmpeg/SVT-AV1 outside Resolve.
- H.264/H.265 hardware encode works on Apple Silicon; 21 added MainConcept
  H.265.
- 21.0 added MultiMaster trims (grade one timeline into several
  deliverables), relevant to the three-ratio workflow.
- Direct upload presets (YouTube, Vimeo, Frame.io, TikTok and others) are
  documented for older versions; the 21 menu is UNVERIFIED. Resolve's
  `GetRenderCodecs` via the Resolve MCP would list the exact Mac encoders
  (needs Resolve open).

## 5. Deep-research pass (08.12.2026)

Raw report: `docs/research/2026-12-08-deep-research-report.md` (its
`cite...` markers are tool artefacts with no URL; the inline links are the
sources). Re-checked here on 08.12.2026: Password Protection USD 20/project/
month on Pro (Vercel changelog); Hobby non-commercial (ToS section 4, above);
`next-sanity` 13.5.2 peers `next ^16`; WP-CLI latest v3.0.1 (01.12.2026);
`inkjs` 2.4.0; Mux pricing page "Up to 10 videos stored" and 100,000 free
delivery minutes; Shopify's MCP page still says "Coming soon"; Cal.com USD
12 team tier. Everything else below is the report's, with its source.

### 5a. Client platforms (agent workflow)

| Platform | Agent can safely | Preview / rollback | Verdict |
|---|---|---|---|
| Shopify OS 2.0 theme + Shopify CLI | edit theme code locally, `shopify theme dev`, push to an unpublished theme | dev themes vanish after 7 days idle, so review on a persistent unpublished theme; GitHub integration for code history; product/order data is not in git | Default for apparel clients |
| Shopify store-admin MCP | nothing yet: "Coming soon" | n/a | Wait; no autonomous admin |
| Shopify Hydrogen / headless | full custom storefront | SZL would own SEO, caching, cart, deploys | Only when a theme genuinely cannot do it |
| WordPress block theme + WP-CLI 3.x | code locally, WP-CLI on local/staging, revision diff/restore | host staging; full backups are the host's job | When WordPress already fits the client |
| WordPress MCP Adapter (official) | only the abilities registered for it | scope narrowly, no broad production writes | Try, narrowly |
| Webflow MCP (official) | pages, styles, components, interactions, CMS, with a dedicated user's permissions | staging; Site Activity logs MCP changes, backups/restores | Strongest builder for design-led marketing sites |
| Wix / Wix Studio + official Wix MCP | docs, APIs, site management | Site History restores pages/code but NOT CMS collections (back those up separately) | Try |
| Squarespace 7.1 | little: code injection, commerce APIs | a duplicate site drops commerce settings, orders, integrations, domains | Skip for agent-built work |

House rule for client sites (report, adopted into `client-site-care`):
the agent creates and modifies; a person approves publishing,
customer/order changes, refunds, permissions, billing, DNS and deletion.
Shopify prohibits developers asking merchants for passwords; every
platform above has collaborator roles.

### 5b. A content editor for our site (a choice for the owner)

The report recommends **Sanity**: free tier up to 20 seats, official
visual-editing guide targets Next 16 App Router; content lives in Sanity,
not git. If content must stay in git: Keystatic (Next 16 support
UNVERIFIED) or TinaCMS (free for 2 users). The CMS holds metadata and
poster stills plus video IDs; video stays on Stream/R2. Not decided.

### 5c. Studio sites worth studying

Studio Riot (Melbourne, nightlife and festivals), Glasshouse Motion
Pictures (Melbourne), Cerne Studios (Sydney), Moustache Films (Perth, a
trio), Ironbark Video (Perth), BaseMgmt (Perth), Strangeworld Studios
(Melbourne), Cine Artistlabs, Craft Frame Media (loads YouTube only after
play), JSMotions (London, treats vertical as its own format). Shared
pattern: one strong visual, one sentence of positioning, two actions
(watch, enquire); credits next to the work; vertical in real 9:16 boxes.
Speeds untested; URLs in the raw report.

### 5d. Commerce, bookings, game

- Merch: start with Shopify Buy Button / Storefront Web Components on the
  existing site (Shopify Basic AU about AUD 42/month annual, AUD 56
  monthly; 1.75% + AUD 0.30 domestic cards); Storefront API later;
  Hydrogen no.
- Stripe Checkout / Payment Links for deposits (AU domestic 1.65% + AUD
  0.30, no monthly fee).
- Bookings: enquiry form, then a Cal.com link for a call once the lead is
  real (individual plan free), then a deposit. Not a public time-slot
  calendar.
- Game: a plain React state machine on its own lazy-loaded `/game` route;
  `inkjs` (2.4.0) if the script grows; Phaser / Three.js only if it becomes
  a real 2D/3D game.

### 5e. Australian rules (general research, not legal advice)

- Accessibility: the Human Rights Commission points to WCAG 2.2, Level AA.
  That is the build baseline for SZL and client sites.
- Privacy Act: the AUD 3m small-business exemption still stands on
  08.12.2026 (the 31.08.2026 exposure draft is still under consideration),
  with listed exceptions.
- Spam Act: consent (record source and time), sender identified,
  unsubscribe honoured within 5 working days and kept working 30 days.
- Consumer law for stores: no "no refunds" wording; returns page separates
  change-of-mind policy from faulty-goods remedies.
- Prices shown GST-inclusive (total price).
- No general Australian cookie-banner rule; disclose analytics in the
  privacy notice, add consent tooling only where the tracking requires it.

### 5f. Market pricing (observations, not a rate card)

Published Australian 2026 figures: small-business sites about AUD
1,500-15,000 (median advertised starting price about AUD 2,500); Shopify
theme builds about AUD 2,000-10,000; care plans mostly AUD 45-175/month
ex GST; freelance design about AUD 80-120/hour. No benchmark found for a
per-drop fee. SZL's prices are the owner's decision.

### 5g. Remaining UNVERIFIED

Shorts embedding (no YouTube primary doc); Chrome's exact first native-HLS
version (shipped by July 2026) and Edge's; whether Cloudflare's current
terms name R2 for video (product docs support it). Confirmed by the
report: unlisted YouTube videos can be embedded (YouTube developer docs);
Resolve 21.1 macOS codec table lists AV1 decode only; Resolve 21.1 direct
upload to YouTube, Vimeo, TikTok, Dropbox, Frame.io.
