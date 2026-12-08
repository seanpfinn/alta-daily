# Alta — redesign proposal (altadaily.com)

A homepage redesign proposal for **Alta** (Flagship AI, Inc. dba Alta Daily), the AI stylist and digital-closet app. Built by Finrez.

Live preview: https://alta-daily.vercel.app/
Proposed identity concepts: https://alta-daily.vercel.app/brand/

![Social preview](og/og-preview.gif)

## Concept — "The Daily Edition"
Alta Daily, read literally: a fashion paper that comes out every morning. The ALTA wordmark becomes a magazine masthead, the cover model is an Alta avatar wearing a look pulled from one closet, the cover lines are the features, and the page runs in chapters like an issue. It answers the line in the brand read that matters most: the fashion-press darling should look like fashion press, not like a generic AI app page.

### Brand read and positioning
- **Who:** people with full closets and "nothing to wear" — before date nights, interviews, trips and plain Tuesdays. Alta's own words: "Dress with confidence", "built around the clothes you already own", "Your best outfits are ahead of you".
- **Peers (Whering, Indyx, Acloset, Cladwell) and the Mobbin category default:** centered headline, phone mockup, store badges, feature cards. Alta's current site is exactly that default.
- **Positioning line:** look like the fashion press that writes about you. Lead with an outfit from a real closet and the TIME / Vogue proof; the app UI comes second.
- Right for Alta: masthead, garment flat-lays, credit lines, warm paper, one sharp accent, numbers as editorial facts. Wrong: neon gradients, laurel clip-art, AI sparkle icons, a phone in the middle of the hero.

## Brand refinement
Scores (1–3): logo 3, distinctiveness 1, color 2, type 2, imagery 2, consistency 2, fit 1. **Tier: Refine.**
The custom ALTA wordmark is kept exactly as drawn (traced from the site's own SVG). Two proposed concepts are on the [brand board](brand/):
- **A · The Daily Edition (used here):** paper #F4EFE6, ink #121212, tag red #A3221B (sampled from the red flats in Alta's demo closet); Inter (display + body) + DM Mono labels. No serif: Alta's own type is a grotesk.
- **B · After Hours:** stays on black, adds champagne #D9C29A from the gold jewelry; Inter only.

This is a **proposed refresh, not Alta's current brand.** Neither concept adds a new mark; if a new symbol is added later, run a trademark search before adopting it. Inter stands in for Alta's licensed NB International Pro, which can drop straight in if they keep the license.

## Composition
Hero archetype: **magazine cover**, revised: the masthead was removed at Sean's direction and the headline now leads (originally masthead across the top, avatar overlapping the bottom of the letters, headline + CTAs left, four cover lines right that jump to the chapters). Page structure: **chapters with full-screen breaks** (01 The closet, 02 The week, 03 Try it on), then Concierge, a table-of-contents feature index, press, FAQ and a goal chooser. Chosen over an index-as-hero and a garment-rail panorama because the cover is the one format Alta's audience reads every day and it lets the clothes, not a phone frame, lead. Phones get their own cover: masthead, headline beside the figure, swipeable cover lines.

## Audit summary (by business impact)
1. **The best proof is invisible.** 100M+ outfits, 20M+ closet items, Vogue Business 100 Innovators, CFDA, GMA are baked into one image; its alt text doesn't match (it mentions TIME, which the image doesn't show, and none of the numbers). → Set them as live text.
2. **"Download App" is a `<button>`, not a link.** There's no App Store link in the page for crawlers or Cmd-click; the listing (id6481705400) is reachable only through script and the Smart App Banner meta tag. → Real `<a href>` to the App Store.
3. **Major pages are orphaned.** The 44-item press archive (/blog/press), Closet Concierge with Marie Kondo / KonMari (/faq), /jobs and /ios are in the sitemap but linked from nowhere on the homepage. → Nav + footer links; Concierge gets its own chapter.
4. **No canonical tag and no structured data** on any page. → Canonical + JSON-LD (Organization, MobileApplication, Service, FAQPage, VideoObject).
5. **Only three headings on the homepage.** "How it works", "Explore Alta" and every feature title are styled divs, so the page outline is H1 → "Your best outfits…" → "What's your style goal?". → Real H2/H3 structure.
6. **Pinch-zoom disabled** (`maximum-scale=1`) — fails WCAG 1.4.4 on Android. → Removed.
7. **Broken preload** for `https://dce5qd200mu0y.cloudfront.net/landing/.mp4` (empty filename) on every page load. → Removed.
8. **og:video is a `.mov` labeled `video/mp4`**, a 600×400 CleanShot recording; inner pages use a different og:image than the homepage. → One 1200×630 mp4 + matching JPEG.
9. **All five "style goal" chips go to /login**, so the question has no answer. → The chips answer in place and lead to the download.
10. **FAQ page:** toggles are not keyboard-accessible elements, the page has no site header or footer, and the answers have typos ("been been", "qualty", "pieeces"). → Native `<details>`; copy cleaned.
11. **Feature icons are 250×250 pixelated webm loops** with no labels; all seven videos autoplay with no pause and no reduced-motion handling. → Videos play only in view, never under reduced motion.
12. **Inconsistencies:** Terms footer says © 2025, Privacy © 2026; Terms "Disclaimer of Warrantiest" heading typo; description meta repeats the tagline on every page with "| T&C" appended.

