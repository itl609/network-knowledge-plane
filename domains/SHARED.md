---
type: domain
title: Shared (applies to all domains)
description: 'Reviewed knowledge for the SHARED domain: facts, rules, practices, decisions, issues.'
domain: SHARED
tags:
- domain/SHARED
status: draft
entry_count: 76
open_questions: 80
generated:
  by: nkp/0.1
  at: '2026-12-18T12:10:58Z'
sources:
- resource: kb/SHARED.jsonl
  title: Machine-readable entries
---

# SHARED · Shared (applies to all domains)

> [!summary]
> The SHARED domain holds planning rules and definitions that apply across Metro, POP, SuperCore, CDN and P&T. Planning uses a 36-month horizon, and forecasts should be based on run 412 (BP27_BASE_v3), with run 413 (high) used only as a sensitivity case and runs 401, 409 and 410 superseded; Finance subscriber forecast FIN_SUBS_BP27_v3 supersedes v2. Utilisation thresholds that trigger planning action are 80% Metro GEA cablelink, 75% POP link, 85% BNG session, 70% SuperCore, 75% CDN aggregation and 70% PNT peer port, with upgrade lead times from 8 to 26 weeks by domain, N-1 resilience rules for POP and SuperCore, and Head of NDSS approval needed for capex above £250k. The weekly usdp_uk_weekly DAG runs Mondays at 02:00 UTC without catchup, so missed weeks are not backfilled, and a stale PlanNet extract or failed forecast affects every domain. Current risks include plans built on run 409 overstating 2028 demand by about 2%, thresholds.yaml drifting from planning_policy_2026.json, and the high scenario's run_id 413 not matching run 412 outputs. Several datasets (alerts, incidents, QoE, the dashboard and the Finance and USDP files) are synthetic or unreliable, with future-dated and duplicate records, and the dashboard's 70%/85% colour levels differ from the 80% Metro breach level, so they should not be treated as production evidence.

## Key facts and relationships

### SHARED-FACT-0001 · x

x ^SHARED-FACT-0001

- **Status:** proposed · **Confidence:** 0.00 · explicit
- **Sources:**
    - PlanNet: dcim_interfaces.json (`sample_pack/01_plannet/dcim_interfaces.json`) — “x”

### SHARED-FACT-0002 · 

 ^SHARED-FACT-0002

- **Status:** proposed · **Confidence:** 0.00 · explicit
- **Sources:**
    - PlanNet: dcim_nes.json (`sample_pack/01_plannet/dcim_nes.json`)

### SHARED-FACT-0003 · Approved BP27 runs are 412 (base) and 413 (high)

group_run_id_mapping maps run ids to BP27 forecast runs. Run 412 (BP27_BASE_v3, base) and run 413 (BP27_HIGH_v3, high) were both created 2026-11-30 and are the only approved runs. Runs 401, 409 and 410 are superseded. ^SHARED-FACT-0003

- **Status:** proposed · **Confidence:** 0.93 · explicit
- **Keys:** `run412`, `run413`, `BP27_BASE_v3`, `BP27_HIGH_v3`, `412`, `413`, `401`, `409`, `410`
- **Tags:** #run-id #forecast #BP27 #team:FCST
- **Sources:**
    - Sauron: group_run_id_mapping.csv (`sample_pack/02_sauron/group_run_id_mapping.csv`) — “412,BP27_BASE_v3,base,2026-11-30,approved,ndss-forecast; 413,BP27_HIGH_v3,high,2026-11-30,approved,ndss-forecast”
    - Sauron: uk_metro_forecast_gea_cablelink_subscriber_weekly.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_subscriber_weekly.csv`) — “group_run_id_mapping: 412 | BP27_BASE_v3 | base | 2026-11-30 | approved; 413 BP27_HIGH_v3 high approved; 401/409/410 superseded”

### SHARED-FACT-0004 · QoE baselines uniform across regions, bounded noise

Baseline QoE is flat across regions, with mean rebuffer about 0.28-0.29% and start failures about 0.45%. Values are tightly bounded, which suggests random generation within fixed ranges. The table should therefore be used for incident correlation demos rather than for calibrating QoE thresholds. ^SHARED-FACT-0004

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Tags:** #team:NPA #baseline
- **Sources:**
    - Metrics (BigQuery): uk_npa_kamara_video_qoe_daily.csv (`sample_pack/03_metrics/npa/uk_npa_kamara_video_qoe_daily.csv`) — “Per-region mean rebuffer 0.282-0.294%, mean start failures 0.448-0.462%; ranges bounded 0.22-0.35 and 0.30-0.60”

### SHARED-FACT-0005 · Dorset wrapper templates.json v5 covers four platform types

The Dorset port allocation wrapper uses a templates.json file (v5 in this run). It covers four device types: 8201-32FH, NCS-5508, 8812 and 8818. Allocation is limited to these platforms. ^SHARED-FACT-0005

- **Status:** proposed · **Confidence:** 0.50 · explicit
- **Keys:** `templates.json`, `8201-32FH`, `NCS-5508`, `8812`, `8818`
- **Tags:** #usdp #templates
- **Sources:**
    - Logs: usdp_uk_weekly__dorset_port_allocation__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__dorset_port_allocation__2026-11-30.log`) — “templates.json v5 loaded (devices: 8201-32FH, NCS-5508, 8812, 8818)”
    - [Confluence: BB-DOC-SC How-to Dorset Virtual Stock for Migrations](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163110866/BB-DOC-SC+How-to+Dorset+Virtual+Stock+for+Migrations) — “A new device type (e.g. 8818) needs an entry in templates.json.”
    - GitHub (company repos): templates.json (`sample_pack/07_repos/dorset/templates.json`) — “"8201-32FH": ... "breakout": ["4x100G"] ... "NCS-5508": ... "line_card": "NC55-36X100G", "default_optic": "QSFP28-100G-LR4"”

### SHARED-FACT-0006 · Incidents are dominated by templated device alarms; Metro and Pop have most

Most incidents are templated alarms of six types: High CPU, CRC errors on member link, BGP session reset, Interface flap, Fan tray alarm and Optic Rx power low. Each is raised against a single device in cmdb_ci. Metro Operations holds the most (59), then Pop Operations (49). The templated rows look synthetic or auto-generated, so the real incident knowledge is in the few narrative incidents. ^SHARED-FACT-0006

- **Status:** proposed · **Confidence:** 0.55 · implicit
- **Tags:** #incident-patterns #alarm-types
- **Sources:**
    - ITSM (Spark): spark_incidents_export.csv (`sample_pack/04_logs/itsm/spark_incidents_export.csv`) — “short_description patterns: 'High CPU on X', 'CRC errors on member link on X', 'BGP session reset on X', 'Interface flap on X', 'Fan tray alarm on X', 'Optic Rx power low on X'”

### SHARED-FACT-0007 · UK peak traffic roughly doubles over 2027-2029 in forecast

Base-case UK peak traffic grows from 18.32 Tbps (Jan 2027) to 34.595 Tbps (Dec 2029), about 1.9x. The high case reaches 37.016 Tbps and the low case 32.519 Tbps by Dec 2029. Start values are 19.602 (high) and 17.22 (low). ^SHARED-FACT-0007

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Tags:** #team:FCST #growth
- **Sources:**
    - Planning models: uchronia_territory_forecast_monthly.csv (`sample_pack/05_models/uchronia/uchronia_territory_forecast_monthly.csv`) — “base 2027-01 peak_traffic_tbps 18.32; 2029-12 34.595; high 2029-12 37.016; low 2029-12 32.519”

### SHARED-FACT-0008 · Satellite-to-IP uplift ramps linearly then caps at 3.5%

The satellite-to-IP uplift rises linearly by 0.12 percentage points per month from 0 in Jan 2027. It is capped at 3.5% from Jul 2029. It is identical across scenarios. It appears to be a ramp assumption for satellite TV migrating to IP delivery that is folded into traffic. ^SHARED-FACT-0008

- **Status:** proposed · **Confidence:** 0.75 · implicit
- **Tags:** #team:FCST #satellite
- **Sources:**
    - Planning models: uchronia_territory_forecast_monthly.csv (`sample_pack/05_models/uchronia/uchronia_territory_forecast_monthly.csv`) — “satellite_to_ip_uplift_pct: 0.0 in 2027-01, +0.12 per month, 3.5 from 2029-07 onward”

### SHARED-FACT-0009 · Most NDSS Jira rows are generic filler

Only NDSS-301 to NDSS-306 carry real descriptions and the kp-storyline label. The other ~118 issues have templated summaries such as 'Validate ETL job (pnt)' and look like filler. They should not be treated as domain knowledge. ^SHARED-FACT-0009

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `NDSS-301`, `NDSS-306`
- **Tags:** #jira #data-quality
- **Sources:**
    - Jira: jira_ndss_issues_export.csv (`sample_pack/09_work_tracking/jira_ndss_issues_export.csv`) — “6 rows labelled kp-storyline: NDSS-301..306; the other 118 rows are generic.”

### SHARED-FACT-0010 · Capacity overview dashboard is a synthetic cross-domain view

The dashboard is labelled SYNTHETIC. It reads from a PostgreSQL datasource with uid sauron-synthetic. It covers POP, PNT, CDN and Metro panels, so it is a sample cross-domain view and not production evidence. ^SHARED-FACT-0010

- **Status:** proposed · **Confidence:** 0.60 · explicit
- **Keys:** `ndss-kp-synthetic`, `sauron-synthetic`
- **Tags:** #grafana
- **Sources:**
    - Grafana: ndss_capacity_overview_dashboard.json (`sample_pack/03_metrics/grafana/ndss_capacity_overview_dashboard.json`) — “"title": "NDSS Capacity Overview (SYNTHETIC)" ... "uid": "sauron-synthetic"”

### SHARED-FACT-0011 · Weekly PlanNet snapshot pulled from DCIM interface-links

