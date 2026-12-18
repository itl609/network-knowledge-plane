---
type: domain
title: Content Delivery Network (caches, CDN aggregation, offload)
description: 'Reviewed knowledge for the CDN domain: facts, rules, practices, decisions, issues.'
domain: CDN
tags:
- domain/CDN
status: draft
entry_count: 29
open_questions: 0
generated:
  by: nkp/0.1
  at: '2026-12-18T16:10:20Z'
sources:
- resource: kb/CDN.jsonl
  title: Machine-readable entries
---

# CDN · Content Delivery Network (caches, CDN aggregation, offload)

> [!summary]
> The CDN domain covers cache egress and origin spill sizing, CDN aggregation LAG capacity across six cda0 nodes (bllon, thlon, eqmnc, brbri, pledi, tcbir), and offload. The main rules are an offload target of 0.88, a 75% aggregation utilisation threshold, an offload anomaly floor of 0.65 that excludes affected days from trend fitting, and not summing peaks across Sauron CDN splits. No link reached 75% peak in the 2026-06-15 to 2026-12-13 window (the highest was cda0.thlon to sc0.thlon at 74.63%), but USDP run 412 forecasts 19 of 28 LAGs breaching 75% between 2027-01 and 2029-12, starting with 400G cache-facing LAGs, the earliest being cda0.brbri to cdn-cache-02.brbri in 2027-11. The proposed AUGMENT_AGG_UPLINK action is applied mechanically to every breach row and carries no sizing or costing. INC0874412 was caused by an edge release 4.18.0 eviction bug on cdn-cache-03.bllon and was resolved by rollback to 4.17.3 (CHG0331190) on 2026-11-23, and bundle-level SNMP status did not show the member link failure. Open risks are that the Kamara QoE data is synthetic and should not drive upgrades, that the ISP split ratios are volatile and do not sum to one, that cache hit ratio appears to be used as a proxy for offload in the anomaly filter, and that CDS has an open action to confirm whether CDN-to-SuperCore upgrades depend only on Fluent output. Entry CDN-FACT-0004 contains only placeholder text. All entries but one are still proposed.

## Key facts and relationships

### CDN-FACT-0001 · Input errors are a low uniform baseline across BLLON interfaces

ifInErrors is a low, steady background of 0-3 per sample, about 265-299 in total per interface over 5 days. It is evenly spread across interfaces. It looks like baseline noise rather than an incident signal. ^CDN-FACT-0001