## What's in the redesign
- Magazine-cover hero with a live New York date in the folio and the real ALTA vector wordmark as masthead.
- **The week (set piece):** seven day tabs from today; choosing one drops that look's pieces onto a flat-lay board (spring "drop" motion), fills a readout (pieces, wear count, "0 new purchases"), and lights the matching dots on **the rail** — all 17 pieces with a dot per day worn. The first three looks (Office Comfort, Refined Workspace, Downtown Design) are Alta's own; the other four are sample combinations of the same pieces and labeled as such.
- **Fitting room diptych:** flat-lay → avatar page-turn reveal, with Alta's DressingRoom recording.
- **Closet Concierge chapter** (KonMari, six cities, 3 hours, ~150 pieces) and the concierge FAQ with FAQPage markup.
- Press chapter: 100M+ count-up, six honors, outlet line, partner line (Rent the Runway +35% engagement, Gap, e.l.f., Public School, Poshmark), link to the archive.
- Style-goal chips that answer in place; App Store + web sign-in CTAs.
- Mobile tab bar (Closet · Week · Try on · Get app) with scroll-spy.

## Images and media
- **Flora was unavailable** (workspace at its 3-project limit), so no generated imagery is used. Every garment and the cover avatar are **cut out of Alta's own landing-page videos** (`LandingPageHero.mp4`), and posters come from Alta's recordings. Cutouts are taken from native-resolution frames of the video, then enlarged 2× with an EDSR super-resolution model before background removal. Replace them with Alta's full-resolution product images and avatar renders before launch.
- Alta's three screen recordings (Prettify, DressingRoom, LandingPageHero) are hotlinked from their CloudFront and load only when scrolled into view. Move them to the new host at launch.
- No stock photography. Image rights belong to Alta.

## Pattern references (Mobbin, structure only)
Whering outfit planner (week strip over one flat-lay), Alta's own Today screen (occasion + flat-lay), Craft download band (App Store + continue on web), Cloudflare press grid (honor as text, not logos), Jeton closing number.

## Spacing, type and performance
Spacing tokens 8/12/16/24/32/48/64 and fluid section padding; one sans family (Inter 700 display with tight tracking, 400 body ≥16px on phones), DM Mono labels ≥12px. Each headline is set in a single face, weight and style. axe (WCAG 2.2 AA + best practice): 0 violations at 1440/390/360. No horizontal overflow; the readout reserves its tallest state so day switching never shifts layout. Cutouts are WebP (~30 KB avatar). One rAF scroll handler; reduced motion shows everything at rest.

