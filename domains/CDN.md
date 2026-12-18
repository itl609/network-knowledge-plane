---
type: domain
title: Content Delivery Network (caches, CDN aggregation, offload)
description: 'Reviewed knowledge for the CDN domain: facts, rules, practices, decisions, issues.'
domain: CDN
tags:
- domain/CDN
status: draft
entry_count: 26
open_questions: 27
generated:
  by: nkp/0.1
  at: '2026-12-18T12:10:46Z'
sources:
- resource: kb/CDN.jsonl
  title: Machine-readable entries
---

# CDN · Content Delivery Network (caches, CDN aggregation, offload)

> [!summary]
> The CDN domain covers cache sizing, the cda0 aggregation routers and their uplinks to SuperCore, and how cache offload feeds transit demand. Offload is the cache hit ratio, cache sizing uses a 0.88 offload target, aggregation uplinks use a 75% utilisation threshold (CDN-AGG-75), and offload days below 0.65 or affected by INC0874412 are excluded from trend fits. Links are 400G cache-facing LAGs and 1600G or 2400G SuperCore uplinks, and peaks are measured in a 20:00 to 21:15 UTC evening window. In the 6-month window no link exceeded 74.63%, but USDP run 412 forecasts 19 of 28 links breaching 75% by 2029-12, with the earliest in 2027-11 on cache-facing links at brbri and bllon, and each breach month is only flagged as AUGMENT_AGG_UPLINK rather than sized or dated. INC0874412 (21 to 23 November 2026) was caused by an eviction bug in Edge 4.18.0 that cut BLLON offload and congested Telia transit, was fixed by rollback to 4.17.3 under CHG0331190, and showed that planning had not modelled offload loss as transit demand. Open issues are uneven sc0/sc1 loading at thlon and bllon, unclear provider attribution in the brand/service-type table, synthetic-looking brand peak values that should not be used for sizing, and a hit ratio panel that reuses utilisation thresholds; entries CDN-FACT-0007 and CDN-FACT-0008 are placeholders with no content.

## Key facts and relationships

### CDN-FACT-0001 · Peacock peaks are about a third of Sky/NOW; values look synthetic

Sky and NOW rows range up to about 400 Gbps with averages of about 180-235 Gbps. Peacock rows are capped at about 120 Gbps, averaging about 57-75 Gbps. Sky and NOW values are spread almost uniformly between ranges, with similar averages across service types. This is consistent with synthetic or randomly generated data, so these values should not be used for real sizing. ^CDN-FACT-0001

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Tags:** #synthetic #data-quality #team:NPA
- **Sources:**
    - Sauron: uk_cdn_api_brand_servicetype_summary_daily.csv (`sample_pack/02_sauron/uk_cdn_api_brand_servicetype_summary_daily.csv`) — “Max peak_gbps: NOW ~399.6, Sky 399.6, Peacock 119.8; avg Peacock ~60-75 vs ~200-230 for Sky/NOW”

### CDN-FACT-0002 · INC0874412 offload drop visible as CDN fall and Telia port rise

At 18:40 UTC on 2026-11-21, utilisation on cda0.bllon Bundle-Ether10 fell from about 35% to about 22%. At the same time, utilisation on the pt0.bllon Bundle-Ether83 peer port rose from about 17% to about 27%. This is consistent with the CDN offload drop in the INC0874412 PIR, where traffic moved from the caches to transit. ^CDN-FACT-0002

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `INC0874412`, `cda0.bllon`, `pt0.bllon`, `Bundle-Ether10`, `Bundle-Ether83`
- **Tags:** #incident #offload #team:NPA
- **Sources:**
    - Metrics (BigQuery): bllon_incident_window_5min_20261120_20261124.csv (`sample_pack/03_metrics/snmp/bllon_incident_window_5min_20261120_20261124.csv`) — “2026-11-21 18:35 Bundle-Ether10 util 34.75 -> 18:40 22.3 (cda0.bllon); pt0.bllon Bundle-Ether83 17.46 -> 27.06 at same times; PIR snippet: "18:40 [BLLON] hit ratio drops below 0.6; [cda0.bllon] member link down"”

### CDN-FACT-0003 · Emergency SkyCDN rollback CHG0331190 on cdn-cache-03.bllon

Emergency change CHG0331190 rolled back the SkyCDN edge software to 4.17.3 on cdn-cache-03.bllon on 2026-11-23 (10:30-11:30). It is closed, risk Moderate, with no TG reference. ^CDN-FACT-0003

