---
okf_version: "0.2"
---
# NDSS Network Knowledge Plane

Knowledge extracted by the scheduled agent loop and reviewed through pull requests. Each domain page lists facts, rules, practices, decisions, data definitions, lessons and issues, each with sources, confidence and review status.

| Domain | Scope | Entries | Approved | Disputed | Open questions |
| --- | --- | --- | --- | --- | --- |
| [[METRO]] | Metro (access GEA, backhaul, metro aggregation) | 51 | 0 | 2 | 14 |
| [[CDN]] | Content Delivery Network (caches, CDN aggregation, offload) | 29 | 0 | 0 | 0 |
| [[SC]] | SuperCore (national backbone, core refresh) | 38 | 0 | 0 | 3 |
| [[POP]] | Point of Presence (TA, BNG, PR, AR at PoP sites) | 23 | 0 | 0 | 1 |
| [[PNT]] | Peering and Transit (PNI, IXP, transit contracts) | 29 | 0 | 0 | 2 |
| [[MOBILE]] | Mobile (mobile network; joining NDSS, may have no data yet) | 2 | 0 | 0 | 0 |
| [[SHARED]] | Shared (applies to all domains) | 65 | 0 | 0 | 12 |

Open questions across all domains: **32**. Answer them in the open pull request.

- [[log]]: what each run changed
- [[sources]]: source systems the agents read
- `kb/`: the same knowledge as JSON lines, for other agents
