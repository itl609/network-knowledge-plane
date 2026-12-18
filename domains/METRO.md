---
type: domain
title: Metro (access GEA, backhaul, metro aggregation)
description: 'Reviewed knowledge for the METRO domain: facts, rules, practices, decisions, issues.'
domain: METRO
tags:
- domain/METRO
status: draft
entry_count: 40
open_questions: 46
generated:
  by: nkp/0.1
  at: '2026-12-18T12:10:58Z'
sources:
- resource: kb/METRO.jsonl
  title: Machine-readable entries
---

# METRO · Metro (access GEA, backhaul, metro aggregation)

> [!summary]
> The Metro domain covers GEA cablelinks, backhaul and metro aggregation, built as a hub-and-spoke tree of 8 ta0 PoPs and 60 ma2 exchanges, with 318 cablelinks across 314 BT switch codes. Rule MET-GEA-UTIL-80 flags a cablelink when weekly utilisation reaches 80% (raised from 70% by the Planning Forum on 2026-09-10), and a 10G link gets a 10G to 20G upgrade while a link at 20G or more gets a new cablelink. Run 412, the approved BP27 base scenario, proposes 71 upgrades (66 upgrades and 5 new cablelinks) with triggers from 2027-06-14 to 2029-12-24, and the earliest are CLBER-003, OXOXF-006 and BXBRI-002. Contradictions and risks under review include the Confluence page BB-DOC-MET still stating 70% (NDSS-302 is To Do), the unexplained choice of action per link (CLBER-003 is an upgrade while its siblings get new links), a hardcoded run 412 in the forecast panel, and the unconfirmed BA-009 CityFibre assumption, which is only in review. Data quality issues include a duplicate reversed-direction link row, four duplicate btswitch_code rows that inflate joins (use the cablelink id as the join key), an undocumented 'pa' column, and no logged write destination for the high scenario run 413. All entries are currently in proposed status.

## Key facts and relationships

### METRO-FACT-0001 · Metro ma-ta links are 100G LAGs with 2-4 members

Metro MA-to-TA links are all 100G LAGs with 2 to 4 members (200G to 400G). Every other domain uses 400G members, with capacities up to 4.8T on sc.sc-sc. Metro links therefore have the smallest headroom per LAG and the least room to add members. ^METRO-FACT-0001

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `metro.ma-ta`
- **Tags:** #metro #capacity
- **Sources:**
    - PlanNet: dcim_interface_links.json (`sample_pack/01_plannet/dcim_interface_links.json`) — “metro.ma-ta 100G 141 links, member_count 2..4, capacity 200000..400000”

### METRO-FACT-0002 · Run 412 Metro GEA cablelink upgrades proposed under 80% rule

Run 412 proposes 71 Metro GEA cablelink upgrades under rule MET-GEA-UTIL-80. Each is triggered when forecast utilisation first reaches 80%, and every row has status 'proposed'. Trigger weeks run from 2027-06-14 to 2029-12-24. ^METRO-FACT-0002

- **Status:** proposed · **Confidence:** 0.88 · explicit
- **Keys:** `MET-GEA-UTIL-80`, `run 412`, `uk_metro_forecast_gea_cablelink_upgrade`
- **Tags:** #gea #cablelink #upgrade #forecast #team:NPA
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_upgrade.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_upgrade.csv`) — “71 rows; rule_id MET-GEA-UTIL-80 (71); trigger_utilisation range 0.8 .. 0.8058; trigger_week 2027-06-14 .. 2029-12-24; status proposed (71)”
    - Logs: usdp_uk_weekly__metro_gea_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__metro_gea_planning__2026-11-30.log`) — “Applying rule MET-GEA-UTIL-80 (threshold=0.80, lead_time_weeks=12)”

### METRO-FACT-0003 · Earliest Metro cablelink triggers are CLBER-003, OXOXF-006 and BXBRI-002

The earliest trigger is GEA-CL-CLBER-003 in week 2027-06-14, with a required_by date of 2027-03-22. The next earliest are GEA-CL-OXOXF-006 (2027-11-15) and GEA-CL-BXBRI-002 (2027-11-22). These need action first. ^METRO-FACT-0003

- **Status:** proposed · **Confidence:** 0.83 · explicit
- **Keys:** `GEA-CL-CLBER-003`, `GEA-CL-BXBRI-002`, `GEA-CL-OXOXF-006`, `MET-GEA-UTIL-80`
- **Tags:** #priority #team:NPA
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_upgrade.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_upgrade.csv`) — “id 15: GEA-CL-CLBER-003, trigger_week 2027-06-14, required_by 2027-03-22; id 10 GEA-CL-BXBRI-002 2027-11-22; id 50 GEA-CL-OXOXF-006 2027-11-15”
    - Logs: usdp_uk_weekly__metro_gea_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__metro_gea_planning__2026-11-30.log`) — “71 cablelinks breach threshold within horizon; earliest GEA-CL-CLBER-003 2027-06-14”

### METRO-FACT-0004 · Five rows add a cablelink rather than upgrade capacity

66 of the actions are a 10G to 20G upgrade. 5 are ADD_GEA_CABLELINK: four at CLBER (002, 004, 006, 007) and one at CVCOV (CVCOV-005). The choice of action per link is not explained in the data. CLBER-003 is a 10G to 20G upgrade even though its sibling links get new cablelinks. ^METRO-FACT-0004

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `GEA-CL-CLBER-002`, `GEA-CL-CLBER-004`, `GEA-CL-CLBER-006`, `GEA-CL-CLBER-007`, `GEA-CL-CVCOV-005`
- **Tags:** #action #team:NPA
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_upgrade.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_upgrade.csv`) — “action: UPGRADE_10G_TO_20G (66), ADD_GEA_CABLELINK (5)”

### METRO-FACT-0005 · BA-007 Gigafast+ uplift +9% for CLBER from 2027-03

The weekly UK forecast (usdp_uk_weekly, task uchronia_forecast) applies business assumptions register rev 14. BA-007 adds a +9% Gigafast+ uplift to the CLBER cluster from 2027-03. The run loads the Finance subscriber forecast FIN_SUBS_BP27_v3.xlsx. ^METRO-FACT-0005

- **Status:** proposed · **Confidence:** 0.50 · explicit · **Since:** 2027-03-01
- **Keys:** `BA-007`, `CLBER`, `FIN_SUBS_BP27_v3.xlsx`
- **Tags:** #team:FCST #forecast #business-assumption
- **Sources:**
    - Logs: usdp_uk_weekly__uchronia_forecast__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__uchronia_forecast__2026-11-30.log`) — “Business assumptions register rev 14 applied (BA-007 Gigafast+ uplift CLBER cluster +9% from 2027-03)”
    - Business files: business_assumptions_register_rev14.xlsx / Assumptions (`sample_pack/08_business_logic/strategy/business_assumptions_register_rev14.xlsx`) — “BA-007,Gigafast+ launch,Product,METRO;POP,New 2.5G FTTP tier; early adopters concentrated in CLBER cluster,2027-03,+9% subs on CLBER cablelinks; PA x1.04,approved”

### METRO-FACT-0006 · Uneven ma2 fan-out across the 8 ta0 parents

