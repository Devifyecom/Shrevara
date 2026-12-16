# 04. Changelog: Phase 4

16 Dec 2026. Branch `cro-phase-4`. Uploaded to `hba0t9-ce.myshopify.com` as the unpublished theme **Shrevara CRO v1** (#158060511301). Not published.

Preview: https://hba0t9-ce.myshopify.com?preview_theme_id=158060511301

## Files created

| File | What it is | Why |
|---|---|---|
| `sections/cro-content.liquid` | Heading, text, optional image and button | Story, origin, interim reviews message, final CTA, lab section |
| `sections/cro-ceylon-vs-cassia.liquid` | Two-column table with callout and source line | The lead angle, made concrete |
| `sections/cro-comparison.liquid` | Us vs them table | Answers "they're all the same" |
| `sections/cro-benefits-grid.liquid` | Icon cards or compact strip | Home trust strip and benefits, PDP benefit sections |
| `sections/cro-timeline.liquid` | Numbered steps | Daily ritual on home, "what to expect" on PDP |
| `sections/cro-guarantee.liquid` | 90-day seal and terms | Risk reversal close to the final CTA |
| `sections/cro-offer.liquid` | Product card with live price | Home page previously showed no price |
| `sections/cro-sticky-atc.liquid` | Mobile sticky bar | Triggers the real add-to-cart button, so it goes through the same form |
| `sections/cro-disclaimer.liquid` | FDA disclaimer | Required wherever structure/function claims appear |
| `snippets/cro-icon.liquid` | Inline SVG icons | No icon library to download |
| `snippets/cro-buybox-bullets.liquid` | PDP benefit bullets block | Replaces hardcoded HTML, editable in the Customizer |
| `snippets/cro-buybox-trust.liquid` | PDP micro-copy and badges block | Reassurance directly under the button |
| `snippets/cro-buybox-bundle.liquid` | PDP bundle selector block, **off by default** | Tags, price per day and savings, for bundles set up as variants. Off because Smart Discounts handles bundles today |
| `.theme-check.yml` | Theme check config | Ignores backups and the vendor theme's ~29,000 untranslated locale strings |

## Files modified

| File | Change | Why |
|---|---|---|
| `templates/index.json` | New section order and approved copy | 15 sections: hook, educate, prove, handle objections, close |
| `templates/product.cro-product-1.json` | New buy box, section order and copy. Native price turned on. Native sticky bar off (replaced). Lab tab and lab section off | Price no longer depends only on the app. Lab content waits for a real report |
| `sections/header-group.json` | Two announcement messages. Logo H1 turned off on home | Approved copy. One H1 per page. **This file is shared by all pages** |
| `sections/main-product.liquid` | Registered three new block types | Additive. Existing blocks, variant logic, cart form and app blocks untouched |
| `sections/pure-ceylon-hero.liquid` | New "Heading level" setting, default H2 | Lets the home hero be the H1 |
| `sections/page-header.liquid` | New "logo as H1" setting, default on | Same |

### Fixes for errors theme check found in the original theme

| File | Fix |
|---|---|
| `sections/countdown-timer.liquid` | Removed a duplicate schema key, corrected a translation key |
| `snippets/countdown-timer.liquid` | Corrected the same translation key |
| `sections/page-footer.liquid` | Removed a filter that does not exist (`get_image`) |
| `sections/product-slider.liquid` | Added `defer` to a render-blocking script |
| `sections/main-password-header.liquid`, `snippets/mega-menu.liquid`, `snippets/suggest-product-item.liquid` | Added missing image width/height attributes |

## Removed from the two templates

- "Rated 4.9, 128 Reviews" demo rating and "Rated 4.8 / 5" hero rating
- "435+ clinicians" badge
- "93% Sold" bar
- "Sold out 12 times last year" notice and "Less than 1% claim our guarantee" card (both copied from Metabolae)
- "Why Trust" card (copied, image hotlinked from metabolae.com)
- AI-generated review photos and "Verified Customer" reviews
- Reddit quotes, research cards with empty links, science video, old journey section
- Theme demo text ("Items you love at prices that fit your budget") and disabled skincare demo sections
- Pasted `<!DOCTYPE html>` blocks whose CSS restyled the whole product page
- Per-section Google Fonts requests on the sections that were kept

The section files themselves were not deleted. Only the templates stopped using them.

## Backups

Original versions of every modified theme file are in `_backup/20261216-183934/`, same paths.

## QA

| Check | Result |
|---|---|
| `shopify theme check` with `.theme-check.yml` | 0 errors, 196 warnings |
| Horizontal overflow at 375 / 768 / 1440 | None, both templates |
| H1 count in rendered templates | One per page |
| JavaScript errors | None |
| Height of new buttons and FAQ rows | All 44px or more |
| Sticky bar | Hidden at top, appears after scrolling past the button, hides again, submits the product form once per tap, shows "Sold out" when the main button is disabled |
| Removed claims and `[[NEED]]` text in rendered pages | None found |

The render checks were run locally (LiquidJS + headless Chrome) with mock product data, placeholder images and a stand-in buy button.

### Tested on the unpublished theme on the real store (375px)

- [x] Smart Discounts widget renders
- [x] Buy 1 Pouch: add to cart gives 1 unit at $39.18, plus the free gift
- [x] Buy 2 Pouches: 2 units at $72.50, plus the free gift
- [x] Buy 3 Pouches: 3 units at $97.97, plus the free gift
- [x] Native price block updates with the selected bundle
- [x] Sticky add to cart adds the selected bundle
- [x] Product is already assigned the `cro-product-1` template
- [x] No JavaScript errors, no horizontal overflow

Not tested: checkout and payment, Safari on a physical iPhone, load speed and layout shift scores.

## `[[NEED]]`: facts to fill in

Nothing below shows on the page as a placeholder. Copy that depended on a missing fact was left out.

| # | Need | Where it goes |
|---|---|---|
| 1 | Support email. Copy currently says "email us" with no address | Guarantee sections, FAQ "Can I return it?", Shipping & returns tab |
| 2 | Return terms: send bottles back? Empty OK? Who pays shipping? **Confirm "No forms to hunt down" is true** | Same |
| 3 | Shipping cost, threshold, processing and delivery time | Announcement bar, Shipping & returns tab, micro-copy |
| 4 | Current offer, if any | Announcement bar |
| 5 | Prices and bundle tiers, subscription yes/no | Smart Discounts app, or the bundle selector block |
| 6 | Lab report, lab name, coumarin result | Turn on the Lab testing tab and section. Add the coumarin bullet |
| 7 | Non-GMO and gluten-free certificates | Trust badges block, only once you have them |
| 8 | Printed label | Check every number in Supplement Facts. Confirm bottle or pouch |
| 9 | Gelatin source | FAQ "Is it vegan?" |
| 10 | Real reviews | Install a review app, turn on the Rating block, replace the "New here?" section |
| 11 | The free "Ceylon vs Cassia" guide your footer newsletter promises | Confirm it exists, or change the footer text |

## Images to supply

| Image | Size | Notes |
|---|---|---|
| Hero | 1672 x 941, under 300 KB | The current one is AI-generated. Check it doesn't pose as a customer. A real product photo is better |
| Product gallery, 5 to 7 | 2048 x 2048 | Front, label, softgel in hand, size, lifestyle |
| Supplement Facts label | 1600px wide | Set as "Label image" in Supplement Facts. The "View label" button appears automatically |
| Ceylon vs cassia sticks side by side | 1400 x 800 | Would strengthen the 10-second test |
| Formula scene | 1774 x 887, dark on the left | Current image is kept. Check it shows your real packaging |

## A/B tests, by expected impact

1. **Default bundle: 1 month vs 3 months.** Measure revenue per visitor, not conversion rate alone.
2. **Hero headline:** "The cinnamon in your pantry probably isn't true cinnamon" vs "Real Ceylon cinnamon. One softgel. Every day."
3. **Price per day shown vs total price only** on the bundle options.
4. **Lab report link directly under add to cart** vs trust badges there. Needs the report.
5. **Ceylon vs cassia directly below the buy box** vs after the benefit sections.

## Updating the unpublished theme

Your Shopify CLI defaults to a **different store (Print-to-gift)**. Always pass `--store`.

```bash
cd ~/Desktop/Shrevara
shopify theme push --theme 158060511301 --store hba0t9-ce.myshopify.com --ignore assets/settings.css
```

On 16 Dec the live theme was identical to the files this work started from. If it is edited in the Customizer before you publish, those edits will not be in this version.