- **Status:** approved · **Confidence:** 0.40 · implicit
- **Tags:** #errors #baseline #team:NPA
- **Verified by:** @itl609 (PR #3)
- **Sources:**
    - Metrics (BigQuery): bllon_incident_window_5min_20261120_20261124.csv (`sample_pack/03_metrics/snmp/bllon_incident_window_5min_20261120_20261124.csv`) — “ifInErrors range 0..3, 4 distinct values; summed errors 265-299 per interface over 1440 samples”

### CDN-FACT-0002 · cda0.thlon to sc0.thlon is the hottest CDN link

The busiest CDN link is cda0.thlon to sc0.thlon (2400G, link 300230). It averages 66.6% peak utilisation and peaked at 74.63% (1791 Gbps in). Its sibling cda0.thlon to sc1.thlon averages only 50.7%, so the two uplinks are unevenly loaded. The next busiest are cda0.brbri to cdn-cache-02.brbri (max 73.07%) and cda0.thlon to cdn-cache-02.thlon (max 71.33%). ^CDN-FACT-0002

- **Status:** proposed · **Confidence:** 0.85 · implicit
- **Keys:** `cda0.thlon`, `sc0.thlon`, `interface_link_id 300230`, `sc1.thlon`, `cda0.brbri`, `cdn-cache-02.brbri`, `cdn-cache-02.thlon`
- **Tags:** #hotspot #imbalance #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_cdn_snmp_link_peak_daily.csv (`sample_pack/03_metrics/snmp/uk_cdn_snmp_link_peak_daily.csv`) — “cda0.thlon -> sc0.thlon, 2400G: avg 66.6%, max 74.63%, max_in 1791.13 Gbps”

### CDN-FACT-0003 · No CDN link exceeds 75% peak; cache 400G links run hot

In the 2026-06-15 to 2026-12-13 window no CDN link reached 75% peak utilisation. Cache-facing 400G links run hotter, with several above 65% average, than SC uplinks. Whether this leaves enough headroom depends on the planning threshold, which the table does not state. ^CDN-FACT-0003

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Tags:** #headroom #threshold #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_cdn_snmp_link_peak_daily.csv (`sample_pack/03_metrics/snmp/uk_cdn_snmp_link_peak_daily.csv`) — “max peak_util_pct 74.63 across all 5096 rows; the 28 per-link maxima range from 48.65 to 74.63”

### CDN-FACT-0004 · x

x ^CDN-FACT-0004

- **Status:** proposed · **Confidence:** 0.50 · explicit
- **Sources:**
    - [Confluence: BB-DOC-CDN Cache Sizing Method](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163063352/BB-DOC-CDN+Cache+Sizing+Method) — “x”

### CDN-FACT-0005 · QoE value ranges are narrow and bounded

QoE metrics sit in narrow bounded bands: rebuffer 0.22-0.90%, start failures 0.30-0.60% and bitrate 6.29-8.2 Mbps. The tight, uniform-looking ranges across all regions suggest generated data with no congestion signal. The table is unlikely to show degradation from the incident window. ^CDN-FACT-0005

- **Status:** proposed · **Confidence:** 0.45 · implicit
- **Keys:** `uk_npa_kamara_video_qoe_daily`
- **Tags:** #team:NPA #qoe
- **Sources:**
    - Metrics (BigQuery): uk_npa_kamara_video_qoe_daily.csv (`sample_pack/03_metrics/npa/uk_npa_kamara_video_qoe_daily.csv`) — “rebuffer_ratio_pct range 0.22 .. 0.902; video_start_failures_pct range 0.301 .. 0.6; avg_bitrate_mbps range 6.29 .. 8.2”

### CDN-FACT-0006 · BLLON CDN aggregation bundles peak at 69% in window, with 400G bundles highest

Over 5 days, no BLLON bundle exceeded 68.74% utilisation (cda0.bllon Bundle-Ether10, 400G). The 400G bundles on cda0.bllon (BE10, BE53, BE32, BE80) peak at 55-69%. The 1.6T and 2.4T bundles and the pt0/pt1 bundles peak at 29-57%. Peaks fall in the early afternoon (about 14:00-14:50 UTC). No bundle reaches the 75-80% planning thresholds. ^CDN-FACT-0006

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Keys:** `cda0.bllon`, `Bundle-Ether10`, `Bundle-Ether53`, `Bundle-Ether32`, `Bundle-Ether80`, `Bundle-Ether57`, `Bundle-Ether25`, `pt0.bllon`, `pt1.bllon`
- **Tags:** #utilisation #peak #team:NPA
- **Sources:**
    - Metrics (BigQuery): bllon_incident_window_5min_20261120_20261124.csv (`sample_pack/03_metrics/snmp/bllon_incident_window_5min_20261120_20261124.csv`) — “cda0.bllon Bundle-Ether10 400G max 68.74% on 2026-11-24 14:05; Bundle-Ether53 400G max 64.7%; Bundle-Ether32 max 59.61%”

### CDN-FACT-0007 · CDN aggregation link topology and coverage

The table covers six CDN aggregation nodes (cda0 at bllon, thlon, eqmnc, brbri, pledi, tcbir). Their links go to cdn-cache hosts at 400G and to SuperCore routers (sc0/sc1) at 1600G or 2400G. Coverage is complete: every link has data for all 182 days. ^CDN-FACT-0007

- **Status:** proposed · **Confidence:** 0.85 · implicit
- **Keys:** `cda0.bllon`, `cda0.thlon`, `cda0.eqmnc`, `cda0.brbri`, `cda0.pledi`, `cda0.tcbir`
- **Tags:** #topology #coverage #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_cdn_snmp_link_peak_daily.csv (`sample_pack/03_metrics/snmp/uk_cdn_snmp_link_peak_daily.csv`) — “SELECT ne1, ne2, capacity_gbps... group by all: 28 links, all with n=182 days; ne1 values cda0.bllon, cda0.thlon, cda0.eqmnc, cda0.brbri, cda0.pledi, cda0.tcbir”

### CDN-FACT-0008 · 19 of 28 CDN LAGs breach 75% within the 3-year horizon

In USDP run 412, 19 of 28 CDN aggregation LAGs (cda0 to cache or to SuperCore) are forecast to exceed the 75% link_peak_util threshold between 2027-01 and 2029-12. The earliest breach is cda0.brbri Bundle-Ether62 to cdn-cache-02.brbri (400G) in 2027-11, peaking at 98.09%. The other 9 LAGs stay below the threshold. ^CDN-FACT-0008

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Also relevant to:** [[SC]]
- **Keys:** `run412`, `cda0.brbri`, `cdn-cache-02.brbri`
- **Tags:** #capacity #breach #team:FCST
- **Sources:**
    - Planning models: usdp_cdn_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_cdn_capacity_requirements_run412.csv`) — “SQL: count(distinct object)=28; objects with breach=19; breach rows=254; first_breach=2027-11-01; threshold_pct=75 for all rows”

### CDN-FACT-0009 · Earliest CDN breaches are on 400G cache-facing LAGs, plus two big SC uplinks

The earliest CDN breaches are concentrated on 400G cache-facing LAGs at brbri, bllon and thlon. Larger SuperCore-facing LAGs (1600G and 2400G) breach later, with the exception of thlon Be51 to sc0.thlon (2400G, 2028-04) and brbri Be76 to sc0.tcbir (1600G, 2028-04). The 400G cache LAGs are the first upgrade candidates. ^CDN-FACT-0009

- **Status:** proposed · **Confidence:** 0.85 · implicit
- **Also relevant to:** [[SC]]
- **Keys:** `cda0.bllon`, `cda0.thlon`, `cda0.brbri`, `cda0.tcbir`, `sc0.thlon`, `sc0.tcbir`
- **Tags:** #prioritisation
- **Sources:**
    - Planning models: usdp_cdn_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_cdn_capacity_requirements_run412.csv`) — “SQL first_breach by object: 400G cache-facing LAGs brbri-02 2027-11, bllon-04 2028-02, thlon-02 2028-06, brbri-01 2028-06; 2400G thlon Be51 to sc0.thlon 2028-04”