## Before launch
- Swap video-frame cutouts for full-resolution product images and avatar renders.
- Confirm: "100 Innovators" (Vogue Business) wording, CFDA partner date, honors list, partner names and the RTR +35% figure.
- The week's sample looks 4–7 are illustrative combinations, not app outputs.
- Point the App Store links to the right regional listing if needed.

## Social preview and metadata
Live URL: https://alta-daily.vercel.app/ — `og:url` and the canonical point there until launch. **At launch, find-and-replace `https://alta-daily.vercel.app` with `https://www.altadaily.com`** and re-scrape in the Facebook Sharing Debugger.
OG video: `og/og-video.mp4` (1200×630, 60 fps, 8 s), image `og/og-image.jpg`, source `og/og-video.html`.

## Files
`index.html` · `brand/index.html` · `img/` · `og/` · `logo.svg` · `favicon.svg` · icons + `site.webmanifest`

## Revision — 2026-12-07
Removed the serif (Spectral) and every single-word italic accent from the page, brand board and OG video at Sean's direction. Display type is now Inter 700 with tight tracking, matching Alta's grotesk; chapter numerals changed from roman to 01/02/03. axe still 0 violations at 1440/390/360; OG video re-cut.

## Revision — 2026-12-07 (hero)
- Header always shows the ALTA logo (it was hidden until scroll).
- The folio banner is now a ticker (date, TIME Best Inventions 2025, 100M+ outfits, 20M+ closet items, press, CFDA, Free on iPhone, Made in NYC) with a pause button; it pauses on hover/focus and stays still under reduced motion.
- Headline resized so "confidence." no longer clips at 1440/390/360.
- The static cover figure is now a looping generative sequence: the 17-piece closet → the prompt "Look professional at work" types in and six pieces are picked → they settle into a flat-lay → a scan line dresses the avatar in them. ~10 s loop with a pause button; reduced motion shows the finished look. Phones get a 4:5 stage with the flat-lay and avatar side by side.

## Revision — 2026-12-07 (masthead)
- Removed the oversized ALTA masthead from the hero; the header logo carries the brand. The headline "Dress with confidence." is now the hero's lead at ~101px desktop / ~66px phone, in a 1.3 / 300px / 0.8 grid with the generative stage centered. OG video re-cut to match.

## Revision — 2026-12-07 (mobile nav)
- Frosted-glass header that extends under the status bar; icon menu button (morphs to an X) opens a full-screen frosted menu with large links and Sign in / Get the app; the tab bar hides while it's open.
- Tab bar now holds only the quick links and the CTA (logo removed).

## Revision — 2026-12-07 (images + fitting room)
- Garment and avatar cutouts rebuilt from native 950×1920 video frames (previously screen captures at ~0.7×), super-resolved 2× (EDSR) and re-masked; WebP, 9–41 KB each.
- Phone recording now sits centered over the seam of the The pieces / On you diptych; flat-lay rearranged to clear it.
- Captions softened to muted gray (phone labels on light glass; hero caption fully muted).

## Revision — 2026-12-08 (tighter, closer to Alta's brand)
- **Palette switched to concept B "After Hours":** ink #0E0E0E ground, paper text, champagne #D9C29A accents, closer to Alta's own black-and-white site. Product imagery (hero stage, week board, rail, fitting room) sits on light "studio" cards so dark garments stay legible.
- **About half the length:** 12,486px → 6,774px on desktop, 13,392px → 8,041px on phones. The Concierge chapter, feature index and FAQ are gone (Concierge is now step 04 in the closet section and links to their FAQ page; daily outfits, trips and wishlist are folded into the week intro); the three full-screen chapter breaks became numbered section headings; the press block is condensed.
- **Real app recording in the hero:** Alta's own "How can I style you?" recording sits beside the generative animation on desktop, and beside the intro on phones.
- JSON-LD: Concierge Service and FAQPage removed with those sections. OG video re-cut in the new palette.
