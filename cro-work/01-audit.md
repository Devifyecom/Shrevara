# 01. Shrevara CRO audit: home page + `product.cro-product-1`

Date: 16 Dec 2026. Read-only. No theme files were changed.

## How this audit was done, and its limits

- Read `templates/index.json`, `templates/product.cro-product-1.json`, header/footer groups, `config/settings_data.json`, and the relevant section Liquid and JS.
- **The live site was not scanned.** No store URL was given, `shrevara.com` does not resolve, and Shrevara is not one of the connected Shopify stores. Anything that depends on rendering (real load time, the bundle widget, actual price, cart drawer behaviour) is unverified and marked as such.
- Scores are a CRO judgement of the content and structure in the files, not analytics.

## What the theme already tells us

| Item | Found in theme | Still needed |
|---|---|---|
| Brand | Shrevara (also called "Pure Ceylon" in places) | Which is the product name? |
| Product handle | `ceylon-cinnamon-softgels` | Public domain |
| Dose | 600 mg *Cinnamomum verum* bark extract, 12:1 (7,200 mg equivalent), 1 softgel/day | Confirm against physical label |
| Supply | 30 servings | Bottle or pouch? Copy says "pouch" in several places |
| Other ingredients | MCT oil (coconut), gelatin, glycerin, purified water. Not vegan | Confirm allergen statement |
| Origin | Sri Lanka | Supplier documentation |
| Guarantee | 90-day money-back | Terms: empty bottles? Who pays return shipping? |
| Shipping | A "Free shipping over $50" message exists but is **disabled** | Actual policy and delivery time |
| Price / bundles | **Not in the theme.** Price block is disabled; offers come from the Smart Discounts app | All prices and tiers |
| Certifications | Copy claims third-party tested, non-GMO, gluten-free | COA / certificates for each |
| Reviews | **No review app installed.** All ratings and reviews are hardcoded | Whether any real reviews exist |
| Brand colors | CTA `#8A5436`, hover `#704229`, cream `#F7F3ED`, text `#241B17`, accent `#B87D56`, gold `#C5A880`. Merriweather + Figtree | Nothing. Keep these |

## Section by section

### Home page (`templates/index.json`)

| # | Section | What it is now | Score | Why |
|---|---|---|---|---|
| - | Announcement bar | Marquee: 90-day refund / Ceylon from Sri Lanka. Free-shipping message disabled | 6 | Good risk reversal. No offer. Marquee text is hard to read on mobile |
| 1 | `pure-ceylon-hero` | "The Cinnamon In Your Pantry Isn't Doing What You Think." 4.8 rating, "435+ clinicians" badge, CTA "FEEL THE DIFFERENCE" | 5 | Strong curiosity hook. Rating and clinician badge are unsupported. CTA doesn't say what happens. No price. Headline is an `h2` (the logo is the page's `h1`) |
| 2 | `SS-trust-badges` | True Ceylon / Clean ingredients / Third-party tested | 6 | Right place. "Clean, trusted" is filler. Testing claim has no proof behind it |
| 3 | `ss-real-stories-reviews` | 8 photos + 3 reviews labelled "Verified Customer" | 2 | Photos and avatars are AI-generated images (`Gemini_Generated_Image_*`), and no review source exists. Review title "No more 3pm slump" doesn't match its body |
| 4 | `problem-solution-comparison` | "From Sugar Crashes To Steady, All-Day Energy", 4 problems / 4 solutions | 6 | Good structure. "Worried about your next blood test results" points at a medical condition. No CTA |
| 5 | `brand-vs-others` | 5-row table + benefits + "ORDER YOURS NOW" | 7 | Best home section. Some competitor claims are unprovable ("pass through unabsorbed") |
| 6 | `featured-product` | Disabled | - | There is no way to see price or buy from the home page |
| 7 | `features-banner` | Fast Shipping / 24/7 Support / Secure Payment | 1 | **Theme demo text is live**: all three say "Items you love at prices that fit your budget." 24/7 support is an unverified claim |

Missing from the home page entirely: Ceylon vs Cassia education, how it works, origin story, guarantee section, FAQ, final CTA, FDA disclaimer.

### Product page (`templates/product.cro-product-1.json`)