### CDN-REL-0001 · BLLON bundle capacities are static in window; BE53 and BE57 appear in run412 plan

The cda0.bllon bundles have fixed ifSpeed values: 400G for BE10, 32, 53 and 80, 1.6T for BE25, and 2.4T for BE57. Each speed is constant through the window. This shows no capacity change and no member-loss speed change. The run412 upgrade plan references cda0.bllon BE53 and BE57 links. ^CDN-REL-0001

- **Status:** proposed · **Confidence:** 0.55 · implicit
- **Keys:** `cda0.bllon`, `Bundle-Ether53`, `Bundle-Ether57`, `UPG-CDN-0013`
- **Tags:** #capacity #run412 #team:NPA
- **Sources:**
    - Metrics (BigQuery): bllon_incident_window_5min_20261120_20261124.csv (`sample_pack/03_metrics/snmp/bllon_incident_window_5min_20261120_20261124.csv`) — “ifSpeed_bps 400000000000 for BE10/32/53/80; 2400000000000 for BE57; 1600000000000 for BE25; 5-day max util 68.74%”

## Rules, thresholds and policies

### CDN-RULE-0001 · AUGMENT_AGG_UPLINK is applied to every breach row, one generic action

In run 412 the proposed action AUGMENT_AGG_UPLINK is set on exactly the rows where breach is true (254 rows) and is null elsewhere. It is a single generic action with no sizing or target capacity. The breach rows and the proposed-action rows coincide one-to-one, which suggests the action is derived mechanically from the 75% threshold and is not a costed plan. ^CDN-RULE-0001

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `AUGMENT_AGG_UPLINK`
- **Tags:** #upgrade-logic #usdp
- **Sources:**
    - Planning models: usdp_cdn_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_cdn_capacity_requirements_run412.csv`) — “breach_rows=254, act_rows=254, b_noact=0, act_nobreach=0; proposed_action values: None (754), AUGMENT_AGG_UPLINK (254)”

### CDN-RULE-0002 · Do not sum peaks across Sauron CDN splits

Sauron CDN tables are aggregated by brand, service type, CDN and time grain. Summing peaks across splits overstates the real peak because each split peaks at a different time, so the table whose split matches the question must be chosen. ^CDN-RULE-0002

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Tags:** #sauron #data-quality #team:NPA
- **Sources:**
    - [Confluence: BB-DOC-CDN-DATA Sauron CDN Tables - Which Table to Query](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163087109/BB-DOC-CDN-DATA+Sauron+CDN+Tables+-+Which+Table+to+Query) — “Summing peaks across splits overstates the real peak because each split peaks at a different time. The agent must pick the table whose split matches the question.”

### CDN-RULE-0003 · CDN offload and aggregation thresholds

CDN targets 0.88 offload, 0.75 aggregation utilisation, and treats offload below 0.65 as an anomaly. No lead time is defined for CDN. ^CDN-RULE-0003

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `thresholds.yaml`
- **Tags:** #threshold
- **Sources:**
    - GitHub (company repos): thresholds.yaml (`sample_pack/07_repos/usdp/config/thresholds.yaml`) — “cdn: offload_target: 0.88 agg_util: 0.75 anomaly_offload_floor: 0.65”

### CDN-RULE-0004 · Offload anomaly floor 0.65 excludes days from trend fitting

Days where offload is below anomaly_offload_floor (0.65) are excluded from trend fitting. The example is BLLON on 2026-11-21 to 2026-11-23, linked to INC0874412. ^CDN-RULE-0004

- **Status:** proposed · **Confidence:** 0.85 · explicit · **Since:** 2026-11-21
- **Keys:** `INC0874412`, `BLLON`, `anomaly_offload_floor`
- **Tags:** #data-quality #forecasting #team:FCST
- **Sources:**
    - GitHub (company repos): cache_sizing.py (`sample_pack/07_repos/usdp/usdp/domains/cdn/cache_sizing.py`) — “Days with offload < anomaly_offload_floor (0.65) are excluded from trend fitting (e.g. BLLON 2026-11-21..23, INC0874412).”

## Work practices and procedures

_None yet._

## Decisions

### CDN-DEC-0001 · CDN trend fitting excludes incident anomaly days

After INC0874412, CDN trend fitting excludes the anomaly days so that incident-driven traffic does not distort growth forecasts. ^CDN-DEC-0001

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Also relevant to:** [[SHARED]]
- **Keys:** `INC0874412`, `51b0d3f`
- **Tags:** #team:FCST #forecasting
- **Sources:**
    - [Confluence: BB-DOC-PIR PIR INC0874412 BLLON CDN Offload Drop and Telia Congestion](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163142542/BB-DOC-PIR+PIR+INC0874412+BLLON+CDN+Offload+Drop+and+Telia+Congestion) — “CDN trend fitting excludes the anomaly days.”
    - GitHub (company repos): GIT_LOG.txt (`sample_pack/07_repos/usdp/GIT_LOG.txt`) — “commit 51b0d3f 2026-11-24 cds-modelling cdn: exclude offload anomalies < 0.65 from trend (INC0874412)”

## Data sources and definitions

### CDN-DEF-0001 · Split ratios per ISP do not sum to one

Split ratios are independent per provider/ISP, not shares that sum to 1 across ISPs. For Akamai, the six ISP values sum to between 2.26 and 3.56 per month. Each value is probably the fraction of an ISP's traffic served by that provider's domain. Do not normalise or sum the values across ISPs as if they were a distribution. ^CDN-DEF-0001

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `uk_cdn_log_provider_domain_isp_split_ratio_monthly`
- **Tags:** #split-ratio #data-interpretation
- **Sources:**
    - Sauron: uk_cdn_log_provider_domain_isp_split_ratio_monthly.csv (`sample_pack/02_sauron/uk_cdn_log_provider_domain_isp_split_ratio_monthly.csv`) — “SELECT provider, month_start, sum(split_ratio) ... GROUP BY provider, month_start → Akamai 2026-01 sum=3.564 over 6 ISPs; 2026-10 sum=2.262”

### CDN-DEF-0002 · Kamara video QoE daily table definition

uk_npa_kamara_video_qoe_daily holds daily video QoE per region (rebuffer ratio %, average bitrate Mbps, video start failure %, sessions) for the single service SkyGo/NOW VOD. It covers 6 regions (London, South West, Yorkshire, Scotland, North West, Midlands) from 2026-06-15 to 2026-12-13, with 1092 rows (182 days x 6 regions). ^CDN-DEF-0002

- **Status:** proposed · **Confidence:** 0.70 · explicit
- **Keys:** `uk_npa_kamara_video_qoe_daily`
- **Tags:** #team:NPA #qoe #kamara
- **Sources:**
    - Metrics (BigQuery): uk_npa_kamara_video_qoe_daily.csv (`sample_pack/03_metrics/npa/uk_npa_kamara_video_qoe_daily.csv`) — “source: 1 distinct; values: kamara_synthetic (1092); service: SkyGo/NOW VOD (1092)”

### CDN-DEF-0003 · Definition of the USDP CDN capacity requirements table

This table holds the monthly forecast peak utilisation per CDN LAG for run 412, covering 36 months from 2027-01 to 2029-12. Each row carries capacity in Gbps, a fixed 75% threshold, a breach flag and a proposed action. There are 28 objects and 1008 rows, and the table only has the domain CDN. Object names follow the pattern LAG~A:Bundle-EtherX~B:Bundle-EtherY. ^CDN-DEF-0003

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `usdp_cdn_capacity_requirements_run412`
- **Tags:** #usdp #schema
- **Sources:**
    - Planning models: usdp_cdn_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_cdn_capacity_requirements_run412.csv`) — “Columns: object, metric=link_peak_util, month_start, forecast_util_pct, capacity, capacity_unit=Gbps, threshold_pct=75, breach, proposed_action”