Metro fan-out varies by TA. ta0.bllon (11), ta0.eqmnc (10) and ta0.tcbir (9) carry the most ma2 exchanges. ta0.pledi (3) and ta0.gsgla (4) carry the fewest. A failure or capacity issue at the larger TAs affects more exchanges. ^METRO-FACT-0006

- **Status:** proposed · **Confidence:** 0.75 · implicit
- **Keys:** `ta0.bllon`, `ta0.eqmnc`, `ta0.tcbir`, `ta0.thlon`, `ta0.pledi`, `ta0.gsgla`, `ta0.brbri`, `ta0.ldlee`
- **Tags:** #fanout #risk
- **Sources:**
    - Sauron: group_metro_topology_edge.csv (`sample_pack/02_sauron/group_metro_topology_edge.csv`) — “SELECT site2,count(*) from edges: ta0.bllon 11, ta0.eqmnc 10, ta0.tcbir 9, ta0.brbri 8, ta0.thlon 8, ta0.ldlee 7, ta0.gsgla 4, ta0.pledi 3”

### METRO-FACT-0007 · Exchange counts per PoP graph are uneven; each exchange has one parent

Graph sizes are uneven. Graph 2 (ta0.bllon) has 11 downstream exchanges and graph 3 (ta0.eqmnc) has 10. Graph 5 (ta0.pledi) has only 3 exchanges (ma2.ellei, ma2.eppor, ma2.eddal), and graph 8 (ta0.gsgla) has 4. Each exchange belongs to exactly one graph, so it has a single parent PoP in this table. ^METRO-FACT-0007

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `ta0.bllon`, `ta0.pledi`, `ta0.gsgla`, `ta0.eqmnc`, `ma2.ellei`, `ma2.eppor`, `ma2.eddal`
- **Tags:** #concentration #single-parent
- **Sources:**
    - Sauron: group_metro_topology_vertex.csv (`sample_pack/02_sauron/group_metro_topology_vertex.csv`) — “graph_ids values: {2} (12), {3} (11), {4} (10), {6} (9), {1} (9), {7} (8), {8} (5), {5} (4); PoP+exchanges per graph”

### METRO-FACT-0008 · Run 412 is the approved BP27 base scenario for this table

This table only contains _run_id 412, which is BP27_BASE_v3, the approved base scenario created on 2026-11-30. The high scenario is run 413, and runs 401, 409 and 410 are superseded. Consumers should filter to the approved run through group_run_id_mapping. This table has no high-scenario rows. ^METRO-FACT-0008

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Also relevant to:** [[SHARED]]
- **Keys:** `_run_id 412`, `BP27_BASE_v3`, `BP27_HIGH_v3`
- **Tags:** #run-id #scenario #team:FCST
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_pa_weekly.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_pa_weekly.csv`) — “group_run_id_mapping: 412 BP27_BASE_v3 base 2026-11-30 approved; 413 BP27_HIGH_v3 high approved; 401/409/410 superseded”

### METRO-FACT-0009 · Triggers cluster by exchange and sit just over the threshold

The 71 cablelinks span 44 exchanges, so several exchanges trigger more than one link, for example CLBER with 5. Triggers are clustered, so upgrades may be bundled per exchange. Trigger utilisation sits just above 80% (0.8 to 0.8058), which suggests the first week to cross the threshold is recorded. ^METRO-FACT-0009

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `MET-GEA-UTIL-80`
- **Tags:** #clustering #team:NPA
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_upgrade.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_upgrade.csv`) — “71 distinct cablelinks across 44 exchange_codes; trigger_utilisation max 0.8058”

### METRO-FACT-0010 · Extended-reach flag and version scoping

15 of 318 rows are flagged is_extended_reach. The snapshot holds a single version_id (30) and a single territory (1). Per the catalogue, use the latest version_id or approved run (see group_run_id_mapping). ^METRO-FACT-0010

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `is_extended_reach`, `version_id`
- **Tags:** #versioning #snapshot
- **Sources:**
    - Sauron: uk_metro_gea_btswitch_inventory_metadata.csv (`sample_pack/02_sauron/uk_metro_gea_btswitch_inventory_metadata.csv`) — “is_extended_reach true count = 15 of 318; version_id range 30..30; _territory_id 1”

### METRO-FACT-0011 · Metro GEA cablelink costs are opex-dominated

A new GEA 10G cablelink costs £1,800 capex plus £5,200/yr opex with a 12-week lead time. Upgrading a cablelink from 10G to 20G costs £900 capex plus £4,100/yr with a 10-week lead time. The cost is dominated by recurring Openreach opex, not capex. ^METRO-FACT-0011

- **Status:** proposed · **Confidence:** 0.70 · explicit
- **Keys:** `GEA-CL-10G`, `GEA-CL-UP20`
- **Tags:** #gea #cablelink #opex
- **Sources:**
    - Business files: capex_unit_costs_and_budget_FY27.xlsx / Unit_Costs (`sample_pack/08_business_logic/finance/capex_unit_costs_and_budget_FY27.xlsx`) — “GEA-CL-10G,GEA 10G cablelink (Openreach),METRO,each,1800,5200,12; GEA-CL-UP20,...,900,4100,10”

### METRO-REL-0001 · Cablelink id is the join key, not switch code

The table has 318 cablelink ids but only 314 BT switch codes, and each cablelink maps to exactly one switch. So some switches carry more than one cablelink. Joins must use _cablelink_id, not btswitch_code alone, or rows will duplicate. ^METRO-REL-0001

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Keys:** `btswitch_code`, `_cablelink_id`, `BTSWLHH51`, `BTSWFIF32`, `BTSWCLB82`, `BTSWWDW69`
- **Tags:** #join-key #team:FCST
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_pa_weekly.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_pa_weekly.csv`) — “318 distinct _cablelink_id vs 314 distinct btswitch_code; no cablelink maps to more than one switch”
    - Sauron: uk_metro_forecast_gea_cablelink_subscriber_weekly.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_subscriber_weekly.csv`) — “318 cablelink ids vs 314 btswitch_codes; BTSWLHH51, BTSWFIF32, BTSWCLB82 and BTSWWDW69 each map to 2 cablelink ids”

### METRO-REL-0002 · Weekly Uchronia forecast feeds GEA cablelink subscriber table

The uchronia_forecast task of the usdp_uk_weekly DAG runs weekly on Mondays at 02:00 UTC. It reads the Finance subscriber forecast and writes GEA cablelink subscriber forecasts to uk_metro_forecast_gea_cablelink_subscriber_weekly. Run 412 is the base scenario and run 413 is the high scenario. ^METRO-REL-0002

