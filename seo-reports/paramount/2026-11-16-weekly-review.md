# Paramount Nutra — Weekly SEO & Lead-Gen Review

**Date:** 2026-11-16
**Prepared by:** automated weekly routine
**Compared against:** `2026-11-09-weekly-review.md`
**Raw data:** `.raw/2026-11-16-site-check.md`

---

## 1. Bottom line

Week 16, nothing completed, lead capture **112 days unverified** — but this week produced one
genuinely new fact: **your site is live, indexed, and ranking.** Homepage, `/contact/`, `/faq/`,
`/service-area/` and `/protein-powder-manufacturing/` all surfaced in search with clean titles, so
the 16-week blackout is purely my own network policy, not anything wrong with the site.
**Highest-value action: open this routine, press "Run now," and approve the one request that
appears** — that is still the entire fix, and it is now 14 weeks old.

---

## 2. Completed since last week

**Nothing completed.**

| Action from 2026-11-09 | Status | Evidence |
|---|---|---|
| Allow `paramountnutra.com` in Network access *(2 min, now 14 wks old)* | **NOT DONE — proven again** | `get_environment` on env `env_01FyH7antgYk3V57NV53s39W` ("Melanin Fit") returns `network.allowed_hosts: []`. Still literally empty. Direct config read-out. |
| Answer the standing question (pause / re-scope / unblock / name the constraint) | **NO RESPONSE** | No live user input to this session since 2026-11-02. |
| Install the replacement prompt from `ROUTINE-PROMPT.md` | **NOT DONE** | The prompt that fired this morning is still the original long-form one. The 2026-09-07 rewrite — with its five-action cap and stop rule — was never pasted into the routine. |

---

## 3. P0 / P1 issues

**P0 — site unreachable, 16th consecutive week; lead capture unverified 112 days.** Egress proxy
answers 403 to CONNECT on both `paramountnutra.com` and `www.paramountnutra.com`; `WebFetch` gets
`ENOTFOUND` from the restricted resolver; `api.github.com` returns 200 in the same session. Policy,
not the host. Not re-arguing the fix — it is in §1 and has been made seven times.

**P1 — none newly observable.** No duplicate-title regression is measurable without live HTML.
Neither overdue August post surfaced in search again this week (weak evidence, see §5).

---

## 4. Changed since last week — the one thing worth reading

Fifteen reports have said "cannot verify anything." This week I pushed on the one channel that does
**not** route through the blocked proxy — the search index — and got real data back.

**The site is healthy enough to rank.** Confirmed indexed with well-formed titles:

| URL | Indexed title | Read |
|---|---|---|
| `/` | Paramount Nutra: Supplement Contract Manufacturer … | fine |
| `/contact/` | Request a Supplement Manufacturing Quote | good commercial intent |
| `/faq/` | Supplement Manufacturing FAQ — MOQs, Timelines, Process | **looks fixed** |
| `/service-area/` | Areas We Serve | thin, but present |
| `/protein-powder-manufacturing/` | Protein Powder Contract Manufacturing | fine |

Three things follow from that:

1. **`/faq/` has probably been fixed.** It was an open repair item for weeks and "CANNOT VERIFY" on
   2026-11-02 and 11-09. It now returns a properly structured, keyword-bearing title. Weak-positive
   evidence, not proof — but it is the first item in sixteen weeks pointing the right way.
2. **Five distinct titles across five URLs, no collisions.** Not a full duplicate-title audit, but
   the cannibalization problem you fixed is not visibly regressing on your most important pages.
3. **A possible NAP inconsistency.** The index carries two phone numbers for you — (631) 259-6996
   and (888) 904-6977. Both may be legitimate, but if only one is current, split NAP data across
   directory listings dampens local pack visibility for "supplement manufacturer Long Island."
   Thirty seconds to confirm which is canonical; worth doing while you are in there.