### CDN-DEF-0004 · Kamara video QoE alerting threshold

Kamara alerts on video quality of experience by region. The default threshold is a rebuffer ratio of 0.5%. ^CDN-DEF-0004

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `Kamara`
- **Tags:** #team:NPA #alerting #QoE
- **Sources:**
    - [Confluence: BB-DOC-NPA Night's Watch and Kamara Alerting](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163118785/BB-DOC-NPA+Night's+Watch+and+Kamara+Alerting) — “Kamara | Video QoE by region | rebuffer ratio 0.5%”

### CDN-DEF-0005 · CDN cache egress and origin spill sizing formula

CDN cache egress is computed as peak viewers multiplied by bitrate in Mbps, divided by 1000 to give Gbps. Origin spill is egress multiplied by (1 - offload). The default offload target is 0.88, loaded from the cdn thresholds config. ^CDN-DEF-0005

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `required_cache_egress`, `offload_target`
- **Tags:** #sizing #offload
- **Sources:**
    - GitHub (company repos): cache_sizing.py (`sample_pack/07_repos/usdp/usdp/domains/cdn/cache_sizing.py`) — “offload = offload or th["offload_target"] # 0.88 egress = viewers_peak * bitrate_mbps / 1000 # Gbps origin = egress * (1 - offload)”
    - GitHub (company repos): cache_sizing.py (`sample_pack/07_repos/usdp/usdp/domains/cdn/cache_sizing.py`) — “origin = egress * (1 - offload) # spills to SuperCore / PNT”

