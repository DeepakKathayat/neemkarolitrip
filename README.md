# Neem Karoli Trip: how the website is organised

An independent Kainchi Dham trip guide (not the official trust). Static site on GitHub Pages: neemkarolitrip.com

| File | What it holds | Edit it when |
|---|---|---|
| `index.html` | The page text and layout (English + Hindi), the alert bar, the crowd-meter dates | Wording, rules, new sections |
| `style.css` | **All** the design (colours, spacing, phone/tablet/desktop layouts, light/dark) | Look and feel |
| `app.js` | **All** the features (trip planner, Ask the guide, crowd meter, filters, menu, analytics consent) | Behaviour. The "Ask the guide" answers start at `var KB = [` |
| `privacy.html`, `404.html` | Privacy policy, "page not found" | Rarely |
| `fonts/` | Self-hosted fonts (no Google Fonts requests) | Almost never |
| `tools/make-critical.py` | Rebuilds the small first-screen design inside `index.html` | After changing `style.css` (see below) |

## Two things to know

1. **Version number on the links.** `index.html` loads the files as `/style.css?v=20261018` and `/app.js?v=20261018`.
   After changing `style.css` or `app.js`, change that date (YYYYMMDD) in `index.html` so visitors get the new file at once.
2. **First-screen design.** A small copy of the rules the first screen needs sits inside `index.html` (`<style id="critical">`), so the page appears instantly while `style.css` loads. `style.css` is the one real source.
   After changing `style.css`, regenerate that block (it only needs Python + Playwright and a local server of the site):
   `python3 tools/make-critical.py http://localhost:8767/index.html index.html`
   If you forget, nothing breaks: `style.css` always wins once it loads; the first split second may just look slightly different.

## Numbers
Digits and the rupee sign use Mukta Bold everywhere (the heading font only supplies letters). Avoid `ch` units on heading text: the `ch` width follows the digit zero.


## Guide pages

`delhi-to-kainchi-dham.html`, `kainchi-dham-parking-shuttle.html`, `kainchi-dham-timings.html` and `nainital-kathgodam-to-kainchi-dham.html` are **generated**. Do not edit the HTML by hand.

- Edit the text in `tools/guide_content.py` (English and Hindi side by side), then run `python3 tools/build-guides.py` from the repo root.
- The shared design is `guide.css`. Bump the `?v=` date in `tools/build-guides.py` (`VER`) when you change it.
- The builder copies the font block, the "independent guide" notice and the consent banner from `privacy.html` and `index.html`, so those stay in step.
- Each page has Article, BreadcrumbList and FAQPage data built in. New pages also need an entry in `sitemap.xml` and links from the menu and footer in `index.html`.
- The parking page shows a dated **example** traffic plan. Replace it when a newer plan is confirmed.


## Light effects (fx.js)

A small WebGL layer: night-sky glow behind the hero headline, light along the hero river, a soft pointer light on cards, and a gentle shine on the main button and logo.

- **On for everyone by default** (`FX_DEFAULT = true` in the last part of `app.js`). It skips reduced-motion, Data Saver, 2G and low-end phones, and removes itself if the frame rate drops. Test off on one phone with `neemkarolitrip.com/?fx=off`; set `FX_DEFAULT = false` to disable for all.
- `fx.js` is only downloaded when the phone passes the checks in `app.js`: no reduced motion, no Data Saver, not 2G, not a very low-end phone. It then loads after the page is ready.
- It draws at low resolution, 30 frames a second, only while the hero is on screen and not scrolling. If the phone cannot keep up, it lowers the resolution once, then removes itself and the page looks as before.
- The page looks the same with it off: the CSS sky stays underneath, and all the extra CSS applies only when `html.fx-gl` is set.
- `?fx=force` skips the speed checks (for testing on a computer).

## Glass cards, haptics, bell sound, WhatsApp enquiry