- **Status:** proposed · **Confidence:** 0.60 · explicit
- **Keys:** `uk_metro_forecast_gea_cablelink_subscriber_weekly`, `usdp_uk_weekly`, `uchronia_forecast`
- **Tags:** #team:FCST #pipeline #lineage
- **Sources:**
    - Logs: usdp_uk_weekly__uchronia_forecast__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__uchronia_forecast__2026-11-30.log`) — “run_id=412 scenario=base written to uk_metro_forecast_gea_cablelink_subscriber_weekly”

### METRO-REL-0003 · graph_id identifies one TA-rooted metro tree

graph_id has a one-to-one mapping with the parent ta0. Each graph is one TA's metro tree: 1=thlon, 2=bllon, 3=eqmnc, 4=tcbir, 5=pledi, 6=brbri, 7=ldlee, 8=gsgla. ^METRO-REL-0003

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Keys:** `graph_id`, `ta0.thlon`, `ta0.bllon`, `ta0.eqmnc`, `ta0.tcbir`, `ta0.pledi`, `ta0.brbri`, `ta0.ldlee`, `ta0.gsgla`
- **Tags:** #graph
- **Sources:**
    - Sauron: group_metro_topology_edge.csv (`sample_pack/02_sauron/group_metro_topology_edge.csv`) — “graph_id 1..8 aligned with site2: ta0.thlon=1, ta0.bllon=2, ta0.eqmnc=3, ta0.tcbir=4, ta0.pledi=5, ta0.brbri=6, ta0.ldlee=7, ta0.gsgla=8”

### METRO-REL-0004 · Metro topology: 8 PoP roots each serve a graph of ma2 exchanges

The Sauron Metro topology vertex table has 68 sites: 8 PoPs (ta0.* TA sites) and 60 exchanges (ma2.*). Each PoP is the root of one Metro graph (graph_ids 1-8) and lists the ma2 exchanges it feeds in downstream_sites. Exchanges have no downstream sites. ^METRO-REL-0004

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `ta0.thlon`, `ta0.bllon`, `ta0.eqmnc`, `ta0.tcbir`, `ta0.pledi`, `ta0.brbri`, `ta0.ldlee`, `ta0.gsgla`, `ma2.clber`, `ma2.ememe`, `ma2.crcro`, `ma2.ststr`, `ma2.isisl`, `ma2.rfrom`, `ma2.gfgui`, `ma2.lulut`
- **Tags:** #topology #metro-graph
- **Sources:**
    - Sauron: group_metro_topology_vertex.csv (`sample_pack/02_sauron/group_metro_topology_vertex.csv`) — “1,ta0.thlon,pop,{1},"{ma2.clber,ma2.ememe,ma2.crcro,ma2.ststr,ma2.isisl,ma2.rfrom,ma2.gfgui,ma2.lulut}",True,30,1 (8 pop rows, 60 exchange rows)”

### METRO-REL-0005 · metro_gea_planning writes uk_metro_forecast_gea_cablelink_upgrade each week

The DAG usdp_uk_weekly runs task metro_gea_planning on a weekly schedule (Mondays 02:00 UTC). It writes its output to the table uk_metro_forecast_gea_cablelink_upgrade, tagged with a _run_id (412 for this run). ^METRO-REL-0005

- **Status:** proposed · **Confidence:** 0.75 · implicit
- **Keys:** `uk_metro_forecast_gea_cablelink_upgrade`, `usdp_uk_weekly`, `metro_gea_planning`
- **Tags:** #lineage #pipeline
- **Sources:**
    - Logs: usdp_uk_weekly__metro_gea_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__metro_gea_planning__2026-11-30.log`) — “Written uk_metro_forecast_gea_cablelink_upgrade (_run_id=412)”

## Rules, thresholds and policies

### METRO-RULE-0002 · GEA upgrade action depends on current capacity

A 10G cablelink gets UPGRADE_10G_TO_20G (unit cost item GEA-CL-UP20). A cablelink at 20G or more gets ADD_GEA_CABLELINK (unit cost item GEA-CL-10G, i.e. an additional 10G link). ^METRO-RULE-0002

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `UPGRADE_10G_TO_20G`, `ADD_GEA_CABLELINK`, `GEA-CL-UP20`, `GEA-CL-10G`
- **Tags:** #costing
- **Sources:**
    - [Confluence: BB-DOC-MET Planning Rules - GEA Cablelink Upgrades](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163039595/BB-DOC-MET+Planning+Rules+-+GEA+Cablelink+Upgrades) — “10G UPGRADE_10G_TO_20G GEA-CL-UP20 | >= 20G ADD_GEA_CABLELINK GEA-CL-10G”

### METRO-RULE-0003 · required_by precedes trigger week by roughly 3 months