### CDN-DEF-0006 · CDN log provider/domain/ISP split ratio table structure and usage

This is a monthly reference table. It holds one row per provider (SkyCDN, Akamai, Fastly, Cloudfront), its VOD domain, and ISP (BT, Virgin Media, Vodafone, TalkTalk, Sky Broadband, Other), covering 2026-01 to 2026-12. The catalogue guidance says not to sum peaks across brand/service splits, and to use the table whose split matches the question. ^CDN-DEF-0006

- **Status:** proposed · **Confidence:** 0.70 · explicit
- **Keys:** `uk_cdn_log_provider_domain_isp_split_ratio_monthly`
- **Tags:** #reference #cdn-logs
- **Sources:**
    - Sauron: uk_cdn_log_provider_domain_isp_split_ratio_monthly.csv (`sample_pack/02_sauron/uk_cdn_log_provider_domain_isp_split_ratio_monthly.csv`) — “288 rows; month_start 12 distinct 2026-01-01..2026-12-01; 4 providers x 4 domains x 6 ISPs; usage_guidance: 'Do not sum peaks across brand/service splits; use the table matching the question's split.'”

### CDN-DEF-0007 · CDN SNMP daily link peak table definition

uk_cdn_snmp_link_peak_daily holds one row per CDN link per day, 28 links over 182 days (2026-06-15 to 2026-12-13). Each row is the p95 of 5-minute samples within the evening peak window (20:00-21:15 UTC). It gives peak in/out Gbps and peak utilisation percent against LAG capacity. Use it for CDN link headroom, not for average load. ^CDN-DEF-0007

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `uk_cdn_snmp_link_peak_daily`
- **Tags:** #snmp #p95 #peak-window #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_cdn_snmp_link_peak_daily.csv (`sample_pack/03_metrics/snmp/uk_cdn_snmp_link_peak_daily.csv`) — “method: p95_5min_in_peak_window (5096 rows); peak_hour_utc range 20:00:00 .. 21:15:00; peak_util_pct 28.38 .. 74.63”

