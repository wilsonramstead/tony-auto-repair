# Tony Auto Repair — demo site

Demo build for **Tony Auto Repair**, auto repair, Lakeland, FL.
Live demo: https://wilsoninnovations.net/tony-auto-repair/

- **Wave:** 75 (manifest index 4, slug `tony-auto-repair`)
- **Built:** 2026-08-22
- **Tier:** 1 — Clean Slate
- **Status:** demo, `noindex` until they pay. Remove the `robots` meta + the DEMO comment at go-live.

## Business facts (provenance)

Everything on the page comes from the wave-75 manifest entry, sourced from the Google Business
Profile via the Places API. Nothing is invented — no email, no license number, no founding year,
no pricing, no warranty, no service list beyond what a customer put in writing.

| Field | Value |
|---|---|
| Name | Tony Auto Repair |
| Category | Auto repair |
| Owner | Tony (evidenced by name and by four of the five reviews) |
| Phone | (863) 934-9114 |
| Address on file | 2118 Elizabeth St, Lakeland, FL 33815 (Polk County) — **not printed on the site, see below** |
| Rating | 4.6 |
| Review count | 28 |
| Hours | Mon–Sat 8:00 AM – 5:00 PM · Sunday closed |
| Existing website | none (`website_status: none`) |

Reviews quoted on the page, verbatim, first name + last initial, no dates: **Taeyang L.**,
**Mary C.**, **Abadie L.**, **Marta G.**, **Steeve W.** — all five from the manifest, each used
once. Abadie's missing space in "He's the best.thanks Tony and family" is left exactly as written;
so is Marta's unpunctuated sentence. No quote is edited, merged, or invented.

## Build rules applied

- **NO-HERO RATING (4.5–4.6 band doctrine).** The 4.6 appears **exactly once** in the whole file —
  the plain aggregate strip at the top of the reviews section. It is NOT in the hero, the hero
  trust chip, the `<title>`, the meta description, the OG/Twitter tags, or the JSON-LD (the
  `AutoRepair` node carries no `aggregateRating` at all). The hero trust chip is built from the
  review **count** (28) plus quoted substance ("Fair, honest") and the owner-run/family fact.
- **The honesty identity leads.** The first section after the hero is the verbatim centerpiece,
  set as the largest quote on the page: *"A rare thing to find in a mechanic, nowadays!"* —
  Taeyang L. Everything downstream is that same claim in other customers' words (fair, very
  reasonable, a well run shop, respectful).
- **Family shop stated because it is evidenced** — "thanks Tony and family" (Abadie L.) and "Tony
  and his crew" (Taeyang L.). No "Why Tony" owner-personality section; Tony is named in copy only
  as the shop's owner and inside verbatim quotes.
- **Services are evidence-only.** Engine work up to a full rebuild (Marta G.: "rebuilt my engine"),
  cars and trucks (Mary C. "our vehicles several times"; Marta G. "my truck"), and getting a
  vehicle running again (Taeyang L. "running in no time"). Nothing else is claimed; the section
  closes by telling the reader to call and ask rather than listing services the shop never
  advertised.
- Aggregate rating is a plain strip, never styled as a quote card. Reviews grid is **2 columns on
  desktop** (the leading five-star card spans the full width), 1 column on mobile.
- No contact form. No live review embed. No fixed/sticky bottom call bar. Exactly one footer
  "Website by Wilson Innovations" credit.
- Reveals are JS-gated (`.js` class set inline). With JavaScript disabled every section renders at
  full opacity — verified, 0 of 20 reveal elements hidden. All motion is gated behind
  `prefers-reduced-motion`.

## ⚠️ CALL ITEMS

### 1. Shop vs. home — address deliberately withheld

`2118 Elizabeth St, Lakeland` is a **residential-adjacent street** and the manifest flags the
location's nature as unconfirmed. Per the manifest's address guidance, the site therefore uses
**locality-lean framing only**: "Lakeland and the surrounding Polk County towns", plus a "call the
shop and he will tell you where to bring it" line. There is **no street address in the visible
copy, no map embed, and no `streetAddress` in the JSON-LD** (locality/region/postal code only).

