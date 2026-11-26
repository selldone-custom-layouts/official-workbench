<p align="center">
  <img src="docs/screenshots/cover.jpg" alt="Workbench Pro Tools, a custom Layout for Selldone, on desktop and phone" width="100%">
</p>

<h1 align="center">Workbench Pro Tools</h1>

<p align="center">
  <b>Every tool with its full spec sheet.</b><br>
  A custom Selldone Layout built on the official <a href="https://github.com/selldone/storefront">selldone/storefront</a>.
</p>

<p align="center">
  <a href="https://workbench.selldone.shop"><img src="https://img.shields.io/badge/live%20shop-workbench.selldone.shop-BB4900?style=flat-square" alt="Live shop"></a>
  <a href="https://github.com/selldone-custom-layouts/official-workbench/wiki"><img src="https://img.shields.io/badge/docs-wiki-2D1A11?style=flat-square" alt="Wiki"></a>
  <a href="https://github.com/selldone-custom-layouts/official-workbench/wiki/Install-with-AI"><img src="https://img.shields.io/badge/set%20up-with%20AI-FFECE4?style=flat-square" alt="Set up with AI"></a>
  <img src="https://img.shields.io/badge/Selldone-Layout-2B2F7A?style=flat-square" alt="Selldone Layout">
  <img src="https://img.shields.io/badge/Vue-3-1fc8a9?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue 3">
  <img src="https://img.shields.io/badge/languages-en%20·%20ar-26333A?style=flat-square" alt="Languages">
</p>

<p align="center">
  <a href="https://workbench.selldone.shop"><b>Open the live shop</b></a> ·
  <a href="https://github.com/selldone-custom-layouts/official-workbench/wiki/Install-with-AI">Set it up with AI</a> ·
  <a href="https://github.com/selldone-custom-layouts/official-workbench/wiki/Manual-Setup">Manual setup</a> ·
  <a href="https://github.com/selldone-custom-layouts/official-workbench/wiki/Shop-Requirements">What your shop needs</a> ·
  <a href="https://github.com/selldone-custom-layouts">All Selldone custom layouts</a>
</p>

---

## What it is

**Workbench Pro Tools** — A spec-first pro tool counter, dark by default: a Departments mega menu of spec values, a scoped search, a strip of live spec values, battery platforms, price-drop bento, kit or bare tool, spec cards, a department spec table with a filter bar, a product page that leads with the full spec sheet and a table against similar tools, compare and the whole checkout.

- **one colour family**: the palette's hue gives every ground (the dark page or the white one, the soft tint bands, the plates, the lines, the words, the dark service strip and footer) and the one action colour (Hi-vis orange by default: `#c4500f` in dark mode, `#bb4900` in light), so a palette or a custom colour re-tints the whole page;
- Saira Condensed for headings, the wordmark and prices, over IBM Plex Sans for reading and buttons, with IBM Plex Mono for the specifications, kickers and section numbers;
- **one shape language**: circles for round things, 6 px panels and photos, 4 px inner parts; square only where a band meets the window's edge; focus rings inside the box, one per control;
- the shop's products on a white plate (a light neutral in dark mode); five photo slots (the hero, wide and square, the battery and delivery promos, About), each with a fallback that never shows an empty box (the hero on the family's darkest band, a promo left out, About with the shop's own products as cut-outs);
- flat buttons, hover changes the colour only, no line under any word or icon;
- dark by default, with the other mode in the same family; a **Theme** row in the footer on the showcase shop: Hi-vis orange, Steel blue, Moss, Brick, a **Custom colour** and Light / Dark;
- it says **cart**; every word it writes is in English and Arabic (right to left).

