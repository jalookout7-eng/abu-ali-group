# Abu Ali Group — Project Handover

**Live URL:** https://jalookout7-eng.github.io/abu-ali-group/
**GitHub Repo:** https://github.com/jalookout7-eng/abu-ali-group
**Client:** Abu Ali Contracting L.L.C — Dubai, UAE
**Account:** jalookout7-eng (jalookout7@gmail.com)
**Last Updated:** 2026-03-27

---

## What Was Built

A single-page scroll-driven website for Abu Ali Group — a Dubai construction company specialising in luxury villas, commercial buildings, warehouses, HVAC, aluminium & glass, and carpentry.

**Key feature:** A scroll-driven frame animation in the hero where the user scrolls through a 360° villa video, which then crossfades into a full-screen construction/heavy machinery image. All other sections are standard content.

---

## Tech Stack

- **Pure HTML/CSS/JS** — single `index.html` file, no frameworks, no build tools
- **Fonts:** Google Fonts — Playfair Display (headings) + Inter (body)
- **Images:** Pexels CDN (hotlinked, free commercial use), local AI-generated villa renders
- **Deployment:** GitHub Pages (branch: `main`, root `/`)

---

## How the Scroll Animation Works

The video (`kling_20260327_VIDEO_Smooth_360_150_0.mp4`) was pre-extracted into **40 JPEG frames** using ffmpeg at 10fps, stored in `frames/frame_001.jpg` → `frames/frame_040.jpg`.

On scroll:
1. `index.html` swaps `<img id="frame-img">` src across the 40 frames
2. All values (frame index, opacities, parallax positions) are lerped in a `requestAnimationFrame` loop at 0.14 speed for smooth motion
3. After ~55% scroll progress, the frame sequence crossfades into the construction image
4. Hero text parallaxes at different speeds (tag: 0.25x, title: 0.40x, subtitle: 0.55x)
5. Scroll container height is `220vh` — controls total scroll distance for animation

**Why frames instead of video scrubbing:** Direct mp4 `currentTime` seeking causes keyframe jank. Pre-extracted JPEGs swap instantly from browser cache.

**ffmpeg command used:**
```bash
ffmpeg -i kling_20260327_VIDEO_Smooth_360_150_0.mp4 -vf "fps=10,scale=1280:-1" -q:v 3 frames/frame_%03d.jpg
```
ffmpeg is installed at:
`C:\Users\John\AppData\Local\Microsoft\WinGet\Packages\Gyan.FFmpeg_Microsoft.Winget.Source_8wekyb3d8bbwe\ffmpeg-8.1-full_build\bin\ffmpeg.exe`

---

## File Structure

```
Abu Wali Co/
├── index.html                          # Entire website (HTML + CSS + JS)
├── final_logo_white.png                # Company logo (white version)
├── Landscape - Generated Image...png   # AI villa render (used in projects section)
├── Landscape Exploded - ...png         # AI exploded villa render (not currently used)
├── frames/
│   ├── frame_001.jpg → frame_040.jpg  # Pre-extracted video frames
├── kling_20260327_VIDEO_Smooth_360_150_0.mp4  # Source video (not deployed, .gitignored)
├── .gitignore
└── HANDOVER.md
```

---

## Brand & Design Decisions

| Decision | Choice | Reason |
|---|---|---|
| Primary accent | `#1A56DB` (royal blue) | Matches current Abu Ali Group website |
| Secondary accent | `#3B82F6` (lighter blue) | Hover/highlight states |
| Content background | White `#ffffff` | Client requested light theme |
| Footer | Dark navy `#0f172a` | Standard contrast footer on white sites |
| Headings | Playfair Display (serif) | Luxury / premium feel |
| Body | Inter (sans-serif) | Clean, modern readability |
| Hero background | Near-black gradient | Makes video/animation pop |
| Nav | Logo only (no text) | Client preferred logo-only |

---

## Content Sections (top to bottom)

1. **Hero** — Scroll-driven 360° villa animation + headline "Leaders in Construction"
2. **Construction phase** — Heavy machinery image crossfade with "Built from the Ground Up"
3. **About** — Company story, Mr. Arshad Mahmood, est. 2003
4. **Stats** — 2003 / 50+ projects / 35+ clients
5. **Services** — 6 cards: Villas, Commercial, Industrial, Aluminium & Glass, HVAC, Wood & Carpentry
6. **Projects Gallery** — Masonry grid (wide/tall cards) with Pexels images + AI villa render
7. **CTA** — "Your Vision. Our Precision." + Get In Touch button
8. **Footer** — Logo, services list, contact info, social links

---

## Contact Info (from client's existing website)

- **Address:** Al Quoz 3, Dubai, UAE
- **PO Box:** 38230
- **Tel:** +971 04 338 0044
- **Mob:** +971 50 451 4266
- **Email:** abualico@hotmail.com
- **GPS:** 25°9'39"N 55°14'20"E
- **Social:** Facebook, Twitter, Instagram (links are `#` placeholders — need real URLs)

---

## Known Issues / Pending Work

- [ ] **Social media links** — Facebook/Twitter/Instagram hrefs are `#` placeholders. Need real URLs from client
- [ ] **Contact form** — CTA button links to `mailto:info@abualigroupuae.com` — confirm correct email with client (existing site uses `abualico@hotmail.com`)
- [ ] **Projects gallery images** — Currently using Pexels stock photos. Client should supply real project photos to replace them
- [ ] **Projects section** — No actual project portfolio yet; client has real project renders on their old site
- [ ] **Mobile nav** — Links are hidden on mobile (`display: none`). Consider adding a hamburger menu
- [ ] **Heavy machinery image** — Sourced from Pexels (photo ID 534220). Could be swapped for a real site photo from client
- [ ] **Video watermark** — The source video has a "Kling AI 3.0 Omni" watermark. It's hidden via gradient overlay + clip-path but a clean video would be better
- [ ] **Exploded villa image** — Generated but not currently used. Could be reintroduced as a section
- [ ] **Real domain** — Currently on GitHub Pages subdomain. Client may want a custom domain (e.g. abualigroupuae.com)
- [ ] **Analytics** — No tracking set up yet (Google Analytics / Plausible)

---

## How to Continue Development

### On a new machine:

```bash
git clone https://github.com/jalookout7-eng/abu-ali-group.git
cd abu-ali-group
# Open index.html in browser to preview
# Edit index.html directly — no build step needed
```

### To re-extract frames (if video changes):

```bash
# Install ffmpeg first, then:
ffmpeg -i kling_20260327_VIDEO_Smooth_360_150_0.mp4 -vf "fps=10,scale=1280:-1" -q:v 3 frames/frame_%03d.jpg
```

### To deploy changes:

```bash
git add .
git commit -m "your message"
git push
# GitHub Pages auto-deploys in ~30 seconds
```

### Key variables in `index.html` (bottom script block):

| Variable | Default | Effect |
|---|---|---|
| `TOTAL_FRAMES` | `40` | Number of frames in sequence |
| `LERP_SPEED` | `0.14` | Smoothness of scroll (higher = snappier) |
| Scroll container height | `220vh` | How far user scrolls during animation |
| `fadeStart` / `fadeEnd` | `0.50` / `0.72` | When crossfade to construction image starts/ends |

---

## Git History Summary

| Commit | Change |
|---|---|
| `63ed48c` | Initial build — frame animation, hero, all sections |
| `ba91e6e` | Reduce subtitle blur/opacity for better visibility |
| `1548cb9` | Fix phase text on mobile — stacked vertical layout |
| `758c6d0` | Switch content sections to white background |