- **Status:** proposed · **Confidence:** 0.50 · explicit · **Since:** 2026-11-23
- **Keys:** `CHG0331190`, `cdn-cache-03.bllon`
- **Tags:** #change #rollback
- **Sources:**
    - ITSM (Spark): spark_changes_export.csv (`sample_pack/04_logs/itsm/spark_changes_export.csv`) — “CHG0331190,Emergency,Closed,2026-11-23 10:30:00,2026-11-23 11:30:00,cdn-cache-03.bllon,Rollback SkyCDN edge to 4.17.3,Moderate,”

### CDN-FACT-0004 · CDN run412: 19 of 28 links breach 75% within horizon

In USDP run 412 the CDN forecast covers 28 LAG links over 36 months (2027-01 to 2029-12) against a 75% peak utilisation threshold. 19 links breach within the horizon (254 of 1008 link-months). Earliest breach is cda0.brbri Bundle-Ether62 to cdn-cache-02.brbri (400G) in 2027-11, peaking at 98.09%. ^CDN-FACT-0004

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `run412`, `AUGMENT_AGG_UPLINK`, `cda0.brbri`, `cdn-cache-02.brbri`
- **Tags:** #run412 #breach
- **Sources:**
    - Planning models: usdp_cdn_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_cdn_capacity_requirements_run412.csv`) — “SQL grouped by object: 19 of 28 objects have breach months; 254 breach rows of 1008, all with proposed_action AUGMENT_AGG_UPLINK; first breach LAG~cda0.brbri:Bundle-Ether62~cdn-cache-02.brbri:Bundle-Ether137 on 2027-11-…”
    - Planning models: usdp_cdn_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_cdn_capacity_requirements_run412.csv`) — “capacity range 400..2400, 3 distinct; threshold_pct 75 only”

### CDN-FACT-0005 · CDN hotspots: thlon-sc0 uplink and 400G cache links near 70%+

No CDN link exceeded 74.63% peak utilisation in the 6-month window. The hottest is cda0.thlon to sc0.thlon (2400G, average 66.6%). Next are the 400G cache links cdn-cache-02.brbri (73.07%), cdn-cache-02.thlon (71.33%) and cdn-cache-04.bllon (70.97%). They are the first candidates to cross an 80% threshold with growth, though none has done so yet. ^CDN-FACT-0005

- **Status:** proposed · **Confidence:** 0.75 · implicit
- **Keys:** `cda0.thlon`, `sc0.thlon`, `cda0.brbri`, `cdn-cache-02.brbri`, `cdn-cache-02.thlon`, `cdn-cache-04.bllon`, `TG0461`, `cda0.bllon`
- **Tags:** #hotspot #utilisation
- **Sources:**
    - Metrics (BigQuery): uk_cdn_snmp_link_peak_daily.csv (`sample_pack/03_metrics/snmp/uk_cdn_snmp_link_peak_daily.csv`) — “max peak_util_pct: cda0.thlon-sc0.thlon 74.63 (avg 66.6, 2400G); cda0.brbri-cdn-cache-02.brbri 73.07 (400G); cda0.thlon-cdn-cache-02.thlon 71.33; cda0.bllon-cdn-cache-04.bllon 70.97”

### CDN-FACT-0006 · Early CDN breaches concentrate on 400G cache-facing LAGs