required_by is set about 85 to 100 days (roughly 12 to 14 weeks) before trigger_week. The lead time looks like roughly a quarter. Most rows have an offset of 84 or 91 days, and a few have more. The lead time is inferred from the data, not stated. ^METRO-RULE-0003

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Keys:** `MET-GEA-UTIL-80`
- **Tags:** #lead-time #team:NPA
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_upgrade.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_upgrade.csv`) — “trigger_week 2027-06-14 -> required_by 2027-03-22; 2029-12-24 -> 2029-10-01”

### METRO-RULE-0004 · Metro GEA cablelink 80% utilisation trigger

Rule MET-GEA-UTIL-80 flags a GEA cablelink when its weekly utilisation reaches 80% or more. The threshold was 70% before v2.3. The first breaching week triggers an upgrade proposal. ^METRO-RULE-0004

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `MET-GEA-UTIL-80`, `uk_metro_forecast_gea_cablelink_utilisation_weekly_v`
- **Tags:** #threshold #gea #cablelink
- **Supersedes:** [[METRO#^METRO-RULE-0001|METRO-RULE-0001]]
- **Sources:**
    - GitHub (company repos): upgrade_rules.py (`sample_pack/07_repos/usdp/usdp/domains/metro/upgrade_rules.py`) — “breach = g[g["utilisation"] >= th["gea_cablelink_util"]] # 0.80 since v2.3 (was 0.70)”

### METRO-RULE-0005 · Upgrade action depends on cablelink capacity (20G cap)

If a breaching cablelink has capacity of 20,000 Mbps or more, it cannot be upgraded further, so the action is to add a new GEA cablelink. Smaller links get a 10G to 20G upgrade. ^METRO-RULE-0005

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `MET-GEA-UTIL-80`
- **Tags:** #upgrade-action #capacity
- **Sources:**
    - GitHub (company repos): upgrade_rules.py (`sample_pack/07_repos/usdp/usdp/domains/metro/upgrade_rules.py`) — “action = "ADD_GEA_CABLELINK" if r["capacity_mbps"] >= 20000 else "UPGRADE_10G_TO_20G"”

## Work practices and procedures

### METRO-PRAC-0001 · Pending migrations are added to target utilisation before rule check

In-flight customer migrations (status not completed) are applied to utilisation before the rule is evaluated. Each pending migration's contribution_to_util is added to the target cablelink. The source link is not reduced, despite the docstring saying traffic moves. ^METRO-PRAC-0001

- **Status:** proposed · **Confidence:** 0.75 · implicit
- **Keys:** `uk_broadband_gea_customer_migrations`
- **Tags:** #migrations #data-quality
- **Sources:**
    - GitHub (company repos): upgrade_rules.py (`sample_pack/07_repos/usdp/usdp/domains/metro/upgrade_rules.py`) — “pending = migrations[migrations["status"] != "completed"] ... util["utilisation"] += util["cablelink_reference"].map(delta).fillna(0)”

### METRO-PRAC-0002 · Use latest version_id and approved run mapping for topology

This is a snapshot reference table. Planners should use the latest version_id and the approved _run_id from group_run_id_mapping. This copy contains only version 30, all live, for territory 1. ^METRO-PRAC-0002

- **Status:** proposed · **Confidence:** 0.70 · explicit
- **Keys:** `group_metro_topology_edge`, `group_run_id_mapping`, `version_id`
- **Tags:** #versioning
- **Sources:**
    - Sauron: group_metro_topology_edge.csv (`sample_pack/02_sauron/group_metro_topology_edge.csv`) — “usage_guidance: Use latest version_id / approved _run_id (see group_run_id_mapping). All rows live=True, version_id=30, _territory_id=1”

## Decisions

### METRO-DEC-0001 · Metro GEA cablelink upgrade threshold raised to 80%

On 2026-09-10 the Planning Forum raised the Metro GEA cablelink upgrade threshold from 70% to 80% utilisation, because better optics monitoring reduces risk. A code change (MR !214) implements it. ^METRO-DEC-0001

- **Status:** proposed · **Confidence:** 0.90 · explicit · **Since:** 2026-09-10
- **Keys:** `PF-2026-031`, `MR !214`
- **Tags:** #threshold #gea #cablelink
- **Sources:**
    - [Confluence: BB-DOC-GOV Planning Forum Decisions Log](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163134623/BB-DOC-GOV+Planning+Forum+Decisions+Log) — “2026-09-10 PF-2026-031 Raise Metro GEA cablelink upgrade threshold from 70% to 80% (better optics monitoring reduces risk). Code change MR !214.”

### METRO-DEC-0002 · v2 to v3 changes: lower 2028 base and earlier Gigafast+ launch

In v3 the 2028 closing subscriber base is reduced by about 2% because the churn assumption was revised. The Gigafast+ launch moves earlier, from 2027-05 to 2027-03. The earlier launch may bring forward capacity demand on Metro and upstream links in 2027. The lower 2028 base slightly reduces long-horizon demand. ^METRO-DEC-0002

- **Status:** proposed · **Confidence:** 0.80 · explicit · **Since:** 2026-11-27
- **Also relevant to:** [[POP]], [[SC]], [[SHARED]]
- **Keys:** `FIN_SUBS_BP27_v3`, `Gigafast+`
- **Tags:** #subscriber-forecast #churn #gigafast+ #team:FCST
- **Sources:**
    - Business files: FIN_SUBS_BP27_v3.xlsx / README (`sample_pack/08_business_logic/finance/FIN_SUBS_BP27_v3.xlsx`) — “Change v2->v3: 2028 closing base reduced ~2% (churn assumption revised); Gigafast+ launch moved from 2027-05 to 2027-03”

## Data sources and definitions

### METRO-DEF-0001 · Metro topology edge: each ma2 homes to one ta0

group_metro_topology_edge lists each Metro ma2 exchange site (site1) and the single ta0 PoP site (site2) it homes to. There are 60 edges and 8 parent TA sites. Each ma2 appears once, so the topology is a strict hub-and-spoke tree with no dual-homing. ^METRO-DEF-0001

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Also relevant to:** [[POP]]
- **Keys:** `group_metro_topology_edge`, `ta0.bllon`, `ta0.eqmnc`, `ta0.tcbir`, `ta0.brbri`, `ta0.thlon`, `ta0.ldlee`, `ta0.gsgla`, `ta0.pledi`
- **Tags:** #topology #reference
- **Sources:**
    - Sauron: group_metro_topology_edge.csv (`sample_pack/02_sauron/group_metro_topology_edge.csv`) — “60 rows; site1 = ma2.* (60 distinct), site2 = ta0.* (8 distinct: ta0.bllon 11, ta0.eqmnc 10, ta0.tcbir 9, ta0.brbri 8, ta0.thlon 8, ta0.ldlee 7, ta0.gsgla 4, ta0.pledi 3)”

### METRO-DEF-0002 · Topology vertex is a versioned snapshot; use latest version_id

This table is a snapshot reference. Every row is live, with version_id 30 and territory 1. The catalogue says to use the latest version_id or approved _run_id, as mapped in group_run_id_mapping. Joins from other Metro data should be pinned to that version. ^METRO-DEF-0002

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `version_id 30`, `group_run_id_mapping`, `run 412`
- **Tags:** #versioning #reference-data
- **Sources:**
    - Sauron: group_metro_topology_vertex.csv (`sample_pack/02_sauron/group_metro_topology_vertex.csv`) — “live: 1 distinct, true; version_id: 30 only; _territory_id: 1 only”
    - Sauron: uk_metro_forecast_gea_cablelink_upgrade.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_upgrade.csv`) — “usage_guidance: Use latest version_id / approved _run_id (see group_run_id_mapping). _run_id 412 only”
    - Sauron: uk_metro_snmp_fibre_traffic_weekly_actuals.csv (`sample_pack/02_sauron/uk_metro_snmp_fibre_traffic_weekly_actuals.csv`) — “usage_guidance: Use latest version_id / approved _run_id (see group_run_id_mapping).”

### METRO-DEF-0003 · Metro cablelink PA weekly forecast: coverage and shape

The table holds one weekly forecast row per GEA cablelink (318 cablelinks, 314 BT switch codes) for 156 weeks from 2027-01-04 to 2029-12-24, which is 49,608 rows. Every cablelink has a full 156-week series. The pa values range from 3.17 to 7.01. Each cablelink series rises gradually week on week. ^METRO-DEF-0003

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `uk_metro_forecast_gea_cablelink_pa_weekly`, `_run_id 412`
- **Tags:** #forecast #weekly #gea #team:FCST
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_pa_weekly.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_pa_weekly.csv`) — “SELECT count(*), count(distinct btswitch_code), count(distinct _cablelink_id), min(pa), max(pa) -> 49608, 314, 318, 3.1717, 7.0149; 156 distinct date_start 2027-01-04..2029-12-24”

### METRO-DEF-0004 · BT switch to exchange to Metro switch mapping

The table maps each GEA BT switch code (BTSW...) to its exchange code and the Metro aggregation switch (sky_switch_name, format ma2.<exchange>) that serves it. It has 318 rows across 60 exchanges, with up to 7 BT switches per exchange. Use it to roll GEA-level data up to exchange and Metro switch. ^METRO-DEF-0004

- **Status:** proposed · **Confidence:** 0.85 · implicit
- **Keys:** `uk_metro_gea_btswitch_inventory_metadata`, `ma2.clber`, `CLBER`
- **Tags:** #reference #gea
- **Sources:**
    - Sauron: uk_metro_gea_btswitch_inventory_metadata.csv (`sample_pack/02_sauron/uk_metro_gea_btswitch_inventory_metadata.csv`) — “Sample: 1,BTSWCLB88,CLBER,ma2.clber,False,30,1; 318 rows, 60 distinct exchange_code, 60 distinct sky_switch_name (ma2.<exchange>)”

### METRO-DEF-0005 · Site naming convention: ta0 = PoP TA, ma2 = exchange

Site naming follows the pattern ta0.<code> for PoP TAs and ma2.<code> for Metro exchange sites. Site type can be inferred from the prefix, and exchange codes appear to be a doubled abbreviation of the place name. ^METRO-DEF-0005

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `ma2.*`, `ta0.*`, `ma2.ememe`, `ma2.clber`, `ma2.alalt`
- **Tags:** #naming
- **Sources:**
    - Sauron: group_metro_topology_vertex.csv (`sample_pack/02_sauron/group_metro_topology_vertex.csv`) — “ma2.ememe, ma2.clber ... site names are PoP code plus abbreviations; e.g. ma2.alalt”

### METRO-DEF-0006 · Metro cablelink weekly subscriber forecast: scope and grain

The table holds the weekly forecast subscriber count for each Metro GEA cablelink. It covers 318 cablelinks and 156 Monday-start weeks, from 2027-01-04 to 2029-12-24. That is 49,608 rows and no null subs. It contains only run 412. ^METRO-DEF-0006

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `run 412`, `BP27_BASE_v3`
- **Tags:** #forecast #subscribers #team:FCST
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_subscriber_weekly.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_subscriber_weekly.csv`) — “49608 rows; 318 distinct _cablelink_id; 156 distinct date_start 2027-01-04..2029-12-24; _run_id=412 only. SQL: count(distinct date_start)=156”