The usdp_uk_weekly DAG runs on Mondays at 02:00 UTC. It pulls /dcim/interface-links/ (14 pages) and writes a dated parquet snapshot. The 2026-11-30 snapshot held 262 links. ^SHARED-FACT-0011

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `plannet_snapshot_20261130.parquet`, `usdp_uk_weekly`
- **Tags:** #plannet #snapshot #schedule
- **Sources:**
    - Logs: usdp_uk_weekly__extract_plannet__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__extract_plannet__2026-11-30.log`) — “Snapshot written: plannet_snapshot_20261130.parquet (262 links)”

### SHARED-FACT-0012 · Domain assignment follows link classification, not device prefix

The domain label depends on how the link is classified, not on the device prefix. PR-to-SC LAGs are labelled SUPERCORE, not POP. The pt-to-sc LAG is labelled PNT, and CDN LAGs to sc devices are labelled CDN. The domain split therefore follows link ownership and cannot be derived from the endpoints alone. ^SHARED-FACT-0012

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `UPG-SUP-0032`, `UPG-PNT-0051`, `pr0.eqmnc`, `sc0.eqmnc`, `pt1.eqmnc`, `sc1.eqmnc`
- **Tags:** #classification
- **Sources:**
    - Planning models: usdp_upgrade_plan_run412.csv (`sample_pack/05_models/usdp/usdp_upgrade_plan_run412.csv`) — “UPG-SUP-0032,LAG~pr0.eqmnc:Bundle-Ether94~sc0.eqmnc:Bundle-Ether194,412,SUPERCORE ; UPG-PNT-0051,LAG~pt1.eqmnc...~sc1.eqmnc,412,PNT”

### SHARED-FACT-0013 · v3 applies business assumptions register rev 14

The v3 runs apply business assumptions register rev 14. BA-001 covers satellite-to-IP migration. BA-007 covers Gigafast+ from 2027-03. BA-011 is only proposed, so it is not applied. ^SHARED-FACT-0013

- **Status:** proposed · **Confidence:** 0.85 · explicit · **Since:** 2027-03-01
- **Keys:** `BA-001`, `BA-007`, `BA-011`
- **Tags:** #team:FCST #business-assumptions
- **Sources:**
    - [Confluence: BB-DOC-FC uChronia Demand Forecast Methodology](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163095028/BB-DOC-FC+uChronia+Demand+Forecast+Methodology) — “v3 applies business assumptions register rev 14 (BA-001 satellite-to-IP, BA-007 Gigafast+ from 2027-03, BA-011 proposed only).”

### SHARED-FACT-0014 · usdp_uk_weekly runs Mondays 02:00 UTC on Cloud Composer 2

The uSDP weekly run is the Airflow DAG usdp_uk_weekly. It runs on Mondays at 02:00 UTC on Cloud Composer 2. It was migrated from Composer 1 before the 2026-09-15 end of life. ^SHARED-FACT-0014

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `usdp_uk_weekly`, `usdp-ci`
- **Tags:** #usdp #composer #airflow
- **Sources:**
    - [Confluence: BB-DOC-OPS uSDP Weekly Run Runbook](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163102947/BB-DOC-OPS+uSDP+Weekly+Run+Runbook) — “DAG usdp_uk_weekly runs Mondays 02:00 UTC on Cloud Composer 2 (migrated from Composer 1 before 2026-09-15 EOL).”

### SHARED-FACT-0015 · Domain rule IDs and the modules that hold them

Each domain's rules live in a code module. Metro: MET-GEA-UTIL-80 and MET-MA-UPLINK-75. PoP: POP-LINK-75, POP-BNG-85 and POP-N1. SuperCore: SC-LINK-70 and SC-SRLG-N1. CDN: CDN-OFFLOAD-088 and CDN-AGG-75. P&T: PNT-PORT-70 and PNT-SPILL-90. The numeric suffixes appear to be utilisation percentages. ^SHARED-FACT-0015

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `MET-GEA-UTIL-80`, `MET-MA-UPLINK-75`, `POP-LINK-75`, `POP-BNG-85`, `POP-N1`, `SC-LINK-70`, `SC-SRLG-N1`, `CDN-OFFLOAD-088`, `CDN-AGG-75`, `PNT-PORT-70`, `PNT-SPILL-90`
- **Tags:** #rules #thresholds
- **Sources:**
    - GitHub (company repos): README.md (`sample_pack/07_repos/usdp/README.md`) — “| Metro | `usdp/domains/metro/upgrade_rules.py` | MET-GEA-UTIL-80, MET-MA-UPLINK-75 | ... | P&T | `usdp/domains/pnt/failover_matrix.py` | PNT-PORT-70, PNT-SPILL-90 |”

### SHARED-FACT-0016 · usdp_uk_weekly runs Mondays 02:00 UTC without catchup

The USDP UK weekly planning pipeline is an Airflow DAG named usdp_uk_weekly. It runs at 02:00 UTC every Monday, with a start date of 2026-01-05 and catchup disabled. Missed weeks are therefore not backfilled. ^SHARED-FACT-0016

- **Status:** proposed · **Confidence:** 0.85 · explicit · **Since:** 2026-01-05
- **Keys:** `usdp_uk_weekly`
- **Tags:** #airflow #schedule
- **Sources:**
    - GitHub (company repos): usdp_uk_weekly.py (`sample_pack/07_repos/usdp/dags/usdp_uk_weekly.py`) — “DAG("usdp_uk_weekly", schedule="0 2 * * MON", start_date=pendulum.datetime(2026, 1, 5, tz="UTC"), catchup=False, tags=["ndss", "usdp"])”

### SHARED-FACT-0017 · FIN_SUBS_BP27_v3 supersedes v2 as the subscriber forecast

FIN_SUBS_BP27_v3, the Finance Planning broadband subscriber forecast, is dated 2026-11-27. It supersedes v2 (2026-10-16). Planners should use v3 for subscriber-driven demand. Any forecast built on v2 may be stale. ^SHARED-FACT-0017

- **Status:** proposed · **Confidence:** 0.85 · explicit · **Since:** 2026-11-27
- **Keys:** `FIN_SUBS_BP27_v3`, `FIN_SUBS_BP27_v2`
- **Tags:** #team:FCST #finance #subscriber-forecast #version
- **Sources:**
    - Business files: FIN_SUBS_BP27_v3.xlsx / README (`sample_pack/08_business_logic/finance/FIN_SUBS_BP27_v3.xlsx`) — “Version: v3 (2026-11-27) supersedes v2 (2026-10-16)”

### SHARED-REL-0001 · dcim_sites: 10 PoPs and 60 exchanges linked via related_site

dcim_sites holds 70 sites: 10 PoPs (ids 101-110, types contain 1, with OP codes for 8 of them) and 60 BT exchanges (type [2]) that host Metro MA. Every exchange carries a code_1141 and a related_site pointing to one of 8 PoP site ids (101-108), so the exchange to parent PoP mapping lives in this table. ^SHARED-REL-0001

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Also relevant to:** [[METRO]], [[POP]]
- **Tags:** #dcim #site-hierarchy
- **Sources:**
    - PlanNet: dcim_sites.json (`sample_pack/01_plannet/dcim_sites.json`) — “SQL grouping dcim_sites by description: 'BT exchange (Metro MA host)' 60 rows, types [2], related_site 101..108 on all 60; 10 PoP rows types [1,...], related_site null”

### SHARED-REL-0002 · Run 412 demand uplift for mobile+wholesale from BA-011

Scenario SC-412-03 applies a demand uplift for mobile and wholesale traffic, referencing business assumption BA-011, effective 2027-01-01. It has no TG reference. ^SHARED-REL-0002

- **Status:** proposed · **Confidence:** 0.50 · explicit
- **Keys:** `run412`, `SC-412-03`, `BA-011`
- **Tags:** #fluent #demand #team:FCST
- **Sources:**
    - Planning models: fluent_scenario_table_run412.csv (`sample_pack/05_models/fluent/fluent_scenario_table_run412.csv`) — “SC-412-03,412,demand_uplift,mobile+wholesale (BA-011),2027-01-01,”

### SHARED-REL-0003 · Scenario spread comes from per-subscriber busy-hour rate, not subscribers

Subscribers grow about 0.18% per month, from 6.21M to 6.61M, and are the same in all scenarios. Scenario spread comes from per-subscriber peak Mbps: high is about +7% and low about -6% against base from the first month. Base Mbps grows from 2.95 to 5.23. ^SHARED-REL-0003

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Tags:** #team:FCST #subscribers
- **Sources:**
    - Planning models: uchronia_territory_forecast_monthly.csv (`sample_pack/05_models/uchronia/uchronia_territory_forecast_monthly.csv`) — “base subscribers 6210000 (2027-01) to 6613442 (2029-12); high 3.1565 vs base 2.95 vs low 2.773 Mbps in 2027-01”

### SHARED-REL-0004 · Domain wiki pages map to owning teams

The NDSS wiki assigns owning teams by domain page. Metro (access GEA, backhaul, MA) belongs to team Metro. PoP (TA, BNG, PR, AR-WS) and SuperCore (backbone, MAP-T, refresh) belong to team Core. CDN (SkyCDN caches, CDN agg) and P&T (PNI, IXP, transit) belong to team CDS. ^SHARED-REL-0004

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Tags:** #ownership #wiki-structure
- **Sources:**
    - [Confluence: BB-DOC NDSS Domains and Wiki Structure](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163158380/BB-DOC+NDSS+Domains+and+Wiki+Structure) — “Wiki page Covers Team: Metro Access (GEA), backhaul, MA Metro; PoP TA, BNG, PR, AR-WS Core; SuperCore Backbone, MAP-T, refresh Core; CDN SkyCDN caches, CDN agg CDS; P&T PNI, IXP, transit CDS”

### SHARED-REL-0005 · USDP domain code ownership by modelling team

In the usdp repo, CODEOWNERS assigns domain code to three modelling teams. @metro-modelling owns Metro. @core-modelling owns POP and SuperCore. @cds-modelling owns CDN and PNT. Mobile has no entry. ^SHARED-REL-0005

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `usdp`, `@metro-modelling`, `@core-modelling`, `@cds-modelling`
- **Tags:** #ownership #codeowners
- **Sources:**
    - GitHub (company repos): CODEOWNERS (`sample_pack/07_repos/usdp/CODEOWNERS`) — “usdp/domains/metro/ @metro-modelling usdp/domains/pop/ @core-modelling usdp/domains/supercore/ @core-modelling usdp/domains/cdn/ @cds-modelling usdp/domains/pnt/ @cds-modelling”

### SHARED-REL-0006 · dorset learns rules from PlanNet; device rules in templates.json

The dorset wrapper learns planning rules from PlanNet. Device-level rules are held in templates.json rather than in code. ^SHARED-REL-0006

- **Status:** proposed · **Confidence:** 0.50 · explicit
- **Keys:** `dorset`, `PlanNet`, `templates.json`
- **Tags:** #dorset #planning-rules
- **Sources:**
    - GitHub (company repos): README.md (`sample_pack/07_repos/dorset/README.md`) — “Learns planning rules from PlanNet; device rules live in templates.json.”

### SHARED-REL-0007 · USDP stage order and dependencies

USDP runs these stages in order: PlanNet extract, uChronia forecast, Metro GEA planning, PoP planning, SuperCore planning via Fluent, CDN planning, P&T planning, Dorset port allocation, then publish to Sauron and a PlanNet wrapper. The diagram layout makes the exact dependencies ambiguous. Each domain stage depends on the forecast, and publishing depends on all of them. ^SHARED-REL-0007

- **Status:** proposed · **Confidence:** 0.75 · implicit
- **Keys:** `extract_plannet`, `uchronia_forecast`, `metro_gea_planning`, `pop_planning`, `supercore_planning`, `cdn_planning`, `pnt_planning`, `dorset_port_allocation`, `publish`
- **Tags:** #pipeline #dependency
- **Sources:**
    - GitHub (company repos): README.md (`sample_pack/07_repos/usdp/README.md`) — “extract_plannet -> uchronia_forecast -> metro_gea_planning -> pop_planning -> supercore_planning (Fluent) -> cdn_planning -> pnt_planning -> dorset_port_allocation -> publish (Sauron + PlanNet wrapper)”

### SHARED-REL-0008 · PlanNet extract feeds Uchronia forecast, which gates all domain planning

The pipeline starts by extracting PlanNet data (extract_plannet). The Uchronia forecast (uchronia_forecast) then runs on that extract. Every domain planning task depends on the forecast, so a stale extract or a failed forecast affects all domains. ^SHARED-REL-0008

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `extract_plannet`, `uchronia_forecast`, `usdp_uk_weekly`
- **Tags:** #team:FCST #dependency
- **Sources:**
    - GitHub (company repos): usdp_uk_weekly.py (`sample_pack/07_repos/usdp/dags/usdp_uk_weekly.py`) — “tasks["extract_plannet"] >> tasks["uchronia_forecast"] >> tasks["metro_gea_planning"] >> tasks["pop_planning"]”

### SHARED-REL-0009 · Dorset port allocation is the join step before publish

dorset_port_allocation waits for PoP, SuperCore, CDN and PNT planning to finish. Only then does publish run. Port allocation is therefore a cross-domain step that uses the combined planning outputs. Metro reaches it only through PoP. ^SHARED-REL-0009

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `dorset_port_allocation`, `publish`
- **Tags:** #dependency #port-allocation
- **Sources:**
    - GitHub (company repos): usdp_uk_weekly.py (`sample_pack/07_repos/usdp/dags/usdp_uk_weekly.py`) — “[tasks["pop_planning"], tasks["supercore_planning"], tasks["cdn_planning"], tasks["pnt_planning"]] >> tasks["dorset_port_allocation"] >> tasks["publish"]”

## Rules, thresholds and policies

### SHARED-RULE-0001 · LAG capacity equals members times member rate

For every link, capacity (in Mbps) equals member_count multiplied by the member rate (100G=100000, 400G=400000). Capacity can be recomputed from member count. A LAG upgrade means adding members, and the capacity then follows. ^SHARED-RULE-0001

- **Status:** proposed · **Confidence:** 0.85 · implicit
- **Keys:** `capacity`, `member_count`, `rate`, `ma2.clber`
- **Tags:** #capacity #lag
- **Sources:**
    - PlanNet: dcim_interface_links.json (`sample_pack/01_plannet/dcim_interface_links.json`) — “SQL: mismatch count of capacity vs member_count*rate = 0 for all classes; e.g. ma2.clber 100G x3 = 300000”

### SHARED-RULE-0002 · Required in-service date is breach month minus three months

For the sampled rows, required_in_service is three months before the breach month_start. The apparent lead time is three months and applies to all domains. A planner should treat it as the latest in-service date for the augment. ^SHARED-RULE-0002

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `required_in_service`, `month_start`, `UPG-POP-0001`, `UPG-CDN-0016`
- **Tags:** #lead-time
- **Sources:**
    - Planning models: usdp_upgrade_plan_run412.csv (`sample_pack/05_models/usdp/usdp_upgrade_plan_run412.csv`) — “UPG-POP-0001 ... forecast 2028-01-01 ... required_in_service 2027-10-01; UPG-CDN-0016 2027-11-01 -> 2027-08-01”

### SHARED-RULE-0003 · thresholds.yaml must match planning policy JSON

USDP thresholds come from config/thresholds.yaml. That file must stay consistent with planning_policy_2026.json, which is the policy source. The two files can drift apart, so they need a manual or automated check. ^SHARED-RULE-0003

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `config/thresholds.yaml`, `planning_policy_2026.json`
- **Tags:** #config #drift-risk
- **Sources:**
    - GitHub (company repos): README.md (`sample_pack/07_repos/usdp/README.md`) — “Thresholds are loaded from `config/thresholds.yaml`, which must match `planning_policy_2026.json`.”

### SHARED-RULE-0004 · 2026 planning horizon is 36 months

The 2026 planning policy (NDSS-PLAN-POLICY-2026) sets a 36-month planning horizon for capacity planning across domains. ^SHARED-RULE-0004

- **Status:** proposed · **Confidence:** 0.95 · explicit
- **Keys:** `NDSS-PLAN-POLICY-2026`
- **Tags:** #policy #horizon
- **Sources:**
    - Business files: planning_policy_2026.json (`sample_pack/08_business_logic/strategy/planning_policy_2026.json`) — “"planning_horizon_months": 36”

### SHARED-RULE-0005 · Per-domain utilisation thresholds in 2026 policy

Utilisation thresholds that trigger planning action: Metro GEA cablelink 80%, POP link 75%, POP BNG session 85%, SuperCore link 70%, CDN aggregation 75%, PNT peer port 70%. ^SHARED-RULE-0005

- **Status:** proposed · **Confidence:** 0.93 · explicit · **Since:** 2026-01-01
- **Also relevant to:** [[CDN]], [[METRO]], [[PNT]], [[POP]], [[SC]]
- **Keys:** `NDSS-PLAN-POLICY-2026`, `METRO_GEA_cablelink_util`, `POP_link_util`, `POP_bng_session_util`, `SUPERCORE_link_util`, `CDN_agg_util`, `PNT_peer_port_util`
- **Tags:** #thresholds #utilisation
- **Sources:**
    - Business files: planning_policy_2026.json (`sample_pack/08_business_logic/strategy/planning_policy_2026.json`) — “"METRO_GEA_cablelink_util": 0.8, "POP_link_util": 0.75, "POP_bng_session_util": 0.85, "SUPERCORE_link_util": 0.7, "CDN_agg_util": 0.75, "PNT_peer_port_util": 0.7”

### SHARED-RULE-0006 · Capex over £250k needs Head of NDSS approval

Capex above GBP 250,000 requires approval by the Head of NDSS. ^SHARED-RULE-0006

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `NDSS-PLAN-POLICY-2026`
- **Tags:** #approval #capex
- **Sources:**
    - Business files: planning_policy_2026.json (`sample_pack/08_business_logic/strategy/planning_policy_2026.json`) — “"approval": {"capex_over_gbp": 250000, "approver": "Head of NDSS (fictional)"}”

### SHARED-RULE-0007 · Night's Watch alert thresholds: 85% default util, per-metric overrides

Most util_pct alerts use an 85% threshold. The Telia peer port uses 90%, BNG session utilisation uses 95%, CDN cache hit ratio uses 0.8, and rebuffer ratio uses 0.5%. Thresholds appear to be set per metric and object type. ^SHARED-RULE-0007

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `bng1.thlon`
- **Tags:** #thresholds #team:NPA
- **Sources:**
    - Night's Watch alerts: nights_watch_kamara_alerts.jsonl (`sample_pack/04_logs/alerts/nights_watch_kamara_alerts.jsonl`) — “threshold 85.0 on 59 of 62 util_pct alerts; PNT peer port alert threshold 90.0; bng1.thlon session_util_pct threshold 95.0”

### SHARED-RULE-0008 · USDP run412 upgrade plan: per-domain breach thresholds

In run 412 the upgrade plan has 102 rows, and every row is a threshold breach. The thresholds are 70% for PNT and SuperCore, 75% for POP links and CDN links, and 85% for BNG sessions. Rows are ordered by object name, not by urgency. ^SHARED-RULE-0008

- **Status:** proposed · **Confidence:** 0.85 · implicit
- **Keys:** `run412`
- **Tags:** #thresholds #usdp
- **Sources:**
    - Planning models: usdp_upgrade_plan_run412.csv (`sample_pack/05_models/usdp/usdp_upgrade_plan_run412.csv`) — “threshold_pct: 3 distinct; range 70 .. 85; domain values PNT (42), POP (22), SUPERCORE (19), CDN (19); breach: all true”

### SHARED-RULE-0009 · Use run 412 BP27_BASE_v3 as the approved base forecast

Run 412 BP27_BASE_v3 is the approved base forecast and should be used for planning. Run 413 BP27_HIGH_v3 is approved only as a sensitivity case. Runs 401 (v1) and 409 (v2) are superseded. ^SHARED-RULE-0009

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `401`, `409`, `412`, `413`, `BP27_BASE_v3`, `BP27_HIGH_v3`
- **Tags:** #team:FCST #forecast-run
- **Sources:**
    - [Confluence: BB-DOC-FC uChronia Demand Forecast Methodology](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163095028/BB-DOC-FC+uChronia+Demand+Forecast+Methodology) — “412 BP27_BASE_v3 approved (use this) | 413 BP27_HIGH_v3 approved (sensitivity) | 401 BP27_BASE_v1 superseded | 409 BP27_BASE_v2 superseded”

### SHARED-RULE-0010 · BA-001 satellite-to-IP migration adds capped peak uplift

Approved assumption BA-001 (owner Strategy, effective 2027-01) says linear TV viewers move from satellite to IP. It adds a peak uplift of +0.12pp per month, capped at 3.5%. It affects Metro, POP, CDN and SuperCore. ^SHARED-RULE-0010

- **Status:** proposed · **Confidence:** 0.80 · explicit · **Since:** 2027-01
- **Also relevant to:** [[CDN]], [[METRO]], [[POP]], [[SC]]
- **Keys:** `BA-001`
- **Tags:** #forecast-assumption #team:FCST
- **Sources:**
    - Business files: business_assumptions_register_rev14.xlsx / Assumptions (`sample_pack/08_business_logic/strategy/business_assumptions_register_rev14.xlsx`) — “BA-001,Satellite-to-IP migration,Strategy,METRO;POP;CDN;SUPERCORE,...,2027-01,"+0.12pp/month peak uplift, capped 3.5%",approved,14”

### SHARED-RULE-0011 · Resilience design rules by domain

Resilience rules: POP requires N-1 at TA and PR; SuperCore requires N-1 per SRLG; PNT requires that loss of a PNI spills to transit without exceeding 90% utilisation. Metro and CDN have no resilience rule stated. ^SHARED-RULE-0011

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Also relevant to:** [[PNT]], [[POP]], [[SC]]
- **Keys:** `NDSS-PLAN-POLICY-2026`
- **Tags:** #resilience #N-1
- **Sources:**
    - Business files: planning_policy_2026.json (`sample_pack/08_business_logic/strategy/planning_policy_2026.json`) — “"resilience": {"POP": "N-1 at TA and PR", "SUPERCORE": "N-1 per SRLG", "PNT": "PNI loss must spill to transit without exceeding 90%"}”

### SHARED-RULE-0012 · Upgrade lead times by domain

Upgrade lead times in weeks: Metro 12, POP 16, SuperCore 26, CDN 14, PNT 8. Breach dates should be compared against these to set the order-by date. ^SHARED-RULE-0012

- **Status:** proposed · **Confidence:** 0.92 · explicit
- **Also relevant to:** [[CDN]], [[METRO]], [[PNT]], [[POP]], [[SC]]
- **Keys:** `NDSS-PLAN-POLICY-2026`
- **Tags:** #lead-time
- **Sources:**
    - Business files: planning_policy_2026.json (`sample_pack/08_business_logic/strategy/planning_policy_2026.json`) — “"lead_times_weeks": {"METRO": 12, "POP": 16, "SUPERCORE": 26, "CDN": 14, "PNT": 8}”

## Work practices and procedures

### SHARED-PRAC-0001 · Dashboard uses 70% warn / 85% critical thresholds

Every panel on the NDSS Capacity Overview dashboard uses the same absolute colour thresholds: green below 70, orange from 70, red from 85. This implies a dashboard-level convention of 70% as the warning level and 85% as the critical level. It differs from the 80% breach level used in Metro forecasting. ^SHARED-PRAC-0001

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `ndss-kp-synthetic`
- **Tags:** #thresholds #grafana
- **Sources:**
    - Grafana: ndss_capacity_overview_dashboard.json (`sample_pack/03_metrics/grafana/ndss_capacity_overview_dashboard.json`) — “"steps": [{"color": "green", "value": null}, {"color": "orange", "value": 70}, {"color": "red", "value": 85}]”

### SHARED-PRAC-0002 · usdp-ci runs a cross-domain test suite and fails the build on any failure

The usdp-ci pipeline runs one pytest suite covering the metro, pop, supercore, pnt, cdn and common (Sauron client) domains. A single failing test fails the whole build, so a POP resilience failure marks the build failed even though 57 of 58 tests pass. ^SHARED-PRAC-0002

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `usdp-ci`, `scripts/ci/test.sh`
- **Tags:** #ci #testing
- **Sources:**
    - Logs: concourse_usdp-ci_build_1873.log (`sample_pack/04_logs/ci/concourse_usdp-ci_build_1873.log`) — “tests/pop/test_resilience.py .....F ... 1 failed, 57 passed in 41.2s ... failed”

### SHARED-PRAC-0003 · Routine automated commits and logins dominate syslog volume

Four message templates each have about 1,030 occurrences: BGP neighbor Up, config commits by service account 'svc_dne', HundredGigE line-protocol Up, and SSH logins by 'netops_ro'. Their near-identical counts suggest synthetic or automated, periodic activity. Automated config commits by svc_dne and read-only polling by netops_ro are routine and should be filtered out when looking for human changes. ^SHARED-PRAC-0003

- **Status:** proposed · **Confidence:** 0.55 · implicit
- **Keys:** `svc_dne`, `netops_ro`
- **Tags:** #syslog #automation #svc_dne #team:NPA
- **Sources:**
    - Logs: network_syslog_20261120_20261124.log (`sample_pack/04_logs/syslog/network_syslog_20261120_20261124.log`) — “1030 %MGBL-CONFIG-#-DB_COMMIT : Configuration committed by user 'svc_dne'”

### SHARED-PRAC-0004 · Dorset virtual stock practice for migrations

Dorset virtual stock tracks optics and line cards freed by decommissions so that later adds can reuse them. Enable it when a plan has both a decommission and a commission. The output records this in the from_virtual_stock and status columns. ^SHARED-PRAC-0004

- **Status:** proposed · **Confidence:** 0.76 · explicit
- **Keys:** `Dorset`, `virtual stock`, `dorset`, `NDSS-306`, `sc0.thlon`
- **Sources:**
    - Planning models: dorset_output_run412.csv (`sample_pack/05_models/dorset/dorset_output_run412.csv`) — “When an upgrade plan contains a decommission and a commission (migration), enable virtual stock.”
    - [Confluence: BB-DOC-SC How-to Dorset Virtual Stock for Migrations](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163110866/BB-DOC-SC+How-to+Dorset+Virtual+Stock+for+Migrations) — “When an upgrade plan contains a decommission and a commission (migration), enable virtual stock. Optics and cards freed by the decommission return to the virtual stock and are reused by later additions before new hardwa…”
    - GitHub (company repos): README.md (`sample_pack/07_repos/dorset/README.md`) — “Virtual stock tracks optics/LCs freed by decommissions for reuse.”
    - Jira: jira_ndss_issues_export.csv (`sample_pack/09_work_tracking/jira_ndss_issues_export.csv`) — “Decom + commission in same plan; reuse optics from sc0.thlon.”

### SHARED-PRAC-0005 · Proposed action is a fixed template per domain

Action is set by domain. POP links get +1x400G, SuperCore LAGs +2x400G, CDN links AUGMENT_AGG_UPLINK, peer ports +100G member, PT-SC link AUGMENT_PT_SC, and BNG sessions ADD_BNG_OR_LICENCE. The action does not scale with the size of the overshoot. ^SHARED-PRAC-0005

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Tags:** #actions
- **Sources:**
    - Planning models: usdp_upgrade_plan_run412.csv (`sample_pack/05_models/usdp/usdp_upgrade_plan_run412.csv`) — “proposed_action: ADD_100G_MEMBER, AUGMENT_LAG_+1x400G (POP), AUGMENT_LAG_+2x400G (SC), AUGMENT_AGG_UPLINK (CDN), AUGMENT_PT_SC, ADD_BNG_OR_LICENCE”

### SHARED-PRAC-0006 · Virtual stock enabled but starts empty

Virtual stock is enabled with an empty initial state. Planned builds probably draw on notional inventory that starts at zero. ^SHARED-PRAC-0006

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `virtual_stock`
- **Tags:** #dorset #stock
- **Sources:**
    - GitHub (company repos): templates.json (`sample_pack/07_repos/dorset/templates.json`) — “"virtual_stock": {"enabled": true, "initial": {}}”

### SHARED-PRAC-0007 · USDP CI gates DAG deployment to Composer on passing tests

The USDP repo's CI pipeline has two jobs. 'test' runs unit tests whenever the main branch changes. 'deploy-composer2' syncs DAGs and only runs on commits that passed 'test'. The name and task suggest DAGs are deployed to Cloud Composer 2 (Airflow), which is inferred and not stated. ^SHARED-PRAC-0007

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `usdp`, `usdp-repo`, `deploy-composer2`, `sync-dags`
- **Tags:** #ci #usdp #airflow #deployment
- **Sources:**
    - GitHub (company repos): pipeline.yml (`sample_pack/07_repos/usdp/ci/pipeline.yml`) — “- name: deploy-composer2 plan: - get: usdp-repo passed: [test] - task: sync-dags file: usdp-repo/ci/tasks/sync_dags.yml”
    - GitHub (company repos): pipeline.yml (`sample_pack/07_repos/usdp/ci/pipeline.yml`) — “- get: usdp-repo trigger: true”

### SHARED-PRAC-0008 · Assumptions register: only approved items feed forecasts

The register (rev 14) holds assumptions with an owner team, impacted domains, effective month and quantification. Only the approved ones should be applied in demand forecasts. Ids are non-contiguous (BA-001 to BA-013), so the register is probably an extract. ^SHARED-PRAC-0008

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `rev14`, `BA-001`, `BA-013`
- **Tags:** #forecast-assumption #governance #team:FCST
- **Sources:**
    - Business files: business_assumptions_register_rev14.xlsx / Assumptions (`sample_pack/08_business_logic/strategy/business_assumptions_register_rev14.xlsx`) — “6 rows; status: approved (4), in review (1), proposed (1); rev 14”

### SHARED-PRAC-0009 · PlanNet extract dedups swapped-endpoint links, keeping lowest id

The weekly PlanNet extract (usdp_uk_weekly DAG, extract_plannet task) de-duplicates interface-links that appear twice with swapped endpoints. It keeps the lowest id. Example: link 300264 was dropped as a duplicate of 300007 on 2026-11-30. ^SHARED-PRAC-0009

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `interface-link 300264`, `interface-link 300007`, `usdp_uk_weekly`, `extract_plannet`
- **Tags:** #data-quality #plannet #dedup
- **Sources:**
    - Logs: usdp_uk_weekly__extract_plannet__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__extract_plannet__2026-11-30.log`) — “interface-link 300264 duplicates 300007 with swapped endpoints; keeping lowest id”

