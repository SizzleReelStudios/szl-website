I run a small videography studio in Perth, Western Australia (nightlife, DJ sets, music videos, event recaps, brand promos). We are building our own portfolio website and starting to build and manage websites for small business clients (mostly streetwear/apparel brands with online stores, venues, promoters and artists). All building is done by a three-person team using Claude Code (Anthropic's CLI coding agent) on a Mac. Today is December 2026. Please do deep, current research and verify everything against primary sources; my existing notes may be out of date.

What we already have (do not re-derive, only correct if wrong):
- Our site: Next.js 16 App Router, React 19, Tailwind CSS 4, TypeScript, on Vercel. Dark, cinematic, video-heavy.
- Video plan: art-directed poster stills, 5-8 s silent H.264 MP4 hover previews (on Cloudflare R2), full videos and 60-150 minute DJ sets as adaptive HLS via Cloudflare Stream (Mux as alternative), Video.js v10 as the player, YouTube via a click-to-load lite-youtube-embed facade, no Google Drive on the public site.
- Tooling: Anthropic frontend-design plugin, Vercel web-design-guidelines skill, Next.js team skills (next-dev-loop, next-performance, next-bundle-optimizer), next-devtools-mcp, Chrome DevTools MCP, Lighthouse run locally.
- Security plan: stay on the latest Next.js minor, static CSP, Server Actions with zod + honeypot + Vercel BotID/Turnstile + WAF rate limit, Vercel Deployment Protection instead of a middleware password gate.

Research these, in priority order:

1. Building and managing CLIENT websites with an AI coding agent, per platform. For Shopify (themes, Online Store 2.0, Shopify CLI, Shopify's official AI/MCP tooling such as the Dev MCP, Hydrogen vs theme), WordPress (block themes, WP-CLI, any official or well-regarded MCP), Webflow (Webflow MCP / API), Squarespace and Wix (what can and cannot be done programmatically): what an agent can actually do safely, the recommended preview/staging workflow, how collaborator/staff access works without sharing passwords, and the backup/rollback story. Which platform should a small studio recommend to a small apparel brand in 2026, and why?

2. Content editing for non-coders on a Next.js site: a CMS so two non-developers can add portfolio projects, videos and credits without touching code. Compare current options (e.g. Sanity, Payload, Keystatic, TinaCMS, Decap, Contentful, Storyblok) on cost at small scale, Next.js 16 / React 19 support, video-field handling, preview, and whether content stays in git.

3. Small creative and music/nightlife videography studio websites that are genuinely good: find 8-10 real examples (ideally small studios, music-video directors, event videographers, plus a few Australian ones), and summarise the patterns: first screen, how the reel is shown, how vertical video is presented, how credits/clients are shown, the enquiry path, and load speed on mobile.

4. Commerce and bookings for our own later phases: (a) a small merch store attached to a Next.js site (Shopify Buy Button / Storefront API / headless Shopify, Stripe Checkout, alternatives), with fees in AUD; (b) a booking/enquiry flow for creative services (calendar booking tools vs a custom form, deposits).

5. A small browser game on the site (a short branching horror walk with dialogue choices and several endings): the lightest stack options (plain React state machine, Ink/inkjs, Twine export, Phaser, PixiJS, Three.js), bundle cost, mobile performance, lazy-loading so the rest of the site stays fast, and existing narrative-engine libraries.

6. Australian legal and compliance basics for small business websites we build or run: accessibility obligations (Disability Discrimination Act, WCAG level expected), Privacy Act position for businesses under AUD 3m turnover in 2026 including any reform progress, Spam Act rules for mailing lists, consumer-law requirements for online stores (refund/returns wording, pricing incl. GST), and cookie/analytics consent expectations in Australia.

7. Pricing and packaging of website work by small creative studios (market research, not advice): common structures (project fee, monthly care retainer, per-drop fee, hourly) and typical AUD ranges for small-business builds and maintenance in Australia, with sources.

8. Anything in late 2026 that a small team using Claude Code for web work should know and probably does not: new Claude Code skills, plugins or MCP servers for web design, QA, accessibility, SEO or performance; notable security incidents affecting Next.js, npm or website platforms; changes to Core Web Vitals or Google Search that affect small sites.

Please also verify these specific points I could not confirm:
- Vercel's Hobby plan terms on commercial use, and the current price of Vercel Password Protection on Pro.
- Mux's free plan limits today, and Mux's player/iframe host names needed for a Content Security Policy.
- Whether unlisted YouTube videos and Shorts can be embedded, per YouTube's own documentation.
- Whether Cloudflare's current terms explicitly allow serving video files from R2.
- Whether Chrome desktop (142+) and Edge now play HLS natively.
- Whether DaVinci Resolve Studio 21 on Apple Silicon can export AV1, and which direct-upload destinations its Deliver page supports.

Output format:
- Start with a one-page summary: the 10 most useful findings, each with what we should do.
- Then one section per numbered topic. For each tool or option: name, what it does, cost (in AUD where given, else the listed currency), current version or status with a date, source URLs, and a verdict for a three-person studio (Adopt / Try / Skip) with a one-line reason.
- Mark anything you could not confirm from a primary source as UNVERIFIED. Do not invent prices, versions, commands or legal requirements. Give dates in DD.MM.YYYY.