### METRO-DEF-0007 · Metro weekly SNMP fibre traffic actuals: coverage and grain

The table holds one weekly SNMP traffic actual per Metro GEA cablelink. It covers 318 cablelinks across 60 exchanges and 314 BT switch codes. The weeks run from 2025-12-15 to 2026-12-07, and every cablelink has 52 weekly rows with no nulls. Rows are keyed by cablelink_reference, btswitch_code and date_start (the week start, apparently a Monday). ^METRO-DEF-0007

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Keys:** `uk_metro_snmp_fibre_traffic_weekly_actuals`
- **Tags:** #actuals #weekly #gea-cablelink #team:NPA
- **Sources:**
    - Sauron: uk_metro_snmp_fibre_traffic_weekly_actuals.csv (`sample_pack/02_sauron/uk_metro_snmp_fibre_traffic_weekly_actuals.csv`) — “SELECT count(*), count(distinct cablelink_reference), min(date_start), max(date_start) -> 16536, 318, 2025-12-15, 2026-12-07; every cablelink has exactly 52 rows”

### METRO-DEF-0008 · Cablelink utilisation definition

Cablelink utilisation is forecast subscribers times peak-average Mbps per sub, divided by cablelink capacity_mbps. The code mirrors the Sauron weekly utilisation view. ^METRO-DEF-0008

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `uk_metro_forecast_gea_cablelink_utilisation_weekly_v`
- **Tags:** #utilisation #sauron #metric #team:NPA
- **Sources:**
    - GitHub (company repos): upgrade_rules.py (`sample_pack/07_repos/usdp/usdp/domains/metro/upgrade_rules.py`) — “traffic = subs x peak_average (Mbps); utilisation = traffic / capacity_mbps. Mirrors the Sauron view uk_metro_forecast_gea_cablelink_utilisation_weekly_v.”

## Incidents and lessons

_None yet._

## Known issues and data quality

### METRO-ISS-0001 · Duplicate reversed-direction Metro link row

The link ma3.mrmer Bundle-Ether12 to ta1.bllon Bundle-Ether127 appears twice, as id 300007 and as id 300264. The second row has ne_1 and ne_2 reversed and the same interfaces 500048/500049. This is a duplicate. Any capacity sum or link count will overcount it. ^METRO-ISS-0001

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `ma3.mrmer`, `ta1.bllon`, `300007`, `300264`, `NDSS-303`
- **Tags:** #data-quality #duplicate
- **Sources:**
    - PlanNet: dcim_interface_links.json (`sample_pack/01_plannet/dcim_interface_links.json`) — “ids 300007 and 300264 both named LAG~ma3.mrmer:Bundle-Ether12~ta1.bllon:Bundle-Ether127 with ends swapped”
    - Jira: jira_ndss_issues_export.csv (`sample_pack/09_work_tracking/jira_ndss_issues_export.csv`) — “NDSS-303 Duplicate edge with swapped endpoints breaks topology graph.”

### METRO-ISS-0002 · Meaning of 'pa' column is undocumented

The column 'pa' is not defined in the catalogue. It looks like a per-subscriber peak-time metric, in Mbps or similar, that grows about 0.4% per week. Its units are unconfirmed. ^METRO-ISS-0002

- **Status:** proposed · **Confidence:** 0.40 · implicit
- **Keys:** `pa`, `PA`
- **Tags:** #definition-gap #team:FCST
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_pa_weekly.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_pa_weekly.csv`) — “pa range 3.1717 .. 7.0149; sample 3.7393 -> 3.7535 -> 3.7678”
    - [Confluence: BB-DOC Glossary](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163126704/BB-DOC+Glossary) — “PA | Peak Average - per-subscriber traffic at network peak (Mbps)”

### METRO-ISS-0003 · Metro forecast panel hardcodes forecast run 412

The Metro forecast panel reads the weekly cablelink utilisation view and filters to a single forecast run, _run_id=412, which is hardcoded. The panel will go stale when newer forecast runs are produced. ^METRO-ISS-0003

- **Status:** proposed · **Confidence:** 0.55 · implicit
- **Keys:** `uk_metro_forecast_gea_cablelink_utilisation_weekly_v`, `GEA-CL-CLBER`
- **Tags:** #team:FCST #forecast #staleness
- **Sources:**
    - Grafana: ndss_capacity_overview_dashboard.json (`sample_pack/03_metrics/grafana/ndss_capacity_overview_dashboard.json`) — “FROM uk_metro_forecast_gea_cablelink_utilisation_weekly_v WHERE cablelink_reference LIKE 'GEA-CL-CLBER%' AND _run_id=412”

### METRO-ISS-0004 · London rebuffer spike 21-23 Nov 2026 is the only QoE anomaly

Outside London, rebuffer ratio never exceeds about 0.35%. London reached 0.902% on 2026-11-21, 0.795% on 11-22 and 0.829% on 11-23, which are the only values above 0.35%. This coincides with the 2026-11-20 to 11-24 London incident window, so the series carries an injected London degradation. ^METRO-ISS-0004

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `London`, `bllon_incident_window_5min_20261120_20261124`
- **Tags:** #team:NPA #incident #London
- **Sources:**
    - Metrics (BigQuery): uk_npa_kamara_video_qoe_daily.csv (`sample_pack/03_metrics/npa/uk_npa_kamara_video_qoe_daily.csv`) — “Top rebuffer rows: 2026-11-21 London 0.902; 2026-11-23 London 0.829; 2026-11-22 London 0.795; all other rows <=0.35”

### METRO-ISS-0005 · High scenario write destination not logged

The log confirms a write target only for the base scenario (run 412). For the high scenario (run 413) it says only 'written', with no table named. Consumers may not be able to tell whether the high scenario is stored in the same table. ^METRO-ISS-0005

- **Status:** proposed · **Confidence:** 0.40 · implicit
- **Keys:** `run_id=413`, `run_id=412`
- **Tags:** #team:FCST #data-quality #lineage
- **Sources:**
    - Logs: usdp_uk_weekly__uchronia_forecast__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__uchronia_forecast__2026-11-30.log`) — “run_id=413 scenario=high written”

### METRO-ISS-0006 · Metro threshold doc says 70% but code uses 80%

The Confluence page BB-DOC-MET still states a 70% Metro threshold. The code (usdp metro rules v2.3) has used 0.80 since 2026-09. NDSS-302 tracks aligning the page and is To Do (8 points). ^METRO-ISS-0006