The earliest breaches are mostly on 400G cache-facing LAGs (brbri, bllon, thlon, tcbir). The 1600G and 2400G cda0-to-supercore uplinks breach from 2028-04 onwards, and the earliest of those are thlon Bundle-Ether51 and brbri Bundle-Ether76. Sites brbri and bllon are the priority for early action. ^CDN-FACT-0006

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `cda0.bllon`, `cda0.brbri`, `cda0.thlon`
- **Tags:** #prioritisation
- **Sources:**
    - Planning models: usdp_cdn_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_cdn_capacity_requirements_run412.csv`) — “capacity 400 links: brbri Bundle-Ether62 first breach 2027-11, bllon Bundle-Ether10 2028-02; 2400G links first breach 2028-04 or later”

### CDN-FACT-0007 · placeholder

placeholder ^CDN-FACT-0007

- **Status:** proposed · **Confidence:** 0.50 · explicit
- **Sources:**
    - [Confluence: BB-DOC-CDN CDN Domain Overview](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163023757/BB-DOC-CDN+CDN+Domain+Overview) — “placeholder”

### CDN-FACT-0008 · x

x ^CDN-FACT-0008

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Sources:**
    - [Confluence: BB-DOC-CDN-DATA Sauron CDN Tables - Which Table to Query](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163087109/BB-DOC-CDN-DATA+Sauron+CDN+Tables+-+Which+Table+to+Query) — “x”

### CDN-REL-0001 · CDN link tiers: 400G cache links, 1.6-2.4T SC uplinks

Each cda0 router has links of two kinds. Links to cdn-cache-NN hosts are 400G LAGs. Uplinks to SuperCore routers (sc0/sc1) are 1600G or 2400G LAGs. The topology is a cache-to-CDN-aggregation-to-SuperCore hierarchy. The same SC peer can show different capacities at different sites. ^CDN-REL-0001

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `cda0.thlon`, `sc0.thlon`, `sc1.tcbir`
- **Tags:** #topology #capacity
- **Sources:**
    - Metrics (BigQuery): uk_cdn_snmp_link_peak_daily.csv (`sample_pack/03_metrics/snmp/uk_cdn_snmp_link_peak_daily.csv`) — “capacity_gbps distinct values 400, 1600, 2400; cache links are 400 and sc* uplinks are 1600 or 2400”

### CDN-REL-0002 · CDN origin fetch feeds P&T transit demand

Origin fetch traffic, the share not offloaded by caches, is passed to Peering and Transit as additional transit demand. Lower CDN offload therefore raises transit demand. ^CDN-REL-0002

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Tags:** #offload #transit-demand
- **Sources:**
    - [Confluence: BB-DOC-CDN Cache Sizing Method](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163063352/BB-DOC-CDN+Cache+Sizing+Method) — “Origin fetch is handed to P&T as extra transit demand.”

## Rules, thresholds and policies

### CDN-RULE-0001 · CDN cache sizing uses offload target 0.88

The weekly USDP UK CDN planning task (cdn_planning.py) sized caches using an offload target of 0.88 in the run scheduled 2026-11-30. ^CDN-RULE-0001

- **Status:** proposed · **Confidence:** 0.80 · explicit · **Since:** 2026-11-30
- **Keys:** `usdp_uk_weekly`, `cdn_planning`, `BLLON`
- **Tags:** #offload #cache-sizing #team:FCST
- **Sources:**
    - Logs: usdp_uk_weekly__cdn_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__cdn_planning__2026-11-30.log`) — “Cache sizing using offload target 0.88”
    - Logs: usdp_uk_weekly__cdn_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__cdn_planning__2026-11-30.log`) — “BLLON offload 2026-11-21..23 below 0.65 - excluded as anomaly from trend fit”

### CDN-RULE-0002 · Offload anomaly exclusion below 0.65

When fitting offload trends, days with offload below 0.65 are treated as anomalies and excluded from the fit. ^CDN-RULE-0002

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Tags:** #offload #anomaly #trend-fit
- **Sources:**
    - [Confluence: BB-DOC-CDN Cache Sizing Method](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163063352/BB-DOC-CDN+Cache+Sizing+Method) — “anomaly: days with offload < 0.65 excluded from trend fit”

### CDN-RULE-0003 · CDN aggregation uplink threshold 75% (CDN-AGG-75)

CDN aggregation uplinks from cda0 to SuperCore use a 75% utilisation threshold, rule CDN-AGG-75. ^CDN-RULE-0003

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `CDN-AGG-75`
- **Tags:** #threshold
- **Sources:**
    - [Confluence: BB-DOC-CDN Cache Sizing Method](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163063352/BB-DOC-CDN+Cache+Sizing+Method) — “CDN aggregation uplinks (cda0 -> sc) use threshold 75% (CDN-AGG-75).”

### CDN-RULE-0004 · CDN trend fitting excludes incident anomaly days

After INC0874412, CDN trend fitting excludes the anomaly days so that incident-affected traffic does not distort the forecast. ^CDN-RULE-0004

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Also relevant to:** [[PNT]]
- **Keys:** `INC0874412`
- **Tags:** #team:FCST #forecasting
- **Sources:**
    - [Confluence: BB-DOC-PIR PIR INC0874412 BLLON CDN Offload Drop and Telia Congestion](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163142542/BB-DOC-PIR+PIR+INC0874412+BLLON+CDN+Offload+Drop+and+Telia+Congestion) — “CDN trend fitting excludes the anomaly days.”

### CDN-RULE-0005 · BA-004 4K sports raises event peak x1.18

Approved assumption BA-004 (owner Commercial, effective 2027-08) says UHD Premier sport events raise the event peak to x1.18 of a normal Saturday. It affects CDN, PNT and SuperCore. ^CDN-RULE-0005

- **Status:** proposed · **Confidence:** 0.80 · explicit · **Since:** 2027-08
- **Also relevant to:** [[PNT]], [[SC]]
- **Keys:** `BA-004`
- **Tags:** #forecast-assumption #event-peak #team:FCST
- **Sources:**
    - Business files: business_assumptions_register_rev14.xlsx / Assumptions (`sample_pack/08_business_logic/strategy/business_assumptions_register_rev14.xlsx`) — “BA-004,4K sports streaming season,Commercial,CDN;PNT;SUPERCORE,...,2027-08,Event peak x1.18 vs normal Saturday,approved”

### CDN-RULE-0006 · Breach flag maps one-to-one to AUGMENT_AGG_UPLINK action

The model sets proposed_action to AUGMENT_AGG_UPLINK on every breach month and leaves it empty otherwise. It is a flag, not a sized or dated upgrade, and it is used even for cache-facing links. ^CDN-RULE-0006

- **Status:** proposed · **Confidence:** 0.85 · implicit
- **Keys:** `AUGMENT_AGG_UPLINK`, `run412`
- **Tags:** #usdp #rule
- **Sources:**
    - Planning models: usdp_cdn_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_cdn_capacity_requirements_run412.csv`) — “breach=true rows 254 all have proposed_action=AUGMENT_AGG_UPLINK; breach=false 754 have null”