**Confirm on the call whether this is a commercial shop or he works out of the property.** If it
is a shop, drop the street address into the visit panel, add the map, and add `streetAddress` to
the JSON-LD — a three-line edit. If it is home-based, the page already reads correctly as-is and
nothing needs changing.

### 2. Hours — Saturday

The manifest's `notes` field summarizes the hours as "Mon–Fri 8-5", but the manifest's own `hours`
**array** lists **Saturday: 8:00 AM – 5:00 PM** alongside Monday–Friday, with Sunday closed. The
array is the raw GBP data, so the site shows **Mon–Sat 8:00 AM – 5:00 PM, Sunday closed** rather
than dropping a real open day. Softened with "hours can move when a job runs long — call before
you drive over." **Confirm Saturday on the call.**

## Design

- **Palette:** warm white base (`#FBF7F1` / `#F4ECE1`) + **walnut brown** (`#684328` / `#8A5C39` /
  `#4A2E1A` / `#33200F`) + **steel blue** accent (`#41637E` / `#2F4B61`, used only on the callout
  strip and one icon chip). Checked against all 200+ auto-lane siblings, including the wave-75
  siblings building concurrently (Performance Tire Center = racing blue, Main Street Auto & Tire =
  brick red, Cope Auto = evergreen/copper). The auto lane is amber/orange-dominant almost
  everywhere; a **brown-dominant** scheme on warm white is unclaimed. Nearest neighbours were
  checked and cleared: `sasaki-brothers-auto` is denim-dominant with leather as the accent (this
  build inverts that and uses grey-blue, not navy), `jackson-tires-plus` is a redder chestnut on
  heavy cream, `spring-hill-transmission` uses dark walnut panels with caramel as the accent, and
  `florida-garage-racks` uses brown only as a minor note in a steel/safety-orange scheme.
- **Fonts:** Staatliches (display) + Karla (body) — a **new pair**; no site in the portfolio uses
  both. ⚠️ Flag per manifest: Staatliches already exists at `matts-barbershop`, `aftermath-tattoo`
  and — in the same trade — `jerrys-automotive`, all three paired with **Chivo**. Different body
  face here, and `jerrys-automotive` is an amber/steel scheme, so the two auto sites do not read
  alike; the manifest assigned this pair explicitly.
- Single self-contained `index.html` (inline CSS + one small IntersectionObserver script).
- Verified with puppeteer-core + Edge at a true 390px and 1440px: zero horizontal overflow at both
  widths (`scrollWidth === clientWidth`), H1 renders on exactly 2 lines at 390px, and the full hero
  stack (eyebrow → headline → sub → CTA pair → trust chip) sits above the fold at 1440×900
  (chip bottom 707px) and 1366×768 (652px), and inside the first viewport at 390×844 (764px).
  All CTA buttons ≥ 44px; only inline prose links fall below.

## Images

Unsplash stock, `order_by=latest`, dedup-checked against every `websites/*/index.html`,
`websites/*/README.md` and `templates/*/index.html` both **before download and again immediately
before commit** (2,700+ IDs in the exclude list), plus a perceptual-hash check against the
self-hosted folders that hide their IDs (`woods-fencing`, `da-costa-construction`,
`coastal-irrigation`, `out-fox-welding`, `marquez-pavers`) — minimum pHash distance 22, clear.
No `premium_` assets. Every image was viewed at full size before use and matches its alt text;
signage and painted-phone-number shots were rejected on sight.

| File | Unsplash ID |
|---|---|
| `img/hero-shop-repair.jpg` | `photo-1765638713564-151797d5bae4` |
| `img/mechanic-hands.jpg` | `photo-1783427399083-c820dabb35a7` |
| `img/engine-rebuild.jpg` | `photo-1786028924516-b24200948a52` |
| `img/engine-bay-service.jpg` | `photo-1786028924340-a60c24b2382b` |

All re-encoded to ≤350 KB progressive JPEG. These are **placeholders** — swap in Tony's own shop
photos after the sale.

## Go-live checklist

1. Remove `<meta name="robots" content="noindex">` and the DEMO comment.
2. Resolve the shop-vs-home question; add street address + map + JSON-LD `streetAddress` if it is a
   commercial shop.
3. Confirm Saturday hours.
4. Swap the stock photos for the shop's own.
5. Point the domain and update `canonical` / `og:url` / JSON-LD `url`.