### SHARED-PRAC-0010 · USDP thresholds are loaded from one cached YAML file

The USDP code loads its planning thresholds from a single YAML file, config/thresholds.yaml, via load_thresholds() in usdp/common/config.py. The result is cached with functools.lru_cache, so the file is read once per process. Threshold changes therefore need a process restart or a cache clear to take effect. The numeric values are not in this file, so they must be read from thresholds.yaml. ^SHARED-PRAC-0010

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `usdp/common/config.py`, `config/thresholds.yaml`, `load_thresholds`
- **Tags:** #thresholds #config #usdp
- **Sources:**
    - GitHub (company repos): config.py (`sample_pack/07_repos/usdp/usdp/common/config.py`) — “def load_thresholds(): return yaml.safe_load((pathlib.Path(__file__).parents[2] / "config" / "thresholds.yaml").read_text())”

## Decisions

_None yet._

## Data sources and definitions

### SHARED-DEF-0001 · DCIM interface links: LAG inventory by link class

dcim_interface_links holds 263 LAG links across 10 link classes (metro.ma-ta 141; pop.ta-pr, pop.bng-pr, pop.ta-bng 16 each, pop.pr-pr 8; sc.pr-sc and sc.sc-sc 16 each; cdn.cache-agg 16 and cdn.agg-sc 12; pnt.pt-sc 6). All are active, and dtg is null for every row. The link_class value maps each link to a planning domain. ^SHARED-DEF-0001

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Also relevant to:** [[CDN]], [[METRO]], [[PNT]], [[POP]], [[SC]]
- **Keys:** `dcim_interface_links`
- **Tags:** #dcim #link_class
- **Sources:**
    - PlanNet: dcim_interface_links.json (`sample_pack/01_plannet/dcim_interface_links.json`) — “SQL grouped by link_class: metro.ma-ta 141, pop.* 56, sc.* 32, cdn.* 28, pnt.pt-sc 6; all link_type=LAG, is_active=true”

