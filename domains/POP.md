---
type: domain
title: Point of Presence (TA, BNG, PR, AR at PoP sites)
description: 'Reviewed knowledge for the POP domain: facts, rules, practices, decisions, issues.'
domain: POP
tags:
- domain/POP
status: draft
entry_count: 31
open_questions: 27
generated:
  by: nkp/0.1
  at: '2026-12-18T12:10:58Z'
sources:
- resource: kb/POP.jsonl
  title: Machine-readable entries
---

# POP · Point of Presence (TA, BNG, PR, AR at PoP sites)

> [!summary]
> The POP domain covers BNG session licences and intra-site LAG links (800, 1200 or 1600G) at PoP sites, tracked through link peak utilisation and BNG session utilisation. The main rules trigger ADD_BNG_OR_LICENCE when BNG sessions reach 85% of the 64,000 licence, trigger AUGMENT_LAG_+1x400G when link peak utilisation reaches 75%, and require POP-N1 post-failure utilisation of a surviving TA->PR path to stay at or below 100%. PoP upgrades have a 16-week lead time and are flagged LATE when the required date has passed. The most serious risks are at thlon: bng1.thlon has been at or above 85% of licence for 182 days and is the only BNG breaching in the forecast, and the pr0.thlon-ta0.thlon LAG is forecast at 87.6% in 2027-01 with a peak of 126.27%. Both thlon upgrades had a required in-service date of 2026-10-01, which is past, while the Dorset date for UPG-POP-0039 is 2027-04-12. The N-1 test also failed for ta1.thlon->pr1.thlon at 1.31, though the N-1 model is described as conservative and its code relies on name matching. Open questions include the CPU data, which is capped near 55% and may be synthetic, and the inferred thresholds; all entries are still proposed.

## Key facts and relationships

### POP-FACT-0001 · TG0461 TA uplift THLON on 2027-04-12

TG0461 'TA Uplift THLON' is dated 2027-04-12 and augments the ta0/ta1.thlon uplinks to pr0/pr1. It is tagged to the pop domain. ^POP-FACT-0001

- **Status:** proposed · **Confidence:** 0.75 · explicit · **Since:** 2027-04-12
- **Keys:** `TG0461`, `ta0.thlon`, `ta1.thlon`, `pr0`, `pr1`
- **Tags:** #thlon #uplift
- **Sources:**
    - PlanNet: dcim_tgs.json (`sample_pack/01_plannet/dcim_tgs.json`) — “61,TA Uplift THLON,2027-04-12,ta0/ta1.thlon uplink augment to pr0/pr1,TG0461,"[""pop""]",[2]”

### POP-FACT-0002 · BNG session utilisation grows steadily across all BNGs

Session utilisation rose on all 16 BNGs over the 6 months, typically by 3 to 7 percentage points. The highest after bng1.thlon are bng1.brbri (79.7%), bng0.ldlee (79.1%), bng0.gsgla (77.1%) and bng0.pledi (77.0%). These are the next licence candidates if growth continues. ^POP-FACT-0002

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `bng1.brbri`, `bng0.ldlee`, `bng1.thlon`, `bng0.gsgla`, `bng0.pledi`
- **Tags:** #growth #trend #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_pop_bng_sessions_daily.csv (`sample_pack/03_metrics/bng/uk_pop_bng_sessions_daily.csv`) — “2026-06-15 vs 2026-12-13 util: bng1.brbri 72.84->79.3, bng0.ldlee 68.92->75.99, bng1.thlon 86.46->91.61”

### POP-FACT-0003 · POP link structure: intra-site LAG bundles of 800/1200/1600G

POP links are LAG bundles between BNG and TA, PR and TA, BNG and PR, or PR and PR within a site. Capacities are 800, 1200 or 1600 Gbps. The 56 links cover 32 NEs across the sites. Utilisation is computed against LAG capacity, so a member-link change alters the denominator. ^POP-FACT-0003

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `bng0`, `ta0`, `pr0`, `pr1`, `bng0.thlon`, `ta0.thlon`, `pr0.eqmnc`, `pr1.eqmnc`
- **Tags:** #topology #lag #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_pop_snmp_link_peak_daily.csv (`sample_pack/03_metrics/snmp/uk_pop_snmp_link_peak_daily.csv`) — “link_name LAG~bng0.thlon:Bundle-Ether70~ta0.thlon:Bundle-Ether181; LAG~pr0.eqmnc...~pr1.eqmnc; capacity_gbps 800..1600”

### POP-FACT-0004 · THLON POP evening breaches: bng1 sessions and pr0-ta0 link

Two real-looking POP warnings with time windows are a BNG session utilisation breach on bng1.thlon (98.3% vs 95%) on 22 Nov evening, and a pr0.thlon to ta0.thlon link at 86.4% on 3 Dec evening. Both lasted about 1 to 1.5 hours and have no linked incident. ^POP-FACT-0004

