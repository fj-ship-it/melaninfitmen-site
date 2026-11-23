# Paramount Nutra — Weekly SEO & Lead-Gen Review

**Date:** 2026-11-23
**Prepared by:** automated weekly routine
**Compared against:** `2026-11-16-weekly-review.md`
**Raw data:** `.raw/2026-11-23-site-check.md`

---

## 1. Bottom line

Still no network access to the site, so lead capture is **119 days unverified** — but the
search-index method matured this week and retired most of the uncertainty around it:
**13 URLs confirmed live, 13 distinct titles, no cannibalization regression, and 3 of your
5 money pages confirmed indexed.** The two August posts are now very likely genuinely
unpublished, not merely invisible to me. **Highest-value action this week is not the network
fix — it is publishing `/gummy-vs-capsule/` and `/what-cgmp-actually-means/`, which have been
sitting unpublished for 15 and 13 weeks and need no tooling from me at all.**

---

## 2. P0 / P1 issues

**P0 — lead-capture integrity still unverified, 17th consecutive week (119 days).**
Egress proxy returns `403` to CONNECT on both `paramountnutra.com` and
`www.paramountnutra.com`; `WebFetch` gets `ENOTFOUND` from the restricted resolver;
`api.github.com` returns `200` in the same session. Policy, not the host. The environment
`env_01FyH7antgYk3V57NV53s39W` ("Melanin Fit") still reports `allowed_hosts: []`.

I attempted the fix directly this run. `update_environment` was **refused**: it requires a
person's approval and nobody is present on a scheduled run. That is by design, and I did not
retry or route around it. **A human can clear this in about two minutes:** start this routine
with **"Run now"** and approve the request that appears, or add both hosts under the
environment's Network access settings. Until then, nothing in §1 of the routine brief —
`gform_3` on 15 URLs, the quote form, the Launch-Guide PDF, `generate_lead`, `G-XK72PDD5T8`,
the two homepage trust strings — can be checked by me at all.

**P1 — both August posts are now very likely never published.** Upgraded from "inconclusive"
last week on much better evidence. A query this week returned Paramount's **blog index** and
enumerated its posts: `/supplement-moqs-explained/`, `/private-label-vs-custom-formulation/`
and `/how-to-start-a-supplement-brand/` all appear; a separate query pulled body copy out of
`/how-much-does-it-cost-to-manufacture-a-supplement/`. The same backend that can read your
blog index and your post bodies **does not see `/gummy-vs-capsule/` or
`/what-cgmp-actually-means/`.** Last week I called that absence inconclusive. It is not any
more. Check WordPress → Posts for two stuck drafts or missed scheduled publishes.

**P1 — `/tablet-manufacturing/` and `/stock-formulations/` did not surface on any of three
targeted queries**, while the other three money pages did. One result said plainly that no
dedicated tablet page with details surfaced, and that stock formulas "appear only in the
site's navigation." Two readings: the pages don't exist as real indexed URLs, or they exist
and are too thin to rank for their own names. Either is a problem for pages on your
money-page checklist. Confirm the slugs exist in WordPress.

**P2 — three-year-old pricing is publicly indexed.** New find:
`/wp-content/uploads/2023/11/Stock_Gummies-2022-Paramount-Nutra.pdf` is crawlable and carries
2022 stock-gummy tiers (5,000 bottles @ $5.33, 12,000 @ $5.03). A founder can find your 2022
prices via search and anchor a negotiation to them, or assume they're current and bounce when
quoted today's number. Either noindex it or replace it with a current gated catalog (see §6.3).

---

## 3. Changed since last week

| | 2026-11-16 | 2026-11-23 |
|---|---|---|
| URLs confirmed live | 5 | **13** |
| Money pages confirmed | 0 of 5 | **3 of 5** (gummy, private-label, liquid) |
| Blog posts confirmed | 0 | **4** + blog index |
| Duplicate titles | not measurable | **0 collisions across 13 titles** |
| August posts | "genuinely inconclusive" | **strong negative evidence** |
| Network fix | asked, not done | **attempted directly, refused — no human present** |

Three things genuinely changed:

1. **The cannibalization fix is holding.** 13 URLs, 13 distinct titles, zero collisions. That
   was the major problem you fixed, and the regression check it most needed is now as close to
   clean as I can get without HTML.