- **Status:** proposed · **Confidence:** 0.85 · explicit · **Since:** 2026-09-01
- **Also relevant to:** [[SHARED]]
- **Keys:** `NDSS-302`, `BB-DOC-MET`, `usdp metro rules v2.3`
- **Tags:** #threshold #documentation-drift
- **Sources:**
    - Jira: jira_ndss_issues_export.csv (`sample_pack/09_work_tracking/jira_ndss_issues_export.csv`) — “BB-DOC-MET planning rules page still states 70%; usdp metro rules v2.3 use 0.80 since 2026-09.”

### METRO-ISS-0007 · Duplicate btswitch_code rows inflate joins

Four btswitch_codes appear twice, each time under the same exchange. This gives 318 rows but 314 distinct codes. Joins on btswitch_code will double count unless the table is deduplicated. ^METRO-ISS-0007

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `BTSWFIF32`, `BTSWLHH51`, `BTSWCLB82`, `BTSWWDW69`
- **Tags:** #data-quality #duplicates
- **Sources:**
    - Sauron: uk_metro_gea_btswitch_inventory_metadata.csv (`sample_pack/02_sauron/uk_metro_gea_btswitch_inventory_metadata.csv`) — “SQL: group by btswitch_code having count(*)>1 returned BTSWFIF32 (FIFIL x2), BTSWLHH51 (LHHEA x2), BTSWCLB82 (CLBER x2), BTSWWDW69 (WDWAT x2); 318 rows vs 314 distinct codes”

### METRO-ISS-0008 · BA-009 CityFibre wholesale 120k subs is still in review

Assumption BA-009 (Wholesale) expects 120k CityFibre handover subscribers at THLON/BLLON by 2028-12, effective 2027-06. Its status is only 'in review', so it should not be treated as approved in planning. ^METRO-ISS-0008

- **Status:** proposed · **Confidence:** 0.70 · explicit · **Since:** 2027-06
- **Keys:** `BA-009`, `THLON`, `BLLON`
- **Tags:** #forecast-assumption #unapproved #team:FCST
- **Sources:**
    - Business files: business_assumptions_register_rev14.xlsx / Assumptions (`sample_pack/08_business_logic/strategy/business_assumptions_register_rev14.xlsx`) — “BA-009,CityFibre wholesale on-net,Wholesale,METRO;POP,...,2027-06,120k subs by 2028-12,in review,14”

## Contradictions under review

_None._

## Open questions for reviewers