It runs on **[workbench.selldone.shop](https://workbench.selldone.shop)**, one domain of the Selldone shop Toolino (Selldone lets each domain of a shop carry its own Layout; the shop's default and its other domains keep theirs).

Everything is read live from the shop: its title (drawn as the wordmark), departments with their images, products with their brands, SKUs and specs (the filters, the key specs, kit or bare tool, the battery platforms and the batteries that fit all come from the products' own spec), prices and savings, delivery ways with their days, fees and time windows, the pickup point and its hours, the way to pay, the articles. Nothing about Toolino is written in the code, so another shop that imports the Layout gets its own data. Selldone's own cart, checkout, payments and orders keep working underneath.

## The home

| # | Section | Variant | What it shows |
| --- | --- | --- | --- |
| 1 | `wb-hero` | `photo` | Workbench: the full photo with the eyebrow, the line, Shop all tools and Compare (no finder: the header's search and the filters do the finding). |
| 2 | `wb-rail` | `icons` | Workbench: every department with its own image on a round plate. |
| 3 | `wb-platforms` | `cards` | Workbench: the battery platforms the products' own spec names, each with a battery, two tools on it, Batteries and Tools on it. |
| 4 | `wb-drops` | `bento` | Workbench: price drops: the biggest saving set large beside eight spec cards; only with live offers. |
| 5 | `wb-kitbare` | `split` | Workbench: kit or bare tool: two panels of three tools each; only when the spec has both. |
| 6 | `wb-sidebyside` | `table` | Workbench: the three best sellers of the biggest department side by side, one row per filter key, and Open the full comparison. |
| 7 | `wb-specrows` | `two` | Workbench: two departments ranked by their key spec, six tools each with the value set large. |
| 8 | `wb-duo` | `photos` | Workbench: two photo promos: batteries that fit (only with a platform) and how delivery works. |
| 9 | `wb-brands` | `grid` | Workbench: the products' brands as tiles with the departments each covers. |
| 10 | `wb-notes` | `rows` | Workbench: field notes: the four newest posts as dated rows. |

A section the shop has no data for hides itself; tint bands alternate with white.

## Screenshots

| Desktop | Phone |
| --- | --- |
| ![Home on desktop](docs/screenshots/desktop-home.jpg) | ![Home on a phone](docs/screenshots/phone-home.jpg) |
| ![A department on desktop](docs/screenshots/desktop-category.jpg) | ![A department on a phone](docs/screenshots/phone-category.jpg) |
| ![A product on desktop](docs/screenshots/desktop-product.jpg) | ![A product on a phone](docs/screenshots/phone-product.jpg) |
| ![The cart on desktop](docs/screenshots/desktop-cart.jpg) | ![The cart on a phone](docs/screenshots/phone-cart.jpg) |

Take them from the live shop once it is pinned: `node --use-system-ca scripts/doc-shots.cjs` (through `new-shop-kits/pw-lock.sh`).

## Tests

Every check runs one browser at a time against the shop, at 1440px, 1024px and 390px, dark and light, every palette and the custom colours #ffff00, #00ffff and #111111, and Arabic (right to left). Each is delivered at **TOTAL 0**.

<!-- TESTS:START -->
1.0.0 (25 Nov 2026) on workbench.selldone.shop: the full fast-check suite at TOTAL 0 (ring, card-edge, corner, circle, contrast, cart, currency, box, i18n, text-col, shape, underline, variant) at 1440, 1024, 820 and 390 and the wide widths, dark and light, every palette and the custom colours, and Arabic; guest walks by truck and to the pickup point, each to Selldone's payment window at 1440, 1024, 820 and 390, nothing ordered; every language with a currency on eight pages with no page error; the production-bundle check OK, 275 files, the server copy verified. Each version's checks are in [`LAYOUT.md`](LAYOUT.md). Before an upload: `scripts/release.sh` step 5b (the production bundle through the live shop's own HTML). After the pin: the full suite on the live domain (`scripts/run-checks.sh https://workbench.selldone.shop <logs>`, or the fast runner with `scripts/fast-checks.config.mjs`) and the guest checkout walk (`scripts/checkout-walk.mjs`).
<!-- TESTS:END -->

## Photos

| Slot | File | Size | In the build |
| --- | --- | --- | --- |
| hero | `skins/workbench/photos/hero.webp` | 2400 × 1029 | yes |
| hero-sq | `skins/workbench/photos/hero-sq.webp` | 900 × 900 | yes |
| promo-battery | `skins/workbench/photos/promo-battery.webp` | 1280 × 720 | yes |
| promo-delivery | `skins/workbench/photos/promo-delivery.webp` | 1280 × 720 | yes |
| about | `skins/workbench/photos/about.webp` | 1440 × 960 | yes |
| each collection | `skins/workbench/photos/col-<slug of its title>.webp` | 1040 × 780 | 0 file(s); departments show their own image from Selldone, and only the About page's panels read these (a collection without one shows its best sellers there) |

## Use it on your shop

| You want to… | Read |
| --- | --- |
| Let an AI agent (Claude Code, Codex…) set it up for your shop | [Install with AI](https://github.com/selldone-custom-layouts/official-workbench/wiki/Install-with-AI) |
| Do it yourself, step by step | [Manual Setup](https://github.com/selldone-custom-layouts/official-workbench/wiki/Manual-Setup) |
| Know what data your shop needs for the design to look right | [Shop Requirements](https://github.com/selldone-custom-layouts/official-workbench/wiki/Shop-Requirements) |
| Build, upload and verify a release | [Build and Upload](https://github.com/selldone-custom-layouts/official-workbench/wiki/Build-and-Upload) |
| Put the Layout live on your shop, or on one domain of it | [Go Live](https://github.com/selldone-custom-layouts/official-workbench/wiki/Go-Live) |
| Change the name, sections, pages, photos or languages | [Customize](https://github.com/selldone-custom-layouts/official-workbench/wiki/Customize) |
| Change the colours, dark or light, the visitor switcher | [Theme and colours](https://github.com/selldone-custom-layouts/official-workbench/wiki/Theme-and-colours) |
| Fix a blank page, a rejected upload or an old version showing | [Troubleshooting](https://github.com/selldone-custom-layouts/official-workbench/wiki/Troubleshooting) |

## Quick start (developers)

```bash
git clone https://github.com/selldone-custom-layouts/official-workbench.git
cd official-workbench
npm run setup            # the six Selldone modules (modules/)
for p in components translate; do git -C modules/$p apply ../../patches/modules-$p.kalio.patch; done
npm install --force
npm run serve            # dev server on http://localhost:9180, reading the shop named in .env
```

The skin is `skins/workbench/skin.json` (names, palettes, fonts, radius, wordmark, basket word, home sections, photo slots, loading screen) with its photos in `skins/workbench/photos/`; after a change run `node scripts/skin-apply.mjs`. Releases:

```bash
LAYOUT_ID=<your Layout id> SELLDONE_CLI_SRC=<cli clone> bash scripts/release.sh <new version> desk
```

Leave `LAYOUT_ID` out on the first upload; use the id printed after it from then on. Never reuse a version number. Keep the build at 300 files or fewer (the release script prints the count).

## Where things are

| Area | Files |
| --- | --- |
| The skin (the only file that makes this Layout this Layout) | [`skins/workbench/skin.json`](skins/workbench/skin.json), photos in `skins/workbench/photos/` |
| Generated from the skin (never edit) | `components/ly/skin.gen.ts`, `style/ly-skin.gen.scss`, `manifest.json`, `selldone-layout.json`, `.env`, `scripts/loading/config.json`, `checks/` |
| Your theme (palette, brand colour, mode, switcher) | [`components/ly/ly-theme.settings.ts`](components/ly/ly-theme.settings.ts) |
| The colour family | [`components/ly/ly-family-core.ts`](components/ly/ly-family-core.ts) (maths), [`ly-family.ts`](components/ly/ly-family.ts) (painting) |
| The look | Workbench's own [`style/ly/wb.css`](style/ly/wb.css) (the shell and the spec cards) and [`style/ly/wb-pages.css`](style/ly/wb-pages.css) (the home, the listing, the product page and the pages); the base's [`style/ly/`](style/ly/) (`base.css`, `pages.css`, `look.css`, `variants.css`), [`style/ly-layout.scss`](style/ly-layout.scss), [`style/ly-sd.scss`](style/ly-sd.scss) |
| Header, cart drawer, footer, splash | [`components/ly/shell/`](components/ly/shell/) |
| Spec cards, listing, product page | [`components/ly/ui/LyCard.vue`](components/ly/ui/LyCard.vue), [`components/ly/shop/LyListing.vue`](components/ly/shop/LyListing.vue), [`components/ly/product/`](components/ly/product/) |
| Home and its sections | [`components/ly/home/`](components/ly/home/) (`LyHome.vue` draws the skin's order; `sections.json` is the library) and [`components/ly/workbench/home/`](components/ly/workbench/home/) (Workbench's sections, one component each, with `wb-home.ts`) |
| Workbench's reads and pages | [`components/ly/workbench/wb.ts`](components/ly/workbench/wb.ts) (brands, kit or bare tool, battery platforms, the batteries that fit, a department's filters, key specs, the spec strip), [`components/ly/workbench/pages/`](components/ly/workbench/pages/) (Brands, Pickup point, Delivery and returns), `WbNoteRows.vue` (the field notes' rows) |
| Words (English and Arabic) | [`components/kalio/i18n/ly.en.ts`](components/kalio/i18n/ly.en.ts), [`ly.ar.ts`](components/kalio/i18n/ly.ar.ts); Workbench's `wb.*` words at their call sites in English, in `skin.json` "words" in Arabic, with the skin's other words there |
| Release notes, Layout id, checks of each version | [`LAYOUT.md`](LAYOUT.md) |
| The base this Layout is a skin of | [`BASE.md`](BASE.md) |
| Checks and release tooling | [`scripts/`](scripts/) (`run-checks.sh`, `fast-checks.config.mjs`, `release.sh`, `prod-check.mjs`, `checkout-walk.mjs`, `publish-github.sh`) |
| Selldone storefront's original README | [`README.selldone.md`](README.selldone.md) |

## Credits and license

Built on the official [Selldone Storefront](https://github.com/selldone/storefront) (MIT License, © Selldone); see [`LICENSE.md`](LICENSE.md). The photos were generated with Magnific (Freepik) for Toolino under the owner's plan. Part of **[Selldone Custom Layouts](https://github.com/selldone-custom-layouts)**.
