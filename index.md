---
okf_version: "0.2"
---
# NDSS Network Knowledge Plane

Knowledge extracted by the scheduled agent loop and reviewed through pull requests. Each domain page lists facts, rules, practices, decisions, data definitions, lessons and issues, each with sources, confidence and review status.

| Domain | Scope | Entries | Approved | Disputed | Open questions |
| --- | --- | --- | --- | --- | --- |
| [[METRO]] | Metro (access GEA, backhaul, metro aggregation) | 40 | 0 | 0 | 46 |
| [[CDN]] | Content Delivery Network (caches, CDN aggregation, offload) | 26 | 0 | 0 | 27 |
| [[SC]] | SuperCore (national backbone, core refresh) | 29 | 0 | 0 | 27 |
| [[POP]] | Point of Presence (TA, BNG, PR, AR at PoP sites) | 31 | 0 | 0 | 27 |
| [[PNT]] | Peering and Transit (PNI, IXP, transit contracts) | 36 | 0 | 0 | 27 |
| [[MOBILE]] | Mobile (mobile network; joining NDSS, may have no data yet) | 3 | 0 | 0 | 2 |
| [[SHARED]] | Shared (applies to all domains) | 76 | 0 | 0 | 80 |

Open questions across all domains: **236**. Answer them in the open pull request.

- [[log]]: what each run changed
- [[sources]]: source systems the agents read
- `kb/`: the same knowledge as JSON lines, for other agents
