---
type: domain
title: Metro (access GEA, backhaul, metro aggregation)
description: 'Reviewed knowledge for the METRO domain: facts, rules, practices, decisions, issues.'
domain: METRO
tags:
- domain/METRO
status: draft
entry_count: 57
open_questions: 0
generated:
  by: nkp/0.1
  at: '2026-12-18T16:10:38Z'
sources:
- resource: kb/METRO.jsonl
  title: Machine-readable entries
---

# METRO · Metro (access GEA, backhaul, metro aggregation)

> [!summary]
> Metro covers Openreach GEA access cablelinks, MA switches in exchanges and MA-to-TA backhaul into the parent PoP, with each MA dual-homed to ta0 and ta1 at a single PoP across 8 PoP-rooted graphs and 60 exchanges. Approved rules say a GEA cablelink is upgraded by a 10G to 20G upgrade if it is 10G, or by an added cablelink if it is already 20G or more, and that pending migrations are added to the target cablelink before evaluation. Run 412 (BP27_BASE_v3) is the approved base run and earlier runs 401, 409 and 410 are superseded, but the upgrade rows are proposals only. The upgrade trigger is disputed: rule MET-GEA-UTIL-80 and decision METRO-DEC-0001 (not yet approved) use 80%, while METRO-RULE-0001 still states 70% with a 12-week lead time, and the Confluence page BB-DOC-MET is out of date (NDSS-302 tracks the fix). Run 412 flags 71 cablelinks at 80% (66 upgrades, 5 added links), and 41 are forecast to exceed 100% utilisation from 2027-12-20, with breaches concentrated at CLBER. Current risks are the two ma2.clber uplinks to thlon that are above 80% peak utilisation, the four blacklisted exchanges (LHHAC, MSSTO, SOSOL, YKYOR) with space or power constraints, and open data issues such as the missing DCIM site for ma2.gfgui, unreliable location data and the dashboard pinned to run 412.

## Key facts and relationships

### METRO-FACT-0001 · Blacklisted exchanges are all due to space/power constraints

Four exchanges are blacklisted, and all four have the reason Space/power constraint: LHHAC (Hackney), MSSTO (Stockport), SOSOL (Solihull) and YKYOR (York). Greylisted exchanges have no reason recorded. ^METRO-FACT-0001

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `LHHAC`, `MSSTO`, `SOSOL`, `YKYOR`
- **Tags:** #blacklist #space-power
- **Sources:**
    - Sauron: group_sem_exch_classification.csv (`sample_pack/02_sauron/group_sem_exch_classification.csv`) — “blacklist_reason (VARCHAR): 1 distinct, 56 null; values: None (56), Space/power constraint (4)”

### METRO-FACT-0002 · Migration status lifecycle and forward plan

Status is consistent with the request date. Every completed migration has a completion_date. Every in_progress or requested row has none. Completed rows were requested from 2026-10-01 to 2026-12-03, and the other 165 rows were requested from 2026-12-04 to 2027-01-29. The 165 open rows therefore include future-dated requests, so the table mixes history with a forward plan. Batches run MIG-B49 to MIG-B57. ^METRO-FACT-0002

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Keys:** `MIG-B49`, `MIG-B57`
- **Tags:** #status #batch
- **Sources:**
    - Sauron: uk_broadband_gea_customer_migrations.csv (`sample_pack/02_sauron/uk_broadband_gea_customer_migrations.csv`) — “status: completed 173 (requested 2026-10-01..2026-12-03, all with completion_date); in_progress 93 and requested 72 (all requested 2026-12-04..2027-01-29, no completion_date)”

### METRO-FACT-0003 · CLBER cablelinks absorb most migrations

CLBER cablelinks are the main migration targets. GEA-CL-CLBER-001 receives 91 of the 338 moves, with a summed utilisation contribution of about 0.043 (4.3%). GEA-CL-CLBER-002 receives 41 moves. Every other target receives 11 to 20 moves. Each move contributes only 0.0001 to 0.0009 of utilisation. ^METRO-FACT-0003

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Keys:** `GEA-CL-CLBER-001`, `GEA-CL-CLBER-002`, `GEA-CL-CLBER-006`
- **Tags:** #clber #hotspot
- **Sources:**
    - Sauron: uk_broadband_gea_customer_migrations.csv (`sample_pack/02_sauron/uk_broadband_gea_customer_migrations.csv`) — “SELECT to_gea_cablelink, count(*), sum(contribution_to_util) ... GEA-CL-CLBER-001: 91 rows, 0.043; GEA-CL-CLBER-002: 41 rows, 0.02028; the others have 11-20 rows each”

### METRO-FACT-0004 · Run 412 PA forecast covers 318 cablelinks over 156 weeks

Run 412 covers 318 cablelinks across 314 BTSwitch codes. Weekly values run from 2027-01-04 to 2029-12-24, which is 156 weeks. PA ranges from 3.17 to 7.01 Mbps and averages 4.83. Some BTSwitch codes carry more than one cablelink, because there are 318 cablelinks and 314 codes. The sample for BTSWCLB88 rises about 0.38% per week. ^METRO-FACT-0004

- **Status:** proposed · **Confidence:** 0.75 · implicit
- **Keys:** `_run_id 412`, `BTSWCLB88`
- **Tags:** #run412 #coverage #team:FCST
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_pa_weekly.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_pa_weekly.csv`) — “count=49608, 318 cablelinks, 314 btswitch codes, 156 weeks, pa min 3.1717 max 7.0149 avg 4.83; _run_id=412 only”

### METRO-FACT-0005 · Run 412 flags 71 GEA cablelinks breaching 80% utilisation

In run 412, 71 Metro GEA cablelinks are proposed for upgrade under rule MET-GEA-UTIL-80, which triggers when forecast utilisation reaches 80%. Trigger weeks run from 2027-06-14 (GEA-CL-CLBER-003, the earliest) to 2029-12-24 (GEA-CL-CVCOV-005, the latest). Observed trigger utilisation is 0.8000 to 0.8058. ^METRO-FACT-0005

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `MET-GEA-UTIL-80`, `GEA-CL-CLBER-003`, `GEA-CL-CVCOV-005`, `run 412`, `usdp_uk_weekly`, `metro_gea_planning`
- **Tags:** #forecast #upgrade #utilisation-threshold
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_upgrade.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_upgrade.csv`) — “71 rows; rule_id MET-GEA-UTIL-80 (71); trigger_utilisation range 0.8 .. 0.8058; trigger_week range 2027-06-14 .. 2029-12-24”
    - Sauron: uk_metro_forecast_gea_cablelink_utilisation_weekly_v.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_utilisation_weekly_v.csv`) — “SQL over utilisation view: 318 cablelinks; 71 reach utilisation >=0.8; earliest GEA-CL-CLBER-003 on 2027-06-14.”
    - Logs: usdp_uk_weekly__metro_gea_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__metro_gea_planning__2026-11-30.log`) — “Applying rule MET-GEA-UTIL-80 (threshold=0.80, lead_time_weeks=12)”
    - Logs: usdp_uk_weekly__metro_gea_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__metro_gea_planning__2026-11-30.log`) — “71 cablelinks breach threshold within horizon; earliest GEA-CL-CLBER-003 2027-06-14”

### METRO-FACT-0006 · Breaches cluster at a few exchanges, notably CLBER

The 71 links sit in 44 exchanges. CLBER has 5 flagged links, and BLBOL, EDDAL, GFGUI, RDREA and SNSWI have 3 each. These clusters suggest exchange-level capacity pressure, so planners should consider them together. ^METRO-FACT-0006

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `CLBER`, `BLBOL`, `EDDAL`, `GFGUI`, `RDREA`, `SNSWI`
- **Tags:** #clustering
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_upgrade.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_upgrade.csv`) — “exchange_code: 44 distinct; CLBER has five rows (-002,-003,-004,-006,-007)”

