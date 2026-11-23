# Raw site check — 2026-11-23

## Direct access attempts (all failed)

```
curl https://paramountnutra.com/?v=$RANDOM      -> curl: (56) CONNECT tunnel failed, response 403
curl https://www.paramountnutra.com/?v=$RANDOM  -> curl: (56) CONNECT tunnel failed, response 403
curl https://api.github.com                     -> HTTP:200 TIME:0.039s   (control host, same session)
WebFetch https://paramountnutra.com/sitemap.xml -> getaddrinfo ENOTFOUND paramountnutra.com
```

Conclusion: egress policy, not the host. Control host resolves and returns 200 in the
same session; the restricted resolver does not even resolve paramountnutra.com.

## Environment config (direct read, not inferred)

`get_environment` -> env `env_01FyH7antgYk3V57NV53s39W` ("Melanin Fit")
```
network.type           = limited
network.allowed_hosts  = []          <-- still literally empty, week 17
editable_by_you        = true
is_current             = true
```

## Fix attempt this run

`update_environment` add_allowed_hosts [paramountnutra.com, www.paramountnutra.com]
-> REFUSED: "needs a person's approval, and nobody is present on this routine run".
Not retried. This is the documented behaviour for an unattended scheduled run: the
allowlist edit cannot be self-approved, by design.

## Indexed-URL enumeration (search index — the one channel that works)

Five brand/slug queries. SERP-displayed titles; note engines sometimes rewrite titles,
so treat these as strong-but-not-canonical.

| URL | Indexed title | chars |
|---|---|---|
| / | Paramount Nutra: Supplement Contract Manufacturer … (truncated in SERP) | >60 |
| /contact/ | Request a Supplement Manufacturing Quote | 40 |
| /faq/ | Supplement Manufacturing FAQ — MOQs, Timelines, Process | 54 |
| /blog/ | Supplement Manufacturing Insights | 33 |
| /gallery/ | Inside Our Facilities — Production Gallery | 42 |
| /service-area/ | Areas We Serve | 14 |
| /dietary-supplement/ | Dietary Supplement Company | 26 |
| /health-and-wellness-brands/ | Dietary Supplement Manufacturing for Health and Wellness Brands | 63 |
| /protein-powder-manufacturing/ | Protein Powder Contract Manufacturing | 37 |
| /gummy-manufacturing/ | Gummy Contract Manufacturer | 27 |
| /private-label-supplement-manufacturer/ | Private Label Supplement Manufacturer | 38 |
| /liquid-supplement-manufacturing/ | Liquid Supplement Manufacturer | 30 |
| /how-much-does-it-cost-to-manufacture-a-supplement/ | How Much Does It Cost to Manufacture a Supplement? (2026 Breakdown) - Paramount Nutra | 85 |

13 distinct URLs, 13 distinct titles, zero collisions.

Did NOT surface across any query:
- /tablet-manufacturing/   (3 targeted queries; one result explicitly: "the search did not
  surface a dedicated tablet page with details"; "homepage points to its tablet
  manufacturing services but gives few specifics")
- /stock-formulations/     (described only as homepage sections / nav items)
- /gummy-vs-capsule/       (overdue post, due 2026-08-04)
- /what-cgmp-actually-means/ (overdue post, due 2026-08-18)

## Blog index retrieval — the key methodological upgrade this week

A query against /blog/ returned the blog INDEX and enumerated its posts. It listed:
- "Supplement MOQs Explained: What Minimums to Expect by Format"
- "Private Label vs. Custom Formulation"
- "How to Start a Supplement Brand in 2026: A Manufacturer's Playbook"
and separately /how-much-does-it-cost-to-manufacture-a-supplement/ was retrieved with
body detail (per-unit price ranges, 20-40% cost drop on doubling volume).

It did NOT list /gummy-vs-capsule/ or /what-cgmp-actually-means/.

This matters: the same backend that CAN read Paramount's blog index and CAN pull body
copy from a Paramount post did not see those two. Last week their absence was
"genuinely inconclusive." This week it is strong negative evidence.

## Stale public asset found (new)

https://paramountnutra.com/wp-content/uploads/2023/11/Stock_Gummies-2022-Paramount-Nutra.pdf
Indexed, publicly crawlable, carries 2022 stock-gummy price tiers:
5,000 bottles @ $5.33 / 12,000 bottles @ $5.03. Over three years old.

## Claim inconsistencies visible in index snippets

- "six facilities across North America" (/service-area/, /health-and-wellness-brands/)
  vs "cGMP-certified, FDA-registered PARTNER facilities" (homepage, /gummy-manufacturing/,
  /private-label-supplement-manufacturer/). Owned vs partner is unclear.
- /faq/ describes the stock range as "mainly extensive liquid stock formulations";
  homepage lists stock gummies, capsules and tablets too.
- Two phone numbers still both live: (631) 259-6996 and (888) 904-6977. Carried from
  2026-11-16.

## NOT verifiable this week (unchanged, 119 days)

gform_3 presence on 15 URLs; gform_wrapper on /contact/; the Supplement-Launch-Guide-2026.pdf
HTTP status; generate_lead snippet; G-XK72PDD5T8; "Made in cGMP-Certified"; "What Our
Clients Say"; sitemap completeness; meta descriptions; redirect chains; response time;
payload size.