- **Q-METRO-0001**: Please confirm METRO-ISS-0002: The column 'pa' is not defined in the catalogue. It looks like a per-subscriber peak-time metric, in Mbps or similar, that grows about 0.4% per week. Its units are unconfirmed. (about [[METRO#^METRO-ISS-0002|METRO-ISS-0002]])
- **Q-METRO-0002**: Please confirm METRO-ISS-0005: The log confirms a write target only for the base scenario (run 412). For the high scenario (run 413) it says only 'written', with no table named. Consumers may not be able to tell whether the high scenario is stored in the same table. (about [[METRO#^METRO-ISS-0005|METRO-ISS-0005]])
- **Q-METRO-0003**: Is version_id 30 the latest approved topology version, and which _run_id in group_run_id_mapping does it correspond to? (about [[METRO#^METRO-DEF-0001|METRO-DEF-0001]], [[METRO#^METRO-FACT-0006|METRO-FACT-0006]], [[METRO#^METRO-REL-0003|METRO-REL-0003]], [[METRO#^METRO-PRAC-0002|METRO-PRAC-0002]])
- **Q-METRO-0004**: Are the ma2 to ta0 edges the logical homing used for traffic aggregation, and do any ma2 sites have a secondary or resilient parent that this table omits? (about [[METRO#^METRO-DEF-0001|METRO-DEF-0001]], [[METRO#^METRO-FACT-0006|METRO-FACT-0006]], [[METRO#^METRO-REL-0003|METRO-REL-0003]], [[METRO#^METRO-PRAC-0002|METRO-PRAC-0002]])
- **Q-METRO-0005**: Does the table cover only territory 1, and do other territories exist? (about [[METRO#^METRO-DEF-0001|METRO-DEF-0001]], [[METRO#^METRO-FACT-0006|METRO-FACT-0006]], [[METRO#^METRO-REL-0003|METRO-REL-0003]], [[METRO#^METRO-PRAC-0002|METRO-PRAC-0002]])
- **Q-METRO-0006**: Is the downstream_sites list complete? Do exchanges have dual-homing to a second PoP, given that graph_ids is always a single value? (about [[METRO#^METRO-DEF-0002|METRO-DEF-0002]], [[METRO#^METRO-REL-0004|METRO-REL-0004]], [[METRO#^METRO-FACT-0007|METRO-FACT-0007]], [[METRO#^METRO-DEF-0005|METRO-DEF-0005]])
- **Q-METRO-0007**: Does the topology vertex table align with dcim_sites and the GEA cablelink exchange list, and which one is the authority for exchange-to-PoP mapping? (about [[METRO#^METRO-DEF-0002|METRO-DEF-0002]], [[METRO#^METRO-REL-0004|METRO-REL-0004]], [[METRO#^METRO-FACT-0007|METRO-FACT-0007]], [[METRO#^METRO-DEF-0005|METRO-DEF-0005]])
- **Q-METRO-0008**: Is version_id 30 the approved version according to group_run_id_mapping? (about [[METRO#^METRO-DEF-0002|METRO-DEF-0002]], [[METRO#^METRO-DEF-0004|METRO-DEF-0004]], [[METRO#^METRO-DEF-0005|METRO-DEF-0005]], [[METRO#^METRO-FACT-0007|METRO-FACT-0007]], [[METRO#^METRO-FACT-0010|METRO-FACT-0010]], [[METRO#^METRO-ISS-0007|METRO-ISS-0007]], [[METRO#^METRO-REL-0004|METRO-REL-0004]])
- **Q-METRO-0009**: What does 'pa' stand for and what are its units (e.g. peak average Mbps per subscriber)? (about [[METRO#^METRO-DEF-0003|METRO-DEF-0003]], [[METRO#^METRO-REL-0001|METRO-REL-0001]], [[METRO#^METRO-ISS-0002|METRO-ISS-0002]], [[METRO#^METRO-FACT-0008|METRO-FACT-0008]])
- **Q-METRO-0010**: Why do 4 cablelinks share a BT switch code with another cablelink? (about [[METRO#^METRO-DEF-0003|METRO-DEF-0003]], [[METRO#^METRO-REL-0001|METRO-REL-0001]], [[METRO#^METRO-ISS-0002|METRO-ISS-0002]], [[METRO#^METRO-FACT-0008|METRO-FACT-0008]])
- **Q-METRO-0011**: Is the horizon 2027-2029 aligned with the utilisation and traffic weekly views that use pa? (about [[METRO#^METRO-DEF-0003|METRO-DEF-0003]], [[METRO#^METRO-REL-0001|METRO-REL-0001]], [[METRO#^METRO-ISS-0002|METRO-ISS-0002]], [[METRO#^METRO-FACT-0008|METRO-FACT-0008]])
- **Q-METRO-0012**: Is run 412 the approved run in group_run_id_mapping, and when do 'proposed' rows become approved? (about [[METRO#^METRO-DEF-0002|METRO-DEF-0002]], [[METRO#^METRO-FACT-0002|METRO-FACT-0002]], [[METRO#^METRO-FACT-0003|METRO-FACT-0003]], [[METRO#^METRO-FACT-0004|METRO-FACT-0004]], [[METRO#^METRO-RULE-0003|METRO-RULE-0003]])
- **Q-METRO-0013**: What drives the choice between ADD_GEA_CABLELINK and UPGRADE_10G_TO_20G? (about [[METRO#^METRO-DEF-0002|METRO-DEF-0002]], [[METRO#^METRO-FACT-0002|METRO-FACT-0002]], [[METRO#^METRO-FACT-0003|METRO-FACT-0003]], [[METRO#^METRO-FACT-0004|METRO-FACT-0004]], [[METRO#^METRO-RULE-0003|METRO-RULE-0003]])
- **Q-METRO-0014**: Is required_by a fixed lead time before trigger_week, and what is it? (about [[METRO#^METRO-DEF-0002|METRO-DEF-0002]], [[METRO#^METRO-FACT-0002|METRO-FACT-0002]], [[METRO#^METRO-FACT-0003|METRO-FACT-0003]], [[METRO#^METRO-FACT-0004|METRO-FACT-0004]], [[METRO#^METRO-RULE-0003|METRO-RULE-0003]])
- **Q-METRO-0015**: Several required_by dates (2027-03-22) may already be close or past relative to approval. How are these handled? (about [[METRO#^METRO-DEF-0002|METRO-DEF-0002]], [[METRO#^METRO-FACT-0002|METRO-FACT-0002]], [[METRO#^METRO-FACT-0003|METRO-FACT-0003]], [[METRO#^METRO-FACT-0004|METRO-FACT-0004]], [[METRO#^METRO-RULE-0003|METRO-RULE-0003]])
- **Q-METRO-0016**: Are the 4 duplicate btswitch_code rows true duplicates to be removed, or do they represent distinct ports or devices that need extra keys? (about [[METRO#^METRO-DEF-0004|METRO-DEF-0004]], [[METRO#^METRO-ISS-0007|METRO-ISS-0007]], [[METRO#^METRO-FACT-0010|METRO-FACT-0010]])
- **Q-METRO-0017**: What does is_extended_reach mean for planning (for example, longer copper reach, different utilisation or capacity treatment)? (about [[METRO#^METRO-DEF-0004|METRO-DEF-0004]], [[METRO#^METRO-ISS-0007|METRO-ISS-0007]], [[METRO#^METRO-FACT-0010|METRO-FACT-0010]])
- **Q-METRO-0018**: The profile has no version_id or _run_id column, so how does this extract map to group_run_id_mapping? (about [[METRO#^METRO-DEF-0002|METRO-DEF-0002]], [[METRO#^METRO-DEF-0007|METRO-DEF-0007]])
- **Q-METRO-0019**: What unit is traffic in (Mbps?), and is it the weekly peak or the mean? The values range from 712.5 to 9497.84. (about [[METRO#^METRO-DEF-0002|METRO-DEF-0002]], [[METRO#^METRO-DEF-0007|METRO-DEF-0007]])
- **Q-METRO-0020**: The latest week is 2026-12-07. Is a partial or late week expected, and when do actuals refresh? (about [[METRO#^METRO-DEF-0002|METRO-DEF-0002]], [[METRO#^METRO-DEF-0007|METRO-DEF-0007]])
- **Q-METRO-0021**: 318 cablelinks are present but 314 distinct btswitch codes. Which cablelinks share a switch code? (about [[METRO#^METRO-DEF-0002|METRO-DEF-0002]], [[METRO#^METRO-DEF-0007|METRO-DEF-0007]])
- **Q-METRO-0022**: Is the 12-week lead time applied to the breach date to produce the upgrade order-by date, or only used as metadata? (about [[METRO#^METRO-FACT-0002|METRO-FACT-0002]], [[METRO#^METRO-FACT-0003|METRO-FACT-0003]], [[METRO#^METRO-REL-0005|METRO-REL-0005]])
- **Q-METRO-0023**: What is the planning horizon length used when counting the 71 breaching cablelinks? (about [[METRO#^METRO-FACT-0002|METRO-FACT-0002]], [[METRO#^METRO-FACT-0003|METRO-FACT-0003]], [[METRO#^METRO-REL-0005|METRO-REL-0005]])
- **Q-METRO-0024**: Is 2027-06-14 the breach date or the forecast week start? (about [[METRO#^METRO-FACT-0002|METRO-FACT-0002]], [[METRO#^METRO-FACT-0003|METRO-FACT-0003]], [[METRO#^METRO-REL-0005|METRO-REL-0005]])
- **Q-METRO-0025**: Is the high scenario (run_id=413) written to the same table as the base scenario, and how do consumers pick the scenario? (about [[METRO#^METRO-FACT-0005|METRO-FACT-0005]], [[METRO#^METRO-REL-0002|METRO-REL-0002]], [[METRO#^METRO-ISS-0005|METRO-ISS-0005]])
- **Q-METRO-0026**: Which CLBER cablelinks does BA-007 apply to, and is the +9% uplift applied to subscribers or to utilisation? (about [[METRO#^METRO-FACT-0005|METRO-FACT-0005]], [[METRO#^METRO-REL-0002|METRO-REL-0002]], [[METRO#^METRO-ISS-0005|METRO-ISS-0005]])
- **Q-METRO-0027**: Is the 02:00 UTC Monday schedule fixed, and how long does the forecast take to refresh before capacity planning uses it? (about [[METRO#^METRO-FACT-0005|METRO-FACT-0005]], [[METRO#^METRO-REL-0002|METRO-REL-0002]], [[METRO#^METRO-ISS-0005|METRO-ISS-0005]])
- **Q-METRO-0028**: Is the glossary complete? Terms such as CHG, INC, PF, UPG and the 80% utilisation threshold are used elsewhere but not defined here. (about [[METRO#^METRO-ISS-0002|METRO-ISS-0002]], [[SHARED#^SHARED-DEF-0007|SHARED-DEF-0007]], [[SHARED#^SHARED-DEF-0008|SHARED-DEF-0008]], [[CDN#^CDN-DEF-0002|CDN-DEF-0002]], [[SHARED#^SHARED-DEF-0012|SHARED-DEF-0012]])
- **Q-METRO-0029**: Does SC mean the SuperCore router in the device context and the SuperCore domain elsewhere? Should the glossary state this explicitly? (about [[METRO#^METRO-ISS-0002|METRO-ISS-0002]], [[SHARED#^SHARED-DEF-0007|SHARED-DEF-0007]], [[SHARED#^SHARED-DEF-0008|SHARED-DEF-0008]], [[CDN#^CDN-DEF-0002|CDN-DEF-0002]], [[SHARED#^SHARED-DEF-0012|SHARED-DEF-0012]])
- **Q-METRO-0030**: Are the PA peak-hour definition and its measurement window documented anywhere? (about [[METRO#^METRO-ISS-0002|METRO-ISS-0002]], [[SHARED#^SHARED-DEF-0007|SHARED-DEF-0007]], [[SHARED#^SHARED-DEF-0008|SHARED-DEF-0008]], [[CDN#^CDN-DEF-0002|CDN-DEF-0002]], [[SHARED#^SHARED-DEF-0012|SHARED-DEF-0012]])
- **Q-METRO-0031**: Has MR !214 been merged and deployed, so the 80% Metro threshold is live in the planning code? (about [[METRO#^METRO-DEC-0001|METRO-DEC-0001]])
- **Q-METRO-0032**: The page was last modified 2026-03-04. Is the 70% threshold still current? Other Metro material refers to an 80% breach threshold. (about [[METRO#^METRO-RULE-0001|METRO-RULE-0001]], [[METRO#^METRO-RULE-0002|METRO-RULE-0002]])
- **Q-METRO-0033**: Does ADD_GEA_CABLELINK always add a 10G link (cost item GEA-CL-10G)? What happens for a link that is already 20G or more? (about [[METRO#^METRO-RULE-0001|METRO-RULE-0001]], [[METRO#^METRO-RULE-0002|METRO-RULE-0002]])
- **Q-METRO-0034**: What does PA stand for, and what is its unit? (about [[METRO#^METRO-RULE-0001|METRO-RULE-0001]], [[METRO#^METRO-RULE-0002|METRO-RULE-0002]])
- **Q-METRO-0035**: Does the 12-week lead time apply to both actions, or does a new link take longer than an upgrade? (about [[METRO#^METRO-RULE-0001|METRO-RULE-0001]], [[METRO#^METRO-RULE-0002|METRO-RULE-0002]])
- **Q-METRO-0036**: What is the current lead_time_weeks value for metro, and where is it configured? (about [[METRO#^METRO-RULE-0001|METRO-RULE-0001]], [[METRO#^METRO-PRAC-0001|METRO-PRAC-0001]], [[METRO#^METRO-RULE-0004|METRO-RULE-0004]], [[METRO#^METRO-RULE-0005|METRO-RULE-0005]], [[METRO#^METRO-DEF-0008|METRO-DEF-0008]])
- **Q-METRO-0037**: Does apply_migrations deliberately omit subtracting contribution from the source cablelink? The docstring says 'move' but only the target is incremented. (about [[METRO#^METRO-RULE-0001|METRO-RULE-0001]], [[METRO#^METRO-PRAC-0001|METRO-PRAC-0001]], [[METRO#^METRO-RULE-0004|METRO-RULE-0004]], [[METRO#^METRO-RULE-0005|METRO-RULE-0005]], [[METRO#^METRO-DEF-0008|METRO-DEF-0008]])
- **Q-METRO-0038**: Is the 70% to 80% change in v2.3 an approved decision? Who approved it and when? (about [[METRO#^METRO-RULE-0001|METRO-RULE-0001]], [[METRO#^METRO-PRAC-0001|METRO-PRAC-0001]], [[METRO#^METRO-RULE-0004|METRO-RULE-0004]], [[METRO#^METRO-RULE-0005|METRO-RULE-0005]], [[METRO#^METRO-DEF-0008|METRO-DEF-0008]])
- **Q-METRO-0039**: Is 20,000 Mbps the real maximum GEA cablelink capacity, or are there other capacity tiers such as 40G? (about [[METRO#^METRO-RULE-0001|METRO-RULE-0001]], [[METRO#^METRO-PRAC-0001|METRO-PRAC-0001]], [[METRO#^METRO-RULE-0004|METRO-RULE-0004]], [[METRO#^METRO-RULE-0005|METRO-RULE-0005]], [[METRO#^METRO-DEF-0008|METRO-DEF-0008]])
- **Q-METRO-0040**: Is the BA-001 cap of 3.5% a cumulative cap on peak uplift, and does it apply per domain? (about [[METRO#^METRO-FACT-0005|METRO-FACT-0005]], [[PNT#^PNT-DEC-0001|PNT-DEC-0001]], [[CDN#^CDN-RULE-0005|CDN-RULE-0005]], [[SHARED#^SHARED-PRAC-0008|SHARED-PRAC-0008]], [[SHARED#^SHARED-RULE-0010|SHARED-RULE-0010]])
- **Q-METRO-0041**: Are the forecasts in run412 already applying BA-004, BA-007 and BA-013? Are BA-009 and BA-011 excluded? (about [[METRO#^METRO-FACT-0005|METRO-FACT-0005]], [[PNT#^PNT-DEC-0001|PNT-DEC-0001]], [[CDN#^CDN-RULE-0005|CDN-RULE-0005]], [[SHARED#^SHARED-PRAC-0008|SHARED-PRAC-0008]], [[SHARED#^SHARED-RULE-0010|SHARED-RULE-0010]])
- **Q-METRO-0042**: Does BA-013 raise PNI demand by the same Gbps that it removes from transit? (about [[METRO#^METRO-FACT-0005|METRO-FACT-0005]], [[PNT#^PNT-DEC-0001|PNT-DEC-0001]], [[CDN#^CDN-RULE-0005|CDN-RULE-0005]], [[SHARED#^SHARED-PRAC-0008|SHARED-PRAC-0008]], [[SHARED#^SHARED-RULE-0010|SHARED-RULE-0010]])
- **Q-METRO-0043**: Is the register complete? The ids skip numbers such as BA-002 and BA-003. (about [[METRO#^METRO-FACT-0005|METRO-FACT-0005]], [[PNT#^PNT-DEC-0001|PNT-DEC-0001]], [[CDN#^CDN-RULE-0005|CDN-RULE-0005]], [[SHARED#^SHARED-PRAC-0008|SHARED-PRAC-0008]], [[SHARED#^SHARED-RULE-0010|SHARED-RULE-0010]])
- **Q-METRO-0044**: Is the 80% Metro threshold the approved value, so that the Confluence page is the one to change? (about [[METRO#^METRO-ISS-0001|METRO-ISS-0001]], [[POP#^POP-ISS-0003|POP-ISS-0003]], [[SC#^SC-ISS-0001|SC-ISS-0001]], [[SHARED#^SHARED-PRAC-0004|SHARED-PRAC-0004]], [[METRO#^METRO-ISS-0006|METRO-ISS-0006]])
- **Q-METRO-0045**: Is bringing TG0457 forward feasible, or is an interim augment of sc0.thlon-sc0.eqmnc the preferred option? (about [[METRO#^METRO-ISS-0001|METRO-ISS-0001]], [[POP#^POP-ISS-0003|POP-ISS-0003]], [[SC#^SC-ISS-0001|SC-ISS-0001]], [[SHARED#^SHARED-PRAC-0004|SHARED-PRAC-0004]], [[METRO#^METRO-ISS-0006|METRO-ISS-0006]])
- **Q-METRO-0046**: Are the 118 templated tickets real work items or synthetic placeholders? (about [[METRO#^METRO-ISS-0001|METRO-ISS-0001]], [[POP#^POP-ISS-0003|POP-ISS-0003]], [[SC#^SC-ISS-0001|SC-ISS-0001]], [[SHARED#^SHARED-PRAC-0004|SHARED-PRAC-0004]], [[METRO#^METRO-ISS-0006|METRO-ISS-0006]])

## Superseded

- ~~METRO-RULE-0001 · GEA cablelink upgrade trigger at 70% utilisation, 12-week lead time~~ superseded by [[METRO#^METRO-RULE-0004|METRO-RULE-0004]]. ^METRO-RULE-0001

## Change log

- `run-20261218-1204`: added 41
