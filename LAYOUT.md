# Workbench Pro Tools — release notes

**Workbench Pro Tools** (package `workbench-pro-tools`) is a Layout of the Selldone shop **Toolino** (xapi `toolino-Nz2AovCw`), built for **workbench.selldone.shop**. It is a skin of the Layout base (see [`BASE.md`](BASE.md)): everything that makes it this Layout is `skins/workbench/skin.json` and `skins/workbench/photos/`; the code, the flows and the checks are the base's.

## Setup

| Area | What is set |
| --- | --- |
| Repo | `workbench-layout`, branch `main`; remote `upstream` (selldone/storefront, fetch only, push disabled); `origin` = `selldone-custom-layouts/official-workbench` once published (`scripts/publish-github.sh`) |
| Names | `manifest.json` and `selldone-layout.json` from the skin (`package` is permanent after the first upload; the `description` must be right on the FIRST upload, Selldone keeps it) |
| Dev server | port **9180**, shop `toolino-Nz2AovCw` (`.env`); `npm run serve` (launch entry `workbench-layout`) |
| Skin | Hi-vis orange, Steel blue, Moss, Brick (brand `hivis`), Saira Condensed over IBM Plex Sans, radius 6 / 4 px, basket word "cart" |
| Layout id | (after the first upload) |

## Home

1. **hero** (split): The shop's name and line on the left; the counter photo bleeding to the right edge of the frame, a framed inset across the seam with the best seller, the three most-ordered collections set large on the photo's dark corner (from Pralino).
2. **journal** (photo, tint band): The four newest posts beside a tall photo with the big word 'Journal' (from Pralino; best last).

## Photos

| Slot | File | Size | In the build |
| --- | --- | --- | --- |
| hero | `skins/workbench/photos/hero.webp` | 2400 × 1029 | yes |
| hero-sq | `skins/workbench/photos/hero-sq.webp` | 900 × 900 | yes |
| promo-battery | `skins/workbench/photos/promo-battery.webp` | 1280 × 720 | yes |
| promo-delivery | `skins/workbench/photos/promo-delivery.webp` | 1280 × 720 | yes |
| about | `skins/workbench/photos/about.webp` | 1440 × 960 | yes |
| each collection | `skins/workbench/photos/col-<slug of its title>.webp` | 1040 × 780 | 0 file(s); a collection without one shows its best sellers on a plate |

## Checks

<!-- CHECKS:START -->
(none yet)
<!-- CHECKS:END -->

## Releases

| Version | Date | Layout | Deploy | What |
| --- | --- | --- | --- | --- |
