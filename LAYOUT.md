#. 29 Nov: on GitHub (main aedfdfb) and the official catalog entry 23 now binds deploy 858 (published in the admin page after the owner typed the authenticator code) |
Workbench Pro Tools — release notes

**Workbench Pro Tools** (package `workbench-pro-tools`) is a Layout of the Selldone shop **Toolino** (xapi `toolino-Nz2AovCw`), built for **workbench.selldone.shop**. It is a skin of the Layout base (see [`BASE.md`](BASE.md)): everything that makes it this Layout is `skins/workbench/skin.json` and `skins/workbench/photos/`; the code, the flows and the checks are the base's.

## Setup

| Area | What is set |
| --- | --- |
| Repo | `workbench-layout`, branch `main`; remote `upstream` (selldone/storefront, fetch only, push disabled); `origin` = `selldone-custom-layouts/official-workbench` once published (`scripts/publish-github.sh`) |
| Names | `manifest.json` and `selldone-layout.json` from the skin (`package` is permanent after the first upload; the `description` must be right on the FIRST upload, Selldone keeps it) |
| Dev server | port **9180**, shop `toolino-Nz2AovCw` (`.env`); `npm run serve` (launch entry `workbench-layout`) |
| Skin | Hi-vis orange, Steel blue, Moss, Brick (brand `hivis`), Saira Condensed over IBM Plex Sans, radius 6 / 4 px, basket word "cart" |
| Layout id | **55** (domain workbench.selldone.shop, id 1283: pinned to the exact version, mode private; the shop's default untouched; the domain's home is the shop page; custom loading screen from `scripts/loading/config.json`) |

## What makes it Workbench

The look follows acmetools.com's tool superstore, turned into a spec-first pro counter (dark by default, hi-vis
accent). The design reference is `toolino-design/workbench/*.html` in the workspace. The shared reads (brands, SKU,
kit or bare tool, batteries that fit, a department's filters from its products' own spec) started from Depot's.