- **Status:** proposed · **Confidence:** 0.50 · explicit
- **Keys:** `bng1.thlon`, `pr0.thlon`, `ta0.thlon`, `NW-2026-11-22-0103`, `NW-2026-12-03-0007`
- **Tags:** #peak-evening #team:NPA
- **Sources:**
    - Night's Watch alerts: nights_watch_kamara_alerts.jsonl (`sample_pack/04_logs/alerts/nights_watch_kamara_alerts.jsonl`) — “NW-2026-11-22-0103 bng1.thlon session_util_pct 98.3 vs 95.0, 2026-11-22 21:14-22:40; NW-2026-12-03-0007 pr0.thlon<->ta0.thlon util_pct 86.4 vs 85”

### POP-FACT-0005 · UPG-POP-0039 allocates one port on ta0.thlon

UPG-POP-0039 (400G add, ta0.thlon to pr0.thlon, 2027-04-12) is allocated on ta0.thlon port 0/6/0/30. It needs no new hardware. The output lists only the ta0.thlon end. ^POP-FACT-0005

- **Status:** proposed · **Confidence:** 0.50 · implicit · **Since:** 2027-04-12
- **Keys:** `DR-0002`, `UPG-POP-0039`, `ta0.thlon`, `pr0.thlon`, `QDD-400G-ZR-`
- **Sources:**
    - Planning models: dorset_output_run412.csv (`sample_pack/05_models/dorset/dorset_output_run412.csv`) — “DR-0002,ta0.thlon,0/6,0/6/0/30,QDD-400G-ZR-S,,False,OK”

### POP-FACT-0006 · 21 POP LAGs breach 75%; remedy is +1x400G

In run 412, 21 of 56 POP LAGs breach 75% at some point in the horizon: 10 at 1200G, 6 at 800G and 5 at 1600G. The proposed action for breaching link-months is AUGMENT_LAG_+1x400G, which appears on 323 rows. The action is applied to every month from the breach onwards, so planners should count it once per LAG, not once per row. ^POP-FACT-0006

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `run412`
- **Tags:** #augment #run412
- **Sources:**
    - Planning models: usdp_pop_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_pop_capacity_requirements_run412.csv`) — “breach_objs: 10 (1200G), 6 (800G), 5 (1600G); 323 rows with AUGMENT_LAG_+1x400G”

### POP-REL-0001 · POP capacity measured via link peak util and BNG session util

POP capacity is tracked with two measures. One is TA-to-PR link peak utilisation, taken from uk_pop_snmp_link_peak_daily (shown for THLON, pr0.thlon and ta0.thlon). The other is BNG session utilisation, taken from uk_pop_bng_sessions_daily. ^POP-REL-0001

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `uk_pop_snmp_link_peak_daily`, `uk_pop_bng_sessions_daily`, `pr0.thlon`, `ta0.thlon`
- **Tags:** #metrics
- **Sources:**
    - Grafana: ndss_capacity_overview_dashboard.json (`sample_pack/03_metrics/grafana/ndss_capacity_overview_dashboard.json`) — “SELECT date, peak_util_pct FROM uk_pop_snmp_link_peak_daily WHERE ne1='pr0.thlon' AND ne2='ta0.thlon'”

### POP-REL-0002 · PoP planning runs downstream of Metro GEA planning

Metro GEA planning runs after the forecast and before PoP planning in a serial chain. PoP planning therefore consumes Metro GEA results, or at least waits for them. SuperCore, CDN and PNT planning run in parallel off the forecast and do not depend on Metro. ^POP-REL-0002

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `metro_gea_planning`, `pop_planning`
- **Tags:** #dependency
- **Sources:**
    - GitHub (company repos): usdp_uk_weekly.py (`sample_pack/07_repos/usdp/dags/usdp_uk_weekly.py`) — “tasks["uchronia_forecast"] >> tasks["metro_gea_planning"] >> tasks["pop_planning"]”

### POP-REL-0003 · Metro MAs dual-home to ta0/ta1, demand split 50/50

Each Metro aggregation (MA) node homes dually to ta0 and ta1 at its parent PoP, as recorded in group_metro_topology_edge. Metro demand is split 50/50 across the two TAs in the normal state. ^POP-REL-0003

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `group_metro_topology_edge`, `ta0`, `ta1`, `aggregate_metro_to_ta`
- **Tags:** #dual-homing #metro-to-pop
- **Sources:**
    - GitHub (company repos): planning.py (`sample_pack/07_repos/usdp/usdp/domains/pop/planning.py`) — “Each MA homes dual to ta0/ta1 at its parent PoP (group_metro_topology_edge). Demand is split 50/50 in normal state.”

## Rules, thresholds and policies

### POP-RULE-0001 · POP-BNG-85 BNG session licence threshold

When a BNG's sessions reach 85% or more of its licence, the action is ADD_BNG_OR_LICENCE. Either another BNG or more licence capacity is added. ^POP-RULE-0001

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `POP-BNG-85`
- **Tags:** #planning-rules #bng
- **Sources:**
    - [Confluence: BB-DOC-POP Planning and Resilience Rules](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163047514/BB-DOC-POP+Planning+and+Resilience+Rules) — “POP-BNG-85 | BNG | sessions >= 85% licence | ADD_BNG_OR_LICENCE”

### POP-RULE-0002 · POP run412 thresholds: 75% for links, 85% for BNG sessions

Run 412 POP requirements cover 72 objects over 36 months from 2027-01 to 2029-12. Of these, 56 are LAG links evaluated as link_peak_util and 16 are BNGs evaluated as bng_session_util. The link breach threshold is 75% of capacity (800, 1200 or 1600 Gbps). The BNG session threshold is 85% of 64000 sessions. Both thresholds are inferred from the data. ^POP-RULE-0002

- **Status:** proposed · **Confidence:** 0.85 · implicit
- **Keys:** `run412`
- **Tags:** #threshold #run412
- **Sources:**
    - Planning models: usdp_pop_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_pop_capacity_requirements_run412.csv`) — “SELECT metric, threshold_pct ... group by: bng_session_util threshold 85, 64000 sessions, 16 objects; link_peak_util threshold 75, capacities 800/1200/1600 Gbps”