### SHARED-DEF-0002 · DCIM regions: UK, IT and ROI as top-level partitions

The PlanNet DCIM regions table has three rows: UK (id 1), IT (id 2) and ROI (id 3). It is the top-level geographic partition for sites and network elements. Many other planning tables are UK-only, so region should be checked before comparing or aggregating across tables. ^SHARED-DEF-0002

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `dcim_regions`
- **Tags:** #dcim #region #reference-data
- **Sources:**
    - PlanNet: dcim_regions.json (`sample_pack/01_plannet/dcim_regions.json`) — “id,name 1,UK 2,IT 3,ROI”

### SHARED-DEF-0003 · TG table structure with default root transition TG0001

dcim_tgs holds transition gates (TGs) with an nis_ref, a date, the domains they affect and a list of dependency TG ids. TG0001 'Default Start Transition' dated 2000-01-02 is a placeholder root with no domains. Both real TGs depend on it, so it acts as the common root of the dependency graph. ^SHARED-DEF-0003

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `TG0001`, `TG0457`, `TG0461`
- **Tags:** #transition-gate #dcim
- **Sources:**
    - PlanNet: dcim_tgs.json (`sample_pack/01_plannet/dcim_tgs.json`) — “2,Default Start Transition,2000-01-02,Default Start Transition,TG0001,[],[]; 57,...,[2]; 61,...,[2]”

### SHARED-DEF-0004 · Kamara video QoE table is synthetic, single-service, 6 regions

The table holds daily video QoE for one service (SkyGo/NOW VOD) across 6 regions, 2026-06-15 to 2026-12-13. Metrics are sessions, rebuffer ratio %, average bitrate Mbps and video start failures %. Every row is labelled source=kamara_synthetic, so the values are not measured customer data. ^SHARED-DEF-0004

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `uk_npa_kamara_video_qoe_daily`
- **Tags:** #team:NPA #kamara #synthetic
- **Sources:**
    - Metrics (BigQuery): uk_npa_kamara_video_qoe_daily.csv (`sample_pack/03_metrics/npa/uk_npa_kamara_video_qoe_daily.csv`) — “SELECT region, avg(rebuffer_ratio_pct), max(...) ... source = kamara_synthetic (1092 rows, 1 distinct value)”

### SHARED-DEF-0005 · Device name prefixes indicate role and domain in syslog

Hostnames in syslog follow a role-number.site-code convention. ma2/ma3 are likely Metro aggregation, pr/pt/ta/bng are PoP and peering roles, sc is SuperCore, and cda is CDN aggregation. This lets syslog be mapped to domains by prefix. ^SHARED-DEF-0005

- **Status:** proposed · **Confidence:** 0.40 · implicit
- **Keys:** `ma2`, `ma3`, `pr0`, `pt0`, `ta0`, `bng0`, `sc0`, `cda0`, `pr0.mimil`, `sc0.eqmnc`
- **Tags:** #naming #team:NPA
- **Sources:**
    - Logs: network_syslog_20261120_20261124.log (`sample_pack/04_logs/syslog/network_syslog_20261120_20261124.log`) — “Nov 20 00:03:09 pr0.mimil ... Nov 20 00:02:18 sc0.eqmnc”

### SHARED-DEF-0006 · Dorset input/output definition

Dorset takes a small list of requests (request_id, upgrade_id, ne_a, ne_b, add_gbps, date, action) and returns per-NE slot, port and optic assignments. Each output has a status and a virtual-stock flag. Negative add_gbps with action=decommission releases optics. ^SHARED-DEF-0006

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `dorset_input_run412`, `dorset_output_run412`, `QDD-400G-ZR-`
- **Tags:** #dorset #run412
- **Sources:**
    - Planning models: dorset_input_run412.csv (`sample_pack/05_models/dorset/dorset_input_run412.csv`) — “Dorset input has 4 rows; output statuses OK, NEEDS_LINE_CARD, RETURNED_TO_VIRTUAL_STOCK x12”
    - Planning models: dorset_output_run412.csv (`sample_pack/05_models/dorset/dorset_output_run412.csv`) — “DR-0001 .. DR-0004 rows with request_id, ne, slot, ports, optic, new_hw, from_virtual_stock, status”

### SHARED-DEF-0007 · Network device role abbreviations (MA, TA, PR, SC, PT, BNG, GEA)

MA is the Metro Aggregation switch at the exchange. TA is the Transport Aggregation switch at the PoP. PR, SC and PT are the PoP router, SuperCore router and Peering-Transit router. GEA is Generic Ethernet Access (Openreach), and BNG is Broadband Network Gateway. ^SHARED-DEF-0007

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `MA`, `TA`, `PR`, `SC`, `PT`, `BNG`, `GEA`
- **Tags:** #glossary #device-roles
- **Sources:**
    - [Confluence: BB-DOC Glossary](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163126704/BB-DOC+Glossary) — “MA / TA | Metro Aggregation switch (exchange) / Transport Aggregation switch (PoP); PR / SC / PT | PoP router / SuperCore router / Peering-Transit router”

### SHARED-DEF-0008 · TG is a dated bundle of planned changes in PlanNet