## Work practices and procedures

### CDN-PRAC-0001 · Peak measured in evening window; inbound dominates

The peak is measured inside a fixed evening window, not over 24 hours. The observed peak hours are 20:00 to 21:15 UTC. Utilisation here is directional (in plus out) and the peak_util_pct figures appear to be driven by peak_in, because traffic is heavily inbound to the cda0 router from the cache or SC side. ^CDN-PRAC-0001

- **Status:** proposed · **Confidence:** 0.40 · implicit
- **Keys:** `uk_cdn_snmp_link_peak_daily`
- **Tags:** #method #directionality #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_cdn_snmp_link_peak_daily.csv (`sample_pack/03_metrics/snmp/uk_cdn_snmp_link_peak_daily.csv`) — “peak_hour_utc 5 distinct values 20:00..21:15; method p95_5min_in_peak_window”

## Decisions

_None yet._

## Data sources and definitions

### CDN-DEF-0001 · CDN brand/service-type daily peaks: definition and non-additivity

uk_cdn_api_brand_servicetype_summary_daily holds one daily peak_gbps and peak_time_utc per brand (Sky, NOW, Peacock) and service_type (VOD, LINEAR, DOWNLOAD), with a cdn_provider attached to each row. It covers 2026-06-15 to 2026-12-13. Peaks of different splits occur at different times, so they must not be summed. Use the table whose split matches the question. ^CDN-DEF-0001

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `uk_cdn_api_brand_servicetype_summary_daily`, `uk_cdn_api_summary_daily`
- **Tags:** #actuals #daily #do-not-sum-peaks #team:NPA
- **Sources:**
    - Sauron: uk_cdn_api_brand_servicetype_summary_daily.csv (`sample_pack/02_sauron/uk_cdn_api_brand_servicetype_summary_daily.csv`) — “usage_guidance: "Do not sum peaks across brand/service splits; use the table matching the question's split." Query: 1638 rows = 182 days x 9 rows (3 brands x 3 service types), no duplicates.”

### CDN-DEF-0002 · Offload is the CDN cache hit ratio

Offload is the cache hit ratio: the share of CDN egress served from cache. PNI is a Private Network Interconnect. ^CDN-DEF-0002

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `Offload`
- **Tags:** #glossary #metric
- **Sources:**
    - [Confluence: BB-DOC Glossary](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163126704/BB-DOC+Glossary) — “Offload | Cache hit ratio - share of CDN egress served from cache”

### CDN-DEF-0003 · CDN cache sizing formula and 0.88 offload target