2. **`/faq/` is confirmed repaired, not just probably.** Title reads
   "Supplement Manufacturing FAQ — MOQs, Timelines, Process," and a result this week cited its
   body content. Close that repair item.
3. **Competitor movement worth reacting to appeared for the first time** — see §6.1 and §6.2.

Two caveats on my own method, in the spirit of last week's correction: SERP-displayed titles
are sometimes rewritten by the engine, so §4's titles are strong evidence but not canonical
HTML. And absence from search remains weaker than a 404 — it is now good evidence because the
*same queries positively surfaced sibling pages*, not because absence alone proved anything.

---

## 4. Site health table

Form presence, meta descriptions, status codes and redirect chains are **unverifiable** —
they need HTML I cannot fetch. This is index data only.

| URL | Indexed | Title | Len | Form | Title/meta OK |
|---|---|---|---|---|---|
| `/` | Y | Paramount Nutra: Supplement Contract Manufacturer … | >60 ⚠ | ? | truncating |
| `/contact/` | Y | Request a Supplement Manufacturing Quote | 40 | ? | Y |
| `/faq/` | Y | Supplement Manufacturing FAQ — MOQs, Timelines, Process | 54 | ? | Y |
| `/blog/` | Y | Supplement Manufacturing Insights | 33 | ? | Y |
| `/gallery/` | Y | Inside Our Facilities — Production Gallery | 42 | ? | Y |
| `/gummy-manufacturing/` | Y | Gummy Contract Manufacturer | 27 | ? | thin ⚠ |
| `/private-label-supplement-manufacturer/` | Y | Private Label Supplement Manufacturer | 38 | ? | Y |
| `/liquid-supplement-manufacturing/` | Y | Liquid Supplement Manufacturer | 30 | ? | thin ⚠ |
| `/tablet-manufacturing/` | **N** | — | — | ? | **P1** |
| `/stock-formulations/` | **N** | — | — | ? | **P1** |
| `/protein-powder-manufacturing/` | Y | Protein Powder Contract Manufacturing | 37 | ? | Y |
| `/service-area/` | Y | Areas We Serve | 14 | ? | **no keyword** ⚠ |
| `/dietary-supplement/` | Y | Dietary Supplement Company | 26 | ? | **vague** ⚠ |
| `/health-and-wellness-brands/` | Y | Dietary Supplement Manufacturing for Health and Wellness Brands | 63 | ? | borderline |
| `/how-much-does-it-cost-to-manufacture-a-supplement/` | Y | How Much Does It Cost…? (2026 Breakdown) - Paramount Nutra | 85 ⚠ | ? | truncating |
| `/supplement-moqs-explained/` | Y (index) | Supplement MOQs Explained: What Minimums to Expect by Format | 59 | ? | Y |
| `/private-label-vs-custom-formulation/` | Y (index) | Private Label vs. Custom Formulation | 36 | ? | Y |
| `/how-to-start-a-supplement-brand/` | Y (index) | How to Start a Supplement Brand in 2026: A Manufacturer's Playbook | 66 ⚠ | ? | borderline |
| `/gummy-vs-capsule/` | **N** | — | — | — | **P1 unpublished** |
| `/what-cgmp-actually-means/` | **N** | — | — | — | **P1 unpublished** |

The six blog posts in the routine brief that I could not probe this week
(`/protein-powder-manufacturing-standards-explained/`, `/the-importance-of-choosing…/`,
`/how-dietary-supplement-companies-are-revolutionizing-wellness/`,
`/capsule-manufacturing-company-in-north-america/`, `/boost-your-immune-system…/`,
`/your-trusted-food-supplement-manufacturer…/`) remain unconfirmed. Note that four of those
six read as consumer-facing or generic titles — when HTML access returns, they are the first
candidates to audit for founder-intent alignment, not just for form presence.

**Claim inconsistencies to fix while you're in there:** "six facilities across North America"
(`/service-area/`, `/health-and-wellness-brands/`) vs "cGMP-certified, FDA-registered
**partner** facilities" (homepage, gummy, private-label). A founder doing diligence will read
that as evasive. Also `/faq/` calls the stock range "mainly extensive liquid stock
formulations" while the homepage advertises stock gummies, capsules and tablets. And the two
phone numbers — (631) 259-6996 and (888) 904-6977 — are still both live.

