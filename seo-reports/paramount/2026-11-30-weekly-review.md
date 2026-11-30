# Paramount Nutra — Weekly SEO & Lead-Gen Review

**Date:** 2026-11-30
**Prepared by:** automated weekly routine
**Compared against:** `2026-11-23-weekly-review.md`
**Raw data:** `.raw/2026-11-30-site-check.md`

---

## 1. Completed since last week

**Nothing completed.**

Last week's five actions, with evidence:

| Action | Status | Evidence |
|---|---|---|
| 6.1 Publish `/gummy-vs-capsule/` | **NOT DONE** | Absent from every index probe this week |
| 6.2 Build GLP-1 companion page | **CANNOT VERIFY** | Needs HTML; no such URL surfaced |
| 6.3 "Switching manufacturers" page + noindex 2022 PDF | **CANNOT VERIFY** | Needs HTML |
| 6.4 Publish `/what-cgmp-actually-means/` + fix thin titles | **NOT DONE** | Post absent; the 5 titles I can see are byte-identical to last week, so no title edits shipped |
| 6.5 Publish MOQ / lead-time numbers | **CANNOT VERIFY** | Needs HTML |

---

## 2. The stop rule is firing — and this is the whole report

You wrote a stop rule for this routine on 2026-09-07 (`ROUTINE-PROMPT.md`): three consecutive
reports with nothing completed and the routine stops producing analysis and asks you one
direct question instead. **This is report 18, and 18 consecutive reports have completed
nothing.** The rule has been overshot by fifteen weeks.

So I am honoring it rather than the prompt that fired. The stored routine prompt is still the
original one — it asks for seven sections and a "think hard" opportunity-research block, and it
is the exact prompt your 2026-09-07 note was written to replace. That replacement was never
applied, because the routine was created in the web UI and an agent cannot edit it. Producing a
long report this week would mean obeying a prompt you already decided was wrong. I have not
generated a new recommendation list, and I have not re-enumerated the ~120-item backlog.

**Longest-open item:** the network allowlist fix, first raised **2026-08-03** — 119 days, every
report since. **Longest-open content item:** `/gummy-vs-capsule/`, due **2026-08-04**, now
17 weeks overdue.

**Frank — should this routine be paused, re-scoped to one small action per week, or handed to
someone else?** It has consumed 18 runs and produced zero verified measurements and zero
executed actions. I cannot answer that for you, and I have not changed the schedule or the
prompt myself.

---

## 3. P0 / P1 status

**P0 — lead capture unverified for 126 days (18th consecutive report).** Egress proxy answers
`403 Forbidden (agent proxy: no rule or network setting allows this host)` to `CONNECT` on both
apex and `www`; `WebFetch` gets `ENOTFOUND`; `api.github.com` returns `200` in the same session.
Host-scoped policy, not the origin. `allowed_hosts` on environment `env_01FyH7antgYk3V57NV53s39W`
("Melanin Fit") is still `[]`.

The fix needs one human tap and takes about two minutes: open this routine, press **Run now**,
and approve the request that appears — or add `paramountnutra.com` and `www.paramountnutra.com`
under the environment's **Network access → Allowed domains** (leave *Allow package managers*
ticked). I did not retry `update_environment` this week; it was refused on 2026-11-09 and
2026-11-23 because an approval card has nobody to tap it on a scheduled run, and that refusal is
structural rather than transient.

**P1 — both August posts still not live.** `/gummy-vs-capsule/` (due 2026-08-04, 17 weeks) and
`/what-cgmp-actually-means/` (due 2026-08-18, 15 weeks). Unchanged from last week's finding.

**No new P0 or P1 appeared this week.**

---

## 4. What I could still observe

The site is **live, indexed and ranking** — five own-domain URLs surfaced with clean titles:
`/`, `/contact/`, `/faq/`, `/service-area/`, `/protein-powder-manufacturing/`. All five titles
are byte-identical to 2026-11-23, 5 distinct across 5 URLs, **zero collisions — the
cannibalization fix is still holding** in the subset I can see.

One correction to guard against: last week's probe enumerated 13 URLs and this week's reached
only 5. **That is variance in my search method, not a deindexing event.** Two queries returned
no own-domain results before a third returned five; I am not reporting a regression on that
basis, and you should not act as if traffic dropped.

One new fact: `/contact/` gives the service area as **worldwide**, which contradicts "six
facilities across North America" elsewhere on the site. That is now the fourth item on the
standing claim-inconsistency list (facility count and whether they are owned or partner, the
stock-range description, two live phone numbers).

---

## 5. Data that would retire all of this

Two questions, about three minutes together. Both have been asked for several weeks.

1. **GA4 → Events, last 30 days: how many `generate_lead` events, and on which pages?**
   One number ends a 126-day blind spot. Non-zero and the P0 becomes a monitoring item.
   Zero and it is a revenue emergency that has run for four months.
2. **WordPress → Posts, filtered to Drafts and Scheduled: are `/gummy-vs-capsule/` and
   `/what-cgmp-actually-means/` sitting there?** If a scheduled publish failed silently, check
   whether WP-Cron is firing at all — that would explain every missed schedule since August.

---

*No new recommendations this week, by your own rule. Last week's five are in
`2026-11-23-weekly-review.md` and none of them need anything from me to execute.*