CDN cache sizing computes egress_gbps as viewers_peak * bitrate_mbps / 1000. Origin traffic is origin_gbps = egress_gbps * (1 - offload), with an offload target of 0.88. ^CDN-DEF-0003

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `offload_target`
- **Tags:** #offload #cache-sizing
- **Sources:**
    - [Confluence: BB-DOC-CDN Cache Sizing Method](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163063352/BB-DOC-CDN+Cache+Sizing+Method) — “egress_gbps = viewers_peak * bitrate_mbps / 1000 origin_gbps = egress_gbps * (1 - offload) # offload target 0.88”
    - GitHub (company repos): cache_sizing.py (`sample_pack/07_repos/usdp/usdp/domains/cdn/cache_sizing.py`) — “offload = offload or th["offload_target"] # 0.88”

### CDN-DEF-0004 · CDN SNMP daily link peak table definition

uk_cdn_snmp_link_peak_daily holds one row per CDN link per day. It covers 28 links on 6 CDN aggregation routers (cda0.*), from 2026-06-15 to 2026-12-13. The peak is the p95 of 5-minute samples inside the evening peak window, with peak hours between 20:00 and 21:15 UTC. It reports in/out Gbps and peak_util_pct against capacity_gbps. Use it for CDN and CDN-to-SuperCore utilisation trends. ^CDN-DEF-0004

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `uk_cdn_snmp_link_peak_daily`, `cda0.bllon`, `cda0.thlon`, `cda0.tcbir`, `cda0.pledi`, `cda0.eqmnc`, `cda0.brbri`
- **Tags:** #snmp #utilisation #definition
- **Sources:**
    - Metrics (BigQuery): uk_cdn_snmp_link_peak_daily.csv (`sample_pack/03_metrics/snmp/uk_cdn_snmp_link_peak_daily.csv`) — “SELECT ... GROUP BY ne1, ne2, capacity_gbps: 28 links, each with 182 rows, 2026-06-15..2026-12-13; method p95_5min_in_peak_window”

## Incidents and lessons

### CDN-LES-0001 · BLLON CDN offload drop from Edge 4.18.0 bug congested Telia transit

INC0874412 (P2, opened 2026-11-21, resolved 2026-11-23) was a London VOD rebuffering incident. A CDN offload drop at BLLON, caused by an eviction bug in Edge release 4.18.0 (CHG0331190, PRB0061203), congested Telia transit. The fix was a rollback to 4.17.3. Traffic was re-steered to Lumen via an SR-TE policy during the incident. ^CDN-LES-0001

- **Status:** proposed · **Confidence:** 0.85 · explicit · **Since:** 2026-11-21
- **Keys:** `INC0874412`, `CHG0331190`, `PRB0061203`, `cdn-cache-03.bllon`, `Telia`, `Lumen`
- **Tags:** #incident #cdn-offload #transit-congestion #rollback #sr-te #team:NPA
- **Sources:**
    - ITSM (Spark): spark_incidents_export.csv (`sample_pack/04_logs/itsm/spark_incidents_export.csv`) — “INC0874412,2026-11-21 19:02:00,2026-11-23 11:30:00,P2,Closed,VOD rebuffering London - BLLON CDN offload drop causing Telia transit congestion,cdn-cache-03.bllon,CDN Operations,CHG0331190,PRB0061203,Edge release 4.18.0 e…”

### CDN-LES-0002 · INC0874412 root cause: edge eviction bug plus unmodelled offload-to-transit spill

INC0874412 was caused by an eviction bug in edge release 4.18.0, which dropped the BLLON cache hit ratio below 0.6. Planning did not model CDN offload loss as extra transit demand, which contributed to the impact. Rollback to 4.17.3 (CHG0331190) on 2026-11-23 restored service. ^CDN-LES-0002

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Also relevant to:** [[PNT]], [[SHARED]]
- **Keys:** `INC0874412`, `cdn-cache-03.bllon`, `CHG0331190`
- **Tags:** #incident #team:NPA
- **Sources:**
    - [Confluence: BB-DOC-PIR PIR INC0874412 BLLON CDN Offload Drop and Telia Congestion](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163142542/BB-DOC-PIR+PIR+INC0874412+BLLON+CDN+Offload+Drop+and+Telia+Congestion) — “Root cause Edge software eviction bug. Contributing factor: planning did not model CDN offload loss as extra transit demand.”

## Known issues and data quality

### CDN-ISS-0001 · Single provider per brand/service/day: provider attribution unclear