| # | Section / block | What it is now | Score | Why |
|---|---|---|---|---|
| 2a | Rating capsule (custom Liquid) | "Rated 4.9 • 128 Reviews" | 1 | Hardcoded. The block's own title says **"preview: demo numbers"** |
| 2b | Title | Product title, `h1` | 6 | No benefit subtitle (the text block for it is disabled) |
| 2c | Benefit list (custom Liquid) | 4 bullets | 7 | Good and mostly compliant. Hardcoded HTML, not editable as settings |
| 2d | Price + variant picker | Both disabled | 3 | Price depends entirely on the app widget. If the app is slow or fails, the page shows no price |
| 2e | Sold bar (custom Liquid) | "93% Sold" | 1 | Manually typed number, animated to look live |
| 2f | Smart Discounts widget | App block | ? | Needs a rendered view. Must be preserved |
| 2g | Buy buttons | ATC in `#8A5436`, quantity selector on, dynamic checkout off | 5 | A quantity stepper next to a bundle selector gives two competing ways to pick quantity. No micro-copy tied to the button |
| 2h | Guarantee card | "Less than 1% of customers claim our 90-Days Money Back Guarantee" | 3 | Good placement. The statistic is copied word for word from Metabolae |
| 2i | Low stock notice | "This product sold out 12 times last year... don't buy fakes on Amazon/eBay" | 0 | Copied word for word from Metabolae. Not Shrevara's history. Also pushes a subscription that may not exist |
| 2j | 4 accordion tabs | Clinical benefits, Ingredients, How it works, How to take | 6 | Solid depth. "How to take" shows a literal `[4–8]` placeholder. No Shipping & Returns tab, no Lab Testing tab |
| 2k | Why Trust card | Badges + checklist | 3 | Copied from Metabolae, background image **hotlinked from metabolae.com** (they can change or remove it any time). "Clinically Backed Formulas", "Globally Trusted Facilities" unsupported |
| 4 | `pure-ceylon-species` | Ceylon vs cassia | 6 | Right idea. Headline is broken ("Is your cinnamon really - confidence?") and so is a label (`"Shrevara" cinnamon" from Sri Lanka`). No coumarin numbers |
| 5 | `pure-ceylon-science` | 3-chapter video story | 6 | Distinctive and premium. Heavy (3 videos) and abstract this high on the page. Typo: "very meal you eat" |
| 6 | `pure-ceylon-research` | Two study cards | 4 | Honest tone, but **both "Read the study" links are empty**. Studies can't be checked |
| 7 | `pure-ceylon-formula` | Annotated ingredient image | 7 | Strong visual. Overlaps with section 16 |
| 14 | `pure-ceylon-real-life` | Two stories + two Reddit quotes | 4 | Good copy. Reddit quotes need verifying (`r/Granding` looks wrong). "Three simple ingredients" conflicts with the label, which lists more |
| 15 | `pure-ceylon-journey` | Week 1-2 to 7-8 timeline | 5 | Useful. Closely follows Metabolae's. "Some notice fewer cravings" implies results. Conflicts with the FAQ's "8 to 12 weeks" |
| 16 | `pure-ceylon-facts` | Supplement Facts in HTML | 7 | Very good for trust. The "View label" button has no label image set |
| 17 | `pure-ceylon-comparison` | Shrevara vs Other Brands | 5 | Third time the same argument is made. "Independently Lab Tested" needs proof |
| 18 | `ss-real-stories-reviews` | Same as home #3 | 2 | Same problem |
| 19 | `pure-ceylon-faq` | 7 questions | 7 | Good, honest medication answer. Missing: burps, gelatin/vegan, testing, shipping, softgel vs capsule |
| - | Sticky ATC | Theme's native bar, enabled | 5 | Exists. Generic label, no price or bundle shown, secondary (light) styling. Needs testing with the bundle app |
| - | Disabled leftovers | Skincare demo sections, "About Herbivore", "Rated 4.9/5.0 by 500k Customers", "Restores Insulin Sensitivity" icons | - | Not visible today, one click from being live. Remove |

## Top 15 conversion leaks, ranked