A TG is a PlanNet Transition Group, a dated bundle of planned changes. PlanNet is the network inventory of record. ^SHARED-DEF-0008

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `TG`, `PlanNet`
- **Tags:** #glossary #planning
- **Sources:**
    - [Confluence: BB-DOC Glossary](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163126704/BB-DOC+Glossary) — “TG | PlanNet Transition Group - dated bundle of planned changes”

### SHARED-DEF-0009 · Demand Forecast and NPA are cross-cutting teams, not domains

Demand Forecast (uChronia and Finance inputs) and NPA (monitoring, QoE, traffic engineering) are cross-cutting teams with their own wiki pages. They are not domains, so their knowledge should be filed under the domain it affects and tagged team:FCST or team:NPA. ^SHARED-DEF-0009

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Tags:** #team:FCST #team:NPA #wiki-structure
- **Sources:**
    - [Confluence: BB-DOC NDSS Domains and Wiki Structure](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163158380/BB-DOC+NDSS+Domains+and+Wiki+Structure) — “Demand Forecast uChronia, Finance inputs Cross-cutting; NPA Monitoring, QoE, traffic engineering Cross-cutting”

### SHARED-DEF-0010 · uChronia traffic = Peak Average x Subscribers

uChronia forecast traffic is Peak Average (PA) multiplied by subscribers. PA is the per-subscriber peak usage, built from historic trend, external guidance and business assumptions. Subscribers come from the Finance forecast FIN_SUBS_BP27_v3, split by exchange and product. ^SHARED-DEF-0010

- **Status:** proposed · **Confidence:** 0.95 · explicit
- **Keys:** `FIN_SUBS_BP27_v3`
- **Tags:** #team:FCST #uchronia #methodology
- **Sources:**
    - [Confluence: BB-DOC-FC uChronia Demand Forecast Methodology](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163095028/BB-DOC-FC+uChronia+Demand+Forecast+Methodology) — “Traffic = Peak Average (PA) x Subscribers PA : uChronia per-subscriber peak usage (historic trend + external guidance + business assumptions) Subs : Finance forecast (FIN_SUBS_BP27_v3), split by exchange / product”

### SHARED-DEF-0011 · Uchronia UK territory forecast structure: three scenarios, 36 months

The Uchronia territory forecast holds 36 monthly rows (2027-01 to 2029-12) for each of the base, low and high scenarios for UK territory. It is produced by model uchronia-2.7.1. Subscribers are identical across scenarios. Scenarios differ only in peak average Mbps and peak traffic Tbps. ^SHARED-DEF-0011

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `run412`, `run413`, `uchronia-2.7.1`
- **Tags:** #team:FCST #uchronia #scenarios
- **Sources:**
    - Planning models: uchronia_territory_forecast_monthly.csv (`sample_pack/05_models/uchronia/uchronia_territory_forecast_monthly.csv`) — “run_id: 2 distinct; range 412 .. 413; scenario base (36), high (36), low (36); territory UK (108); model_version uchronia-2.7.1”

### SHARED-DEF-0012 · Planning tool landscape: uSDP, Dorset, Fluent, uChronia, Sauron