### POP-RULE-0003 · POP-LINK-75 LAG augment trigger at 75% peak utilisation

For PoP LAGs on TA->PR, TA->BNG and BNG->PR links, peak utilisation of 75% or more triggers the action AUGMENT_LAG_+1x400G, which adds one 400G member to the LAG. ^POP-RULE-0003

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `POP-LINK-75`
- **Tags:** #planning-rules #lag
- **Sources:**
    - [Confluence: BB-DOC-POP Planning and Resilience Rules](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163047514/BB-DOC-POP+Planning+and+Resilience+Rules) — “POP-LINK-75 | TA->PR, TA->BNG, BNG->PR LAG | peak util >= 75% | AUGMENT_LAG_+1x400G”

### POP-RULE-0004 · POP-N1 resilience rule for TA pairs

For each PoP with a TA pair, after the failure of one TA the surviving TA->PR path must stay at or below 100% utilisation. If it does not, the surviving path must be augmented. ^POP-RULE-0004

- **Status:** proposed · **Confidence:** 0.88 · explicit
- **Keys:** `POP-N1`
- **Tags:** #n-1 #resilience
- **Sources:**
    - [Confluence: BB-DOC-POP Planning and Resilience Rules](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163047514/BB-DOC-POP+Planning+and+Resilience+Rules) — “POP-N1 | TA pair at a PoP | after failure of one TA, surviving TA->PR util <= 100% | augment surviving path”

### POP-RULE-0005 · PoP upgrade lead time is 16 weeks; past-due upgrades flagged LATE

PoP upgrades have a 16-week lead time. The pipeline flags an upgrade as LATE when its required-in-service date is already in the past. Upgrades therefore need to be triggered at least 16 weeks before the need date. ^POP-RULE-0005

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Tags:** #lead-time #late
- **Sources:**
    - [Confluence: BB-DOC-POP Planning and Resilience Rules](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163047514/BB-DOC-POP+Planning+and+Resilience+Rules) — “Lead time 16 weeks. Upgrades whose required-in-service date is already in the past are flagged LATE by the pipeline.”

### POP-RULE-0006 · TA LAG members planned at 400G

The Dorset planning rules give TA (PoP transit aggregation) LAG members a rate of 400G. No maximum member count is defined for TA. ^POP-RULE-0006

- **Status:** proposed · **Confidence:** 0.60 · explicit
- **Keys:** `dorset`, `templates.json`
- **Tags:** #lag #dorset
- **Sources:**
    - GitHub (company repos): templates.json (`sample_pack/07_repos/dorset/templates.json`) — “"TA": {"lag_member_rate": "400G"}”

### POP-RULE-0007 · BNG session utilisation threshold 0.85 triggers ADD_BNG_OR_LICENCE

A BNG needs action when forecast session utilisation is at or above 0.85 (the pop.bng_session_util threshold). The resulting action is ADD_BNG_OR_LICENCE, meaning add a BNG or session licence capacity. ^POP-RULE-0007

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `bng_session_util`, `ADD_BNG_OR_LICENCE`
- **Tags:** #threshold #bng
- **Sources:**
    - GitHub (company repos): planning.py (`sample_pack/07_repos/usdp/usdp/domains/pop/planning.py`) — “th = load_thresholds()["pop"]["bng_session_util"] # 0.85 ... # -> ADD_BNG_OR_LICENCE”

### POP-RULE-0008 · POP-N1: TA N-1 post-failure utilisation must be <= 100%

Rule POP-N1 requires that after failure of any single TA at a site, all of its load moves to the surviving TA->PR path and post-failure utilisation stays at or below 1.0 (100%). ^POP-RULE-0008

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `POP-N1`, `n_minus_1`
- **Tags:** #n-1 #resilience
- **Sources:**
    - GitHub (company repos): planning.py (`sample_pack/07_repos/usdp/usdp/domains/pop/planning.py`) — “Post-failure util must stay <= 1.0 (rule POP-N1).”