1. **Proof on the page is copied or unsubstantiated.** Metabolae's guarantee statistic, stock warning and trust card are on the PDP verbatim (verified against metabolae.com on 16 Dec). Beyond the legal risk, this is an ad-account and chargeback risk, and any shopper who has seen Metabolae's ads (they are the biggest advertiser in this niche) will read Shrevara as a clone.
2. **Fake-looking reviews.** AI-generated faces with "Verified Customer" badges, a "demo" rating of 4.9/128, and a different rating (4.8) on the home page. This destroys the trust the rest of the page works for. The FTC's rule on fake reviews (16 CFR Part 465) carries civil penalties per violation.
3. **False scarcity** ("93% Sold", "sold out 12 times last year").
4. **No price or product module on the home page.** A ready visitor has to click through before learning what it costs.
5. **PDP price depends on a third-party widget.** No native price fallback.
6. **Demo text live on the home page** ("Items you love at prices that fit your budget" x3).
7. **Testing is claimed five or more times and shown zero times.** No COA, lab name or batch lookup. This is the single most valuable proof asset to add.
8. **The coumarin argument has no numbers.** "Low in coumarin" is what every competitor says. Public BfR data would make it concrete and credible.
9. **No compliant FDA disclaimer** on the home page. The PDP has a partial one inside a collapsed tab, without "These statements have not been evaluated by the Food and Drug Administration."
10. **The PDP is long and repeats itself.** The Ceylon/12:1/MCT argument runs in roughly seven places, while shipping, returns and testing get nothing.
11. **Objections left unanswered:** burps, gelatin, return process, delivery time, "who is behind this?"
12. **Two quantity controls** (bundle widget + quantity stepper) at the moment of decision.
13. **Visible unfinished copy:** `[4–8]` placeholder, broken species headline, "very meal", run-on in the facts intro, empty study links.
14. **Generic sticky ATC** with no price, bundle or guarantee reminder.
15. **Technical drag.** Pasted blocks are full `<!DOCTYPE html>` documents inside the page and their "preview-only" CSS restyles `body` and `:root` on the whole PDP. Nearly every custom section loads Google Fonts separately. Three videos sit high on the page.

## Compliance red flags in existing copy

This is a marketing compliance review, not legal advice. Have a regulatory attorney approve final claims.

### Critical: take down before running traffic

| Where | Copy | Problem |
|---|---|---|
| PDP low stock block | "This product sold out 12 times last year..." | Copied, false scarcity |
| PDP guarantee card | "Less than 1% of customers claim our 90-Days Money Back Guarantee" | Copied statistic |
| PDP sold bar | "93% Sold" | Fabricated figure |
| PDP rating capsule | "Rated 4.9 • 128 Reviews" | Demo number shown as real |
| Home hero | "Rated 4.8 / 5" | No source |
| Home hero | "435+ clinicians share Pure Ceylon on FrontrowMD without compensation" | Expert endorsement claim. Remove unless a real FrontrowMD profile shows this |
| Home + PDP reviews | AI-generated photos and avatars, "Verified Customer" | Fake testimonials |

### High: rewrite or substantiate

| Where | Copy | Problem |
|---|---|---|
| Home solution card | "Supports healthy blood sugar levels, as part of a balanced diet" | Missing "already within the normal range" |
| Home hero, PDP ingredients tab | "to support healthy blood sugar" | Same |
| PDP science ch. 2-3 | "help maintain healthy blood glucose levels", "daily step for healthy blood sugar support" | Same, and placed next to research framing |
| Home problem card | "Worried about your next blood test results" | Implies use for a diagnosed or suspected condition |
| Home solution card, hero | "Helps curb sugar cravings naturally", "fewer cravings" | Efficacy claim with no evidence for this product |
| PDP tab heading | "Clinically Supported Benefits" / "Backed by research" | Implies this product was clinically tested |
| PDP Why Trust, comparison | "Clinically Backed Formulas", "Research-Backed Ingredient" | Same |
| PDP research section | Fasting glucose result from a trial | Trial outcomes on a PDP can turn into an implied disease claim. Links are also missing |
| PDP Reddit quotes | Cravings quote, cited to a username | Third-party posts used as endorsement become your claims. Verify or remove |

### Medium: tighten

| Where | Copy | Problem |
|---|---|---|
| Several | "made to actually absorb", "pass through you largely unused", "the form your body absorbs best" | Absorption superiority needs a study on this formula. Polyphenols in cinnamon are also not simply "fat-soluble" |
| Several | "so you can take it daily with confidence" | Unqualified safety claim. State coumarin facts and keep the doctor warning |
| PDP tab | "Supports healthy circulation", "cellular health" | Thin substantiation |
| Several | "Third party tested", "Non-GMO & Gluten-Free", "no GMOs" | Need documents on file |
| Home footer banner | "24/7 Customers Support" | Unverified service claim |
| Journey + FAQ | Week-by-week effects vs "give it 8 to 12 weeks" | Implied timeline of results, and the two contradict each other |

## Outside the two templates, but visible to shoppers

- `templates/page.faq.json` is the theme's beauty-store demo ("Are your beauty products cruelty-free?").
- `templates/page.contact.json` says "Our entire collection is vegan". The softgel contains gelatin.
- `templates/page.about-us.json` is demo content thanking Herbivore, Mokosh and Bkind.
- The header menu promo block contains skincare demo items ("Firming face serum Orange").

These are outside the brief. I would fix them in Phase 4 only if you say so.