Each date/brand/service_type combination appears exactly once, and a single cdn_provider is recorded for it. The provider changes from day to day for the same split (SkyCDN about 48% of rows, Akamai and Fastly about 26% each). The table therefore does not give a full per-provider split of a brand's traffic. It is not suitable for provider capacity or offload sizing without confirming what the provider field means. ^CDN-ISS-0001

- **Status:** proposed · **Confidence:** 0.55 · implicit
- **Keys:** `SkyCDN`, `Akamai`, `Fastly`
- **Tags:** #data-quality #provider-attribution #team:NPA
- **Sources:**
    - Sauron: uk_cdn_api_brand_servicetype_summary_daily.csv (`sample_pack/02_sauron/uk_cdn_api_brand_servicetype_summary_daily.csv`) — “Per-day check: 9 rows per day; sum of peaks on 2026-06-15 = 916.8 Gbps. Provider counts: SkyCDN 788, Akamai 426, Fastly 424. Each date/brand/service_type appears once.”

### CDN-ISS-0002 · CDN cache hit ratio panel reuses utilisation thresholds

The CDN cache hit ratio panel (id 4) has the same 70/85 thresholds as the utilisation panels. A hit ratio is not a utilisation, and high values are good, so the red-above-85 colouring is probably misleading for it. ^CDN-ISS-0002

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `uk_cdn_api_summary_daily`
- **Tags:** #thresholds #data-quality
- **Sources:**
    - Grafana: ndss_capacity_overview_dashboard.json (`sample_pack/03_metrics/grafana/ndss_capacity_overview_dashboard.json`) — “SELECT date, cdn_site, cache_hit_ratio FROM uk_cdn_api_summary_daily”

### CDN-ISS-0003 · Uneven sc0/sc1 uplink loading at CDN aggregation sites

Load is uneven between the sc0 and sc1 uplinks on the same cda0 router. At thlon, sc0 averages 66.6% and sc1 50.7%. At bllon, sc1 averages 54.8% and sc0 43.9%. This suggests either a routing or traffic-engineering imbalance, or one link serving as primary, rather than an even split. ^CDN-ISS-0003

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `cda0.thlon`, `sc0.thlon`, `sc1.thlon`, `cda0.bllon`
- **Tags:** #balance #traffic-engineering
- **Sources:**
    - Metrics (BigQuery): uk_cdn_snmp_link_peak_daily.csv (`sample_pack/03_metrics/snmp/uk_cdn_snmp_link_peak_daily.csv`) — “cda0.thlon:sc0.thlon avg 66.6% vs cda0.thlon:sc1.thlon avg 50.7%, both 2400G; cda0.bllon sc1 54.8% (2400G) vs sc0 43.9% (1600G)”

## Contradictions under review

_None._

## Open questions for reviewers