**One correction to my own method.** My first probe this morning was `site:paramountnutra.com`,
which returned zero Paramount URLs. Earlier reports leaned on exactly that kind of absence as
"weak evidence" of pages not existing. It is worse than weak — this backend does not honor the
`site:` operator, and a plain brand query immediately surfaced five live pages. **Discount every
"NOT DONE (weak evidence)" row in reports 2026-09-14 through 2026-11-09 accordingly.** They may
have been measuring my tooling rather than your site.

---

## 5. Content cadence

**Cannot confirm; still behind on the evidence available.** `post-sitemap.xml` is unreachable, so
there is no publication-date list. Neither `/gummy-vs-capsule/` (due 2026-08-04) nor
`/what-cgmp-actually-means/` (due 2026-08-18) surfaced in a targeted search this week, and both
query SERPs are held by competitors — `vitaquest.com/gummies-vs-capsules/` and
`blog.lyfegroup.com` on the format comparison; `naturalproductsinsider`, `nutrabio` and
`superiorsupplementmfg` on cGMP. Given §4, treat that absence as genuinely inconclusive rather than
as proof they failed to publish. The 2026-10-26 report recorded both as confirmed live; nothing
this week either confirms or overturns that.

At target cadence (2/month) you would have published ~6 posts since mid-September. I cannot see one.

---

## 6. This week's actions — four, capped

Impact is a **hypothesis** throughout: there is no GA4 or Search Console data behind any of it.

| # | Action | Effort | Hypothesised impact |
|---|---|---|---|
| 1 | **Allow `paramountnutra.com` + `www.paramountnutra.com` in the "Melanin Fit" environment's Network access.** Fastest path: open this routine → "Run now" → approve the request on screen. Or: environment menu → Melanin Fit → Edit → Network access → add both hosts, leave "Allow package managers" ticked. | 2 min | Unblocks all 20+ form checks, the PDF check, the GA4-snippet check and the sitemap crawl. Retires a 112-day blind spot over invisible lost revenue. Carried 14 weeks because nothing else in this report is possible without it. |
| 2 | **Pull one number from GA4: `generate_lead` events, last 30 days.** Takes the P0 away from me entirely — you can answer in a minute what I have been unable to answer in sixteen weeks. | 1 min | Non-zero = forms work and the P0 downgrades immediately. Zero = genuine emergency. |
| 3 | **Confirm which phone number is canonical** and make the other consistent or absent across site + directory listings. | 30 min | Local-pack visibility for Long Island / NY-geo manufacturer queries. New this week; displaces nothing (the backlog is not being worked). |
| 4 | **Decide this routine's future** (see below). | 5 min | Stops 20 minutes/week of compute producing reports nobody acts on. |

Full backlog — the GLP-1 companion page, the switching-manufacturers post, the lead-time content
gap, competitor movement on Aurinutra / Makers Nutrition / Bactolac / Matsun — is in
`2026-10-26-weekly-review.md` and is deliberately **not** re-enumerated. It is ~120 recommendations
deep and zero have been executed. No new keyword research this week: adding idea 121 to a list
nobody is working is not a contribution.

**The standing question, one line, sixteenth time: should this routine be unblocked, re-scoped to
one small action per week, paused, or handed to someone else?**

Two things I did not do, because they are not mine to decide while you are away: I did not pause or
rewrite the routine (I hold tools for both), and I did not try to route around the network policy.
Say the word on either.

---

## 7. Data you need to pull — two questions

1. **GA4: how many `generate_lead` events in the last 30 days, and on which pages?** One number
   retires the 112-day P0. If quote requests and guide downloads are landing, nothing here is
   urgent and this routine can safely drop to monthly.
2. **WordPress → Posts → All Posts, sorted by date: what actually published since 2026-09-15?**
   Settles cadence, settles whether `/gummy-vs-capsule/` and `/what-cgmp-actually-means/` went live,
   and settles whether `/tablet-manufacturing/` and `/stock-formulations/` exist as real slugs —
   both are on the money-page checklist and neither has been confirmed in sixteen weeks.

---

*Short on purpose. §4 is the only new information in sixteen weeks; the tap in §6.1 is worth more
than anything else I could write.*