---

## 5. Content cadence

**Behind. Materially, and now with evidence rather than speculation.**

Confirmed published, dates not visible from the index (no `post-sitemap.xml` access):
`/how-much-does-it-cost-to-manufacture-a-supplement/`, `/supplement-moqs-explained/`,
`/private-label-vs-custom-formulation/`, `/how-to-start-a-supplement-brand/`.

| Scheduled post | Due | Status |
|---|---|---|
| `/gummy-vs-capsule/` | 2026-08-04 | **Not live — 15 weeks overdue** (absent from blog index) |
| `/what-cgmp-actually-means/` | 2026-08-18 | **Not live — 13 weeks overdue** (absent from blog index) |

At 2 posts/month you would have published roughly **7 posts since mid-August**. I can account
for none newer than that cohort of four, and the two that were explicitly scheduled are both
missing from your own blog index. Treat cadence as **stopped, not slipping.**

The good news: both overdue posts are high-intent and both now have a concrete hook from this
week's research (§6.1, §6.4), so they are worth more today than when they were scheduled.

---

## 6. This week's recommended actions — five, capped, ranked by impact ÷ effort

Impact is a **hypothesis** throughout. There is still no GA4 or Search Console data behind any
of it.

### 6.1 — Publish `/gummy-vs-capsule/`, and widen it to lead with GLP-1 companion formats
**Effort: low (post is presumably drafted).** **Impact: high.**
This is the highest ratio on the list because the hard part is allegedly already done. Two
reasons to do it this week specifically:
- A 2026-11-19 trade piece covers weight-loss companion supplements targeting satiety, glucose
  spikes and side effects — the category is hot *right now*, and format choice (gummy vs
  capsule vs liquid shot) is the first question those founders face.
- Your own cost post already contains the gummy-vs-capsule economics ($2.50–6.00 per 60-ct
  capsule bottle vs $4.50–9.00 gummy; 20–40% per-unit drop on doubling volume). Publishing the
  format comparison and cross-linking the two gives you a real internal cluster instead of two
  orphans. Add a CTA to `/gummy-manufacturing/` and `/liquid-supplement-manufacturing/`.

### 6.2 — Build a GLP-1 / weight-loss companion manufacturing page
**Effort: medium (one new money page).** **Impact: high. This is the competitor-movement item.**
**ANJAC has launched a productized "GLP-1 Companion platform"** spanning formulation and
manufacturing — a contract manufacturer packaging this as a named service line. Ingredient
suppliers are shipping companion actives (HTBA's Leanara for lean muscle; an Arla
beta-lactoglobulin companion shot), and finished-goods brands launched through Q3–Q4 2026
(Protocol for Life Balance's GLP-1 Metabolic Support; Lean On, 2026-11-03; Smidge's five-SKU
companion bundle, 2026-09-29). Those brands all needed a manufacturer, and you have **zero
pages on the category.** Search intent is commercial and unambiguous: a founder searching
"GLP-1 companion supplement manufacturer" is looking to place a run, not to read. You already
make capsules, gummies, powders and liquid shots — the whole companion format set. Lead with
muscle-preservation and satiety stacks, name the formats, and put `gform_3` on it.

### 6.3 — Build a "switching supplement manufacturers" page, and kill the 2022 PDF
**Effort: medium.** **Impact: high, and uniquely well-timed.**
Highest-intent query class in this whole space: a founder searching "how to transfer my formula
to a new manufacturer" already has a selling product and an unhappy relationship. There is no
education gap to close and no trust to build from scratch — they are shopping. Two reasons the
timing is unusually good:
- **The market just created a wave of them.** Icelandirect acquired SOMA LABS (NJ) in March
  2026; Kingdomway acquired National Vitamin Company in February 2026. Acquired manufacturers
  mean disrupted accounts and founders actively looking.
- **Your Long Island competitive set thinned.** ABH Pharma moved its HQ off Long Island to
  Largo, FL in July 2025, which orphans local accounts and vacates local-intent queries.