## Incidents and lessons

### CDN-LES-0001 · Emergency SkyCDN rollback CHG0331190 on cdn-cache-03.bllon during incident window

Emergency change CHG0331190 rolled back the SkyCDN edge software to 4.17.3 on cdn-cache-03.bllon on 2026-11-23, in a one-hour window. The date falls inside the bllon incident window 2026-11-20 to 2026-11-24, so the rollback is probably related to that incident. Cross-check against the incident data. ^CDN-LES-0001

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `CHG0331190`, `cdn-cache-03.bllon`, `INC0874412`, `PRB0061203`
- **Tags:** #emergency #rollback #incident
- **Sources:**
    - ITSM (Spark): spark_changes_export.csv (`sample_pack/04_logs/itsm/spark_changes_export.csv`) — “CHG0331190,Emergency,Closed,2026-11-23 10:30:00,2026-11-23 11:30:00,cdn-cache-03.bllon,Rollback SkyCDN edge to 4.17.3,Moderate,”
    - ITSM (Spark): spark_incidents_export.csv (`sample_pack/04_logs/itsm/spark_incidents_export.csv`) — “INC0874412,2026-11-21 19:02:00,2026-11-23 11:30:00,P2,Closed,VOD rebuffering London - BLLON CDN offload drop causing Telia transit congestion,cdn-cache-03.bllon,CDN Operations,CHG0331190,PRB0061203,Edge release 4.18.0 e…”

### CDN-LES-0002 · Bundle-level SNMP status hides member link failure in INC0874412

The BLLON incident-window extract (2026-11-20 to 11-24, 5-minute samples) shows ifOperStatus 'up' on every row. The PIR for INC0874412 reports a cda0.bllon member link down on 2026-11-21 at 18:40. Bundle-level SNMP status therefore does not reveal a member-link failure. Member-level interfaces or alarms are needed to detect it. ^CDN-LES-0002

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `INC0874412`, `cda0.bllon`, `pt0.bllon`, `pt1.bllon`
- **Tags:** #snmp #incident #detection-gap #team:NPA
- **Sources:**
    - Metrics (BigQuery): bllon_incident_window_5min_20261120_20261124.csv (`sample_pack/03_metrics/snmp/bllon_incident_window_5min_20261120_20261124.csv`) — “SQL grouped by device/interface: ifOperStatus has 1 distinct value (up) across all 11520 rows; PIR timeline says '18:40 [BLLON] hit ratio drops below 0.6; cda0.bllon member link down'”

### CDN-LES-0003 · INC0874412 root cause: edge release 4.18.0 eviction bug at BLLON

INC0874412 was caused by an edge software eviction bug (release 4.18.0) on cdn-cache-03.bllon. This dropped the BLLON hit ratio below 0.6 from 2026-11-21. A rollback to 4.17.3 (CHG0331190) on 2026-11-23 restored service. ^CDN-LES-0003

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Also relevant to:** [[PNT]]
- **Keys:** `INC0874412`, `cdn-cache-03.bllon`, `CHG0331190`
- **Tags:** #incident #pir
- **Sources:**
    - [Confluence: BB-DOC-PIR PIR INC0874412 BLLON CDN Offload Drop and Telia Congestion](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163142542/BB-DOC-PIR+PIR+INC0874412+BLLON+CDN+Offload+Drop+and+Telia+Congestion) — “Root cause Edge software eviction bug. Contributing factor: planning did not model CDN offload loss as extra transit demand.”

## Known issues and data quality

### CDN-ISS-0001 · Split ratios are highly volatile month to month