- **Glass cards:** CSS only (end of `style.css`). Frosted menu sheet, Ask card and consent banner; soft clay-style shadows on cards. Skipped automatically if the phone asks for reduced transparency.
- **Tap haptics:** a 10 ms vibration on main buttons (Android Chrome only; skipped for reduced motion).
- **Temple-bell sound:** off by default. Visitors turn it on in the ☰ All menu. The bell is made in the browser, no audio file.
- **WhatsApp enquiry form:** while `WA_NUMBER` (part 11 of `app.js`) is empty, the form opens the visitor's email app to `ENQ_EMAIL` (the brand Gmail). Set `WA_NUMBER` (country code, no + or spaces) later, ideally a separate WhatsApp Business number, and it switches to WhatsApp. Details go only into the WhatsApp message; nothing is stored.

## Elderly guide, emergency help and weather

- **Elderly and family guide:** `tools/guide_content.py` (slug `kainchi-dham-for-elderly-and-families`), per-page "Last checked" date via the `updated` key. It says plainly what could not be confirmed (stairs, wheelchair, walk distance). Add facts only with a source.
- **Weather and emergency help:** `#help` section in `index.html`. Weather loads from Open-Meteo only when the visitor taps the button (part 12 of `app.js`). Emergency numbers: 112, 108, 100 plus CHC Bhowali. Re-check hospital names yearly.
- **Privacy page** updated for the enquiry form, sound/effects choices and the weather request.

## News & updates

- `news.html` and the homepage "Latest news" strip are generated from `tools/news_content.py`.
- To publish a post: copy a block, paste it at the top of `POSTS`, edit the text and source links, then run `python3 tools/build-guides.py && python3 tools/build-news.py`.
- Only write what the linked source says. Each post gets its own anchor link (`news.html#post-id`) and NewsArticle structured data.

## Hindi pages (/hi/)

- `python3 tools/build-guides.py` writes every guide twice: English at `/<slug>.html` and Hindi at `/hi/<slug>.html`, each in one language only, with `hreflang` links between them (x-default = English). The language switch on these pages is a pair of links.
- Hindi titles and descriptions are `title_hi` / `desc_hi` in `tools/guide_content.py`.
- The homepage stays one bilingual page; when a visitor switches it to Hindi, links to guides point at the `/hi/` versions (app.js `setLang`).
- `tools/news-shell.tmpl` is a bilingual page shell written by build-guides.py for `tools/build-news.py`. Run build-guides.py first.

## Homepage design A (December 2026)

The homepage uses design option A, "Bright devotional": cream pages, saffron and temple-red accents, maroon bands and a full-width banner with our own temple photo. All of it is the last block of `style.css` ("DESIGN A"); the older pine rules above it still supply the dark theme.

- **Light by default.** The small script at the top of `index.html` sets `data-theme="light"` unless a visitor picked dark with the moon button.
- **Banner photo:** `photos/kainchi-dham-temple-view-*.webp`, set in the `.hero-photo` block of `index.html` (and its `preload` link in the head). To change it, replace both file names. The WebGL light effects (`fx.js`) are off (`FX_DEFAULT = false`) because they were made for the old drawn night sky.
- **Quick facts card** under the banner: keep "Registration" in step with the Latest rules list.
- **"Last checked" dates** in the top strip and the trust band fill in from `data-checked` on the rules list, so only that attribute (and the visible "Last checked" line) needs changing each week.
- **LIVE line** in the banner rotates only rules that are not marked Past.
- **"Ask us" button** (floating on wide screens, a bottom bar with "Plan my trip" on phones) goes to the enquiry form, which opens email until `WA_NUMBER` is set in `app.js`, then WhatsApp.
- **Menu:** wide screens show six main links and a "More" button for the rest (links with `class="xtra"` hide there); phones scroll all links and keep the "All" button.
- **Banner video:** `video/kainchi-dham-temple-960.mp4` (phones) and `-1280.mp4` (wider screens), a 6-second silent loop cut from our own clip. `app.js` (part 11c) starts it only when the visitor hasn't turned on reduced motion or data saving, fades it in over the photo, shows a "Pause video" button and pauses it when the banner scrolls off screen. Visitors who don't get the video see the photo.