The SERP is held by thin vendor blogs and the questions are answerable and concrete: who owns
the formula, how to document specs independently, the 4–6 week transfer timeline, and running
both manufacturers in parallel to avoid a stockout. Answer those four honestly and you will
outrank the incumbents. **Do the PDF cleanup in the same pass:** noindex
`Stock_Gummies-2022-Paramount-Nutra.pdf` and, if you want the lead, replace it with a current
stock-formula catalog behind `gform_3` — a live catalog download is a better lead magnet than
a stale price sheet is a liability.

### 6.4 — Publish `/what-cgmp-actually-means/` with FAQ schema, and fix the thin titles
**Effort: low.** **Impact: medium.**
Also presumably drafted. cGMP is your central trust claim and the word appears on nearly every
page — including the homepage trust line — with no page explaining it. Publish it, mark it up
with FAQ schema, and link it from `/faq/` and `/gummy-manufacturing/`. While you are in the
editor, three title fixes worth five minutes each: `Gummy Contract Manufacturer` (27 chars) and
`Liquid Supplement Manufacturer` (30) are leaving half the title tag unused — add the
qualifier founders actually search ("Private Label & Custom, Low MOQ"); `Areas We Serve` (14)
carries no keyword at all; and `Dietary Supplement Company` on `/dietary-supplement/` reads
like a consumer page and is the one title in your set that risks soft-cannibalizing the
homepage. Consider whether `/dietary-supplement/` and `/health-and-wellness-brands/` should be
consolidated — they overlap each other and the homepage.

### 6.5 — Publish your MOQ and lead-time numbers on `/faq/` and the money pages
**Effort: low.** **Impact: medium, possibly higher than I can estimate.**
Every competitor source I pulled this week quotes concrete figures — Smartnutras 1,000 60-ct
bottles for stock gummies and 500 for capsules; SMP Nutra 150,000–300,000 pieces or
2,500–5,000 bottles custom; others 2,500 stock / ~8,333 custom gummies. The spread across the
industry is enormous (500 to 300,000+ units), which is exactly why founders search for the
number and why the page that states it plainly wins the click. Your `/private-label-…/` page
currently says only that minimums are "typically lower" and cites 4–8 week timelines; no
actual MOQ appeared anywhere in my results. One competitor is already running the counter-play
of warning that advertised "low minimums" mean low *per SKU* — so state yours per SKU and per
format and you take that objection off the table. This also strengthens
`/supplement-moqs-explained/`, which is already indexed and already targeting the query.

**Deliberately not re-enumerated:** the ~120-item backlog from `2026-10-26-weekly-review.md`.
Nothing in it has been executed. Adding to it is not a contribution.

**The standing question, seventeenth time: should this routine be unblocked, re-scoped to one
small action per week, paused, or handed to someone else?** I did not pause or rewrite it, and
I did not try to route around the network policy — neither is mine to decide while you are away.

---

## 7. Data the human needs to pull

Four questions. The first two retire the P0 and the P1 and need about three minutes between them.

1. **GA4 → Events, last 30 days: how many `generate_lead` events, and on which pages?**
   One number retires a 119-day blind spot. Non-zero means the forms work and the P0 downgrades
   to a monitoring item immediately. Zero means a genuine revenue emergency that has been
   running for four months.
2. **WordPress → Posts → All Posts, filtered to Drafts and Scheduled: are
   `/gummy-vs-capsule/` and `/what-cgmp-actually-means/` sitting there unpublished?**
   I now have strong evidence they are. If a scheduled publish failed silently, check whether
   WP-Cron is firing at all — that would also explain any other missed schedule since August.
3. **WordPress → Pages: do `/tablet-manufacturing/` and `/stock-formulations/` exist as
   published pages, and do they carry Gravity Form 3?** They are on your money-page checklist
   and have never once been confirmed in 17 weeks. If they exist but are thin, that explains
   why they don't rank for their own names.
4. **Search Console → Performance, last 3 months vs previous 3: which queries gained and lost
   impressions, and does `/contact/` appear as a landing page for any commercial query?**
   Specifically: are you getting impressions for anything in the GLP-1 companion or
   "switching manufacturers" clusters already? If you are, §6.2 and §6.3 move from hypothesis
   to confirmed demand, and they jump to the top of the list.

---

*The network block is real and unchanged, but it is no longer the whole story: §4 and §5 are
built on actual index data, and the three actions in §6.1–6.3 need nothing from me to execute.*