uSDP is the Unified Strategic Domain Planning pipeline. Dorset allocates ports, optics and line cards. Fluent models SuperCore traffic and plans. uChronia is the demand forecast model. Sauron is the NDSS planning data store, built on Django/Postgres. ^SHARED-DEF-0012

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `uSDP`, `Dorset`, `Fluent`, `uChronia`, `Sauron`
- **Tags:** #glossary #tooling #team:FCST
- **Sources:**
    - [Confluence: BB-DOC Glossary](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163126704/BB-DOC+Glossary) — “uSDP | Unified Strategic Domain Planning pipeline; Dorset | Port/optic/line-card allocation tool; Fluent | SuperCore traffic/plan modelling; uChronia | Demand forecast model; Sauron | NDSS planning data store (Django/Po…”

### SHARED-DEF-0013 · USDP weekly DAG converts forecast into domain upgrade plan

The USDP (Unified Strategic Domain Planning) repo is a weekly Cloud Composer DAG, `usdp_uk_weekly`. It turns the uChronia forecast into per-domain capacity requirements and an upgrade plan. The README labels the repo as synthetic test. ^SHARED-DEF-0013

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `usdp_uk_weekly`
- **Tags:** #usdp #pipeline #team:FCST
- **Sources:**
    - GitHub (company repos): README.md (`sample_pack/07_repos/usdp/README.md`) — “Weekly pipeline (Cloud Composer DAG `usdp_uk_weekly`) that turns the uChronia forecast into per-domain capacity requirements and an upgrade plan.”

### SHARED-DEF-0014 · USDP sauron_client is a thin REST client for Sauron

The USDP repo includes a thin Python client for Sauron, a Django REST service. It reads the base URL from SAURON_URL and the token from SAURON_TOKEN, and it fetches a named table with optional filters. The file is marked synthetic with no real endpoint. ^SHARED-DEF-0014

- **Status:** proposed · **Confidence:** 0.60 · explicit
- **Keys:** `Sauron`, `usdp`, `SAURON_URL`, `SAURON_TOKEN`
- **Tags:** #sauron #usdp #api
- **Sources:**
    - GitHub (company repos): sauron_client.py (`sample_pack/07_repos/usdp/usdp/common/sauron_client.py`) — “"""Thin client for Sauron (Django REST). SYNTHETIC - no real endpoint."""”

### SHARED-DEF-0015 · FIN_SUBS_BP27_v3 units are month-end closing subscribers

Values in FIN_SUBS_BP27_v3 are subscriber counts taken as the month-end closing base. They are not averages or net adds. Owner is Finance Planning. The file is marked synthetic test data. ^SHARED-DEF-0015

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `FIN_SUBS_BP27_v3`
- **Tags:** #definition #units #subscriber-forecast #team:FCST
- **Sources:**
    - Business files: FIN_SUBS_BP27_v3.xlsx / README (`sample_pack/08_business_logic/finance/FIN_SUBS_BP27_v3.xlsx`) — “Units: subscribers, month-end closing base”

### SHARED-DEF-0016 · FIN_SUBS_BP27 v3 supersedes v2 as Finance subscriber baseline

Finance Planning's BP27 subscriber forecast v3 (2026-11-27) supersedes v2 (2026-10-16). Figures are month-end closing subscriber base. Planners should use v3 as the current Finance baseline. ^SHARED-DEF-0016

- **Status:** proposed · **Confidence:** 0.80 · explicit · **Since:** 2026-11-27
- **Keys:** `FIN_SUBS_BP27_v3`
- **Tags:** #finance #forecast #versioning #team:FCST
- **Sources:**
    - Business files: FIN_SUBS_BP27_v3.xlsx / Territory_Total (`sample_pack/08_business_logic/finance/FIN_SUBS_BP27_v3.xlsx`) — “Version: v3 (2026-11-27) supersedes v2 (2026-10-16)”

### SHARED-DEF-0017 · FY27 unit cost catalogue with capex, opex and lead times

The FY27 Unit_Costs table gives a per-unit capex, annual opex and lead time for 10 standard items. Lead times run from 4 weeks (BNG 16k licence) to 20 weeks (8800 36x400G line card). Planners should use these to cost upgrades and set order-by dates. ^SHARED-DEF-0017

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `LC-88-36EH`, `LC-NCS5500-36H`, `CDN-EDGE-G4`, `BNG-LIC-16K`, `GEA-CL-10G`, `GEA-CL-UP20`, `TRANSIT-100G`, `PNI-100G`, `OPT-QDD-400G-ZR`, `OPT-QSFP28-LR4`
- **Tags:** #capex #lead-time #FY27
- **Sources:**
    - Business files: capex_unit_costs_and_budget_FY27.xlsx / Unit_Costs (`sample_pack/08_business_logic/finance/capex_unit_costs_and_budget_FY27.xlsx`) — “LC-88-36EH,8800 36x400G line card,SUPERCORE,each,185000,9000,20 ... BNG-LIC-16K,...,4”

## Incidents and lessons

_None yet._

## Known issues and data quality

### SHARED-ISS-0001 · Bulk alert rows have inconsistent severity, domain labels and future dates

Around 55 alerts have no start/end or linked incident. Many have values below the 85% threshold yet are severity warning. Some above threshold are only info, so severity does not track threshold breach. Some alert IDs carry dates after the current date (e.g. 2026-12-23, 2026-12-27). Domains also look inconsistent with object names: ma2.* devices are tagged CDN, POP, PNT or SUPERCORE. The bulk of this data looks synthetic or unreliable. ^SHARED-ISS-0001

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `NW-2026-09-21-1000`, `NW-2026-10-28-1001`, `NW-2026-12-23-1009`, `NW-2026-12-27-1044`, `ma2.crcro`, `ma2.chche`
- **Tags:** #data-quality #team:NPA
- **Sources:**
    - Night's Watch alerts: nights_watch_kamara_alerts.jsonl (`sample_pack/04_logs/alerts/nights_watch_kamara_alerts.jsonl`) — “NW-2026-09-21-1000,nights_watch,info,PNT,ma2.crcro,,util_pct,85.8,85.0 ... NW-2026-10-28-1001,nights_watch,warning,METRO,ma2.chche,,util_pct,74.4,85.0”

### SHARED-ISS-0002 · NE with null site is excluded from topology graph

Network elements with no site are excluded from the topology graph during the PlanNet extract. NE id 20018 was excluded on 2026-11-30 for a null site. Any capacity or dependency analysis built on the graph will not include it. ^SHARED-ISS-0002

- **Status:** proposed · **Confidence:** 0.60 · explicit
- **Keys:** `NE 20018`, `extract_plannet`
- **Tags:** #data-quality #plannet #topology
- **Sources:**
    - Logs: usdp_uk_weekly__extract_plannet__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__extract_plannet__2026-11-30.log`) — “NE id 20018 has null site; excluded from topology graph”

### SHARED-ISS-0003 · Future-dated and duplicate incident records in Spark export

Some incidents have opened_at dates later than the current date of 2026-12-18, for example INC0871317 on 2026-12-28, INC0863327 on 2026-12-26 and INC0865739 on 2026-12-20. The number INC0875095 appears twice, on different CIs and dates (cdn-cache-01.thlon and pr1.thlon). Incident numbers are therefore not reliably unique, and some timestamps look wrong. ^SHARED-ISS-0003

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `INC0871317`, `INC0875095`, `INC0865739`, `INC0863327`, `cdn-cache-01.thlon`, `pr1.thlon`
- **Tags:** #data-quality #duplicate-key #future-dated
- **Sources:**
    - ITSM (Spark): spark_incidents_export.csv (`sample_pack/04_logs/itsm/spark_incidents_export.csv`) — “opened_at range 2026-06-02 .. 2026-12-28 12:17; e.g. INC0871317 opened 2026-12-28 while export is dated 2026-12-18; number 140 distinct of 141 rows (INC0875095 appears twice)”

### SHARED-ISS-0004 · Assignment group naming inconsistent; stale In Progress incidents

The assignment group is inconsistently capitalised: 'Cdn Operations' (16) versus 'CDN Operations' (1). Grouping by assignment_group will split CDN. Priority and state values are consistent. The export has 28 P2 incidents, and 29 are still In Progress, some opened as far back as June 2026. ^SHARED-ISS-0004

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Tags:** #data-quality #normalisation
- **Sources:**
    - ITSM (Spark): spark_incidents_export.csv (`sample_pack/04_logs/itsm/spark_incidents_export.csv`) — “assignment_group values: Cdn Operations (16), CDN Operations (1); state Closed with 140 null resolved_at”

### SHARED-ISS-0005 · Fan tray minor alarms are fleet-wide background noise in syslog

In the 20-24 Nov 2026 syslog digest (5207 lines), about 1071 warning lines are mostly MINOR fan-tray-speed alarms. They are spread across many devices (ma2, ma3, pr, pt, ta, bng, sc0/sc1, cda) and many fan trays (FT0-FT31). No single device or tray dominates, so this looks like background noise or a fleet-wide threshold or telemetry setting rather than a localised hardware fault. ^SHARED-ISS-0005

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `%PLATFORM-ENVMON-4-ALARM`
- **Tags:** #syslog #fan-alarm #noise #team:NPA
- **Sources:**
    - Logs: network_syslog_20261120_20261124.log (`sample_pack/04_logs/syslog/network_syslog_20261120_20261124.log`) — “1071 total, first 120 shown ... %PLATFORM-ENVMON-4-ALARM : MINOR ALARM: Fan tray speed above threshold on 0/FT1”

### SHARED-ISS-0006 · DAG tasks are placeholder no-ops in this file

Every task's callable is a no-op lambda. This file defines only the structure of the DAG, and the real logic is elsewhere or not yet built. It should not be read as proof of how planning is computed. ^SHARED-ISS-0006

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `usdp_uk_weekly`
- **Tags:** #data-quality #stub
- **Sources:**
    - GitHub (company repos): usdp_uk_weekly.py (`sample_pack/07_repos/usdp/dags/usdp_uk_weekly.py`) — “PythonOperator(task_id=t, python_callable=lambda **_: None)”

### SHARED-ISS-0007 · Domain column is multi-valued and uses SUPERCORE naming

The domain column holds multiple domains separated by semicolons for shared items (for example METRO;CDN;PNT). Parsing it needs a split rather than an equality match. The domain is also spelled SUPERCORE, where NDSS uses SC. ^SHARED-ISS-0007

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `OPT-QSFP28-LR4`, `OPT-QDD-400G-ZR`, `OPT-QDD-400G-`
- **Tags:** #data-quality #domain-mapping
- **Sources:**
    - Business files: capex_unit_costs_and_budget_FY27.xlsx / Unit_Costs (`sample_pack/08_business_logic/finance/capex_unit_costs_and_budget_FY27.xlsx`) — “OPT-QSFP28-LR4,100G LR4 optic,METRO;CDN;PNT; OPT-QDD-400G-ZR,...,SUPERCORE;POP”

### SHARED-ISS-0008 · Spark incident export lacks resolution, change and problem linkage

Only 1 of 141 incidents has resolved_at, a related change, a problem record or close notes. All of them belong to INC0874412. Many incidents are Closed or Resolved with no resolution timestamp, so MTTR cannot be computed and change-to-incident correlation is mostly impossible from this export. ^SHARED-ISS-0008

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `spark_incidents_export`, `INC0874412`
- **Tags:** #data-quality #itsm
- **Sources:**
    - ITSM (Spark): spark_incidents_export.csv (`sample_pack/04_logs/itsm/spark_incidents_export.csv`) — “resolved_at: 1 distinct, 140 null; related_change: 140 None; problem: 140 None; close_notes: 140 None”

### SHARED-ISS-0009 · Fluent scenario table has sparse TG traceability

Only 1 of 3 scenarios in run 412 has a tg_ref. Policy and demand scenarios are not tied to a TG, so traceability to the upgrade plan is incomplete. ^SHARED-ISS-0009

- **Status:** proposed · **Confidence:** 0.40 · implicit
- **Keys:** `run412`
- **Tags:** #data-quality
- **Sources:**
    - Planning models: fluent_scenario_table_run412.csv (`sample_pack/05_models/fluent/fluent_scenario_table_run412.csv`) — “tg_ref (VARCHAR): 1 distinct, 2 null”

### SHARED-ISS-0010 · High scenario uses run_id 413 while base and low use 412

Base and low scenarios carry run_id 412, matching the run412 capacity requirement tables. The high scenario carries run_id 413. Anyone joining the scenarios to run412 outputs will find no high-scenario match unless run 413 is mapped. ^SHARED-ISS-0010

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `run412`, `run413`
- **Tags:** #team:FCST #run_id
- **Sources:**
    - Planning models: uchronia_territory_forecast_monthly.csv (`sample_pack/05_models/uchronia/uchronia_territory_forecast_monthly.csv`) — “run_id 412 for base and low; 413 for high (e.g. 413,high,UK,2027-01-01,3.1565,...)”

### SHARED-ISS-0011 · Plans built on run 409 overstate 2028 demand by about 2%

Finance v3 cut the 2028 closing subscriber base by about 2% against v2. Any plan built on superseded run 409 overstates 2028 demand and should be rebased on run 412. ^SHARED-ISS-0011

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `409`, `412`, `FIN_SUBS_BP27_v3`
- **Tags:** #team:FCST #risk #stale-plan
- **Sources:**
    - [Confluence: BB-DOC-FC uChronia Demand Forecast Methodology](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163095028/BB-DOC-FC+uChronia+Demand+Forecast+Methodology) — “WARNING: Finance v3 reduced the 2028 closing base about 2% vs v2. Plans built on run 409 overstate 2028 demand.”

## Contradictions under review

_None._

## Open questions for reviewers

- **Q-SHARED-0001**: Please confirm SHARED-FACT-0001: x (about [[SHARED#^SHARED-FACT-0001|SHARED-FACT-0001]], [[SHARED#^SHARED-FACT-0002|SHARED-FACT-0002]])
- **Q-SHARED-0002**: Please confirm SHARED-DEF-0005: Hostnames in syslog follow a role-number.site-code convention. ma2/ma3 are likely Metro aggregation, pr/pt/ta/bng are PoP and peering roles, sc is SuperCore, and cda is CDN aggregation. This lets syslog be mapped to domains by prefix. (about [[SHARED#^SHARED-DEF-0005|SHARED-DEF-0005]])
- **Q-SHARED-0003**: Confirm that per-metric thresholds are set in alert configuration, since this candidate is inferred from alert records. (about [[SHARED#^SHARED-RULE-0007|SHARED-RULE-0007]])
- **Q-SHARED-0004**: Is this new or a duplicate of SHARED-PRAC-0004? Planning tool landscape: uSDP, Dorset, Fluent, uChronia, Sauron (about [[SHARED#^SHARED-DEF-0012|SHARED-DEF-0012]])
- **Q-SHARED-0005**: Is this new or a duplicate of SHARED-FACT-0003? Use run 412 BP27_BASE_v3 as the approved base forecast (about [[SHARED#^SHARED-RULE-0009|SHARED-RULE-0009]])
- **Q-SHARED-0006**: Is this new or a duplicate of SHARED-RULE-0005? Resilience design rules by domain (about [[SHARED#^SHARED-RULE-0011|SHARED-RULE-0011]], [[SHARED#^SHARED-RULE-0012|SHARED-RULE-0012]])
- **Q-SHARED-0007**: Is id 300264 (reversed duplicate of 300007) to be deleted in PlanNet, or does it represent a deliberate second direction? (about [[SHARED#^SHARED-DEF-0001|SHARED-DEF-0001]], [[SHARED#^SHARED-RULE-0001|SHARED-RULE-0001]], [[METRO#^METRO-FACT-0001|METRO-FACT-0001]], [[METRO#^METRO-ISS-0001|METRO-ISS-0001]], [[SC#^SC-REL-0002|SC-REL-0002]])
- **Q-SHARED-0008**: Are LAG capacities for upgrade planning based on member_count x rate as stored, or is there a utilisation or protection limit, for example N-1, to apply? (about [[SHARED#^SHARED-DEF-0001|SHARED-DEF-0001]], [[SHARED#^SHARED-RULE-0001|SHARED-RULE-0001]], [[METRO#^METRO-FACT-0001|METRO-FACT-0001]], [[METRO#^METRO-ISS-0001|METRO-ISS-0001]], [[SC#^SC-REL-0002|SC-REL-0002]])
- **Q-SHARED-0009**: Is dtg always null because no links have been decommissioned, or is the field not populated? (about [[SHARED#^SHARED-DEF-0001|SHARED-DEF-0001]], [[SHARED#^SHARED-RULE-0001|SHARED-RULE-0001]], [[METRO#^METRO-FACT-0001|METRO-FACT-0001]], [[METRO#^METRO-ISS-0001|METRO-ISS-0001]], [[SC#^SC-REL-0002|SC-REL-0002]])
- **Q-SHARED-0010**: Do dcim_sites.region_id and dcim_nes link to dcim_regions ids, and are IT and ROI sites in scope for NDSS capacity planning, or only UK? (about [[SHARED#^SHARED-DEF-0002|SHARED-DEF-0002]])
- **Q-SHARED-0011**: Is the id order (UK=1, IT=2, ROI=3) stable across extracts? The profile shows ROI before IT in its value list, but the CSV lists IT as id 2. (about [[SHARED#^SHARED-DEF-0002|SHARED-DEF-0002]])
- **Q-SHARED-0012**: Is the lack of dependency between TG0461 (TA uplift) and TG0457 (SC refresh) at THLON intentional? (about [[SHARED#^SHARED-DEF-0003|SHARED-DEF-0003]], [[POP#^POP-FACT-0001|POP-FACT-0001]], [[SC#^SC-FACT-0001|SC-FACT-0001]], [[POP#^POP-ISS-0004|POP-ISS-0004]])
- **Q-SHARED-0013**: Is the date 2027-12-06 a '%d-%m' ambiguity, given that 2027-04-12 may mean 4 December? Which date format is used? (about [[SHARED#^SHARED-DEF-0003|SHARED-DEF-0003]], [[POP#^POP-FACT-0001|POP-FACT-0001]], [[SC#^SC-FACT-0001|SC-FACT-0001]], [[POP#^POP-ISS-0004|POP-ISS-0004]])
- **Q-SHARED-0014**: Does the table hold only 3 TGs, or is it a sample of a larger set? (about [[SHARED#^SHARED-DEF-0003|SHARED-DEF-0003]], [[POP#^POP-FACT-0001|POP-FACT-0001]], [[SC#^SC-FACT-0001|SC-FACT-0001]], [[POP#^POP-ISS-0004|POP-ISS-0004]])
- **Q-SHARED-0015**: Only run 412 (base) has _run412 tables in the catalogue. Is the high scenario run 413 intentionally not used for capacity requirements, or are those tables missing? (about [[SHARED#^SHARED-FACT-0003|SHARED-FACT-0003]])
- **Q-SHARED-0016**: Run ids 402-408, 411 are absent from the mapping. Were they deleted or never created? (about [[SHARED#^SHARED-FACT-0003|SHARED-FACT-0003]])
- **Q-SHARED-0017**: Are the four btswitches with two cablelinks genuine dual-link sites or a data defect? (about [[SHARED#^SHARED-FACT-0003|SHARED-FACT-0003]], [[METRO#^METRO-REL-0001|METRO-REL-0001]], [[METRO#^METRO-DEF-0006|METRO-DEF-0006]])
- **Q-SHARED-0018**: Does subs represent end-of-week or average subscribers, and does it include all GEA subscribers on the cablelink? (about [[SHARED#^SHARED-FACT-0003|SHARED-FACT-0003]], [[METRO#^METRO-REL-0001|METRO-REL-0001]], [[METRO#^METRO-DEF-0006|METRO-DEF-0006]])
- **Q-SHARED-0019**: Will the table be refreshed on the run 412 forecast cycle, or do the 3 years of weekly forecast get re-run each quarter? (about [[SHARED#^SHARED-FACT-0003|SHARED-FACT-0003]], [[METRO#^METRO-REL-0001|METRO-REL-0001]], [[METRO#^METRO-DEF-0006|METRO-DEF-0006]])
- **Q-SHARED-0020**: Is the Kamara QoE feed intended to remain synthetic, and when will real NPA QoE data replace it? (about [[SHARED#^SHARED-DEF-0004|SHARED-DEF-0004]], [[METRO#^METRO-ISS-0004|METRO-ISS-0004]], [[SHARED#^SHARED-FACT-0004|SHARED-FACT-0004]])
- **Q-SHARED-0021**: Does the London QoE spike on 21-23 Nov 2026 map to a specific incident (INC) or change record in the incident window dataset? (about [[SHARED#^SHARED-DEF-0004|SHARED-DEF-0004]], [[METRO#^METRO-ISS-0004|METRO-ISS-0004]], [[SHARED#^SHARED-FACT-0004|SHARED-FACT-0004]])
- **Q-SHARED-0022**: Which services beyond SkyGo/NOW VOD will be covered, and are there QoE thresholds that should trigger capacity action? (about [[SHARED#^SHARED-DEF-0004|SHARED-DEF-0004]], [[METRO#^METRO-ISS-0004|METRO-ISS-0004]], [[SHARED#^SHARED-FACT-0004|SHARED-FACT-0004]])
- **Q-SHARED-0023**: Is the bulk of rows (IDs ending 1000-1059) test or synthetic data? If so, should it be excluded? (about [[SHARED#^SHARED-ISS-0001|SHARED-ISS-0001]], [[PNT#^PNT-REL-0003|PNT-REL-0003]], [[SHARED#^SHARED-RULE-0007|SHARED-RULE-0007]], [[POP#^POP-FACT-0004|POP-FACT-0004]])
- **Q-SHARED-0024**: How is severity assigned? Sub-threshold rows are warnings and some over-threshold rows are info. (about [[SHARED#^SHARED-ISS-0001|SHARED-ISS-0001]], [[PNT#^PNT-REL-0003|PNT-REL-0003]], [[SHARED#^SHARED-RULE-0007|SHARED-RULE-0007]], [[POP#^POP-FACT-0004|POP-FACT-0004]])
- **Q-SHARED-0025**: Why are alert IDs dated after the export date, such as 2026-12-27? (about [[SHARED#^SHARED-ISS-0001|SHARED-ISS-0001]], [[PNT#^PNT-REL-0003|PNT-REL-0003]], [[SHARED#^SHARED-RULE-0007|SHARED-RULE-0007]], [[POP#^POP-FACT-0004|POP-FACT-0004]])
- **Q-SHARED-0026**: Are the domain labels for ma2.* devices correct (CDN, POP, PNT, SUPERCORE)? (about [[SHARED#^SHARED-ISS-0001|SHARED-ISS-0001]], [[PNT#^PNT-REL-0003|PNT-REL-0003]], [[SHARED#^SHARED-RULE-0007|SHARED-RULE-0007]], [[POP#^POP-FACT-0004|POP-FACT-0004]])
- **Q-SHARED-0027**: Is the PNT critical threshold of 90% a policy for peer ports? (about [[SHARED#^SHARED-ISS-0001|SHARED-ISS-0001]], [[PNT#^PNT-REL-0003|PNT-REL-0003]], [[SHARED#^SHARED-RULE-0007|SHARED-RULE-0007]], [[POP#^POP-FACT-0004|POP-FACT-0004]])
- **Q-SHARED-0028**: Does the proposed 88-LC1-36EH line card on sc0.thlon slot 0/5 get approved and ordered for UPG-SUP-0057? What is the lead time? (about [[SHARED#^SHARED-FACT-0005|SHARED-FACT-0005]], [[SC#^SC-ISS-0002|SC-ISS-0002]], [[SC#^SC-PRAC-0001|SC-PRAC-0001]])
- **Q-SHARED-0029**: Is the ERROR a hard failure of the DAG task, or does the run continue after proposing the card? (about [[SHARED#^SHARED-FACT-0005|SHARED-FACT-0005]], [[SC#^SC-ISS-0002|SC-ISS-0002]], [[SC#^SC-PRAC-0001|SC-PRAC-0001]])
- **Q-SHARED-0030**: What does virtual stock represent, and how is it refreshed? (about [[SHARED#^SHARED-FACT-0005|SHARED-FACT-0005]], [[SC#^SC-ISS-0002|SC-ISS-0002]], [[SC#^SC-PRAC-0001|SC-PRAC-0001]])
- **Q-SHARED-0031**: Is a snapshot of only 262 links expected for the full UK estate, or is it a partial or sampled extract? (about [[SHARED#^SHARED-ISS-0002|SHARED-ISS-0002]], [[SHARED#^SHARED-PRAC-0009|SHARED-PRAC-0009]], [[SHARED#^SHARED-FACT-0011|SHARED-FACT-0011]])
- **Q-SHARED-0032**: Who owns the resolution of NE 20018's missing site, and is the exclusion tracked anywhere? (about [[SHARED#^SHARED-ISS-0002|SHARED-ISS-0002]], [[SHARED#^SHARED-PRAC-0009|SHARED-PRAC-0009]], [[SHARED#^SHARED-FACT-0011|SHARED-FACT-0011]])
- **Q-SHARED-0033**: Are the duplicate swapped-endpoint links a recurring source defect that should be fixed in PlanNet rather than in the extract? (about [[SHARED#^SHARED-ISS-0002|SHARED-ISS-0002]], [[SHARED#^SHARED-PRAC-0009|SHARED-PRAC-0009]], [[SHARED#^SHARED-FACT-0011|SHARED-FACT-0011]])
- **Q-SHARED-0034**: Are the templated alarm incidents real or synthetic, and should planners use them as a signal of capacity or hardware risk? (about [[SHARED#^SHARED-ISS-0003|SHARED-ISS-0003]], [[SHARED#^SHARED-FACT-0006|SHARED-FACT-0006]], [[SHARED#^SHARED-ISS-0004|SHARED-ISS-0004]], [[CDN#^CDN-LES-0001|CDN-LES-0001]], [[SHARED#^SHARED-ISS-0008|SHARED-ISS-0008]])
- **Q-SHARED-0035**: Why do 140 of 141 incidents lack resolved_at even when state is Closed or Resolved? Is there a fuller ITSM source? (about [[SHARED#^SHARED-ISS-0003|SHARED-ISS-0003]], [[SHARED#^SHARED-FACT-0006|SHARED-FACT-0006]], [[SHARED#^SHARED-ISS-0004|SHARED-ISS-0004]], [[CDN#^CDN-LES-0001|CDN-LES-0001]], [[SHARED#^SHARED-ISS-0008|SHARED-ISS-0008]])
- **Q-SHARED-0036**: Why are some incidents dated after 2026-12-18, and which of the two INC0875095 records is correct? (about [[SHARED#^SHARED-ISS-0003|SHARED-ISS-0003]], [[SHARED#^SHARED-FACT-0006|SHARED-FACT-0006]], [[SHARED#^SHARED-ISS-0004|SHARED-ISS-0004]], [[CDN#^CDN-LES-0001|CDN-LES-0001]], [[SHARED#^SHARED-ISS-0008|SHARED-ISS-0008]])
- **Q-SHARED-0037**: Was Edge 4.18.0 fully withdrawn from the other CDN sites, and did the BLLON Lumen re-steer remain temporary? (about [[SHARED#^SHARED-ISS-0003|SHARED-ISS-0003]], [[SHARED#^SHARED-FACT-0006|SHARED-FACT-0006]], [[SHARED#^SHARED-ISS-0004|SHARED-ISS-0004]], [[CDN#^CDN-LES-0001|CDN-LES-0001]], [[SHARED#^SHARED-ISS-0008|SHARED-ISS-0008]])
- **Q-SHARED-0038**: Are the fan-tray MINOR alarms known noise, or is there an environmental or threshold-configuration issue to raise with the vendor? (about [[SHARED#^SHARED-ISS-0005|SHARED-ISS-0005]], [[SHARED#^SHARED-PRAC-0003|SHARED-PRAC-0003]], [[SHARED#^SHARED-DEF-0005|SHARED-DEF-0005]])
- **Q-SHARED-0039**: Are the equal counts of about 1030 for BGP Up, DB_COMMIT, line-protocol Up and SSH login generated by automation, or is this a synthetic log? Is svc_dne the NDSS automation account? (about [[SHARED#^SHARED-ISS-0005|SHARED-ISS-0005]], [[SHARED#^SHARED-PRAC-0003|SHARED-PRAC-0003]], [[SHARED#^SHARED-DEF-0005|SHARED-DEF-0005]])
- **Q-SHARED-0040**: Does the prefix mapping hold (ma = Metro, pt = Peering/Transit, cda = CDN, bng/pr/ta = PoP)? (about [[SHARED#^SHARED-ISS-0005|SHARED-ISS-0005]], [[SHARED#^SHARED-PRAC-0003|SHARED-PRAC-0003]], [[SHARED#^SHARED-DEF-0005|SHARED-DEF-0005]])
- **Q-SHARED-0041**: Is the SC-412-02 SR-TE policy (effective 2026-06-01) already live in the network, or only a modelled scenario? (about [[SHARED#^SHARED-REL-0002|SHARED-REL-0002]], [[SC#^SC-FACT-0003|SC-FACT-0003]], [[PNT#^PNT-FACT-0006|PNT-FACT-0006]], [[SHARED#^SHARED-ISS-0009|SHARED-ISS-0009]])
- **Q-SHARED-0042**: Is the sc2.thlon addition effective 2027-12-06 confirmed in TG0457, and why is it so late compared with the other scenarios? (about [[SHARED#^SHARED-REL-0002|SHARED-REL-0002]], [[SC#^SC-FACT-0003|SC-FACT-0003]], [[PNT#^PNT-FACT-0006|PNT-FACT-0006]], [[SHARED#^SHARED-ISS-0009|SHARED-ISS-0009]])
- **Q-SHARED-0043**: Is the demand uplift in SC-412-03 a percentage, and where is its value held? The table gives only the reference BA-011. (about [[SHARED#^SHARED-REL-0002|SHARED-REL-0002]], [[SC#^SC-FACT-0003|SC-FACT-0003]], [[PNT#^PNT-FACT-0006|PNT-FACT-0006]], [[SHARED#^SHARED-ISS-0009|SHARED-ISS-0009]])
- **Q-SHARED-0044**: Why is the high scenario run_id 413 while base and low are 412? Is there a mapping in group_run_id_mapping? (about [[SHARED#^SHARED-FACT-0007|SHARED-FACT-0007]], [[SHARED#^SHARED-REL-0003|SHARED-REL-0003]], [[SHARED#^SHARED-FACT-0008|SHARED-FACT-0008]], [[SHARED#^SHARED-DEF-0011|SHARED-DEF-0011]], [[SHARED#^SHARED-ISS-0010|SHARED-ISS-0010]])
- **Q-SHARED-0045**: Is satellite_to_ip_uplift_pct already included in peak_traffic_tbps, or applied on top of it? (about [[SHARED#^SHARED-FACT-0007|SHARED-FACT-0007]], [[SHARED#^SHARED-REL-0003|SHARED-REL-0003]], [[SHARED#^SHARED-FACT-0008|SHARED-FACT-0008]], [[SHARED#^SHARED-DEF-0011|SHARED-DEF-0011]], [[SHARED#^SHARED-ISS-0010|SHARED-ISS-0010]])
- **Q-SHARED-0046**: Is peak_traffic_tbps measured at the UK edge, or at the CDN, PoP or core level? (about [[SHARED#^SHARED-FACT-0007|SHARED-FACT-0007]], [[SHARED#^SHARED-REL-0003|SHARED-REL-0003]], [[SHARED#^SHARED-FACT-0008|SHARED-FACT-0008]], [[SHARED#^SHARED-DEF-0011|SHARED-DEF-0011]], [[SHARED#^SHARED-ISS-0010|SHARED-ISS-0010]])
- **Q-SHARED-0047**: Is Mobile in scope for NDSS or does it sit with NSDS? The page says out of scope, but the domain list says it is joining NDSS. (about [[SHARED#^SHARED-REL-0004|SHARED-REL-0004]], [[SHARED#^SHARED-DEF-0009|SHARED-DEF-0009]], [[MOBILE#^MOBILE-ISS-0001|MOBILE-ISS-0001]])
- **Q-SHARED-0048**: The page has no row for the POP/SC split beyond team Core. Should POP and SC have separate wiki owners? (about [[SHARED#^SHARED-REL-0004|SHARED-REL-0004]], [[SHARED#^SHARED-DEF-0009|SHARED-DEF-0009]], [[MOBILE#^MOBILE-ISS-0001|MOBILE-ISS-0001]])
- **Q-SHARED-0049**: Does 'MA' in the Metro row mean metro aggregation? (about [[SHARED#^SHARED-REL-0004|SHARED-REL-0004]], [[SHARED#^SHARED-DEF-0009|SHARED-DEF-0009]], [[MOBILE#^MOBILE-ISS-0001|MOBILE-ISS-0001]])
- **Q-SHARED-0050**: Is BA-011 still only proposed? If it is approved, will a v4 run be issued, and when? (about [[SHARED#^SHARED-DEF-0010|SHARED-DEF-0010]], [[SHARED#^SHARED-RULE-0009|SHARED-RULE-0009]], [[SHARED#^SHARED-ISS-0011|SHARED-ISS-0011]], [[SHARED#^SHARED-FACT-0013|SHARED-FACT-0013]])
- **Q-SHARED-0051**: Which planning artefacts (domain plans, capacity triggers) are still on run 409, and who is rebasing them? (about [[SHARED#^SHARED-DEF-0010|SHARED-DEF-0010]], [[SHARED#^SHARED-RULE-0009|SHARED-RULE-0009]], [[SHARED#^SHARED-ISS-0011|SHARED-ISS-0011]], [[SHARED#^SHARED-FACT-0013|SHARED-FACT-0013]])
- **Q-SHARED-0052**: Is the ~2% 2028 reduction a total figure, or does it vary by exchange or product? (about [[SHARED#^SHARED-DEF-0010|SHARED-DEF-0010]], [[SHARED#^SHARED-RULE-0009|SHARED-RULE-0009]], [[SHARED#^SHARED-ISS-0011|SHARED-ISS-0011]], [[SHARED#^SHARED-FACT-0013|SHARED-FACT-0013]])
- **Q-SHARED-0053**: Is the BA-007 Gigafast+ start of 2027-03 a firm date, and which domains does it affect most? (about [[SHARED#^SHARED-DEF-0010|SHARED-DEF-0010]], [[SHARED#^SHARED-RULE-0009|SHARED-RULE-0009]], [[SHARED#^SHARED-ISS-0011|SHARED-ISS-0011]], [[SHARED#^SHARED-FACT-0013|SHARED-FACT-0013]])
- **Q-SHARED-0054**: Which PlanNet objects or tables does dorset learn its rules from, and how often does it refresh? (about [[SHARED#^SHARED-PRAC-0004|SHARED-PRAC-0004]], [[SHARED#^SHARED-REL-0006|SHARED-REL-0006]])
- **Q-SHARED-0055**: Does virtual stock apply to all domains or only some, such as POP and Metro? (about [[SHARED#^SHARED-PRAC-0004|SHARED-PRAC-0004]], [[SHARED#^SHARED-REL-0006|SHARED-REL-0006]])
- **Q-SHARED-0056**: Who owns templates.json, and how are changes to it reviewed? (about [[SHARED#^SHARED-PRAC-0004|SHARED-PRAC-0004]], [[SHARED#^SHARED-REL-0006|SHARED-REL-0006]])
- **Q-SHARED-0057**: Is the template version 5 current, and who owns changes to templates.json? (about [[SHARED#^SHARED-FACT-0005|SHARED-FACT-0005]], [[PNT#^PNT-RULE-0003|PNT-RULE-0003]], [[SHARED#^SHARED-PRAC-0006|SHARED-PRAC-0006]], [[SC#^SC-RULE-0004|SC-RULE-0004]], [[POP#^POP-RULE-0006|POP-RULE-0006]])
- **Q-SHARED-0058**: Does the TA rule need a max_lag_members, and does 'TA' mean PoP transit aggregation? (about [[SHARED#^SHARED-FACT-0005|SHARED-FACT-0005]], [[PNT#^PNT-RULE-0003|PNT-RULE-0003]], [[SHARED#^SHARED-PRAC-0006|SHARED-PRAC-0006]], [[SC#^SC-RULE-0004|SC-RULE-0004]], [[POP#^POP-RULE-0006|POP-RULE-0006]])
- **Q-SHARED-0059**: How is virtual_stock initial populated in practice, given that it is empty here? (about [[SHARED#^SHARED-FACT-0005|SHARED-FACT-0005]], [[PNT#^PNT-RULE-0003|PNT-RULE-0003]], [[SHARED#^SHARED-PRAC-0006|SHARED-PRAC-0006]], [[SC#^SC-RULE-0004|SC-RULE-0004]], [[POP#^POP-RULE-0006|POP-RULE-0006]])
- **Q-SHARED-0060**: Which team will own usdp/domains/mobile/ once Mobile onboards? (about [[SHARED#^SHARED-REL-0005|SHARED-REL-0005]], [[MOBILE#^MOBILE-ISS-0002|MOBILE-ISS-0002]])
- **Q-SHARED-0061**: Is there a default owner for usdp paths outside domains/ (e.g. shared code)? CODEOWNERS has no catch-all rule. (about [[SHARED#^SHARED-REL-0005|SHARED-REL-0005]], [[MOBILE#^MOBILE-ISS-0002|MOBILE-ISS-0002]])
- **Q-SHARED-0062**: Should PNT sit with @cds-modelling or with the core teams? Is the CDN and PNT grouping intentional? (about [[SHARED#^SHARED-REL-0005|SHARED-REL-0005]], [[MOBILE#^MOBILE-ISS-0002|MOBILE-ISS-0002]])
- **Q-SHARED-0063**: Is planning_policy_2026.json the authoritative source, and is there an automated check that thresholds.yaml matches it? (about [[SHARED#^SHARED-RULE-0003|SHARED-RULE-0003]], [[SHARED#^SHARED-DEF-0013|SHARED-DEF-0013]], [[SHARED#^SHARED-REL-0007|SHARED-REL-0007]], [[SHARED#^SHARED-FACT-0015|SHARED-FACT-0015]])
- **Q-SHARED-0064**: Do the rule-id suffixes (80, 75, 85, 70, 90) mean utilisation percent? CDN-OFFLOAD-088 uses a three-digit format, so does it mean 0.88 offload? (about [[SHARED#^SHARED-RULE-0003|SHARED-RULE-0003]], [[SHARED#^SHARED-DEF-0013|SHARED-DEF-0013]], [[SHARED#^SHARED-REL-0007|SHARED-REL-0007]], [[SHARED#^SHARED-FACT-0015|SHARED-FACT-0015]])
- **Q-SHARED-0065**: Is this repo synthetic only, or does it reflect the production planning pipeline? (about [[SHARED#^SHARED-RULE-0003|SHARED-RULE-0003]], [[SHARED#^SHARED-DEF-0013|SHARED-DEF-0013]], [[SHARED#^SHARED-REL-0007|SHARED-REL-0007]], [[SHARED#^SHARED-FACT-0015|SHARED-FACT-0015]])
- **Q-SHARED-0066**: What does POP-N1 mean, and how does it differ from SC-SRLG-N1? (about [[SHARED#^SHARED-RULE-0003|SHARED-RULE-0003]], [[SHARED#^SHARED-DEF-0013|SHARED-DEF-0013]], [[SHARED#^SHARED-REL-0007|SHARED-REL-0007]], [[SHARED#^SHARED-FACT-0015|SHARED-FACT-0015]])
- **Q-SHARED-0067**: Which Composer 2 environment (prod or non-prod) does sync_dags.yml deploy to, and which USDP/NDSS pipelines (DAGs) does it carry? (about [[SHARED#^SHARED-PRAC-0007|SHARED-PRAC-0007]])
- **Q-SHARED-0068**: Is the manual trigger on deploy-composer2 intentional as a release gate, and who approves production DAG deployments? (about [[SHARED#^SHARED-PRAC-0007|SHARED-PRAC-0007]])
- **Q-SHARED-0069**: What are the contents of config/thresholds.yaml (for example the 80% utilisation breach threshold) and are they set per domain? (about [[SHARED#^SHARED-PRAC-0010|SHARED-PRAC-0010]])
- **Q-SHARED-0070**: Who owns changes to thresholds.yaml, and how are they reviewed and rolled out given that load_thresholds() is cached per process? (about [[SHARED#^SHARED-PRAC-0010|SHARED-PRAC-0010]])
- **Q-SHARED-0071**: What data tables does Sauron expose, and which domains do they cover? (about [[SHARED#^SHARED-DEF-0014|SHARED-DEF-0014]])
- **Q-SHARED-0072**: Does get_table handle pagination? It returns only the first page of 'results'. (about [[SHARED#^SHARED-DEF-0014|SHARED-DEF-0014]])
- **Q-SHARED-0073**: Is the real Sauron endpoint and token handling documented elsewhere? (about [[SHARED#^SHARED-DEF-0014|SHARED-DEF-0014]])
- **Q-SHARED-0074**: Does the Demand Forecast team's subscriber input (e.g. the uchronia forecast and Metro cablelink forecasts) already use v3, or still v2? (about [[SHARED#^SHARED-FACT-0017|SHARED-FACT-0017]], [[METRO#^METRO-DEC-0002|METRO-DEC-0002]], [[SHARED#^SHARED-DEF-0015|SHARED-DEF-0015]])
- **Q-SHARED-0075**: Is the 2% reduction in the 2028 base applied evenly across all exchanges and territories, or only to some? (about [[SHARED#^SHARED-FACT-0017|SHARED-FACT-0017]], [[METRO#^METRO-DEC-0002|METRO-DEC-0002]], [[SHARED#^SHARED-DEF-0015|SHARED-DEF-0015]])
- **Q-SHARED-0076**: Is Gigafast+ launch timing of 2027-03 confirmed, and does it change per-subscriber traffic assumptions? (about [[SHARED#^SHARED-FACT-0017|SHARED-FACT-0017]], [[METRO#^METRO-DEC-0002|METRO-DEC-0002]], [[SHARED#^SHARED-DEF-0015|SHARED-DEF-0015]])
- **Q-SHARED-0077**: Are the thresholds planning triggers (forecast breach within horizon) or hard operational limits? Which utilisation measure (peak, 95th percentile) applies? (about [[SHARED#^SHARED-RULE-0004|SHARED-RULE-0004]], [[SHARED#^SHARED-RULE-0005|SHARED-RULE-0005]], [[SHARED#^SHARED-RULE-0006|SHARED-RULE-0006]], [[SHARED#^SHARED-RULE-0011|SHARED-RULE-0011]], [[SHARED#^SHARED-RULE-0012|SHARED-RULE-0012]])
- **Q-SHARED-0078**: Do Metro and CDN have resilience requirements not captured here? (about [[SHARED#^SHARED-RULE-0004|SHARED-RULE-0004]], [[SHARED#^SHARED-RULE-0005|SHARED-RULE-0005]], [[SHARED#^SHARED-RULE-0006|SHARED-RULE-0006]], [[SHARED#^SHARED-RULE-0011|SHARED-RULE-0011]], [[SHARED#^SHARED-RULE-0012|SHARED-RULE-0012]])
- **Q-SHARED-0079**: Is the policy marked _synthetic and is the approver 'fictional'; which real policy and approver should be used? (about [[SHARED#^SHARED-RULE-0004|SHARED-RULE-0004]], [[SHARED#^SHARED-RULE-0005|SHARED-RULE-0005]], [[SHARED#^SHARED-RULE-0006|SHARED-RULE-0006]], [[SHARED#^SHARED-RULE-0011|SHARED-RULE-0011]], [[SHARED#^SHARED-RULE-0012|SHARED-RULE-0012]])
- **Q-SHARED-0080**: Which thresholds and lead times should apply to Mobile? (about [[SHARED#^SHARED-RULE-0004|SHARED-RULE-0004]], [[SHARED#^SHARED-RULE-0005|SHARED-RULE-0005]], [[SHARED#^SHARED-RULE-0006|SHARED-RULE-0006]], [[SHARED#^SHARED-RULE-0011|SHARED-RULE-0011]], [[SHARED#^SHARED-RULE-0012|SHARED-RULE-0012]])

## Change log

- `run-20261218-1204`: added 76