| Area | Where | What |
| --- | --- | --- |
| Header | `components/ly/shell/LyHeader.vue` | the dark service strip in mono (door delivery, pickup only with a point, pay on delivery only with COD; Track order, Delivery and returns, language & currency); the bolt glyph and wordmark with its sub-line; the Departments button (a mega menu: every department with its image and two of its own spec keys as quick links); the search with a department scope (suggestions by name, SKU, brand and spec); compare (with the count), saved tools, the account, the cart with its total; the spec strip (Price drops only with offers, the catalogue's own power sources and voltages, Tool kits and Bare tools only when the spec has them, Brands, Field notes); the phone menu |
| Footer | `components/ly/shell/LyFooter.vue` | the darkest band under a brand rule: the wordmark, one line, every delivery way and cash on delivery from live settings; Departments, Shop, Help; the Theme row; the legal row |
| Card | `components/ly/ui/LyCard.vue` | the spec card (brand in mono, Kit / Bare tool, compare button, the saving on the plate, the name, three key specs, price, Add), `lead` (the bento's first), `mini` (kit or bare panels) |
| Reads | `components/ly/workbench/wb.ts` | brands, SKU, kit or bare tool (only the product's own "Battery Included" / "Power Package" rows), batteries that fit (own "Tool Platform" names the brand and voltage), battery platforms, a department's filters from its products' spec (kept per department), key specs, the spec strip's values, a department's ranking key, price bands, way lines |
| Listing | `components/ly/shop/LyListing.vue` | breadcrumb and head (mono kicker, name, the department's line and its filter keys), department chips outside a department, the filter bar (one dropdown per filter: departments, brand, kit or bare tool, the department's spec keys, price bands and boxes; on offer; clear all), the count, the sort, the view (the spec table, default in a department from 980 px, or the spec cards); on a phone the filters scroll sideways and a panel opens from the foot; `?brand=`, `?kit=kit|bare`, `?f=Key:Value|…`, `?price=`, and `?search=` inside a department (the header's scope) |
| Product | `components/ly/product/LyProductOverview.vue`, `LyProductTabs.vue`, `pages/product/StorefrontPageProduct.vue` | the gallery (sticky, never drawn wider than ~1.4 × its own pixels) beside the head (brand · SKU, name, kit tag, reviews, stock), the buy box (price, saving, how to get it from the shop's ways, cash on delivery, add, compare, save, returns), the kit note and the spec sheet (every group, the department's filter keys marked, Print); lettered sections: A against similar tools (a table, Open the full comparison), B batteries that fit (bare tools), C overview and the box, D reviews (honest empty state), E more in the department; a buy bar at the top of a wide window, at the foot of a phone |
| Journal | `pages/blog/list/…`, `pages/blog/view/StorefrontPageBlogsView.vue`, `components/ly/workbench/WbNoteRows.vue` | "Field notes": dated rows (the date in mono, the title in the display face, the cover); a post shows its cover once (the body's copy of the cover leaves the body, its caption goes under the cover) |
| Pages | `components/ly/workbench/pages/` | `/brands`, `/pickup-point` (its map, when to collect, cost and the shop's note; an honest empty state without one), `/help/delivery` (the shop's delivery ways, ways to pay, how a return starts) |
| Styles | `style/ly/wb.css` (shell, cards), `style/ly/wb-pages.css` (home, listing, product, journal, pages, the base pages' title band) | one colour family, 6 / 4 px, Saira Condensed over IBM Plex Sans with IBM Plex Mono for specs, no line art |

## Home

Section heads carry a mono number (a CSS counter: a section that hides itself leaves no gap).

1. **wb-hero** (photo): the full photo, "Spec sheet first", the line, Shop all tools and Compare. No finder on the photo: the header's search and the department filters do the finding (the owner, 25 Nov 2026).
2. **wb-rail** (icons): every department with its own image on a round plate.
3. **wb-platforms** (cards): the products' own "Tool Platform" values (at most six), each with a battery, two tools on it, Batteries and Tools on it.
4. **wb-drops** (bento): the biggest saving set large beside eight spec cards; only with live offers.
5. **wb-kitbare** (split): Tool kits and Bare tools, three each; only when the spec has both.
6. **wb-sidebyside** (table): the three best sellers of the department with the richest spec, one row per filter key, rows that agree muted, Open the full comparison.
7. **wb-specrows** (two): two more departments ranked by their key spec (size, torque, capacity, range…), six tools each.
8. **wb-duo** (photos): batteries that fit (only with a platform) and how delivery works.
9. **wb-brands** (grid): the products' brands with the departments each covers.
10. **wb-notes** (rows): the four newest field notes (Selldone's demo posts left out).

## Photos

| Slot | File | Size | In the build |
| --- | --- | --- | --- |
| hero | `skins/workbench/photos/hero.webp` | 2400 × 1029 | yes |
| hero-sq | `skins/workbench/photos/hero-sq.webp` | 900 × 900 | yes |
| promo-battery | `skins/workbench/photos/promo-battery.webp` | 1280 × 720 | yes |
| promo-delivery | `skins/workbench/photos/promo-delivery.webp` | 1280 × 720 | yes |
| about | `skins/workbench/photos/about.webp` | 1440 × 960 | yes |
| each collection | `skins/workbench/photos/col-<slug of its title>.webp` | 1040 × 780 | none: Workbench shows each department by its own image |

## Checks

<!-- CHECKS:START -->
25 Nov 2026, 1.0.0 on workbench.selldone.shop: the full fast-check suite TOTAL 0 (ring, card-edge, corner, circle, contrast, cart, currency, box, i18n, text-col, shape, underline, variant; 1440, 1024, 820, 390 and the wide widths; dark, light, every palette and custom colours; Arabic). Guest walks, nothing ordered, the cart emptied: the truck to Los Angeles and the pickup point, each to Selldone's payment window at 1440, 1024, 820 and 390 (WALK OK). Every language with a currency (en USD, ar AED, fr EUR, hi INR, zh CNY) at 1440 and 390 on eight pages: no page error, no sideways overflow. Dev: fast checks TOTAL 0, tablet probe TOTAL 0. Production bundle check OK; 275 files; server copy verified (extracting false, error null, shop.js and shop.css equal). After 1.0.0, not released yet: the department rail's plates keep an edge in light mode.
<!-- CHECKS:END -->

## Releases

| Version | Date | Layout | Deploy | What |
| --- | --- | --- | --- | --- |
| 1.0.0 | 2026-11-25 | 55 | 835 | First release: the Workbench header, footer, spec cards, home, listing with the spec table, product page with the spec sheet, field notes, brands, pickup point and delivery pages; pinned on workbench.selldone.shop only |
| 1.0.1 | 2026-11-26 | 55 | 836 | Light mode: the department rail's round image plates keep a 1 px inset edge on the white page (they vanished into it). Dev: ring, contrast, box and shape TOTAL 0. Server copy verified (shop.js and shop.css match); workbench.selldone.shop pinned to 1.0.1 |
| 1.0.2 | 2026-11-26 | 55 | 837 | Phone cart: each line's total stays inside its card (it shared the 44 px remove column and ran 28 px past the card to the screen's edge at 390; `.cr-lt { justify-self: end }` under 760 px). The documentation cover shows the dark default. `cart-line-check.cjs` (both kits) live at 390 and 360. Server copy verified; workbench.selldone.shop pinned to 1.0.2 |
| 1.0.3 | 2026-11-26 | 55 | 838 | No pastry drawings left from the base: the empty cart, About's three panels and Contact's cards draw tools (the base's drawing names mapped to Workbench's wrench, battery, box, bolt, truck, cash and order icons); the empty cart's button is Shop all tools (it scrolled to a "Today’s selection" Workbench has no copy of). Dev: contrast, cart, i18n and shape TOTAL 0; live: every drawing a tool at 1440 and 390, cart lines TOTAL 0. Server copy verified; workbench.selldone.shop pinned to 1.0.3. Docs: README and the wiki rewritten for Workbench, screenshots from 1.0.2 (cover in the dark default) |
| 1.0.4 | 2026-11-27 | 55 | 843 | Arabic: no gift words left from another shop (the empty cart, checkout, footer and About lines say tools, like the English). Dev: contrast and i18n TOTAL 0; live 1.0.3 hover-contrast-check TOTAL 0 on 7 pages light and dark. Server copy verified (the first upload got a Cloudflare 524 and never reached the server; the retry did); workbench.selldone.shop pinned to 1.0.4 (in the dashboard). 28 Nov: published on GitHub (selldone-custom-layouts/official-workbench, main 0910e41; push protection read the public Mapbox key as a secret, marked false positive) and in the official catalog as entry 23 (deploy 843, cover and 14 photos) |
| 1.0.5 | 2026-11-29 | 55 | 858 | Lighter product photos: the shop's photos are now 1600 px (about 520 KB each, were about 30 KB) and Selldone's CDN keeps only 64 and 128 px copies. The product page's gallery thumbnails take the 128 px copy instead of the full photo (about 2 MB less a product page; all 500 of the shop's copies draw). The platforms, side-by-side, spec rows, mini cards, table rows and the product page's side-by-side table had full photos at 41 to 160 px. Every small product photo now carries the srcset of the 128 px copy and the resizer's sizes with its real `sizes`, so a 1x screen takes the 128 px copy; the resized sizes come from the kalio Worker (kalio.selldone.shop/img), which passes the original through while Cloudflare's image transformations fail (seen 29 Nov, every new image, even a 23 KB icon). Server copy verified (js and css match); Dev at 1440: the department page's product photos are all 128 px copies. workbench.selldone.shop pinned to 1.0.5 |