- **Q-CDN-0001**: Please confirm CDN-PRAC-0001: The peak is measured inside a fixed evening window, not over 24 hours. The observed peak hours are 20:00 to 21:15 UTC. Utilisation here is directional (in plus out) and the peak_util_pct figures appear to be driven by peak_in, because traffic is heavily inbound to the cda0 router from the cache or SC side. (about [[CDN#^CDN-PRAC-0001|CDN-PRAC-0001]])
- **Q-CDN-0002**: Is this new or a duplicate of SHARED-DEF-0003? placeholder (about [[CDN#^CDN-FACT-0007|CDN-FACT-0007]])
- **Q-CDN-0003**: Is this new or a duplicate of SHARED-FACT-0001? x (about [[CDN#^CDN-FACT-0008|CDN-FACT-0008]])
- **Q-CDN-0004**: Does cdn_provider on each row mean the provider that carried the peak for that split, or the main provider for that day? Why does it change daily? (about [[CDN#^CDN-DEF-0001|CDN-DEF-0001]], [[CDN#^CDN-ISS-0001|CDN-ISS-0001]], [[CDN#^CDN-FACT-0001|CDN-FACT-0001]])
- **Q-CDN-0005**: Is the catalogue's 'Synthetic copy' label a reason to exclude this table from planning, or is it only a copy of real Sauron data? (about [[CDN#^CDN-DEF-0001|CDN-DEF-0001]], [[CDN#^CDN-ISS-0001|CDN-ISS-0001]], [[CDN#^CDN-FACT-0001|CDN-FACT-0001]])
- **Q-CDN-0006**: Which table should be used for total CDN peak demand: uk_cdn_api_summary_daily or this one? (about [[CDN#^CDN-DEF-0001|CDN-DEF-0001]], [[CDN#^CDN-ISS-0001|CDN-ISS-0001]], [[CDN#^CDN-FACT-0001|CDN-FACT-0001]])
- **Q-CDN-0007**: Is peak_util_pct computed from peak_in_gbps only, or from max(in,out)? Which planning threshold (e.g. 80%) applies to CDN links? (about [[CDN#^CDN-REL-0001|CDN-REL-0001]], [[CDN#^CDN-PRAC-0001|CDN-PRAC-0001]], [[CDN#^CDN-DEF-0004|CDN-DEF-0004]], [[CDN#^CDN-FACT-0005|CDN-FACT-0005]], [[CDN#^CDN-ISS-0003|CDN-ISS-0003]])
- **Q-CDN-0008**: Is the sc0/sc1 load imbalance at thlon and bllon intentional, such as primary/backup, or is it a defect? (about [[CDN#^CDN-REL-0001|CDN-REL-0001]], [[CDN#^CDN-PRAC-0001|CDN-PRAC-0001]], [[CDN#^CDN-DEF-0004|CDN-DEF-0004]], [[CDN#^CDN-FACT-0005|CDN-FACT-0005]], [[CDN#^CDN-ISS-0003|CDN-ISS-0003]])
- **Q-CDN-0009**: Why do the capacities of the same SC uplinks differ across sites (1600G vs 2400G)? Is a CDN uplink upgrade planned? (about [[CDN#^CDN-REL-0001|CDN-REL-0001]], [[CDN#^CDN-PRAC-0001|CDN-PRAC-0001]], [[CDN#^CDN-DEF-0004|CDN-DEF-0004]], [[CDN#^CDN-FACT-0005|CDN-FACT-0005]], [[CDN#^CDN-ISS-0003|CDN-ISS-0003]])
- **Q-CDN-0010**: Is cda0.thlon-sc0.thlon, at 74.63% max, covered by an existing upgrade plan or TG? (about [[CDN#^CDN-REL-0001|CDN-REL-0001]], [[CDN#^CDN-PRAC-0001|CDN-PRAC-0001]], [[CDN#^CDN-DEF-0004|CDN-DEF-0004]], [[CDN#^CDN-FACT-0005|CDN-FACT-0005]], [[CDN#^CDN-ISS-0003|CDN-ISS-0003]])
- **Q-CDN-0011**: Is 0.65 a fixed anomaly threshold for all CDN sites, or specific to BLLON? (about [[CDN#^CDN-RULE-0001|CDN-RULE-0001]])
- **Q-CDN-0012**: Is the 0.88 offload target a global value or per-site, and who owns it? (about [[CDN#^CDN-RULE-0001|CDN-RULE-0001]])
- **Q-CDN-0013**: What caused the BLLON offload drop on 2026-11-21 to 23, and is it a real outage that should affect sizing? (about [[CDN#^CDN-RULE-0001|CDN-RULE-0001]])
- **Q-CDN-0014**: Was CHG0331190 linked to the bllon incident window 2026-11-20 to 11-24? Which incident or problem record does it relate to? (about [[CDN#^CDN-FACT-0003|CDN-FACT-0003]])
- **Q-CDN-0015**: Do all capacity upgrade changes carry a tg_ref? Why are the CDN rollback and the GEA migration changes without one? (about [[CDN#^CDN-FACT-0003|CDN-FACT-0003]])
- **Q-CDN-0016**: Is CHG0331602 (Draft, High risk, planned 2027-12-06) still the intended date for SuperCore refresh wave 1? (about [[CDN#^CDN-FACT-0003|CDN-FACT-0003]])
- **Q-CDN-0017**: Is 75% the correct CDN planning threshold for both cache-facing and supercore-facing LAGs, given that Metro uses 80%? (about [[CDN#^CDN-FACT-0004|CDN-FACT-0004]], [[CDN#^CDN-RULE-0006|CDN-RULE-0006]], [[CDN#^CDN-FACT-0006|CDN-FACT-0006]])
- **Q-CDN-0018**: Does AUGMENT_AGG_UPLINK mean the same action for cache-facing LAGs as for uplinks to supercore, and where is the sizing and lead time? (about [[CDN#^CDN-FACT-0004|CDN-FACT-0004]], [[CDN#^CDN-RULE-0006|CDN-RULE-0006]], [[CDN#^CDN-FACT-0006|CDN-FACT-0006]])
- **Q-CDN-0019**: How was this run's forecast derived (growth ramp assumptions), and does it include the observed CDN peaks from the SNMP tables? (about [[CDN#^CDN-FACT-0004|CDN-FACT-0004]], [[CDN#^CDN-RULE-0006|CDN-RULE-0006]], [[CDN#^CDN-FACT-0006|CDN-FACT-0006]])
- **Q-CDN-0020**: >Is the 0.88 offload target applied uniformly to all caches, or does it vary by site or service? (about [[CDN#^CDN-DEF-0003|CDN-DEF-0003]], [[CDN#^CDN-RULE-0002|CDN-RULE-0002]], [[CDN#^CDN-RULE-0003|CDN-RULE-0003]], [[CDN#^CDN-REL-0002|CDN-REL-0002]])
- **Q-CDN-0021**: Is the 0.65 anomaly cut-off applied to the trend fit only, or also to sizing decisions? Are the excluded days flagged for follow-up? (about [[CDN#^CDN-DEF-0003|CDN-DEF-0003]], [[CDN#^CDN-RULE-0002|CDN-RULE-0002]], [[CDN#^CDN-RULE-0003|CDN-RULE-0003]], [[CDN#^CDN-REL-0002|CDN-REL-0002]])
- **Q-CDN-0022**: Is the CDN-AGG-75 threshold applied to peak or busy-hour utilisation, and is it for the cda0 to SC uplinks only? (about [[CDN#^CDN-DEF-0003|CDN-DEF-0003]], [[CDN#^CDN-RULE-0002|CDN-RULE-0002]], [[CDN#^CDN-RULE-0003|CDN-RULE-0003]], [[CDN#^CDN-REL-0002|CDN-REL-0002]])
- **Q-CDN-0023**: How is origin_gbps handed over to P&T (frequency, format, owner)? (about [[CDN#^CDN-DEF-0003|CDN-DEF-0003]], [[CDN#^CDN-RULE-0002|CDN-RULE-0002]], [[CDN#^CDN-RULE-0003|CDN-RULE-0003]], [[CDN#^CDN-REL-0002|CDN-REL-0002]])
- **Q-CDN-0024**: What was the outcome of the Commercial review of the Telia PP-0003 November overage? (about [[CDN#^CDN-RULE-0004|CDN-RULE-0004]], [[CDN#^CDN-LES-0002|CDN-LES-0002]], [[PNT#^PNT-REL-0004|PNT-REL-0004]], [[PNT#^PNT-PRAC-0003|PNT-PRAC-0003]], [[PNT#^PNT-DEC-0002|PNT-DEC-0002]])
- **Q-CDN-0025**: Why was the cda0.bllon member link down at 18:40? Was it related to the eviction bug or a separate fault? (about [[CDN#^CDN-RULE-0004|CDN-RULE-0004]], [[CDN#^CDN-LES-0002|CDN-LES-0002]], [[PNT#^PNT-REL-0004|PNT-REL-0004]], [[PNT#^PNT-PRAC-0003|PNT-PRAC-0003]], [[PNT#^PNT-DEC-0002|PNT-DEC-0002]])
- **Q-CDN-0026**: Recovery took until 2026-11-23, roughly 40 hours after the start. Why was rollback delayed, and should the release process include a hit-ratio canary check? (about [[CDN#^CDN-RULE-0004|CDN-RULE-0004]], [[CDN#^CDN-LES-0002|CDN-LES-0002]], [[PNT#^PNT-REL-0004|PNT-REL-0004]], [[PNT#^PNT-PRAC-0003|PNT-PRAC-0003]], [[PNT#^PNT-DEC-0002|PNT-DEC-0002]])
- **Q-CDN-0027**: Is the PF-2026-041 spill scenario completed, and what offload-loss percentage does it assume? (about [[CDN#^CDN-RULE-0004|CDN-RULE-0004]], [[CDN#^CDN-LES-0002|CDN-LES-0002]], [[PNT#^PNT-REL-0004|PNT-REL-0004]], [[PNT#^PNT-PRAC-0003|PNT-PRAC-0003]], [[PNT#^PNT-DEC-0002|PNT-DEC-0002]])

## Change log

- `run-20261218-1204`: added 26