## Work practices and procedures

### POP-PRAC-0001 · N-1 model is conservative: failed load added to every surviving TA->PR edge

The N-1 check adds the failed TA's whole node load to the load on every remaining TA->PR edge, and divides by that edge's capacity. It therefore assumes all traffic shifts onto each surviving edge, which is conservative where there are several surviving TAs or paths. It also applies the same rule to every surviving TA->PR edge, including ones at other sites. ^POP-PRAC-0001

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `n_minus_1`
- **Tags:** #n-1 #modelling-assumption
- **Sources:**
    - GitHub (company repos): planning.py (`sample_pack/07_repos/usdp/usdp/domains/pop/planning.py`) — “results[(failed, u, v)] = (d["load"] + graph.nodes[failed]["load"]) / d["capacity"]”

## Decisions

_None yet._

## Data sources and definitions

### POP-DEF-0001 · POP object naming convention for LAGs

POP link objects are named LAG~<devA>:<bundle>~<devB>:<bundle>. They connect BNG to TA, PR to TA, or PR to PR within a site. BNG objects are named by device only. Join to DCIM on these names. ^POP-DEF-0001

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `bng0.thlon`, `ta0.thlon`
- **Tags:** #naming
- **Sources:**
    - Planning models: usdp_pop_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_pop_capacity_requirements_run412.csv`) — “object naming LAG~bng0.thlon:Bundle-Ether70~ta0.thlon:Bundle-Ether181”

### POP-DEF-0002 · uk_pop_bng_sessions_daily definition

uk_pop_bng_sessions_daily has one row per BNG per day, covering 16 BNGs across 8 sites (2 per site), from 2026-06-15 to 2026-12-13. Utilisation is daily peak active sessions divided by the licence cap, which is a uniform 64,000 for every BNG. Other columns are cpu_peak_pct and pppoe_setup_failures. ^POP-DEF-0002

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `uk_pop_bng_sessions_daily`
- **Tags:** #dataset
- **Sources:**
    - Metrics (BigQuery): uk_pop_bng_sessions_daily.csv (`sample_pack/03_metrics/bng/uk_pop_bng_sessions_daily.csv`) — “session_licence_cap 1 distinct: 64000; session_util_pct = active_sessions_peak/64000 (e.g. 37177 -> 58.09)”

### POP-DEF-0003 · POP SNMP daily peak table definition and method

uk_pop_snmp_link_peak_daily holds one row per POP LAG per day (56 links, 182 days, 2026-06-15 to 2026-12-13, no missing days). Peak values are the p95 of 5-minute samples within the evening peak window (20:00-21:15 UTC). The table gives peak_in_gbps, peak_out_gbps, capacity_gbps and peak_util_pct. Traffic is strongly inbound-dominant: in is roughly 250-1150 Gbps against out of 22-217 Gbps. ^POP-DEF-0003

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `uk_pop_snmp_link_peak_daily`
- **Tags:** #snmp #method #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_pop_snmp_link_peak_daily.csv (`sample_pack/03_metrics/snmp/uk_pop_snmp_link_peak_daily.csv`) — “method: p95_5min_in_peak_window (10192 rows); peak_hour_utc 20:00:00..21:15:00; peak_util_pct 31.05..96.01”

## Incidents and lessons

_None yet._

## Known issues and data quality

### POP-ISS-0001 · bng1.thlon is near its session licence cap

bng1.thlon was at or above 85% of its 64,000 session licence on every one of the 182 days from 2026-06-15 to 2026-12-13. It peaked at 93.45% (59,805 sessions) and was 91.61% on 2026-12-13. No other BNG exceeded 79.7%, so it is a clear outlier and the top licence-headroom risk. ^POP-ISS-0001

- **Status:** proposed · **Confidence:** 0.90 · implicit
- **Keys:** `bng1.thlon`, `THLON`, `bng1.brbri`, `bng0.thlon`, `bng0.eqmnc`, `bng1.eqmnc`
- **Tags:** #session-licence #capacity-risk #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_pop_bng_sessions_daily.csv (`sample_pack/03_metrics/bng/uk_pop_bng_sessions_daily.csv`) — “SQL: group by bng -> bng1.thlon max session_util_pct 93.45, avg 89.18, 182 of 182 days >=85%, last >=90% on 2026-12-13; next highest bng1.brbri 79.69”
    - Metrics (BigQuery): uk_pop_bng_sessions_daily.csv (`sample_pack/03_metrics/bng/uk_pop_bng_sessions_daily.csv`) — “bng0.thlon avg 60.2% max 62.88 vs bng1.thlon avg 89.2% max 93.45; bng0.eqmnc max 62.81 vs bng1.eqmnc 67.22”

### POP-ISS-0002 · CPU peak does not track session load

CPU peaks are capped at about 55% for every BNG, whether utilisation is 63% or 93%. The BNG session licence, not CPU, therefore appears to be the binding constraint. The CPU data may be synthetic or clipped. ^POP-ISS-0002

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Tags:** #data-quality
- **Sources:**
    - Metrics (BigQuery): uk_pop_bng_sessions_daily.csv (`sample_pack/03_metrics/bng/uk_pop_bng_sessions_daily.csv`) — “cpu_peak_pct range 25.0 .. 55.0; max cpu per BNG 54.5-55.0 even where utilisation is 63%”

### POP-ISS-0003 · N-1 resilience test shows ta1.thlon->pr1.thlon overload at 1.31

In Concourse usdp-ci build 1873, the POP resilience test test_n_minus_1_thlon_within_limits failed. After an N-1 failure, the link ta1.thlon->pr1.thlon reaches a post-failure utilisation of 1.31, above the 1.0 limit. That means it would be overloaded. ^POP-ISS-0003

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `ta1.thlon`, `pr1.thlon`, `test_n_minus_1_thlon_within_limits`, `usdp-ci build 1873`, `THLON`, `ta0.thlon`, `NDSS-301`, `POP-N1`, `UPG-POP-0039`, `TG0461`, `NDSS-120`
- **Tags:** #n-1 #resilience #ci
- **Sources:**
    - Logs: concourse_usdp-ci_build_1873.log (`sample_pack/04_logs/ci/concourse_usdp-ci_build_1873.log`) — “AssertionError: ta1.thlon->pr1.thlon post-failure util 1.31 > 1.0”
    - Logs: concourse_usdp-ci_build_1873.log (`sample_pack/04_logs/ci/concourse_usdp-ci_build_1873.log`) — “post-failure util 1.31 > 1.0”
    - [Confluence: BB-DOC-POP Planning and Resilience Rules](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163047514/BB-DOC-POP+Planning+and+Resilience+Rules) — “As of 2026-11-28 the N-1 check fails at THLON (ta1->pr1 131% after ta0 failure). Tracked in Jira NDSS-301.”
    - Jira: jira_ndss_issues_export.csv (`sample_pack/09_work_tracking/jira_ndss_issues_export.csv`) — “NDSS-301,Story,Fix N-1 resilience failure at THLON (ta1->pr1 131%),POP,To Do,NDSS Sprint 2026-25,3.0,NDSS-120,kp-storyline,Concourse build 1873 failing test_n_minus_1_thlon_within_limits; UPG-POP-0039 marked LATE vs TG0…”

### POP-ISS-0004 · THLON POP uplift and SC refresh have no mutual dependency

Neither TG depends on the other, although both work at THLON. The POP uplift and the SuperCore refresh are modelled as independent, and the data does not record any sequencing between them. ^POP-ISS-0004

- **Status:** proposed · **Confidence:** 0.40 · implicit
- **Also relevant to:** [[SC]]
- **Keys:** `TG0457`, `TG0461`
- **Tags:** #dependency #thlon
- **Sources:**
    - PlanNet: dcim_tgs.json (`sample_pack/01_plannet/dcim_tgs.json`) — “TG0457 dependencies [2]; TG0461 dependencies [2]”

### POP-ISS-0005 · Single POP link pr0.thlon-ta0.thlon is persistently above 80%

The pr0.thlon to ta0.thlon LAG (Bundle-Ether49/114, 1200G) is the only POP link in the SNMP data that is hot. Its peak utilisation averaged 84% and reached 96%, and it was at or above 80% on 144 of 182 days (2026-06-15 to 2026-12-13). Every other POP link peaked at about 71% or less, so this link is an upgrade or rebalancing candidate. ^POP-ISS-0005

- **Status:** proposed · **Confidence:** 0.90 · implicit
- **Keys:** `pr0.thlon`, `ta0.thlon`, `LAG~pr0.thlon:Bundle-Ether49~ta0.thlon:Bundle-Ether114`
- **Tags:** #capacity #hotspot #thlon #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_pop_snmp_link_peak_daily.csv (`sample_pack/03_metrics/snmp/uk_pop_snmp_link_peak_daily.csv`) — “pr0.thlon:Bundle-Ether49~ta0.thlon:Bundle-Ether114, 1200 Gbps: max util 96.0, avg 84.0, 144 of 182 days >=80%; next highest link max 70.7%”

### POP-ISS-0006 · UPG-POP-0039 Dorset date is later than required in-service

UPG-POP-0039 (+1x400G on the ta0.thlon to pr0.thlon LAG, forecast 87.6% against a 75% threshold) can be built with no hardware blockers (ta0.thlon 0/6/0/30). However, the Dorset date of 2027-04-12 is much later than the plan's required_in_service of 2026-10-01. ^POP-ISS-0006

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `UPG-POP-0039`, `DR-0002`, `TG0461`, `ta0.thlon`, `pr0.thlon`
- **Tags:** #dorset #date-mismatch
- **Sources:**
    - Planning models: dorset_input_run412.csv (`sample_pack/05_models/dorset/dorset_input_run412.csv`) — “DR-0002 UPG-POP-0039 ta0.thlon pr0.thlon 400 2027-04-12; usdp plan required_in_service 2026-10-01, TG0461”

### POP-ISS-0007 · Most urgent POP link: pr0.thlon–ta0.thlon already over at 2027-01

The pr0.thlon to ta0.thlon LAG (Bundle-Ether49/114) is forecast above threshold from the first month, 2027-01, and peaks at 126.27%. It is the most urgent POP link. Other early breaches are pr1.brbri-ta1.brbri in 2027-11, then bng0.brbri-ta0.brbri and pr0.eqmnc-pr1.eqmnc in 2028-01. ^POP-ISS-0007

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `pr0.thlon`, `ta0.thlon`, `LAG~pr0.thlon:Bundle-Ether49~ta0.thlon:Bundle-Ether114`, `pr1.brbri`, `ta1.brbri`, `bng0.brbri`, `ta0.brbri`, `pr0.eqmnc`, `pr1.eqmnc`
- **Tags:** #urgent #run412
- **Sources:**
    - Planning models: usdp_pop_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_pop_capacity_requirements_run412.csv`) — “LAG~pr0.thlon:Bundle-Ether49~ta0.thlon:Bundle-Ether114 first_breach 2027-01-01 max 126.27”

