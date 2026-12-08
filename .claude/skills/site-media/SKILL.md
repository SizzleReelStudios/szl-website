---
name: site-media
description: How video and stills are built into the SZL website - the poster / hover preview / full stream model, the one reusable media card, the provider-agnostic data shape, YouTube embeds, the HLS player, vertical clips, what never to do (Drive, YouTube heroes, catalogue preloading) and the CSP entries each choice needs. Use before writing or changing any component, content entry or config that shows a video, poster, showreel, episode or embed. Triggered by "add a video", "showreel", "hero video", "hover preview", "embed YouTube", "episode", "cinema", "add footage", "media card", "player".
---

# site-media: video on the site

Two source docs, read the relevant part before building:
- `docs/srs-web-media-delivery.md`: the export presets, bitrates, poster
  workflow. Still canonical.
- `docs/2026-12-08-ai-website-tooling-research.md` section 4: what changed
  since (player, YouTube embed, hosting costs, Drive limits).

## 1. The model: three assets, never one

| Asset | Job | Format | Loaded when |
|---|---|---|---|
| poster | first paint, always visible underneath | art-directed still, `next/image` | immediately (above the fold: `preload` + `fetchPriority="high"`) |
| preview | 5-8 s silent loop on a card | H.264 MP4, no audio track, fast start, 25 fps, 720p | on hover / intent (desktop); not auto on phones |
| full video | actual watching | adaptive HLS from Cloudflare Stream (or Mux) | only after the visitor clicks play |

The page never fetches the catalogue. Dozens of players or iframes on load
is a defect.

## 2. Data shape

`MediaAsset` in `lib/srs/types.ts` is `{ type, src, alt }` today. When a
project first gets real video, extend content to this shape (do not
collapse it back into one URL):

```ts
type Poster = { src: string; alt: string; position?: string };   // object-position
type Preview = { src: string; width: number; height: number };   // absolute R2 URL
type FullVideo =
  | { provider: "cloudflare"; id: string }
  | { provider: "mux"; playbackId: string }
  | { provider: "youtube"; id: string };
type ProjectMedia = {
  poster: Poster;
  preview?: Preview;
  video?: FullVideo;
  aspectRatio: "16/9" | "9/16" | "4/5" | "1/1";
};
```

Provider and id, never a provider's full URL baked into a component: the
host can change without touching UI.

## 3. One media card

All cards use one client component (e.g. `components/site/MediaCard.tsx`).
Bespoke playback logic in a section is a defect. The card:

1. renders the poster with `next/image` as the base layer, always;
2. holds a `<video muted playsInline loop preload="none">` with NO `src`
   until hover or focus, then sets it;
3. fades the video in only on `canplay`; poster stays underneath, so a slow
   network never shows a black box;
4. pauses on leave, keeps the loaded src for a return visit;
5. on touch devices shows the poster only; tap opens the full video;
6. under `prefers-reduced-motion` never plays previews;
7. on click loads the full player (dynamic import) for `video`.

## 4. Full player

- Video.js v10 (`@videojs/react`), using its HLS component over the
  provider's manifest URL; skinned with site tokens. Use ABSOLUTE `src`
  URLs (open bug: relative ones fail silently on `HlsVideo`).
- Load it with `next/dynamic` on click; it never ships in the first
  bundle.
- Mux Player is in maintenance mode; `@cloudflare/stream-react` is not
  actively updated. Do not start new work on either.

## 5. YouTube (web series, cinema episodes)

- Use `lite-youtube-embed` from npm (a facade: thumbnail until click, then
  a `youtube-nocookie.com` iframe). Not `@next/third-parties`
  `YouTubeEmbed`: it loads an unpinned `@master` script from jsDelivr.
- Params: `playsinline=1`; `rel=0` only limits suggestions to the channel;
  never send `modestbranding` (dead since 2023).
- 16:9 box for episodes, 9:16 box for Shorts, via `aspect-ratio`.
- Unlisted videos embed (YouTube developer docs); private ones do not.
  Shorts embedding via `/embed/ID` is common practice, not documented.
- Never: a YouTube video as a background or hero, overlays on the player,
  hiding YouTube branding. All break YouTube's terms.

## 6. Vertical (9:16) work

- Masters 1080x1920; previews 720x1280.
- On desktop: a centred box `aspect-ratio: 9/16; max-height: 85vh`, or a
  row of 9:16 cards. Never pillarbox 9:16 inside a 16:9 frame.
- The 4:5 deliverable is a feed crop: on the site it is at most a still.

## 7. Never

- Google Drive as a site video source (not a CDN by Google's own policy;
  over 100 MB links return a virus-scan page). Drive is for masters and
  private client review.
- Video files in `public/` or git. Previews live on R2; full videos on the
  streaming provider.
- GIF for footage. HDR delivery (providers convert to SDR anyway).
- Autoplay with sound.

## 8. When adding a host or embed, update the CSP

Every new origin goes into the CSP in `next.config.ts` in the same change
(see `site-security`):

| Using | Add |
|---|---|
| YouTube facade | `frame-src https://www.youtube-nocookie.com https://www.youtube.com`; `img-src https://i.ytimg.com` |
| Cloudflare Stream | `frame-src`/`media-src`/`connect-src https://*.cloudflarestream.com`; `img-src` for its thumbnails |
| Mux | `frame-src https://player.mux.com` (iframe player); `media-src`/`connect-src`/`img-src https://*.mux.com https://*.litix.io https://storage.googleapis.com` (Mux's own CSP guide: wildcards, hosts change) |
| hls.js | `media-src blob:`; `worker-src blob:` |
| R2 previews | `media-src https://<preview host>` |

Confirm in the browser console that nothing is blocked.

## 9. Verify

Run `site-verify` with the media checks: poster visible on first paint
with the network throttled, no video bytes requested before hover, phone
loads no previews, reduced motion stops loops.