### METRO-FACT-0007 · Metro link capacity mix and inbound-dominant traffic

Metro uplinks are 200G (63 links), 300G (33) or 400G (44). Peak traffic is overwhelmingly inbound (downstream towards the ma node), with peak_out at most about 64 Gbps against peak_in up to 355 Gbps. No 200G link exceeded 65.5% in the window. ^METRO-FACT-0007

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Tags:** #capacity #asymmetry #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_metro_snmp_link_peak_daily.csv (`sample_pack/03_metrics/snmp/uk_metro_snmp_link_peak_daily.csv`) — “SELECT ... GROUP BY capacity_gbps: 200G: 63 links, max 65.48%; 300G: 33 links, max 91.02%; 400G: 44 links, max 88.81%”

### METRO-FACT-0008 · GEA migration batch MIG-B14 cutover completed on ma2.clber

GEA migration batch MIG-B14 was cut over on ma2.clber on 2026-10-14 via Standard, Low-risk change CHG0330987, which is now Closed. This is a completed migration that shifts subscribers or traffic and may affect clber cablelink utilisation baselines. ^METRO-FACT-0008

- **Status:** proposed · **Confidence:** 0.60 · explicit
- **Keys:** `CHG0330987`, `ma2.clber`, `MIG-B14`
- **Tags:** #migration #change
- **Sources:**
    - ITSM (Spark): spark_changes_export.csv (`sample_pack/04_logs/itsm/spark_changes_export.csv`) — “CHG0330987,Standard,Closed,2026-10-14 00:00:00,2026-10-14 03:00:00,ma2.clber,GEA migration batch MIG-B14 cutover,Low”

### METRO-FACT-0009 · Metro MA-TA links are 100G LAGs of 2-4 members, at most 400G

All 141 Metro MA-to-TA LAGs use 100G members with 2 to 4 members, so capacity is 200G to 400G. Every other class uses 400G members, except the 100G cdn.cache-agg links. Metro LAGs are therefore the smallest and the first candidates for member additions. ^METRO-FACT-0009

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `metro.ma-ta`
- **Tags:** #capacity
- **Sources:**
    - PlanNet: dcim_interface_links.json (`sample_pack/01_plannet/dcim_interface_links.json`) — “metro.ma-ta 100G 141 links, member_count 2..4, capacity 200000..400000”

### METRO-FACT-0010 · Graph sizes are uneven; ta0.bllon is largest, ta0.pledi smallest

Graph size varies. Graph 2 (ta0.bllon) has 11 downstream exchanges, and graph 3 (ta0.eqmnc) has 10. Graph 5 (ta0.pledi) has only 3 (ma2.ellei, ma2.eppor, ma2.eddal) and graph 8 (ta0.gsgla) has 4. Failure or capacity impact from a PoP therefore differs a lot by graph. ^METRO-FACT-0010

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `ta0.bllon`, `ta0.eqmnc`, `ta0.tcbir`, `ta0.pledi`, `ta0.gsgla`, `ma2.ellei`, `ma2.eppor`, `ma2.eddal`
- **Tags:** #topology #concentration
- **Sources:**
    - Sauron: group_metro_topology_vertex.csv (`sample_pack/02_sauron/group_metro_topology_vertex.csv`) — “graph_ids: {2} (12), {3} (11), {4} (10), {6} (9), {1} (9), {7} (8), {8} (5), {5} (4)”

### METRO-FACT-0011 · Most proposals are 10G to 20G upgrades; five add cablelinks

66 of the 71 proposals are UPGRADE_10G_TO_20G. The other 5 are ADD_GEA_CABLELINK: four at exchange CLBER (-002, -004, -006, -007) and one at CVCOV (-005). The choice of action appears to depend on the link or exchange. For example, CLBER-003 gets an upgrade but its siblings get new links. ^METRO-FACT-0011

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `GEA-CL-CLBER-002`, `GEA-CL-CLBER-004`, `GEA-CL-CLBER-006`, `GEA-CL-CLBER-007`, `GEA-CL-CVCOV-005`
- **Tags:** #action-mix
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_upgrade.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_upgrade.csv`) — “action: UPGRADE_10G_TO_20G (66), ADD_GEA_CABLELINK (5)”

### METRO-FACT-0012 · 41 cablelinks forecast to exceed 100% utilisation

41 cablelinks are forecast to reach or exceed 100% utilisation, with the first being GEA-CL-CLBER-003 in the week of 2027-12-20. Peak forecast utilisation is 2.37, so some links are forecast far beyond capacity if no upgrade happens. ^METRO-FACT-0012

- **Status:** proposed · **Confidence:** 0.80 · implicit · **Since:** 2027-12-20
- **Keys:** `GEA-CL-CLBER-003`
- **Tags:** #utilisation #saturation #team:NPA
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_utilisation_weekly_v.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_utilisation_weekly_v.csv`) — “41 cablelinks with utilisation>=1.0; earliest GEA-CL-CLBER-003 2027-12-20; max utilisation 2.3738”

### METRO-FACT-0013 · Extended-reach flag and snapshot versioning

15 of 318 BT switches are flagged is_extended_reach. The flag is spread across exchanges, for example one each at CLBER, OLOLD and MRMER. The table is a single snapshot, version_id 30 and territory 1. The catalogue says to use the latest version_id or the approved run per group_run_id_mapping. ^METRO-FACT-0013

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `group_run_id_mapping`
- **Tags:** #snapshot #versioning
- **Sources:**
    - Sauron: uk_metro_gea_btswitch_inventory_metadata.csv (`sample_pack/02_sauron/uk_metro_gea_btswitch_inventory_metadata.csv`) — “is_extended_reach true for 15 of 318 rows; version_id=30 only; usage_guidance: Use latest version_id / approved _run_id”

### METRO-FACT-0014 · BA-007 applies +9% Gigafast+ uplift to CLBER cluster from 2027-03

The weekly UK Metro forecast applies business assumptions register rev 14. BA-007 adds a +9% Gigafast+ uplift for the CLBER cluster from 2027-03. This changes the subscriber-driven demand on GEA cablelinks in that cluster. ^METRO-FACT-0014