### POP-ISS-0008 · bng1.thlon is the only BNG over session threshold from day one

Only bng1.thlon breaches the BNG session threshold. It breaches in all 36 months, starting 2027-01, and peaks at 101.6% of 64000 sessions. The proposed action is ADD_BNG_OR_LICENCE. The other 15 BNGs have no breach. ^POP-ISS-0008

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `bng1.thlon`
- **Tags:** #bng #run412
- **Sources:**
    - Planning models: usdp_pop_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_pop_capacity_requirements_run412.csv`) — “bng1.thlon bng_session_util 2027-01-01 max 101.6 ADD_BNG_OR_LICENCE; 36 breach rows, 1 object”

### POP-ISS-0009 · thlon POP has the most severe and already-overdue breaches

The most urgent items are both at thlon. LAG pr0.thlon to ta0.thlon (UPG-POP-0039, TG0461) is forecast at 87.6% against a 75% threshold in 2027-01. bng1.thlon (UPG-POP-0102) is forecast at 88.35% session utilisation against 85%. Both required in-service dates were 2026-10-01, which is already in the past at the current date of 2026-12-18. ^POP-ISS-0009

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `UPG-POP-0039`, `UPG-POP-0102`, `TG0461`, `pr0.thlon`, `bng1.thlon`, `ta0.thlon`
- **Tags:** #urgent #overdue
- **Sources:**
    - Planning models: usdp_upgrade_plan_run412.csv (`sample_pack/05_models/usdp/usdp_upgrade_plan_run412.csv`) — “UPG-POP-0039,LAG~pr0.thlon:Bundle-Ether49~ta0.thlon:Bundle-Ether114,...,2027-01-01,87.6,1200,...,2026-10-01,TG0461; UPG-POP-0102,bng1.thlon,...,88.35,64000,sessions,85,...,2026-10-01”

### POP-ISS-0010 · N-1 code relies on device-name prefix/suffix matching

The code identifies TAs by node-name prefix 'ta' and site by name suffix. This depends on naming conventions and could mismatch sites whose names are suffixes of other site names. The edge loop is also not limited to the failed TA's site. ^POP-ISS-0010

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `n_minus_1`
- **Tags:** #data-quality #naming
- **Sources:**
    - GitHub (company repos): planning.py (`sample_pack/07_repos/usdp/usdp/domains/pop/planning.py`) — “for failed in [n for n in graph if n.startswith("ta") and n.endswith(site)]”

## Contradictions under review

_None._

## Open questions for reviewers

- **Q-POP-0001**: POP-ISS-0001 reports bng1.thlon at 93.45% of its licence from historical data. Run 412 forecasts it above 85% across all 36 months from 2027-01. Should this be linked as a related forecast and not merged? (about [[POP#^POP-ISS-0008|POP-ISS-0008]])
- **Q-POP-0002**: Is this new or a duplicate of METRO-DEF-0001? Metro MAs dual-home to ta0/ta1, demand split 50/50 (about [[POP#^POP-REL-0003|POP-REL-0003]])
- **Q-POP-0003**: Is this new or a duplicate of POP-RULE-0001? BNG session utilisation threshold 0.85 triggers ADD_BNG_OR_LICENCE (about [[POP#^POP-RULE-0007|POP-RULE-0007]])
- **Q-POP-0004**: Is this new or a duplicate of PNT-RULE-0002? POP-N1: TA N-1 post-failure utilisation must be <= 100% (about [[POP#^POP-RULE-0008|POP-RULE-0008]])
- **Q-POP-0005**: Is this new or a duplicate of POP-PRAC-0001? N-1 code relies on device-name prefix/suffix matching (about [[POP#^POP-ISS-0010|POP-ISS-0010]])
- **Q-POP-0006**: Is the THLON bng0/bng1 imbalance intentional, for example a primary/standby design? Is there a rebalancing or licence upgrade planned for bng1.thlon? (about [[POP#^POP-ISS-0001|POP-ISS-0001]], [[POP#^POP-ISS-0002|POP-ISS-0002]], [[POP#^POP-FACT-0002|POP-FACT-0002]], [[POP#^POP-DEF-0002|POP-DEF-0002]])
- **Q-POP-0007**: What is the planning threshold for BNG session utilisation, such as 80% or 85%, and what is the lead time to buy extra session licences? (about [[POP#^POP-ISS-0001|POP-ISS-0001]], [[POP#^POP-ISS-0002|POP-ISS-0002]], [[POP#^POP-FACT-0002|POP-FACT-0002]], [[POP#^POP-DEF-0002|POP-DEF-0002]])
- **Q-POP-0008**: Is cpu_peak_pct clipped at 55% or is it genuine? (about [[POP#^POP-ISS-0001|POP-ISS-0001]], [[POP#^POP-ISS-0002|POP-ISS-0002]], [[POP#^POP-FACT-0002|POP-FACT-0002]], [[POP#^POP-DEF-0002|POP-DEF-0002]])
- **Q-POP-0009**: Is 64,000 the real licence cap for all BNG models or a placeholder? (about [[POP#^POP-ISS-0001|POP-ISS-0001]], [[POP#^POP-ISS-0002|POP-ISS-0002]], [[POP#^POP-FACT-0002|POP-FACT-0002]], [[POP#^POP-DEF-0002|POP-DEF-0002]])
- **Q-POP-0010**: Is an upgrade already planned or in flight for the pr0.thlon to ta0.thlon LAG (e.g. in usdp_upgrade_plan)? Is its 84% average due to a LAG member down or to real growth? (about [[POP#^POP-ISS-0005|POP-ISS-0005]], [[POP#^POP-DEF-0003|POP-DEF-0003]], [[POP#^POP-FACT-0003|POP-FACT-0003]])
- **Q-POP-0011**: Is the 80% planning threshold applied to p95 peak utilisation for POP links? (about [[POP#^POP-ISS-0005|POP-ISS-0005]], [[POP#^POP-DEF-0003|POP-DEF-0003]], [[POP#^POP-FACT-0003|POP-FACT-0003]])
- **Q-POP-0012**: Is the 1.31 post-failure utilisation on ta1.thlon->pr1.thlon a real capacity risk or a synthetic-fixture artefact, given the worker is named synthetic-worker-03? (about [[POP#^POP-ISS-0003|POP-ISS-0003]], [[SHARED#^SHARED-PRAC-0002|SHARED-PRAC-0002]])
- **Q-POP-0013**: Is the 1.0 limit in test_n_minus_1_thlon_within_limits the official N-1 planning threshold for POP, or a test-specific value? (about [[POP#^POP-ISS-0003|POP-ISS-0003]], [[SHARED#^SHARED-PRAC-0002|SHARED-PRAC-0002]])
- **Q-POP-0014**: Is there an upgrade or ticket already raised for the ta1.thlon uplink? (about [[POP#^POP-ISS-0003|POP-ISS-0003]], [[SHARED#^SHARED-PRAC-0002|SHARED-PRAC-0002]])
- **Q-POP-0015**: Is the 2027-01 breach on pr0.thlon–ta0.thlon and bng1.thlon real current overload, or an artefact of the baseline and forecast start? Are upgrades already in flight? (about [[POP#^POP-DEF-0001|POP-DEF-0001]], [[POP#^POP-RULE-0002|POP-RULE-0002]], [[POP#^POP-FACT-0006|POP-FACT-0006]], [[POP#^POP-ISS-0007|POP-ISS-0007]], [[POP#^POP-ISS-0008|POP-ISS-0008]])
- **Q-POP-0016**: Does AUGMENT_LAG_+1x400G on a 800G LAG bring it below 75% in every case? Should some LAGs get a larger step? (about [[POP#^POP-DEF-0001|POP-DEF-0001]], [[POP#^POP-RULE-0002|POP-RULE-0002]], [[POP#^POP-FACT-0006|POP-FACT-0006]], [[POP#^POP-ISS-0007|POP-ISS-0007]], [[POP#^POP-ISS-0008|POP-ISS-0008]])
- **Q-POP-0017**: Is the 85% BNG threshold versus 75% for links an approved policy? (about [[POP#^POP-DEF-0001|POP-DEF-0001]], [[POP#^POP-RULE-0002|POP-RULE-0002]], [[POP#^POP-FACT-0006|POP-FACT-0006]], [[POP#^POP-ISS-0007|POP-ISS-0007]], [[POP#^POP-ISS-0008|POP-ISS-0008]])
- **Q-POP-0018**: Is the 16-week lead time the same for every upgrade type (LAG member, BNG, licence), or does it apply only to LAG augments? (about [[POP#^POP-ISS-0003|POP-ISS-0003]], [[POP#^POP-RULE-0001|POP-RULE-0001]], [[POP#^POP-RULE-0003|POP-RULE-0003]], [[POP#^POP-RULE-0004|POP-RULE-0004]], [[POP#^POP-RULE-0005|POP-RULE-0005]])
- **Q-POP-0019**: Is the 75% POP-LINK-75 threshold measured on the peak of a daily, weekly or busy-hour average, and over what horizon? (about [[POP#^POP-ISS-0003|POP-ISS-0003]], [[POP#^POP-RULE-0001|POP-RULE-0001]], [[POP#^POP-RULE-0003|POP-RULE-0003]], [[POP#^POP-RULE-0004|POP-RULE-0004]], [[POP#^POP-RULE-0005|POP-RULE-0005]])
- **Q-POP-0020**: What is the current status of NDSS-301? Is an augment already ordered, and will it be late given the 16-week lead time? (about [[POP#^POP-ISS-0003|POP-ISS-0003]], [[POP#^POP-RULE-0001|POP-RULE-0001]], [[POP#^POP-RULE-0003|POP-RULE-0003]], [[POP#^POP-RULE-0004|POP-RULE-0004]], [[POP#^POP-RULE-0005|POP-RULE-0005]])
- **Q-POP-0021**: Does the N-1 rule apply to BNG->PR paths, or only to TA->PR? (about [[POP#^POP-ISS-0003|POP-ISS-0003]], [[POP#^POP-RULE-0001|POP-RULE-0001]], [[POP#^POP-RULE-0003|POP-RULE-0003]], [[POP#^POP-RULE-0004|POP-RULE-0004]], [[POP#^POP-RULE-0005|POP-RULE-0005]])
- **Q-POP-0022**: Are the task callables really stubs, and where is the real planning logic for each task? (about [[POP#^POP-REL-0002|POP-REL-0002]], [[SHARED#^SHARED-ISS-0006|SHARED-ISS-0006]], [[SHARED#^SHARED-FACT-0016|SHARED-FACT-0016]], [[SHARED#^SHARED-REL-0008|SHARED-REL-0008]], [[SHARED#^SHARED-REL-0009|SHARED-REL-0009]])
- **Q-POP-0023**: Does pop_planning actually consume Metro GEA outputs, or is the serial ordering only for scheduling? (about [[POP#^POP-REL-0002|POP-REL-0002]], [[SHARED#^SHARED-ISS-0006|SHARED-ISS-0006]], [[SHARED#^SHARED-FACT-0016|SHARED-FACT-0016]], [[SHARED#^SHARED-REL-0008|SHARED-REL-0008]], [[SHARED#^SHARED-REL-0009|SHARED-REL-0009]])
- **Q-POP-0024**: Why does Metro not feed dorset_port_allocation directly, and what does dorset_port_allocation allocate? (about [[POP#^POP-REL-0002|POP-REL-0002]], [[SHARED#^SHARED-ISS-0006|SHARED-ISS-0006]], [[SHARED#^SHARED-FACT-0016|SHARED-FACT-0016]], [[SHARED#^SHARED-REL-0008|SHARED-REL-0008]], [[SHARED#^SHARED-REL-0009|SHARED-REL-0009]])
- **Q-POP-0025**: Is the BNG threshold 0.85 still current in the config, and is it applied to sessions only or also to licence limits? (about [[POP#^POP-PRAC-0001|POP-PRAC-0001]], [[POP#^POP-REL-0003|POP-REL-0003]], [[POP#^POP-RULE-0007|POP-RULE-0007]], [[POP#^POP-RULE-0008|POP-RULE-0008]], [[POP#^POP-ISS-0010|POP-ISS-0010]])
- **Q-POP-0026**: Should N-1 consider only the surviving TA at the same site and its PR links, rather than all TA->PR edges in the graph? (about [[POP#^POP-PRAC-0001|POP-PRAC-0001]], [[POP#^POP-REL-0003|POP-REL-0003]], [[POP#^POP-RULE-0007|POP-RULE-0007]], [[POP#^POP-RULE-0008|POP-RULE-0008]], [[POP#^POP-ISS-0010|POP-ISS-0010]])
- **Q-POP-0027**: Is a 50/50 split valid for all MAs, or are there known asymmetric homing exceptions? (about [[POP#^POP-PRAC-0001|POP-PRAC-0001]], [[POP#^POP-REL-0003|POP-REL-0003]], [[POP#^POP-RULE-0007|POP-RULE-0007]], [[POP#^POP-RULE-0008|POP-RULE-0008]], [[POP#^POP-ISS-0010|POP-ISS-0010]])

## Change log

- `run-20261218-1204`: added 31