Ratios are very volatile. Individual values range from about 0.004 to 0.999 with no stable per-ISP level (averages 0.44–0.55). Month-to-month swings are large, and the 2026-12 values may be incomplete or synthetic. Treat them with caution as planning inputs for CDN traffic split. ^CDN-ISS-0001

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Tags:** #data-quality #volatility #team:FCST
- **Sources:**
    - Sauron: uk_cdn_log_provider_domain_isp_split_ratio_monthly.csv (`sample_pack/02_sauron/uk_cdn_log_provider_domain_isp_split_ratio_monthly.csv`) — “Per-ISP split_ratio ranges 0.004..0.999; BT avg 0.492 (0.012–0.993); monthly values for Akamai swing 2.26 to 3.56 in summed ratio”

### CDN-ISS-0002 · Open action: do CDN-to-SuperCore upgrades depend only on Fluent output?

An open action is for CDS to confirm whether CDN-to-SuperCore upgrades rely only on Fluent output. ^CDN-ISS-0002

- **Status:** proposed · **Confidence:** 0.60 · explicit
- **Also relevant to:** [[SC]]
- **Keys:** `CDS`, `Fluent`
- **Sources:**
    - [Confluence: BB-DOC-MTG Meeting notes 2026-12-02 uSDP Technical Discussion](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163150461/BB-DOC-MTG+Meeting+notes+2026-12-02+uSDP+Technical+Discussion) — “Action: CDS to confirm whether CDN-to-SuperCore upgrades rely on Fluent output only.”

### CDN-ISS-0003 · Cache hit ratio is used as proxy for offload in anomaly filter

The code filters on the cache_hit_ratio column while the docstring and threshold name refer to offload. This suggests that cache hit ratio is used as a proxy for offload, which is inferred and not stated. ^CDN-ISS-0003

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `drop_anomalies`, `cache_hit_ratio`
- **Tags:** #definition #data-quality
- **Sources:**
    - GitHub (company repos): cache_sizing.py (`sample_pack/07_repos/usdp/usdp/domains/cdn/cache_sizing.py`) — “return df[df.cache_hit_ratio >= floor]”

### CDN-ISS-0004 · Kamara QoE data is synthetic

Every row in the Kamara QoE table is labelled source=kamara_synthetic, so the data is synthetic and not measured customer experience. It should not be used as evidence of real QoE impact or to trigger capacity upgrades until real Kamara data replaces it. ^CDN-ISS-0004

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `uk_npa_kamara_video_qoe_daily`
- **Tags:** #team:NPA #data-quality #synthetic
- **Sources:**
    - Metrics (BigQuery): uk_npa_kamara_video_qoe_daily.csv (`sample_pack/03_metrics/npa/uk_npa_kamara_video_qoe_daily.csv`) — “source: 1 distinct; values: kamara_synthetic (1092)”

## Contradictions under review

_None._

## Open questions for reviewers

_None._

## Answered questions

- **Q-CDN-0001**: Please confirm CDN-FACT-0001: ifInErrors is a low, steady background of 0-3 per sample, about 265-299 in total per interface over 5 days. It is evenly spread across interfaces. It looks like baseline noise rather than an incident signal.
    - **Answer** (@itl609 (PR #3)): Confirmed. ifInErrors at 0-3 per sample is baseline noise, not an incident signal.
- **Q-CDN-0002**: Is split_ratio the share of each ISP's CDN traffic served by that provider? If so, why do the ratios across providers and ISPs not sum to 1?
    - **Answer** (@itl609 (PR #3)): split_ratio is the share of an ISP's traffic for a content domain that is delivered by that CDN provider. It is normalised per ISP and domain, not across providers, so values do not sum to 1 across providers or ISPs. Never sum split ratios. (sample)
- **Q-CDN-0003**: The table includes 2026-12-01, which is the current month. Is that value actual or forecast?
    - **Answer** (@itl609 (PR #3)): The 2026-12-01 row is month-to-date actuals, not forecast. It is partial until the month closes, so exclude it from monthly trends. (sample)

## Reviewer rulings

Rules the agents follow in every run.

- **R-0001**: In CDN monthly tables, the current month is a partial month-to-date value and must not be compared with full months. _(@itl609 (PR #3))_

## Change log

- `run-20261218-1610`: updated 1
- `run-20261218-1236`: added 29
