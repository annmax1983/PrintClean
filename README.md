# PrintClean

Turn the page you are on into a clean printable sheet: the article stays, the navigation, sidebars, ads, cookie banners and comments go. Then print it or save it as a PDF. Everything runs on the device — no account, no analytics, no server.

## What it does

- One button: extract the article from the page in front of you and open it as a preview typeset on a paper-like sheet — the same sheet the printer will produce. The original page is never modified. Short pages can still be previewed with the explicit “Preview this page anyway” action.
- Recent prints: the last 30 pages you previewed, one tap to open again. Titles and addresses only, stored on this device, clearable in one click.
- Adjustable font size, line height and measure; A4 or Letter; three margin presets; the article header on or off; black-and-white and images-off switches. The same typography is used on screen and in print.
- Print, or use the browser's Save as PDF. Tables, code blocks, quotes and figures are kept off page breaks.
- Batch mode takes a list of addresses and gives each one its own sheet — one article per page, never interleaved. It reads static HTML only; pages that require JavaScript may be skipped. It sits one link below the main button, not beside it.
- Settings are four decisions on one screen — text size, line width, paper, images. Rules, licence and rule bundles live on a separate options page, opened from the bottom of the settings panel.
- Shadow DOM is followed, `<picture>`/`srcset` resolved, lazy images found, 1×1 tracking pixels dropped, every URL made absolute. Images can be turned back on in the reader even when the batch started with images off.

**Pro** adds:

- Batch up to 50 pages at a time (free tier: 3).
- Custom CSS selectors — hide anything, or pin what the extractor dropped — remembered per site, with an "everywhere" list on top.
- Rules bundle export and import as a JSON file; importing merges instead of replacing.

## Free vs Pro

| | Free | Pro |
|---|---|---|
| Clean and print the current page | ✅ | ✅ |
| Type, paper, margins, article header, mono, images | ✅ | ✅ |
| Batch pages per run | 3 | 50 |
| Recent prints on the front page | ✅ (30) | ✅ (30) |
| Custom selectors per site | — | ✅ |
| Global selector list | — | ✅ (24 per list, 60 sites) |
| Rules bundle export / import | — | ✅ |
| Licence check | — | optional |

One licence key activates on two browsers; removing it frees that slot again. The check runs at most every two hours, the cached licence works offline, and a failed check never locks a feature.

## Build

```bash
npm install        # only devDependency: terser
npm run locales    # regenerate the six _locales files from tools/make-locales.js
npm run icons      # bake icons/ + assets/icon-master.png
npm test           # node --test: common logic, extraction, rules bundle, i18n, wiring, manifest
npm run e2e        # real Chrome + fixtures: 72 assertions on extraction and the reader
npm run build      # minify and write publish/printclean-v<version>.zip
npm run verify     # unpack the zip and load the packed popup and reader
node tools/shoot.js  # five 1280×800 store shots + promo.png, from the real popup
```

`npm run icons:preview` writes `assets/icon-preview.png` (three glyph candidates at 220/64/48/32/16) without touching `icons/`.

> This repository is for project presentation; the complete source is not published. Install PrintClean from the official browser stores.

## Store screenshots

`node tools/shoot.js` writes `screenshots/01-…05…png` at 1280×800 (the size the stores require) plus `promo.png` at 1400×560. Each shot is the real popup, with `chrome.*` answered by `tools/harness/mock-popup.js`, rendered inside `tools/harness/stage.html`. The extension itself is not loaded — Chrome 137+ refuses `--load-extension` from the command line. The 440×280 tile is derived from `promo.png` separately.

## Pages

`index.html` and `privacy-policy.html` are the landing and privacy pages shipped with the store listing. Both carry their own six-language `MODEL` and a fixed renderer; edit the MODEL, not the markup. `promo.html` is the 1400×560 promotional tile.

## Design notes

- **No mandatory `<all_urls>`.** Single-page printing uses `activeTab` only. Batch mode asks for access to the hosts in the pasted list with `chrome.permissions.request` inside the click handler, so the prompt is tied to a user gesture; the grant lives in `optional_host_permissions`.
- **No CDP, no offscreen document, no `downloads`.** The batch runs in the reader tab: `fetch` the listed static HTML, `DOMParser`, extract, one sheet per article, then the browser's own print dialog. This keeps the build MV3-safe and makes a Firefox twin possible.
- **The article never touches disk.** It is written to `chrome.storage.session` (memory, cleared when the browser closes) and the reader deletes it as soon as it renders. The only thing kept in `chrome.storage.local` is the recent-print list: 30 titles and addresses, no text, clearable from the popup.
- **Keep beats hide for safe content.** A `keep` selector protects structural content such as `aside`, `nav` and form labels from the junk classifier and cleanup passes. Scripts, embeds and other active content are always removed.

## Layout

```
common.js          pure logic: settings, selectors, site rules, URL list, page rule, rules bundle
background.js      messages, scripting.executeScript, payload storage, reader tab
content/extract.js the extractor: scoring, whitelist clone, cleanup, shadow DOM, word count
license.js         Creem licence activation (shared family module)
popup/             the real UI (popup.html / popup.css / popup.js)
options/           the occasional surface: selectors, licence, import/export
reader/            the clean sheet (reader.html / reader.css / reader.js)
_locales/          en, zh_CN, ja, de, es, fr — generated by tools/make-locales.js
icons/             generated by tools/make-icons.js
index.html         landing page, six languages (MODEL + renderer)
privacy-policy.html privacy page, six languages
promo.html         1400×560 store tile
languages/         README_de / es / fr / ja / zh
store-listing/     per-language listing text, CRLF, no browser names
tools/harness/     chrome.* mocks, fixtures and the 1280×800 stage
test/              node --test suites
```

## Repo split

This repository builds the Chrome/Edge package (`background.service_worker`). A Firefox twin, if built, differs only in `manifest.json` (event page instead of a worker), the `chrome.*` → `browser.*` namespace and the packaging script. HTML and README stay in this repo only.

## Status

`npm run build` writes the current package to `publish/`: recent-print history in the popup, a dedicated options page for rules and license, and extractor fixes for faded and collapsed content. The published store listing is live on Microsoft Edge Add-ons ([Install for Edge](https://microsoftedge.microsoft.com/addons/detail/ldohlkpniclllenepagjbdkdeikdgced)) — the Chrome Web Store and Firefox Add-ons spots on the product page are still literal "Coming Soon".

Pricing (one-time, two activations) lives outside this repo: the single source of truth is `annmax-site/js/plans.js` plus the product in the Creem dashboard, and `creems/src/db/migrations/0012_plans_printclean.sql` mirrors it on the checkout side (`creem_plan_id` stays NULL until the product exists). The product page, the extensions index card, the homepage grid and the plan row are all in place.