- **Status:** proposed · **Confidence:** 0.60 · explicit · **Since:** 2027-03-01
- **Keys:** `BA-007`, `FIN_SUBS_BP27_v3.xlsx`, `CLBER`
- **Tags:** #team:FCST #forecast #business-assumption
- **Sources:**
    - Logs: usdp_uk_weekly__uchronia_forecast__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__uchronia_forecast__2026-11-30.log`) — “Business assumptions register rev 14 applied (BA-007 Gigafast+ uplift CLBER cluster +9% from 2027-03)”

### METRO-FACT-0015 · graph_ids is single-PoP; dual-homing is within the PoP

In the Metro topology vertex table, graph_ids always holds a single PoP per vertex. Dual-homing happens inside that PoP: each MA (e.g. ma2.clber) connects to both ta0 and ta1 at its parent PoP, never to two different PoPs. ^METRO-FACT-0015

- **Status:** approved · **Confidence:** 0.95 · explicit
- **Keys:** `ma2.clber`
- **Verified by:** @itl609 (PR #3)
- **Sources:**
    - reviewer: Answer to Q-METRO-0008 (`@itl609 (PR #3)`) — “graph_ids is always one PoP per vertex. Dual-homing happens inside that PoP: each MA (e.g. ma2.clber) connects to both ta0 and ta1 at its parent PoP, never to two different PoPs.”

### METRO-FACT-0016 · Run 412 is the approved Metro base run

Run 412 (BP27_BASE_v3, created 2026-11-30) is the approved base run in group_run_id_mapping. Runs 401, 409 and 410 are superseded. ^METRO-FACT-0016

- **Status:** approved · **Confidence:** 0.95 · explicit
- **Verified by:** @itl609 (PR #3)
- **Sources:**
    - reviewer: Answer to Q-METRO-0011 (`@itl609 (PR #3)`) — “Yes. Run 412 (BP27_BASE_v3, created 2026-11-30) is the approved base run in group_run_id_mapping. Runs 401, 409 and 410 are superseded.”

### METRO-FACT-0017 · 80% trigger covers all breaching links including the 41 above 100%

80% is the Metro GEA upgrade trigger (MET-GEA-UTIL-80). Every cablelink that crosses 80% has a row in uk_metro_forecast_gea_cablelink_upgrade at its first breach week, so the 41 links forecast above 100% are all covered by proposed upgrades. ^METRO-FACT-0017

- **Status:** approved · **Confidence:** 0.95 · explicit
- **Keys:** `MET-GEA-UTIL-80`
- **Verified by:** @itl609 (PR #3)
- **Sources:**
    - reviewer: Answer to Q-METRO-0013 (`@itl609 (PR #3)`) — “Yes, 80% is the Metro GEA trigger (MET-GEA-UTIL-80). Every cablelink that crosses 80% has a row in uk_metro_forecast_gea_cablelink_upgrade at its first breach week, so the 41 links above 100% are all covered by proposed…”

### METRO-FACT-0018 · Four repeated btswitch_codes are genuine parallel cablelinks

BTSWCLB82, BTSWWDW69, BTSWFIF32 and BTSWLHH51 are genuine, not duplicates. Each feeds two parallel GEA cablelinks, so the switch code appears twice. ^METRO-FACT-0018

- **Status:** approved · **Confidence:** 0.95 · explicit
- **Verified by:** @itl609 (PR #3)
- **Sources:**
    - reviewer: Answer to Q-METRO-0014 (`@itl609 (PR #3)`) — “Genuine, not duplicates. BTSWCLB82, BTSWWDW69, BTSWFIF32 and BTSWLHH51 each feed two parallel GEA cablelinks, so the switch code appears twice. (sample)”

### METRO-REL-0001 · Metro topology: 8 PoP-rooted graphs covering 60 exchanges

The Metro topology vertex table describes 8 metro graphs, numbered 1 to 8. Each graph is rooted at one PoP (ta0.*) that lists its downstream ma2.* exchanges. The other 60 vertices are exchanges, and each exchange belongs to exactly one graph. ^METRO-REL-0001

- **Status:** proposed · **Confidence:** 0.85 · implicit
- **Keys:** `ta0.thlon`, `ta0.bllon`, `ta0.eqmnc`, `ta0.tcbir`, `ta0.pledi`, `ta0.brbri`, `ta0.ldlee`, `ta0.gsgla`, `ma2.clber`, `ma2.ememe`
- **Tags:** #topology #reference
- **Sources:**
    - Sauron: group_metro_topology_vertex.csv (`sample_pack/02_sauron/group_metro_topology_vertex.csv`) — “68 rows; site_type: exchange (60), pop (8); graph_ids {1}..{8}; e.g. 1,ta0.thlon,pop,{1},"{ma2.clber,ma2.ememe,...}"”

### METRO-REL-0002 · PA is supplied by uChronia; subscribers by Finance

PA comes from the uChronia demand forecast, which is built from historic trend, external guidance and business assumptions. Subscribers come from Finance (FIN_SUBS_BP27_v3). The two are combined to give Metro traffic. ^METRO-REL-0002

- **Status:** proposed · **Confidence:** 0.60 · explicit
- **Keys:** `FIN_SUBS_BP27_v3`, `uchronia_territory_forecast_monthly`
- **Tags:** #team:FCST
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_pa_weekly.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_pa_weekly.csv`) — “Demand Forecast: subscribers from Finance (FIN_SUBS_BP27_v3) and peak average from uChronia.”
    - [Confluence: BB-DOC-FC uChronia Demand Forecast Methodology](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163095028/BB-DOC-FC+uChronia+Demand+Forecast+Methodology) — “Traffic = Peak Average (PA) x Subscribers. PA : uChronia per-subscriber peak usage (historic trend + external guidance + business assumptions). Subs : Finance forecast (FIN_SUBS_BP27_v3), split by exchange / product”

### METRO-REL-0003 · metro_gea_planning DAG writes the GEA cablelink upgrade forecast table

The weekly Airflow DAG usdp_uk_weekly runs task metro_gea_planning on Mondays at about 02:00 UTC. The task writes its output to the table uk_metro_forecast_gea_cablelink_upgrade, tagged with a _run_id (412 for this run). The run is inferred to be weekly from the DAG name and the run schedule. ^METRO-REL-0003

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `uk_metro_forecast_gea_cablelink_upgrade`, `usdp_uk_weekly`, `metro_gea_planning`
- **Tags:** #pipeline #lineage #team:FCST
- **Sources:**
    - Logs: usdp_uk_weekly__metro_gea_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__metro_gea_planning__2026-11-30.log`) — “Written uk_metro_forecast_gea_cablelink_upgrade (_run_id=412)”

### METRO-REL-0004 · Weekly uchronia_forecast pipeline: Finance subscriber input to Metro cablelink forecast

The usdp_uk_weekly DAG task uchronia_forecast loads the Finance subscriber forecast (FIN_SUBS_BP27_v3.xlsx) and applies the business assumptions register. It writes weekly GEA cablelink subscriber forecasts to uk_metro_forecast_gea_cablelink_subscriber_weekly. Each run produces a base scenario and a high scenario with separate run_ids (412 base, 413 high on 2026-11-30). ^METRO-REL-0004

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Keys:** `usdp_uk_weekly`, `uchronia_forecast`, `FIN_SUBS_BP27_v3.xlsx`, `uk_metro_forecast_gea_cablelink_subscriber_weekly`
- **Tags:** #team:FCST #pipeline #scenario
- **Sources:**
    - Logs: usdp_uk_weekly__uchronia_forecast__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__uchronia_forecast__2026-11-30.log`) — “Loading Finance subscriber forecast FIN_SUBS_BP27_v3.xlsx ... run_id=412 scenario=base written to uk_metro_forecast_gea_cablelink_subscriber_weekly”

## Rules, thresholds and policies

### METRO-RULE-0001 · GEA cablelink upgrade trigger at 70% utilisation, 12-week lead time

A GEA cablelink upgrade is triggered in the first forecast week where utilisation (subs x PA / capacity_mbps) reaches 70% or more. The required-by date is the trigger week minus a 12-week lead time. ^METRO-RULE-0001

- **Status:** disputed · **Confidence:** 0.93 · explicit
- **Keys:** `MET-GEA-UTIL-70`, `uk_metro_forecast_gea_cablelink_traffic_weekly_v`, `MET-GEA-UTIL-80`
- **Tags:** #threshold #lead-time
- **Contradicts:** [[METRO#^METRO-RULE-0005|METRO-RULE-0005]]
- **Authority:** Likely stale: METRO-RULE-0005 is favoured. Authority unclear.
- **Sources:**
    - [Confluence: BB-DOC-MET Planning Rules - GEA Cablelink Upgrades](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163039595/BB-DOC-MET+Planning+Rules+-+GEA+Cablelink+Upgrades) — “A GEA cablelink upgrade is triggered in the first forecast week where utilisation = (subs x PA) / capacity_mbps >= 70%. Required-by date = trigger week minus 12 weeks lead time.”
    - [Confluence: BB-DOC-MET Planning Rules - GEA Cablelink Upgrades](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163039595/BB-DOC-MET+Planning+Rules+-+GEA+Cablelink+Upgrades) — “utilisation = traffic / capacity_mbps; traffic = subs * pa -- uk_metro_forecast_gea_cablelink_traffic_weekly_v”
    - GitHub (company repos): upgrade_rules.py (`sample_pack/07_repos/usdp/usdp/domains/metro/upgrade_rules.py`) — “r["date_start"] - timedelta(weeks=th["lead_time_weeks"])”

### METRO-RULE-0002 · Use the approved run id when reading forecast tables

Forecast tables must be filtered to the approved _run_id. Use group_run_id_mapping to find it. This table contains only run 412. ^METRO-RULE-0002

- **Status:** proposed · **Confidence:** 0.60 · explicit
- **Keys:** `group_run_id_mapping`
- **Tags:** #run-selection
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_pa_weekly.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_pa_weekly.csv`) — “usage_guidance: Use latest version_id / approved _run_id (see group_run_id_mapping).”

### METRO-RULE-0003 · Use the approved run/version when querying Metro actuals

Before using this table, planners should select the latest version_id or approved run id, as listed in group_run_id_mapping. This avoids mixing versions. ^METRO-RULE-0003

- **Status:** proposed · **Confidence:** 0.50 · explicit
- **Keys:** `group_run_id_mapping`
- **Tags:** #usage #run-id
- **Sources:**
    - Sauron: uk_metro_snmp_fibre_traffic_weekly_actuals.csv (`sample_pack/02_sauron/uk_metro_snmp_fibre_traffic_weekly_actuals.csv`) — “Catalogue usage_guidance: "Use latest version_id / approved _run_id (see group_run_id_mapping)."”

### METRO-RULE-0004 · GEA cablelink upgrade action depends on current capacity

A 10G cablelink gets action UPGRADE_10G_TO_20G (cost item GEA-CL-UP20). Cablelinks at 20G or more get ADD_GEA_CABLELINK (cost item GEA-CL-10G), i.e. an extra 10G link. ^METRO-RULE-0004

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `UPGRADE_10G_TO_20G`, `ADD_GEA_CABLELINK`, `GEA-CL-UP20`, `GEA-CL-10G`, `MET-GEA-UTIL-70`
- **Tags:** #actions #cost
- **Sources:**
    - [Confluence: BB-DOC-MET Planning Rules - GEA Cablelink Upgrades](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163039595/BB-DOC-MET+Planning+Rules+-+GEA+Cablelink+Upgrades) — “10G UPGRADE_10G_TO_20G GEA-CL-UP20 | >= 20G ADD_GEA_CABLELINK GEA-CL-10G”

### METRO-RULE-0005 · Metro GEA cablelink upgrade trigger at 80% utilisation

Rule MET-GEA-UTIL-80 flags a GEA cablelink for upgrade when weekly utilisation reaches 0.80 or more. The threshold was raised from 0.70 in v2.3. The first breaching week for each cablelink is the trigger week. ^METRO-RULE-0005

- **Status:** disputed · **Confidence:** 0.90 · explicit
- **Keys:** `MET-GEA-UTIL-80`
- **Tags:** #threshold #gea #cablelink
- **Contradicts:** [[METRO#^METRO-RULE-0001|METRO-RULE-0001]]
- **Authority:** Likely authoritative. Authority unclear.
- **Sources:**
    - GitHub (company repos): upgrade_rules.py (`sample_pack/07_repos/usdp/usdp/domains/metro/upgrade_rules.py`) — “RULE_ID = "MET-GEA-UTIL-80" ... breach = g[g["utilisation"] >= th["gea_cablelink_util"]] # 0.80 since v2.3 (was 0.70)”

### METRO-RULE-0006 · Upgrade action depends on cablelink capacity (20G cap)

For a breaching cablelink with capacity of 20,000 Mbps or more, the proposed action is to add a new GEA cablelink, because 20G links cannot be upgraded further. Smaller links get UPGRADE_10G_TO_20G. ^METRO-RULE-0006

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `MET-GEA-UTIL-80`
- **Tags:** #upgrade-action #gea
- **Sources:**
    - GitHub (company repos): upgrade_rules.py (`sample_pack/07_repos/usdp/usdp/domains/metro/upgrade_rules.py`) — “action = "ADD_GEA_CABLELINK" if r["capacity_mbps"] >= 20000 else "UPGRADE_10G_TO_20G"”

### METRO-RULE-0007 · Migration contribution_to_util units and treatment in forecast

contribution_to_util is a fraction of the target cablelink capacity (0.0005 = 0.05%). Completed migrations are already in the actuals and forecast. Pending migrations (status not completed) are added to the target cablelink before the 80% rule is evaluated. ^METRO-RULE-0007

- **Status:** approved · **Confidence:** 0.95 · explicit
- **Verified by:** @itl609 (PR #3)
- **Sources:**
    - reviewer: Answer to Q-METRO-0010 (`@itl609 (PR #3)`) — “Yes, contribution_to_util is a fraction of the target cablelink capacity (0.0005 = 0.05%). Completed migrations are already in the actuals and forecast. Pending migrations (status not completed) are added to the target …”

### METRO-RULE-0008 · Criterion for ADD_GEA_CABLELINK vs UPGRADE_10G_TO_20G

Current capacity decides the proposed action. A 10G cablelink gets UPGRADE_10G_TO_20G. A cablelink already at 20G or more gets ADD_GEA_CABLELINK. ^METRO-RULE-0008

- **Status:** approved · **Confidence:** 0.95 · explicit
- **Verified by:** @itl609 (PR #3)
- **Sources:**
    - reviewer: Answer to Q-METRO-0012 (`@itl609 (PR #3)`) — “Current capacity decides it. A 10G cablelink gets UPGRADE_10G_TO_20G. A cablelink already at 20G or more gets ADD_GEA_CABLELINK.”

## Work practices and procedures

### METRO-PRAC-0001 · In-flight migrations are applied to target cablelinks before rule evaluation

Before the rule is evaluated, the contribution_to_util of every customer migration that is not completed is added to the target cablelink (to_gea_cablelink). The code does not subtract that contribution from the source cablelink, despite the docstring saying traffic is moved from source to target. ^METRO-PRAC-0001

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `uk_broadband_gea_customer_migrations`
- **Tags:** #migrations
- **Sources:**
    - GitHub (company repos): upgrade_rules.py (`sample_pack/07_repos/usdp/usdp/domains/metro/upgrade_rules.py`) — “Move in-flight customer migrations (uk_broadband_gea_customer_migrations, status != completed) from source to target cablelink before evaluating the rule.”

### METRO-PRAC-0002 · Naming conventions and non-grouped ordering of vertices

Exchange naming follows ma2.<4-letter site> and PoP naming follows ta0.<5-letter site>. Rows 51 to 68 appear appended out of graph order, so ordering by id does not group the exchanges by graph. Always use graph_ids or downstream_sites to group them. ^METRO-PRAC-0002

- **Status:** proposed · **Confidence:** 0.55 · implicit
- **Keys:** `ma2.lulut`, `ma2.mkmil`, `ma2.oxoxf`, `ta0.thlon`, `ma2.clber`
- **Tags:** #naming #data-quality
- **Sources:**
    - Sauron: group_metro_topology_vertex.csv (`sample_pack/02_sauron/group_metro_topology_vertex.csv`) — “ta0.thlon downstream lists ma2.clber ... ma2.lulut; vertex ids 51-68 are exchanges added after the initial 50 rows”

### METRO-PRAC-0003 · Use the latest approved version of the classification

Use only the latest version_id or the approved _run_id when reading this table. group_run_id_mapping resolves which run is approved. The snapshot here has the single version_id 30. ^METRO-PRAC-0003

- **Status:** proposed · **Confidence:** 0.60 · explicit
- **Keys:** `group_run_id_mapping`
- **Tags:** #versioning
- **Sources:**
    - Sauron: group_sem_exch_classification.csv (`sample_pack/02_sauron/group_sem_exch_classification.csv`) — “usage_guidance: Use latest version_id / approved _run_id (see group_run_id_mapping).”

### METRO-PRAC-0004 · required_by is about 13 weeks ahead of trigger week

In every sampled row, required_by falls about 12 to 13 weeks (roughly 84 to 99 days) before trigger_week. For example, a trigger on 2027-06-14 gives required_by 2027-03-22. This implies a delivery lead time of about one quarter. The earliest required_by dates (2027-03-22 for CLBER-003) are the nearest-term work. ^METRO-PRAC-0004

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `MET-GEA-UTIL-80`, `GEA-CL-CLBER-003`, `GEA-CL-ALALT-005`
- **Tags:** #lead-time #planning
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_upgrade.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_upgrade.csv`) — “GEA-CL-CLBER-003 trigger 2027-06-14, required_by 2027-03-22; GEA-CL-ALALT-005 trigger 2029-02-12, required_by 2028-11-20”

### METRO-PRAC-0005 · Pending customer migrations applied before rule evaluation

Migrations that are not completed are applied to the target cablelink before the 70% rule is evaluated. Planned migrations therefore shift forecast load and trigger dates. ^METRO-PRAC-0005

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `uk_broadband_gea_customer_migrations`, `MET-GEA-UTIL-70`
- **Tags:** #migrations
- **Sources:**
    - [Confluence: BB-DOC-MET Planning Rules - GEA Cablelink Upgrades](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163039595/BB-DOC-MET+Planning+Rules+-+GEA+Cablelink+Upgrades) — “Pending customer migrations (status != completed) in uk_broadband_gea_customer_migrations are applied to the target cablelink before the rule is evaluated.”

## Decisions

### METRO-DEC-0001 · Metro GEA cablelink threshold raised from 0.70 to 0.80

The USDP Metro modelling threshold for GEA cablelinks was raised from 0.70 to 0.80 utilisation. The planning forum approved the change on 2026-09-10, and it was committed on 2026-09-15 via MR !214. ^METRO-DEC-0001

- **Status:** proposed · **Confidence:** 0.90 · explicit · **Since:** 2026-09-15
- **Keys:** `MR !214`, `3fd8c11`, `thresholds.yaml`, `v2.3`
- **Tags:** #threshold #GEA #cablelink
- **Sources:**
    - GitHub (company repos): GIT_LOG.txt (`sample_pack/07_repos/usdp/GIT_LOG.txt`) — “commit 3fd8c11 2026-09-15 metro-modelling metro: raise GEA cablelink threshold 0.70 -> 0.80 (MR !214, approved by planning forum 2026-09-10)”
    - GitHub (company repos): thresholds.yaml (`sample_pack/07_repos/usdp/config/thresholds.yaml`) — “Source of truth for planning thresholds (v2.3, changed 2026-09-15: metro 0.70 -> 0.80, see MR !214)”

## Data sources and definitions

### METRO-DEF-0001 · Topology vertex is a versioned snapshot; use latest approved version

This table is a snapshot, version_id 30, territory 1, with all rows live. Planners should use the latest version_id or an approved _run_id, which can be looked up through group_run_id_mapping, when joining it to other data. ^METRO-DEF-0001

- **Status:** proposed · **Confidence:** 0.60 · explicit
- **Keys:** `group_run_id_mapping`, `version_id 30`
- **Tags:** #versioning #reference
- **Sources:**
    - Sauron: group_metro_topology_vertex.csv (`sample_pack/02_sauron/group_metro_topology_vertex.csv`) — “live: 1 distinct true; version_id: 30; _territory_id: 1; usage_guidance: Use latest version_id / approved _run_id (see group_run_id_mapping).”

### METRO-DEF-0002 · Exchange classification table: hot, cold, blacklisted, greylisted

group_sem_exch_classification is a reference snapshot that classifies 60 exchanges into hot (30), cold (22), blacklisted (4) and greylisted (4). Each row carries a site code, full name, code_1141, and a lat/long. All rows are version_id 30 and _territory_id 1. ^METRO-DEF-0002

- **Status:** proposed · **Confidence:** 0.70 · explicit
- **Keys:** `group_sem_exch_classification`
- **Tags:** #reference #exchange-classification
- **Sources:**
    - Sauron: group_sem_exch_classification.csv (`sample_pack/02_sauron/group_sem_exch_classification.csv`) — “class (VARCHAR): 4 distinct; values: hot (30), cold (22), blacklisted (4), greylisted (4)”

### METRO-DEF-0003 · Cablelink PA weekly is the per-subscriber peak input to utilisation

The table holds the weekly forecast peak average (PA, per-subscriber peak usage in Mbps) for each Metro GEA cablelink. Cablelink traffic is subscribers multiplied by PA. Utilisation is traffic divided by capacity_mbps. The utilisation view uk_metro_forecast_gea_cablelink_utilisation_weekly_v uses this table as an input. ^METRO-DEF-0003

- **Status:** proposed · **Confidence:** 0.83 · explicit
- **Keys:** `uk_metro_forecast_gea_cablelink_pa_weekly`, `uk_metro_forecast_gea_cablelink_utilisation_weekly_v`
- **Tags:** #pa #forecast #utilisation #team:FCST
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_pa_weekly.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_pa_weekly.csv`) — “traffic = subs x [peak]_[average] (Mbps); utilisation = traffic / capacity_mbps. Mirrors the Sauron view uk_metro_forecast_gea_cablelink_utilisation_weekly_v.”
    - GitHub (company repos): upgrade_rules.py (`sample_pack/07_repos/usdp/usdp/domains/metro/upgrade_rules.py`) — “traffic = subs x peak_average (Mbps); utilisation = traffic / capacity_mbps. Mirrors the Sauron view uk_metro_forecast_gea_cablelink_utilisation_weekly_v.”

### METRO-DEF-0004 · Metro weekly fibre traffic actuals: complete cablelink-week panel

The table holds one SNMP-derived traffic actual per Metro GEA cablelink per week. It has 318 cablelinks across 60 exchanges and 52 weeks (week starts 2025-12-15 to 2026-12-07). It is a complete panel with no gaps and no null traffic. Rows are keyed by cablelink_reference and date_start, and each row carries the exchange and btswitch. ^METRO-DEF-0004

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `uk_metro_snmp_fibre_traffic_weekly_actuals`
- **Tags:** #actuals #weekly #gea-cablelink #team:NPA
- **Sources:**
    - Sauron: uk_metro_snmp_fibre_traffic_weekly_actuals.csv (`sample_pack/02_sauron/uk_metro_snmp_fibre_traffic_weekly_actuals.csv`) — “SQL: count(*)=16536, distinct cablelink_reference=318, 52 distinct weeks 2025-12-15..2026-12-07, no nulls; no cablelink has fewer than 52 rows”

### METRO-DEF-0005 · Metro SNMP daily link peak table definition

uk_metro_snmp_link_peak_daily holds one row per Metro link per day (140 links, 2026-06-15 to 2026-12-13). Each row is the p95 of 5-minute samples inside the evening peak window (peak hour 20:00-21:15 UTC). It gives inbound and outbound peak Gbps and peak utilisation as a percentage of capacity. Links are LAGs between ma* aggregation nodes (70) and ta* nodes (16). ^METRO-DEF-0005

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `uk_metro_snmp_link_peak_daily`
- **Tags:** #snmp #metro #utilisation #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_metro_snmp_link_peak_daily.csv (`sample_pack/03_metrics/snmp/uk_metro_snmp_link_peak_daily.csv`) — “method: p95_5min_in_peak_window (25480 rows); peak_hour_utc range 20:00:00 .. 21:15:00; columns peak_in_gbps, peak_out_gbps, peak_util_pct”

### METRO-DEF-0006 · GEA customer migrations rebalance load between cablelinks

The table lists per-customer moves between GEA cablelinks within the same exchange. It covers 338 migrations at four exchanges: CLBER, MRMER, STSTR and HMHAM. Each row records the BT switch, the Sky switch, the customer's peak in/out usage and its estimated contribution to utilisation. It is used to rebalance load on Metro cablelinks. ^METRO-DEF-0006

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `uk_broadband_gea_customer_migrations`, `ma2.clber`, `ma2.mrmer`, `ma2.ststr`, `ma2.hmham`
- **Tags:** #gea #migration #rebalancing
- **Sources:**
    - Sauron: uk_broadband_gea_customer_migrations.csv (`sample_pack/02_sauron/uk_broadband_gea_customer_migrations.csv`) — “SELECT ... FROM uk_broadband_gea_customer_migrations: 338 rows; sky_switch_name ma2.clber (132), ma2.mrmer (108), ma2.ststr (58), ma2.hmham (40); from_gea_cablelink 21 distinct, to_gea_cablelink 16 distinct”

### METRO-DEF-0007 · GEA cablelink master: 318 links, capacities 10/20/40G

The table is a snapshot inventory of 318 GEA cablelinks across 60 exchanges. Each row has an exchange, a BT switch code and a capacity. Capacity takes only three values: 10G (151 links), 20G (88 links) and 40G (79 links). The weekly forecast, utilisation and upgrade tables build on this inventory. ^METRO-DEF-0007

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `uk_metro_forecast_gea_cablelink`, `GEA-CL-CLBER-001`
- **Tags:** #cablelink #capacity
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink.csv`) — “SELECT capacity_mbps,count(*) ... -> 10000:151, 20000:88, 40000:79; 318 rows, 60 exchanges”

### METRO-DEF-0008 · Metro cablelink weekly traffic forecast table definition

This table holds weekly forecast traffic per Metro GEA cablelink (identified by btswitch_code and _cablelink_id). It covers 156 weeks from 2027-01-04 to 2029-12-24 for forecast run 412. It has 49608 rows covering 318 cablelink ids and 314 btswitch codes. ^METRO-DEF-0008

- **Status:** proposed · **Confidence:** 0.50 · explicit
- **Keys:** `uk_metro_forecast_gea_cablelink_traffic_weekly_v`, `run412`
- **Tags:** #forecast #weekly
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_traffic_weekly_v.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_traffic_weekly_v.csv`) — “Table `uk_metro_forecast_gea_cablelink_traffic_weekly_v`: 49608 rows, 5 columns. _run_id 412..412; date_start range 2027-01-04 .. 2029-12-24; 156 distinct”

### METRO-DEF-0009 · Upgrade rows are proposals tied to a single run

All rows have status 'proposed' and come from _run_id 412. The table is a snapshot. Planners should use the approved run recorded in group_run_id_mapping, and these rows are not committed work. ^METRO-DEF-0009

- **Status:** proposed · **Confidence:** 0.70 · explicit
- **Keys:** `run 412`
- **Tags:** #run-id #governance
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_upgrade.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_upgrade.csv`) — “status: proposed (71); _run_id: 412 only”

### METRO-DEF-0012 · Metro domain scope and MA dual-homing to TA

Metro covers Openreach GEA access cablelinks (BT switch to Sky MA switch), MA switches in exchanges, and MA-to-TA backhaul into the parent PoP. Each MA dual-homes to ta0 and ta1 at its PoP. ^METRO-DEF-0012

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `ma2.clber`
- **Tags:** #scope #topology
- **Sources:**
    - [Confluence: BB-DOC-MET Metro Domain Overview](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163000000/BB-DOC-MET+Metro+Domain+Overview) — “The Metro domain covers Openreach GEA access (cablelinks between BT switches and Sky MA switches), MA switches in exchanges, and MA-to-TA backhaul into the parent PoP. Each MA (e.g. ma2.clber) dual-homes to ta0 and ta1 …”

### METRO-DEF-0013 · Exchange class meanings and planning actions

The class column in group_sem_exch_classification sets the class. hot = high-growth exchange, planned first. cold = low growth, normal planning. greylisted = under watch; upgrades are still proposed but must be reviewed at the Planning Forum before ordering. blacklisted = no new equipment because of a space or power constraint (blacklist_reason); these exchanges are excluded from automatic upgrades and need a site solution first. ^METRO-DEF-0013

- **Status:** approved · **Confidence:** 0.95 · explicit
- **Verified by:** @itl609 (PR #3)
- **Sources:**
    - reviewer: Answer to Q-METRO-0009 (`@itl609 (PR #3)`) — “The class column in group_sem_exch_classification sets it. hot = high-growth exchange, planned first. cold = low growth, normal planning. greylisted = under watch; upgrades are still proposed but must be reviewed at the…”

### METRO-DEF-0014 · Weekly fibre traffic actuals: Mbps, weekly busy-hour peak

The traffic column in uk_metro_snmp_fibre_traffic_weekly_actuals is in Mbps and is the weekly busy-hour peak, i.e. the highest hourly average in the week. ^METRO-DEF-0014

- **Status:** approved · **Confidence:** 0.95 · explicit
- **Verified by:** @itl609 (PR #3)
- **Sources:**
    - reviewer: Answer to Q-METRO-0015 (`@itl609 (PR #3)`) — “Mbps, weekly busy-hour peak: the highest hourly average in the week. (sample)”

## Incidents and lessons

_None yet._

## Known issues and data quality

### METRO-ISS-0001 · ma2.gfgui has no site in DCIM

Metro device ma2.gfgui is active but has no site assigned in DCIM. Any site-based join, such as site, exchange or region rollups, will drop it. ^METRO-ISS-0001

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Keys:** `ma2.gfgui`
- **Tags:** #data-quality
- **Sources:**
    - PlanNet: dcim_nes.json (`sample_pack/01_plannet/dcim_nes.json`) — “ma2.gfgui | ma | active | site {'id': None, 'name': None}”

### METRO-ISS-0002 · Greylisted exchanges have no documented reason

The greylisted exchanges are BDBRA (Bradford), HMHAM (Hamilton), CWCRE (Crewe) and GLGLO (Gloucester). They have no stated reason, and the table does not define the rules for greylisting. Treat greylisting as an intermediate caution, but this is an inference. ^METRO-ISS-0002

- **Status:** approved · **Confidence:** 0.40 · implicit
- **Keys:** `BDBRA`, `HMHAM`, `CWCRE`, `GLGLO`
- **Tags:** #greylist
- **Verified by:** @itl609 (PR #3) via Q-METRO-0005
- **Sources:**
    - Sauron: group_sem_exch_classification.csv (`sample_pack/02_sauron/group_sem_exch_classification.csv`) — “greylisted (4); BDBRA, HMHAM, CWCRE, GLGLO have blank blacklist_reason”

### METRO-ISS-0003 · Postcode and lat/long values look unreliable

Postcodes and coordinates do not match the site names. Bermondsey has a B3 postcode, and Hackney has an LU2 postcode with a longitude of -1.863. The location data looks synthetic or scrambled, so do not use it for geographic analysis. ^METRO-ISS-0003

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `CLBER`, `LHHAC`
- **Tags:** #data-quality
- **Sources:**
    - Sauron: group_sem_exch_classification.csv (`sample_pack/02_sauron/group_sem_exch_classification.csv`) — “1,CLBER,BERMONDSEY,B3 1ER,...,51.2233,0.1706 ; 4,LHHAC,HACKNEY,LU2 4EZ,...,51.3738,-1.863”

### METRO-ISS-0004 · Four BT switches appear on two cablelinks each

314 distinct BT switch codes cover 318 cablelinks. Four switches each terminate two cablelinks in the same exchange. These may be genuine parallel links, or they may be data-quality defects. Joins keyed on btswitch_code are not unique, so use cablelink_reference as the key. ^METRO-ISS-0004

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `BTSWFIF32`, `BTSWLHH51`, `BTSWCLB82`, `BTSWWDW69`
- **Tags:** #data-quality #join-key
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink.csv`) — “btswitch_code duplicates: BTSWFIF32 (FIFIL-005,-007), BTSWLHH51 (LHHEA-001,-005), BTSWCLB82 (CLBER-005,-007), BTSWWDW69 (WDWAT-005,-007)”
    - Sauron: uk_metro_gea_btswitch_inventory_metadata.csv (`sample_pack/02_sauron/uk_metro_gea_btswitch_inventory_metadata.csv`) — “SELECT btswitch_code ... HAVING count(*)>1 -> BTSWFIF32 (FIFIL x2), BTSWCLB82 (CLBER x2), BTSWWDW69 (WDWAT x2), BTSWLHH51 (LHHEA x2); 318 rows vs 314 distinct codes”

### METRO-ISS-0005 · Traffic unit and aggregation of weekly actuals undocumented

The traffic column has no unit stated. Values range from about 712 to 9498, with a mean of about 2740. They are probably Mbps weekly peak or average, but this is unconfirmed. The catalogue describes the table only as a synthetic copy of the Sauron table. ^METRO-ISS-0005

- **Status:** proposed · **Confidence:** 0.40 · implicit
- **Tags:** #units #data-quality #team:NPA
- **Sources:**
    - Sauron: uk_metro_snmp_fibre_traffic_weekly_actuals.csv (`sample_pack/02_sauron/uk_metro_snmp_fibre_traffic_weekly_actuals.csv`) — “Profile: traffic range 712.5 .. 9497.84, avg 2740.15; no unit column”

### METRO-ISS-0006 · High-scenario output destination not stated in log

The log shows the base scenario was explicitly written to the named table. For the high scenario, it only says it was written, with no target table. The destination of the high scenario is not confirmed by this log. ^METRO-ISS-0006

- **Status:** proposed · **Confidence:** 0.40 · implicit
- **Keys:** `run_id=413`, `run_id=412`
- **Tags:** #team:FCST #data-quality
- **Sources:**
    - Logs: usdp_uk_weekly__uchronia_forecast__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__uchronia_forecast__2026-11-30.log`) — “run_id=413 scenario=high written”

### METRO-ISS-0007 · Metro threshold doc says 70% but code uses 80%

The Confluence page BB-DOC-MET still states a 70% Metro threshold. The usdp metro rules v2.3 code has used 0.80 since 2026-09. NDSS-302 tracks aligning the doc with the code. Treat 80% as the operative threshold. ^METRO-ISS-0007

- **Status:** proposed · **Confidence:** 0.90 · explicit · **Since:** 2026-09-01
- **Keys:** `NDSS-302`, `BB-DOC-MET`
- **Tags:** #threshold #documentation-drift #kp-storyline
- **Sources:**
    - Jira: jira_ndss_issues_export.csv (`sample_pack/09_work_tracking/jira_ndss_issues_export.csv`) — “BB-DOC-MET planning rules page still states 70%; usdp metro rules v2.3 use 0.80 since 2026-09.”

### METRO-ISS-0008 · Metro forecast panel pinned to hardcoded _run_id 412

Metro cablelink forecast utilisation is read from the weekly view uk_metro_forecast_gea_cablelink_utilisation_weekly_v. The dashboard pins a specific forecast run with _run_id=412, so it will not follow newer runs automatically. ^METRO-ISS-0008

- **Status:** proposed · **Confidence:** 0.55 · implicit
- **Keys:** `uk_metro_forecast_gea_cablelink_utilisation_weekly_v`, `GEA-CL-CLBER`
- **Tags:** #forecast #team:FCST
- **Sources:**
    - Grafana: ndss_capacity_overview_dashboard.json (`sample_pack/03_metrics/grafana/ndss_capacity_overview_dashboard.json`) — “FROM uk_metro_forecast_gea_cablelink_utilisation_weekly_v WHERE cablelink_reference LIKE 'GEA-CL-CLBER%' AND _run_id=412”

### METRO-ISS-0009 · ma2.clber uplinks to thlon are the only links above 80%

Only two of 140 Metro links have breached 80% peak utilisation: both are ma2.clber uplinks to the thlon TAs. LAG ma2.clber:Bundle-Ether14 to ta0.thlon (300G) first hit 80% on 2026-08-22 and has hit it on 23 days, with a max of 91.02%. LAG Bundle-Ether27 to ta1.thlon (400G) first hit it on 2026-09-27 and has hit it on 26 days, with a max of 88.81%. Both were still breaching on 2026-12-13, so they are upgrade or rebalance candidates. ^METRO-ISS-0009

- **Status:** proposed · **Confidence:** 0.85 · implicit
- **Keys:** `ma2.clber`, `ta0.thlon`, `ta1.thlon`, `300002`, `300003`
- **Tags:** #hotspot #upgrade-candidate #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_metro_snmp_link_peak_daily.csv (`sample_pack/03_metrics/snmp/uk_metro_snmp_link_peak_daily.csv`) — “300002 ma2.clber->ta0.thlon 300G: 23 days >=80%, max 91.02%, first 2026-08-22; 300003 ma2.clber->ta1.thlon 400G: 26 days >=80%, max 88.81%, first 2026-09-27; last for both 2026-12-13”

## Contradictions under review

- [[METRO#^METRO-RULE-0001|METRO-RULE-0001]] conflicts with [[METRO#^METRO-RULE-0005|METRO-RULE-0005]]. METRO-RULE-0001: Likely stale: METRO-RULE-0005 is favoured. Authority unclear. METRO-RULE-0005: Likely authoritative. Authority unclear.

## Open questions for reviewers

_None._

## Answered questions

- **Q-METRO-0001**: Is this new or a duplicate of METRO-FACT-0005? 41 cablelinks forecast to exceed 100% utilisation
    - **Answer** (@itl609 (PR #3)): New, not a duplicate. METRO-FACT-0012 (41 cablelinks forecast above 100%) is a separate fact from METRO-FACT-0005. Keep both.
- **Q-METRO-0002**: Is this new or a duplicate of METRO-DEF-0003? Definition of the cablelink utilisation weekly view
    - **Answer** (@itl609 (PR #3)): Duplicate. Keep METRO-DEF-0003.
- **Q-METRO-0003**: Is this new or a duplicate of METRO-REL-0001? BT switch to exchange to ma2 switch mapping
    - **Answer** (@itl609 (PR #3)): Duplicate. The BT switch to exchange to MA switch mapping is already METRO-REL-0001.
- **Q-METRO-0004**: METRO-RULE-0005 and METRO-RULE-0001 disagree. Which one is correct?
    - **Answer** (@itl609 (PR #3)): The 80% threshold is correct. thresholds.yaml (v2.3, metro.gea_cablelink_util 0.80) and Planning Forum decision PF-2026-031 (2026-09-10) raised it from 70% to 80%. The Confluence page "Planning Rules - GEA Cablelink Upgrades" (v12, 2026-03-04, rule MET-GEA-UTIL-70) is stale; the entry saying 70% is superseded.
- **Q-METRO-0005**: Please confirm METRO-ISS-0002: The greylisted exchanges are BDBRA (Bradford), HMHAM (Hamilton), CWCRE (Crewe) and GLGLO (Gloucester). They have no stated reason, and the table does not define the rules for greylisting. Treat greylisting as an intermediate caution, but this is an inference.
    - **Answer** (@itl609 (PR #3)): Confirmed. BDBRA, HMHAM, CWCRE and GLGLO are greylisted. See Q-METRO-0009 for what greylisted means.
- **Q-METRO-0006**: Please confirm METRO-ISS-0005: The traffic column has no unit stated. Values range from about 712 to 9498, with a mean of about 2740. They are probably Mbps weekly peak or average, but this is unconfirmed. The catalogue describes the table only as a synthetic copy of the Sauron table.
    - **Answer** (@itl609 (PR #3)): Confirmed. The traffic column is in Mbps, weekly busy-hour peak (see Q-METRO-0015).
- **Q-METRO-0007**: Please confirm METRO-ISS-0006: The log shows the base scenario was explicitly written to the named table. For the high scenario, it only says it was written, with no target table. The destination of the high scenario is not confirmed by this log.
    - **Answer** (@itl609 (PR #3)): The high scenario is written to the same table as the base scenario and is told apart by _run_id = 413. (sample)
- **Q-METRO-0008**: Is graph_ids always a single value per vertex, or can an exchange be dual-homed to two PoPs in other versions of this table?
    - **Answer** (@itl609 (PR #3)): graph_ids is always one PoP per vertex. Dual-homing happens inside that PoP: each MA (e.g. ma2.clber) connects to both ta0 and ta1 at its parent PoP, never to two different PoPs. → [[METRO#^METRO-FACT-0015|METRO-FACT-0015]]
- **Q-METRO-0009**: What criteria define hot, cold and greylisted, and what planning actions does each class trigger (for example, whether blacklisted exchanges are excluded from upgrades)?
    - **Answer** (@itl609 (PR #3)): The class column in group_sem_exch_classification sets it. hot = high-growth exchange, planned first. cold = low growth, normal planning. greylisted = under watch; upgrades are still proposed but must be reviewed at the Planning Forum before ordering. (sample) blacklisted = no new equipment because of a space or power constraint (blacklist_reason); these exchanges are excluded from automatic upgrades and need a site solution first. → [[METRO#^METRO-DEF-0013|METRO-DEF-0013]]
- **Q-METRO-0010**: Is contribution_to_util a fraction of cablelink capacity (0.0005 = 0.05%), and does the forecast model already include completed migrations, or should they be added to it?
    - **Answer** (@itl609 (PR #3)): Yes, contribution_to_util is a fraction of the target cablelink capacity (0.0005 = 0.05%). Completed migrations are already in the actuals and forecast. Pending migrations (status not completed) are added to the target cablelink before the 80% rule is evaluated. → [[METRO#^METRO-RULE-0007|METRO-RULE-0007]]
- **Q-METRO-0011**: Is run 412 the currently approved run for Metro planning, and what is its status in group_run_id_mapping?
    - **Answer** (@itl609 (PR #3)): Yes. Run 412 (BP27_BASE_v3, created 2026-11-30) is the approved base run in group_run_id_mapping. Runs 401, 409 and 410 are superseded. → [[METRO#^METRO-FACT-0016|METRO-FACT-0016]]
- **Q-METRO-0012**: Which criterion chooses ADD_GEA_CABLELINK over UPGRADE_10G_TO_20G (for example, whether 20G is already in place)?
    - **Answer** (@itl609 (PR #3)): Current capacity decides it. A 10G cablelink gets UPGRADE_10G_TO_20G. A cablelink already at 20G or more gets ADD_GEA_CABLELINK. → [[METRO#^METRO-RULE-0008|METRO-RULE-0008]]
- **Q-METRO-0013**: Is the 80% threshold the Metro cablelink upgrade trigger, and are the 41 links forecast above 100% already covered by planned upgrades in the upgrade table?
    - **Answer** (@itl609 (PR #3)): Yes, 80% is the Metro GEA trigger (MET-GEA-UTIL-80). Every cablelink that crosses 80% has a row in uk_metro_forecast_gea_cablelink_upgrade at its first breach week, so the 41 links above 100% are all covered by proposed upgrades. → [[METRO#^METRO-FACT-0017|METRO-FACT-0017]]
- **Q-METRO-0014**: Are the four duplicated btswitch_code rows genuine duplicates to be removed, or distinct physical switches with a reused code?
    - **Answer** (@itl609 (PR #3)): Genuine, not duplicates. BTSWCLB82, BTSWWDW69, BTSWFIF32 and BTSWLHH51 each feed two parallel GEA cablelinks, so the switch code appears twice. (sample) → [[METRO#^METRO-FACT-0018|METRO-FACT-0018]]
- **Q-METRO-0015**: What are the unit (Mbps?) and the weekly aggregation (peak, mean or 95th percentile) of the traffic column in uk_metro_snmp_fibre_traffic_weekly_actuals?
    - **Answer** (@itl609 (PR #3)): Mbps, weekly busy-hour peak: the highest hourly average in the week. (sample) → [[METRO#^METRO-DEF-0014|METRO-DEF-0014]]

## Rejected by reviewers

Kept so the agents do not propose them again.

- ~~METRO-DEF-0010 · Definition of the cablelink utilisation weekly view~~ (rejected by @itl609 (PR #3))
- ~~METRO-DEF-0011 · BT switch to exchange to ma2 switch mapping~~ (rejected by @itl609 (PR #3))

## Change log

- `run-20261218-1610`: added 8, updated 3
- `run-20261218-1236`: added 51
