# Raw site check — 2026-11-30

## Network access attempts (all failed)

### curl, apex, with required UA + cache-buster
```
curl -sL -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) ... Chrome/126.0.0.0 Safari/537.36" \
  "https://paramountnutra.com/?v=13793"
HTTP:000 TIME:0.007406s SIZE:0
```
Verbose shows the cause unambiguously:
```
> CONNECT paramountnutra.com:443 HTTP/1.1
< HTTP/1.1 403 Forbidden (agent proxy: no rule or network setting allows this host)
< Connection: close
* CONNECT tunnel failed, response 403
```
Fail time 0.007s = refused at the local proxy (127.0.0.1:35849), never left the container.

### Other targets
| Target | Result |
|---|---|
| `https://www.paramountnutra.com/` | HTTP 000 (same 403 CONNECT) |
| `https://paramountnutra.com/sitemap.xml` | HTTP 000 (same 403 CONNECT) |
| `WebFetch https://paramountnutra.com/sitemap.xml` | `getaddrinfo ENOTFOUND` (restricted resolver) |
| `https://api.github.com` (control) | **HTTP 200** |

Control host returns 200 in the same session => egress policy scoped to host, not a
general network outage and not the origin refusing us.

### Environment state (get_environment)
```
environment_id: env_01FyH7antgYk3V57NV53s39W
name: "Melanin Fit"   scope: personal   is_current: true   editable_by_you: true
network: { type: limited, allow_mcp_servers: true,
           allow_package_managers: true, allowed_hosts: [] }
```
`allowed_hosts` is still **empty**. Unchanged from 2026-11-09, 11-16, 11-23.
`update_environment` was attempted on 2026-11-09 and 2026-11-23 and refused both times:
the change renders an approval card and a scheduled run has no one to tap it. Not retried
this week — the refusal is structural, not transient.

## Index probe (WebSearch) — only data source available

Query `Paramount Nutra Stony Brook supplement contract manufacturer` (extended mode)
surfaced 5 own-domain URLs:

| URL | SERP title | Len |
|---|---|---|
| `/` | Paramount Nutra: Supplement Contract Manufacturer … | >60 (truncating) |
| `/contact/` | Request a Supplement Manufacturing Quote | 40 |
| `/faq/` | Supplement Manufacturing FAQ — MOQs, Timelines, Process | 54 |
| `/service-area/` | Areas We Serve | 14 |
| `/protein-powder-manufacturing/` | Protein Powder Contract Manufacturing | 37 |

5 URLs, 5 distinct titles, 0 collisions. All five titles byte-identical to those recorded
2026-11-23 => no cannibalization regression in the observable subset.

Two earlier queries returned **zero** own-domain results:
- `paramountnutra.com "gummy vs capsule" OR "what cGMP actually means" blog`
- `"Paramount Nutra" blog supplement manufacturing insights posts`

The third query then returned 5 own-domain URLs. Conclusion: the two empty results are
**method variance in the search backend, not evidence the site or blog deindexed.**
Last week's 13-URL enumeration could not be reproduced this week; that is a limit of the
probe, not a measured change. Do not read it as a regression.

### New fact this week
`/contact/` states the service area is **worldwide**, which conflicts with "six facilities
across North America" (`/service-area/`, `/health-and-wellness-brands/`) and with
"US and Canada" elsewhere. Adds a fourth row to the standing claim-inconsistency list
(facility count/ownership, stock-range description, two live phone numbers).

### Overdue posts
Neither `/gummy-vs-capsule/` nor `/what-cgmp-actually-means/` surfaced on any query.
Consistent with 2026-11-23's strong negative evidence. Still not independently confirmable
without HTML or WP access.

## Checks that remain impossible
`gform_3` on 15 URLs · `gform_wrapper` on `/contact/` · Launch-Guide PDF 200 ·
`generate_lead` · `G-XK72PDD5T8` · `Made in cGMP-Certified` · `What Our Clients Say` ·
HTTP statuses · redirect chains · meta descriptions · response time · payload size ·
sitemap contents · post dates.

All require fetching HTML from the blocked host. 126 days, 18 reports, zero measurements.
