# Chaz Auto & Trailer Repair — demo site

Single-page demo build for **Chaz Auto & Trailer Repair Inc**, Homosassa, FL.

- **Live:** https://wilsoninnovations.net/chaz-auto-trailer/
- **Wave:** 90 (Hernando bench — Homosassa, Citrus County)
- **Built:** 2026-08-29
- **Tier:** 1 — Clean Slate
- **Status:** demo (`noindex` is set; remove when the site goes live)

## Business facts used

Every fact on the page came from the Google Business Profile or the shop's own signage in
its GBP photos. Nothing was invented.

| Field | Value | Source |
|---|---|---|
| Display name | Chaz Auto & Trailer Repair | GBP (`Inc` shown in footer only) |
| Phone | (352) 382-2526 | GBP — **matched**, and painted on two signs in their own photos |
| Address | 7365 W Miss Maggie Dr, Homosassa, FL 34448 | GBP |
| Rating | 4.9 across 181 Google reviews | GBP — full display |
| Hours | Mon–Fri 8–5, Sat 8–12, Sun closed | GBP |
| Existing website | **None** | GBP `websiteUri` empty; obvious-domain probe came back all-free |

**Painted-phone check: PASS.** Two independent signs in the shop's own GBP photos read
`352-382-2526` — the yard shed sign and the red `TRAILER PARTS & SERVICE` banner. A third
sign inside the bay carries the same number. Identity is corroborated, not just asserted.

**"Mike" is confirmed.** One GBP photo shows a shop shirt with a `Mike` name patch above a
`Chaz Auto & Trailer Repair Inc` company patch. Two reviews name him. He is **not** claimed
as the owner anywhere on the page — `owner_name` is still unknown.

## Images — 100% the business's own photos, zero stock

All four images are pulled from the shop's own Google Business Profile photo set and
re-encoded (progressive JPEG, each ≤350 KB). **No Unsplash or other stock imagery is used
anywhere on this site**, so cross-wave image overlap is zero by construction.

| File | What it is | Used for |
|---|---|---|
| `img/shop-lift.jpg` | SUV up on the two-post lift in the open bay, mechanic working underneath | Hero + `og:image` |
| `img/shop-open-bay.jpg` | Minivan at the lift with tool cart and stacked tires | "The auto side" lane |
| `img/trailer-yard.jpg` | The yard: pickup with a hitched utility trailer, carports, the `352-382-2526` shed sign | "The trailer side" lane |
| `img/shop-bays.jpg` | The red service bays — workbench, tool chests, parts shelving | Visit section |

The GBP set was eyeballed frame by frame rather than trusted to the API name-match count
(Billy's lesson). Of the ten photos, several were rejected: another company's wrapped tow
truck, customer vehicles photographed away from the shop, and a repair macro that carried a
manufacturer mark. No GPS/timestamp overlays were present on anything kept.

One judgment call worth knowing before the call: the hero frame has a small **Interstate
Batteries** dealer sign visible in the background. It was kept because it is the shop's own
dealer signage on the shop's own premises (their sign reads "SOLD HERE"), it is incidental
rather than the subject, and it sits under the hero scrim. Easy to swap if he dislikes it.

## Build notes

- **Fonts:** Blaka Hollow (display, live-verified on `fonts.googleapis.com/css2`) + Jost (body).
  Blaka Hollow is deliberately restrained — it appears only as the `CHAZ` shop-sign wordmark in
  the header and footer, never in headings or body copy.
- **Palette:** shop white + trailer steel (`#2C3A46`) with a hitch-red chip (`#D5292F`).
  Deliberately differentiated from the same-town sibling `homosassa-tire-auto`, whose
  citrus-orange-on-warm-paper look is taken, and kept clear of the existing tool-red and
  pit-red auto sites. The dark galvanized-steel band is this site's structural signature.
- **Structure** also differentiates from the Homosassa sibling: a two-lane split (auto /
  trailer as co-equal panels) → integrity story → four review signals → reviews → visit,
  rather than the sibling's services / fleet / reviews / visit spine.
- Reviews render as a **2-column desktop grid**, 1 column on mobile. Quotes are verbatim,
  attributed first name + last initial, with no dates. Google handles (`Kittyvibe`,
  `JustHavinFun`) are shown as-is since they have no surname. The 4.9 × 181 aggregate is
  presented as data, never styled as a quote.
- No contact form, no fixed bottom call bar. Phone and SMS CTAs only.
- Scroll reveals are JS-gated and the page is fully readable with JavaScript off. All motion
  respects `prefers-reduced-motion`.
- JSON-LD `AutoRepair` with address, phone, hours and aggregate rating. Exactly one
  "Website by Wilson Innovations" footer credit.

## Call items for Wilson

1. **Loki the shop dog.** Named warmly in a review ("make sure you say hi to Loki while
   you're there") and given a small card on the page — quote only, **no photo**, because
   there is no real photo of Loki in the GBP set. *Ask for one.* A genuine Loki photo is the
   single easiest upgrade to this page and it is a brand asset most shops would kill for.
2. **The trailer lane is under-described on purpose.** Their banner says
   `TRAILER PARTS & SERVICE` and that is all the evidence there is, so the page says only
   that plus boat/utility trailers. **Get the actual trailer service list from Mike** —
   bearings, axles, lights, brakes, couplers, rewiring, whatever he does. This section is
   built to expand and it is the biggest differentiator he has against every other shop in
   Citrus County.
3. **The integrity story is the pitch.** The featured review is someone who lives an hour
   away, broke down near closing, and could never become a repeat customer — and they
   assessed it anyway, said the car was safe, and quoted fair. Lead the call with it.
   That review is the whole brand.
4. **He has no website at all** and every obvious domain was free at enrichment. Re-check at
   call time.
5. **Ask before the "Mike" framing hardens.** He is evidenced by shirt patch and reviews but
   is not claimed as the owner on the page. Confirm who owns the shop and who to feature.
6. One GBP photo is a customer selfie with Mike in front of the trailer banner. It is a
   great, warm shot and was left off the demo because it shows an identifiable customer.
   Worth asking whether he wants it used.
7. A sign in one bay photo reads "We will be closed the last Saturday of every month." Not
   put on the page because it may be stale — **confirm, then add it to the hours block.**
8. Reviews mention they will send someone to pick a customer up at home. Confirm whether
   that is a standing service or a one-off favor before it gets promoted harder.
