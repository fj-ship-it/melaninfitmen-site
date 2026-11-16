# Raw probe log — 2026-11-16

## Egress / reachability
curl -sS -A "<chrome UA>" https://paramountnutra.com/?v=$RANDOM
  -> curl: (56) CONNECT tunnel failed, response 403 ; http=000 time=0.307s
curl -sS -A "<chrome UA>" https://www.paramountnutra.com/?v=$RANDOM
  -> curl: (56) CONNECT tunnel failed, response 403 ; http=000 time=0.226s
curl -sS https://api.github.com  (control)
  -> http=200

WebFetch https://paramountnutra.com/sitemap.xml
  -> getaddrinfo ENOTFOUND paramountnutra.com (sandbox resolver refuses non-allowlisted hosts)

getent hosts paramountnutra.com  -> no resolve
getent hosts api.github.com      -> 140.82.113.6   (control resolves)

agent-proxy status: recentRelayFailures includes paramountnutra.com:443
  kind=connect_rejected, detail="gateway answered 403 to CONNECT (policy denial or other refusal)"

## Environment configuration (direct read, not inference)
get_environment -> env_01FyH7antgYk3V57NV53s39W "Melanin Fit"
  network.type           = "limited"
  network.allowed_hosts  = []            <-- empty, 16th consecutive week
  allow_package_managers = true
  allow_mcp_servers      = true
  editable_by_you        = true
  has_setup_script       = false
Other envs on account: env_01MtqrdggU5PxSC3teC18wpj "ClaudeCode", env_01Ajztax4A7ikTffizCnNa4U "Default"

## Search-index probes (WebSearch; indirect, does NOT touch the host)
Query "site:paramountnutra.com" -> returned ZERO paramountnutra.com URLs.
  NOTE: this is a tool limitation, not a finding. The site: operator is not honored
  by this search backend. Disproved immediately by the next query.

Query "Paramount Nutra Stony Brook NY supplement contract manufacturer" -> LIVE URLs confirmed:
  https://paramountnutra.com/                              "Paramount Nutra: Supplement Contract Manufacturer ..."
  https://paramountnutra.com/service-area/                 "Areas We Serve"
  https://paramountnutra.com/protein-powder-manufacturing/ "Protein Powder Contract Manufacturing"
  https://paramountnutra.com/contact/                      "Request a Supplement Manufacturing Quote"
  https://paramountnutra.com/faq/                          "Supplement Manufacturing FAQ - MOQs, Timelines, Process"
  NAP from index: 2168 Nesconset Hwy, Stony Brook NY 11790; (631) 259-6996 / (888) 904-6977;
  info@paramountnutra.com; "responds to quote requests within one business day"; claims 16+ yrs, six facilities.
  Two phone numbers both in circulation -> possible NAP inconsistency, unverifiable from here.

Query "paramountnutra.com gummy vs capsule manufacturing blog" -> no Paramount URL.
  SERP held by: vitaquest.com/gummies-vs-capsules/, blog.lyfegroup.com, grove.co, ancientnutrition.
Query "paramountnutra.com cGMP what it actually means" -> no Paramount URL.
  SERP held by: naturalproductsinsider, nutrabio, pharmuni, superiorsupplementmfg, supplysidesj.

## NOT MEASURED THIS WEEK (host unreachable — all require live HTML)
gform_3 presence on 5 money pages + 10 blog posts; gform_wrapper on /contact/;
PDF 200 check; generate_lead + G-XK72PDD5T8 snippet; "Made in cGMP-Certified";
"What Our Clients Say"; sitemap crawl (status/title/meta); duplicate-title check;
response time + transfer size.
