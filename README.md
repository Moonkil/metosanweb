# METOSAN Website

Static multi-language landing site for METOSAN, a character metronome for iPhone, iPad and Mac.

## Images

- `assets/screenshots/` — original App Store screenshots (large PNGs, source only)
- `assets/images/screens/` — web-optimized JPEGs used by the site, per language (`ko`, `en`, `ja`, `zh`):
  - `iphone-{lang}-01-main … 05-store.jpg` (640px wide, from `iPhone-6.3`)
  - `ipad-{lang}-01-main.jpg` (900px wide, from `iPad-13`)
  - `mac-{lang}-01-main.jpg`, `mac-{lang}-02-shortcuts.jpg` (cropped from `Mac-2880x1800`)

- `assets/images/motion/` — character motion frames (language-independent):
  - `clap-apart.jpg` + `beat-1…4.jpg` — overlays on `iphone-{lang}-02-playing.jpg` that replay the playing screen at 120 BPM (captured from the iOS simulator via a temporary UI test in the app repo)
  - `{clap,metronome,woodblock,hihat}-{1,2}.webp` — the app's own character art frames for the "Motions" section
  - `icon-*.png` — sound icons cropped from the app screen

- `assets/images/xmas/` — Christmas characters (Santa, Reindeer, Elf, Snowman) for the "Christmas" section: `{char}-{sound}-0{1,2}.webp`, 600px tall, made from the app repo's `METOSAN/Artworks/` originals using the same pairing as `Artworks/asset-map.tsv`. `app-icon-christmas.png` is the seasonal header icon and favicon, and `metosan-hero-christmas.webp` (snowman costume, 1600×1067, background cut out; the 2496px source PNG is kept outside the repo) is the seasonal hero. After the season, point `src/index.html` back to `app-icon-metosan.png` and `metosan-hero.png` (with its `width="1043" height="680"` and the original `altHero` text in `src/strings.json`), then rebuild.

The page swaps screenshots by language through the `data-shot` attribute (`{l}` is replaced with the language code). To refresh a screenshot, regenerate the JPEG with the same filename, e.g.:

```sh
sips -s format jpeg -s formatOptions 80 --resampleWidth 640 assets/screenshots/iPhone-6.3/ko-01-main.png --out assets/images/screens/iphone-ko-01-main.jpg
```

## Editing the landing page

The landing page is built, one static page per language, so search engines and AI assistants that don't run JavaScript can read every language:

- `src/index.html` — the page template (layout, styles, scripts). Elements with `data-i="key"` get their text from the strings file; `data-i-alt` and `data-i-label` fill `alt` and `aria-label`.
- `src/strings.json` — every visible string, as `{"key": {"ko", "en", "ja", "zh"}}`, plus `metaDesc`/`ogDesc` for search results and link previews and the FAQ (`faq1q`/`faq1a` …). The FAQ also goes into FAQPage JSON-LD, so keep its answers factual.
- `scripts/build.py` — writes `index.html`, `en/`, `ja/`, `zh/` and `sitemap.xml` (title, description, canonical, hreflang, Open Graph, JSON-LD included). Python 3 standard library only.

- `src/blog.html` — the blog page template. The build adds the landing page's styles, header, footer and header script, so they always match.
- `src/blog/<slug>/` — one folder per post: `meta.json` (date, cover image, title and description in four languages) and `ko.html`, `en.html`, `ja.html`, `zh.html` with the post body. `{l}` in an image path becomes the language code. The build writes `/blog/<slug>/`, `/en/blog/<slug>/` …, adds the post to each blog index, the sitemap and BlogPosting JSON-LD. Posts that mention METOSAN keep the note that the METOSAN team runs the blog (`blogNote`), which Korean advertising rules require.

After changing anything in `src/`, run `python3 scripts/build.py` and commit the generated files too. The deploy workflow runs the build again, so the site always matches `src/`. Never edit the generated pages directly.

Preview locally from the repo root (asset paths are absolute): `python3 -m http.server`, then open http://localhost:8000/ or /en/, /ja/, /zh/.

`robots.txt` allows all crawlers, including AI ones, and `llms.txt` is a short English summary for AI assistants — update its facts when features change.

## Pages
- `/blog/`, `/en/blog/`, `/ja/blog/`, `/zh/blog/` — blog index and posts
- `/` (Korean), `/en/`, `/ja/`, `/zh/` — main landing page; the picker moves between languages of the same page, and Korean pages send first-time visitors (and old `?lang=` links) to their browser's language
- `/support/` — contact support: **contact@danbee.ai**
- `/privacy/` — temporary privacy page; replace with finalized policy before App Store review

## Deployment
Deploy as a static site. There is no build step. Use project root `.` if the hosting provider requests an output directory.

The iPhone, iPad and Mac versions are available on the App Store. Both iOS badges in `src/index.html` link to the [iPhone and iPad listing](https://apps.apple.com/kr/app/metosan-메토상/id6830031648) (the build swaps in the storefront-neutral link on `/en/`, `/ja/`, `/zh/`), and both Mac badges link to the [Mac listing](https://apps.apple.com/app/id6830031648). Release copy is localized in all four languages.

© 2026 danbee Inc.

## IndexNow

`dccd52a0e4bbeb1cce234249d7951643.txt` is the IndexNow key that proves this site owns its submissions. After a deploy that adds or changes pages, tell Bing and other IndexNow engines:

```sh
curl -s -X POST https://api.indexnow.org/indexnow -H 'Content-Type: application/json' \
  -d '{"host":"metosan.danbee.ai","key":"dccd52a0e4bbeb1cce234249d7951643","keyLocation":"https://metosan.danbee.ai/dccd52a0e4bbeb1cce234249d7951643.txt","urlList":["https://metosan.danbee.ai/","https://metosan.danbee.ai/en/","https://metosan.danbee.ai/ja/","https://metosan.danbee.ai/zh/"]}'
```
