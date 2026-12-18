---
type: domain
title: Shared (applies to all domains)
description: 'Reviewed knowledge for the SHARED domain: facts, rules, practices, decisions, issues.'
domain: SHARED
tags:
- domain/SHARED
status: draft
entry_count: 63
open_questions: 0
generated:
  by: nkp/0.1
  at: '2026-12-18T16:10:20Z'
sources:
- resource: kb/SHARED.jsonl
  title: Machine-readable entries
---

# SHARED · Shared (applies to all domains)

> [!summary]
> The SHARED domain covers definitions, rules and data-quality issues that apply across all NDSS planning domains. The main rules are to use approved run 412 (BP27_BASE_v3) as the baseline and run 413 (BP27_HIGH_v3) as the sensitivity case, with runs 401, 409 and 410 superseded. The policy also sets a 36-month planning horizon, a required-in-service date 3 months before the breach month, and thresholds.yaml as the source of truth for thresholds and lead times. The usdp_uk_weekly DAG runs Mondays at 02:00 UTC on Composer 2, and every domain's planning depends on its PlanNet extract and Uchronia forecast steps. Current risks are plans still built on run 409 that overstate 2028 demand by about 2% after Finance v3, and PlanNet data problems such as the duplicate reversed LAG row (262 distinct links versus 263 rows), NEs with a null site dropped from the topology graph, and a Sauron client that does not paginate. Contradictions and inconsistencies under review include dashboard and alert thresholds that differ from the domain-specific rules, alert severity and domain labels that do not match values or device roles, and future-dated alert and incident records. The Spark incident export also lacks resolution and change linkage for almost all rows; all entries are still at proposed status.

## Key facts and relationships

### SHARED-FACT-0002 · Standard hardware platform per network role

Each role uses a small, standard hardware model set. Metro ma uses NCS-55A1-24H or NCS-57C3-MOD. PoP ta uses NCS-5508 and bng uses ASR-9906. PoP pr and PNT pt both use 8201-32FH. SuperCore sc uses 8812, with one 8818. cdn-agg uses NCS-57B1-6D24. cdn-cache uses SkyCDN-Edge-G4. ar-ws uses Nokia 7750-SR-7s. ^SHARED-FACT-0002

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `NCS-55A1-24H`, `NCS-57C3-MOD`, `NCS-5508`, `ASR-9906`, `8201-32FH`, `8812`, `8818`, `NCS-57B1-6D24`, `SkyCDN-Edge-G4`, `7750-SR-7s`
- **Tags:** #hardware
- **Sources:**
    - PlanNet: dcim_nes.json (`sample_pack/01_plannet/dcim_nes.json`) — “ne_role/ne_type grouping: ma->NCS-55A1-24H (60) and NCS-57C3-MOD (10); ta->NCS-5508; bng->ASR-9906; pr and pt->8201-32FH; sc->8812 (8) and 8818 (1); cdn-agg->NCS-57B1-6D24; cdn-cache->SkyCDN-Edge-G4; ar-ws->7750-SR-7s”

### SHARED-FACT-0003 · Approved BP27 runs are 412 (base) and 413 (high)

group_run_id_mapping maps numeric run ids to BP27 forecast runs. Run 412 (BP27_BASE_v3, base) and run 413 (BP27_HIGH_v3, high) were created 2026-11-30 and are the only approved runs. Planners should use these ids when picking a run. ^SHARED-FACT-0003

- **Status:** proposed · **Confidence:** 0.90 · explicit · **Since:** 2026-11-30
- **Keys:** `run412`, `run413`, `BP27_BASE_v3`, `BP27_HIGH_v3`, `run 412`, `run 413`
- **Tags:** #run-id #forecast #BP27 #team:FCST
- **Sources:**
    - Sauron: group_run_id_mapping.csv (`sample_pack/02_sauron/group_run_id_mapping.csv`) — “412,BP27_BASE_v3,base,2026-11-30,approved,ndss-forecast; 413,BP27_HIGH_v3,high,2026-11-30,approved,ndss-forecast”
    - Sauron: uk_metro_forecast_gea_cablelink.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink.csv`) — “group_run_id_mapping: 412 BP27_BASE_v3 base 2026-11-30 approved; 413 BP27_HIGH_v3 high approved; 401/409/410 superseded”

### SHARED-FACT-0004 · Earlier BP27 runs v1 and v2 are superseded

Runs 401 (BASE_v1, 2026-09-08), 409 (BASE_v2) and 410 (HIGH_v2), both 2026-10-20, are superseded. Outputs tied to them should not be used for planning. ^SHARED-FACT-0004

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `401`, `409`, `410`
- **Tags:** #run-id #superseded #team:FCST
- **Sources:**
    - Sauron: group_run_id_mapping.csv (`sample_pack/02_sauron/group_run_id_mapping.csv`) — “401 BP27_BASE_v1 superseded; 409 BP27_BASE_v2 superseded; 410 BP27_HIGH_v2 superseded”

### SHARED-FACT-0005 · Incident mix is dominated by templated device alarms across Metro and PoP

Most incidents are generic hardware or interface alarms: high CPU, CRC errors, BGP reset, interface flap, fan tray and low optic Rx power. Their short_description follows the template '<alarm> on <ci>'. Metro Operations (59) and Pop Operations (49) own most of them, with Cdn (17), Pnt (9) and Supercore (7) the rest. Priority is P3 62, P4 51, P2 28, with no P1. The 'CDN Operations' and 'Cdn Operations' group spellings are inconsistent. ^SHARED-FACT-0005

- **Status:** proposed · **Confidence:** 0.55 · implicit
- **Tags:** #incident-profile #data-quality
- **Sources:**
    - ITSM (Spark): spark_incidents_export.csv (`sample_pack/04_logs/itsm/spark_incidents_export.csv`) — “short_description patterns: High CPU, CRC errors on member link, BGP session reset, Interface flap, Fan tray alarm, Optic Rx power low; assignment_group Metro Operations (59), Pop Operations (49)”

### SHARED-FACT-0006 · Fan tray MINOR alarms dominate syslog warnings, spread fleet-wide

In the 20-24 Nov 2026 syslog digest, nearly all of the 1071 warning/alarm lines are MINOR fan-tray-speed alarms. They are spread across many fan trays (FT0-FT31) and many devices of every role (ma2, ma3, pr, pt, ta, bng, sc, cda). No single device or tray dominates, so this looks like background noise and not a localised hardware fault. ^SHARED-FACT-0006

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `%PLATFORM-ENVMON-4-ALARM`
- **Tags:** #syslog #fan-alarm #noise
- **Sources:**
    - Logs: network_syslog_20261120_20261124.log (`sample_pack/04_logs/syslog/network_syslog_20261120_20261124.log`) — “1071 total warning/error/alarm lines; 45 %PLATFORM-ENVMON-#-ALARM : MINOR ALARM: Fan tray speed above threshold on #/FT4”

### SHARED-FACT-0007 · v3 applies business assumptions register rev 14; BA-011 only proposed

Run v3 applies business assumptions register rev 14. BA-001 covers satellite-to-IP migration. BA-007 covers Gigafast+ from 2027-03. BA-011 is only proposed and is not applied. ^SHARED-FACT-0007

- **Status:** proposed · **Confidence:** 0.85 · explicit · **Since:** 2027-03-01
- **Keys:** `BA-001`, `BA-007`, `BA-011`
- **Tags:** #team:FCST #business-assumptions
- **Sources:**
    - [Confluence: BB-DOC-FC uChronia Demand Forecast Methodology](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163095028/BB-DOC-FC+uChronia+Demand+Forecast+Methodology) — “v3 applies business assumptions register rev 14 (BA-001 satellite-to-IP, BA-007 Gigafast+ from 2027-03, BA-011 proposed only).”

### SHARED-FACT-0008 · usdp_uk_weekly DAG runs Mondays 02:00 UTC on Composer 2

The uSDP weekly run is the Airflow DAG usdp_uk_weekly. It runs Mondays at 02:00 UTC on Cloud Composer 2. It was migrated from Composer 1 before the 2026-09-15 end of life. ^SHARED-FACT-0008

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `usdp_uk_weekly`, `usdp-ci`, `uChronia`
- **Tags:** #usdp #composer #airflow
- **Sources:**
    - [Confluence: BB-DOC-OPS uSDP Weekly Run Runbook](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163102947/BB-DOC-OPS+uSDP+Weekly+Run+Runbook) — “DAG usdp_uk_weekly runs Mondays 02:00 UTC on Cloud Composer 2 (migrated from Composer 1 before 2026-09-15 EOL).”
    - GitHub (company repos): README.md (`sample_pack/07_repos/usdp/README.md`) — “Weekly pipeline (Cloud Composer DAG `usdp_uk_weekly`) that turns the uChronia forecast into per-domain capacity requirements and an upgrade plan.”
    - GitHub (company repos): usdp_uk_weekly.py (`sample_pack/07_repos/usdp/dags/usdp_uk_weekly.py`) — “schedule="0 2 * * MON", start_date=pendulum.datetime(2026, 1, 5, tz="UTC"), catchup=False”

### SHARED-FACT-0009 · NDSS epic structure and the kp-storyline tickets

NDSS work is organised into 8 epics: Metro GEA automation, PoP BLLON/THLON resilience, SuperCore TG0457 refresh, CDN logs and SLA (Done), PNT failover and transit cost, Composer migration, uChronia BP27 forecast, and the Knowledge Plane PoC (Done). Only 6 tickets, NDSS-301 to NDSS-306, carry real content and the kp-storyline label. The rest are generic template-style tickets. ^SHARED-FACT-0009

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `NDSS-100`, `NDSS-120`, `NDSS-140`, `NDSS-160`, `NDSS-180`, `NDSS-200`, `NDSS-220`, `NDSS-240`, `TG0457`, `NDSS-301`, `NDSS-306`
- **Tags:** #jira #epics
- **Sources:**
    - Jira: jira_ndss_issues_export.csv (`sample_pack/09_work_tracking/jira_ndss_issues_export.csv`) — “124 rows; epics NDSS-100..NDSS-240; labels kp-storyline (6)”

### SHARED-FACT-0010 · Region list wider than UK-only planning datasets

PlanNet models three regions (UK, IT, ROI), but most NDSS capacity tables, such as those named uk_*, cover only the UK. Non-UK regions may be out of scope for the current planning data. Check the region before joining or aggregating across DCIM data. ^SHARED-FACT-0010

- **Status:** proposed · **Confidence:** 0.45 · implicit
- **Keys:** `dcim_regions`
- **Tags:** #scope #dcim
- **Sources:**
    - PlanNet: dcim_regions.json (`sample_pack/01_plannet/dcim_regions.json`) — “Table `dcim_regions`: 3 rows; values: UK (1), ROI (1), IT (1)”

### SHARED-FACT-0011 · Weekly PlanNet snapshot produced by usdp_uk_weekly extract_plannet

The usdp_uk_weekly DAG runs on a schedule at 02:00 UTC on Mondays. Its extract_plannet task pulls /dcim/interface-links/ over 14 pages and writes a dated parquet snapshot named plannet_snapshot_YYYYMMDD.parquet. The 2026-11-30 snapshot held 262 links, a small count that suggests the extract covers only a subset. ^SHARED-FACT-0011

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `plannet_snapshot_20261130.parquet`, `usdp_uk_weekly`
- **Tags:** #pipeline #snapshot
- **Sources:**
    - Logs: usdp_uk_weekly__extract_plannet__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__extract_plannet__2026-11-30.log`) — “Snapshot written: plannet_snapshot_20261130.parquet (262 links)”

### SHARED-FACT-0012 · USDP DAGs migrated to Composer 2

The platform team migrated the USDP Airflow DAGs to Cloud Composer 2 on 2026-10-30. ^SHARED-FACT-0012

- **Status:** proposed · **Confidence:** 0.60 · explicit · **Since:** 2026-10-30
- **Keys:** `e77a019`
- **Tags:** #platform #composer
- **Sources:**
    - GitHub (company repos): GIT_LOG.txt (`sample_pack/07_repos/usdp/GIT_LOG.txt`) — “commit e77a019 2026-10-30 platform composer: migrate DAGs to Composer 2”

### SHARED-FACT-0013 · FIN_SUBS_BP27_v3 supersedes v2 as the subscriber forecast

FIN_SUBS_BP27_v3, the Finance broadband subscriber forecast, is dated 2026-11-27 and supersedes v2 (2026-10-16). Planning that used v2 subscriber numbers should be refreshed. The owner is Finance Planning. The file is labelled synthetic test data. ^SHARED-FACT-0013

- **Status:** proposed · **Confidence:** 0.90 · explicit · **Since:** 2026-11-27
- **Also relevant to:** [[CDN]], [[METRO]], [[MOBILE]], [[PNT]], [[POP]], [[SC]]
- **Keys:** `FIN_SUBS_BP27_v3`, `FIN_SUBS_BP27_v2`
- **Tags:** #subscriber-forecast #version #team:FCST
- **Sources:**
    - Business files: FIN_SUBS_BP27_v3.xlsx / README (`sample_pack/08_business_logic/finance/FIN_SUBS_BP27_v3.xlsx`) — “Version: v3 (2026-11-27) supersedes v2 (2026-10-16)”

### SHARED-REL-0001 · Link classes map the topology layers across domains

PlanNet models inter-device links as LAGs, 263 in total, with a link_class prefix giving the domain. The classes are metro.ma-ta (141), pop.* (56), sc.* (32), cdn.* (28) and pnt.pt-sc (6). The chain runs cache to agg to SC, TA to BNG to PR to SC, and PNT to SC. ^SHARED-REL-0001

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `metro.ma-ta`, `cdn.cache-agg`, `cdn.agg-sc`, `pop.ta-bng`, `pop.ta-pr`, `pop.bng-pr`, `pop.pr-pr`, `sc.pr-sc`, `sc.sc-sc`, `pnt.pt-sc`
- **Tags:** #topology #link_class
- **Sources:**
    - PlanNet: dcim_interface_links.json (`sample_pack/01_plannet/dcim_interface_links.json`) — “link_class values: metro.ma-ta (141), cdn.cache-agg (16), pop.bng-pr (16), sc.pr-sc (16), pop.ta-bng (16), pop.ta-pr (16), sc.sc-sc (16), cdn.agg-sc (12), pop.pr-pr (8), pnt.pt-sc (6)”

### SHARED-REL-0002 · NDSS wiki domain pages mapped to scope and owning team

The NDSS wiki maps each domain page to a scope and an owning team. Metro (access GEA, backhaul, MA) is owned by the Metro team. PoP (TA, BNG, PR, AR-WS) and SuperCore (backbone, MAP-T, refresh) are owned by Core. CDN (SkyCDN caches, CDN agg) and P&T (PNI, IXP, transit) are owned by CDS. ^SHARED-REL-0002

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Tags:** #wiki-structure #ownership
- **Sources:**
    - [Confluence: BB-DOC NDSS Domains and Wiki Structure](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163158380/BB-DOC+NDSS+Domains+and+Wiki+Structure) — “Metro | Access (GEA), backhaul, MA | Metro; PoP | TA, BNG, PR, AR-WS | Core; SuperCore | Backbone, MAP-T, refresh | Core; CDN | SkyCDN caches, CDN agg | CDS; P&T | PNI, IXP, transit | CDS”

### SHARED-REL-0003 · Alerts link to Spark incidents via linked_incident

Night's Watch and Kamara alerts are tied to Spark incidents through the linked_incident field. ^SHARED-REL-0003

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `linked_incident`, `Spark`
- **Tags:** #team:NPA #incidents
- **Sources:**
    - [Confluence: BB-DOC-NPA Night's Watch and Kamara Alerting](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163118785/BB-DOC-NPA+Night's+Watch+and+Kamara+Alerting) — “Alerts link to Spark incidents via linked_incident.”

### SHARED-REL-0004 · USDP accesses Sauron tables via token-authenticated REST client

USDP reads Sauron data through a thin Django REST client. get_table(name, **filters) sends a GET to {BASE}/{name}/ with the filters as query parameters and token authentication. It returns the 'results' list from the JSON response, with a 60 second timeout. The base URL comes from SAURON_URL and the token from SAURON_TOKEN. The file marks itself as synthetic with no real endpoint. ^SHARED-REL-0004

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `sauron_client.py`, `get_table`, `SAURON_URL`, `SAURON_TOKEN`
- **Tags:** #sauron #usdp #api-client #authentication
- **Sources:**
    - GitHub (company repos): sauron_client.py (`sample_pack/07_repos/usdp/usdp/common/sauron_client.py`) — “"""Thin client for Sauron (Django REST). SYNTHETIC - no real endpoint.""" ... def get_table(name, **filters): r = requests.get(f"{BASE}/{name}/", params=filters, headers={"Authorization": f"Token {os.getenv('SAURON_TOKE…”

### SHARED-REL-0005 · Run id suffix on tables resolves via mapping table

Downstream tables such as the usdp_*_run412, dorset_*_run412 and fluent_scenario_table_run412 carry a run id suffix. The mapping table is the reference for resolving that suffix to a scenario and approval status. The suffix 412 means the approved base scenario. Runs are owned by the ndss-forecast team. ^SHARED-REL-0005

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `group_run_id_mapping`, `usdp_upgrade_plan_run412`, `fluent_scenario_table_run412`
- **Tags:** #lineage #team:FCST
- **Sources:**
    - Sauron: group_run_id_mapping.csv (`sample_pack/02_sauron/group_run_id_mapping.csv`) — “usage_guidance: Use latest version_id / approved _run_id; owner ndss-forecast for all 5 rows; names of tables ending _run412”

### SHARED-REL-0006 · Dorset learns rules from PlanNet; device rules in templates.json

The dorset wrapper learns planning rules from PlanNet. Device-specific rules are held in templates.json, not in the code. ^SHARED-REL-0006

- **Status:** proposed · **Confidence:** 0.50 · explicit
- **Also relevant to:** [[SC]]
- **Keys:** `dorset`, `PlanNet`, `templates.json`
- **Tags:** #dorset #planning-rules
- **Sources:**
    - GitHub (company repos): README.md (`sample_pack/07_repos/dorset/README.md`) — “Learns planning rules from PlanNet; device rules live in templates.json.”

### SHARED-REL-0007 · USDP domain code ownership by modelling team

In the usdp repo, CODEOWNERS assigns each domain directory to a modelling team. Metro goes to @metro-modelling. POP and SuperCore go to @core-modelling. CDN and PNT go to @cds-modelling. Changes to a domain's model code need review from the owning team. ^SHARED-REL-0007

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `usdp`, `@metro-modelling`, `@core-modelling`, `@cds-modelling`
- **Tags:** #ownership #repo:usdp #codeowners
- **Sources:**
    - GitHub (company repos): CODEOWNERS (`sample_pack/07_repos/usdp/CODEOWNERS`) — “usdp/domains/metro/ @metro-modelling usdp/domains/pop/ @core-modelling usdp/domains/supercore/ @core-modelling usdp/domains/cdn/ @cds-modelling usdp/domains/pnt/ @cds-modelling”

### SHARED-REL-0008 · USDP UK weekly planning DAG task dependencies

The usdp_uk_weekly Airflow DAG runs: extract_plannet, then uchronia_forecast. Metro GEA planning then POP planning run in sequence after the forecast. SuperCore, CDN and PNT planning run in parallel after the forecast. All four of POP, SC, CDN and PNT planning must finish before dorset_port_allocation, then publish. Every domain's planning therefore depends on the PlanNet extract and the Uchronia forecast. ^SHARED-REL-0008

- **Status:** proposed · **Confidence:** 0.85 · implicit
- **Keys:** `usdp_uk_weekly`, `extract_plannet`, `uchronia_forecast`, `dorset_port_allocation`, `publish`
- **Tags:** #pipeline #airflow #team:FCST
- **Sources:**
    - GitHub (company repos): usdp_uk_weekly.py (`sample_pack/07_repos/usdp/dags/usdp_uk_weekly.py`) — “tasks["extract_plannet"] >> tasks["uchronia_forecast"] >> tasks["metro_gea_planning"] >> tasks["pop_planning"]”

## Rules, thresholds and policies

### SHARED-RULE-0001 · Utilisation thresholds vary by domain and metric

Breach thresholds differ by object type. They are 70% for peer ports and SuperCore LAGs, including the pt-to-sc link UPG-PNT-0051. They are 75% for POP and CDN LAGs and 85% for BNG session utilisation. ^SHARED-RULE-0001

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `threshold_pct`, `UPG-PNT-0051`
- **Tags:** #threshold
- **Sources:**
    - Planning models: usdp_upgrade_plan_run412.csv (`sample_pack/05_models/usdp/usdp_upgrade_plan_run412.csv`) — “threshold_pct: 70 (PNT, SUPERCORE), 75 (POP, CDN link), 85 (bng_session_util)”

### SHARED-RULE-0002 · LATE upgrade flag means required_in_service is in the past

An upgrade is flagged LATE when its required_in_service date is in the past. The runbook says to escalate it via the planning forum. ^SHARED-RULE-0002

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Tags:** #usdp #late-upgrade #escalation
- **Sources:**
    - [Confluence: BB-DOC-OPS uSDP Weekly Run Runbook](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163102947/BB-DOC-OPS+uSDP+Weekly+Run+Runbook) — “Upgrade flagged LATE | required_in_service in the past | Escalate via planning forum”

### SHARED-RULE-0003 · 2026 planning policy uses a 36-month horizon

Policy NDSS-PLAN-POLICY-2026 sets a 36-month planning horizon for capacity planning across all domains. The file is marked synthetic. ^SHARED-RULE-0003

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `NDSS-PLAN-POLICY-2026`
- **Tags:** #planning-policy #horizon
- **Sources:**
    - Business files: planning_policy_2026.json (`sample_pack/08_business_logic/strategy/planning_policy_2026.json`) — “"policy_id": "NDSS-PLAN-POLICY-2026", "planning_horizon_months": 36”

### SHARED-RULE-0004 · Required-in-service date is breach month minus 3 months

In every row required_in_service is exactly 3 months before the breach month_start. The plan therefore assumes a 3-month lead time for delivering upgrades. ^SHARED-RULE-0004

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `required_in_service`, `month_start`, `UPG-POP-0039`, `UPG-CDN-0010`
- **Tags:** #lead-time
- **Sources:**
    - Planning models: usdp_upgrade_plan_run412.csv (`sample_pack/05_models/usdp/usdp_upgrade_plan_run412.csv`) — “UPG-POP-0039 ... 2027-01-01,87.6,1200,Gbps,75,True,...,2026-10-01 ; UPG-CDN-0010 month_start 2028-02-01 required_in_service 2027-11-01”

### SHARED-RULE-0005 · Use run 412 BP27_BASE_v3; 413 is the sensitivity case

Planners should use run 412 BP27_BASE_v3 as the approved baseline. Run 413 BP27_HIGH_v3 is approved as the sensitivity case. Runs 401 (v1) and 409 (v2) are superseded and must not be used for new plans. ^SHARED-RULE-0005

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `401`, `409`, `412`, `413`, `BP27_BASE_v3`, `BP27_HIGH_v3`
- **Tags:** #team:FCST #forecast-run
- **Sources:**
    - [Confluence: BB-DOC-FC uChronia Demand Forecast Methodology](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163095028/BB-DOC-FC+uChronia+Demand+Forecast+Methodology) — “412 BP27_BASE_v3 approved (use this); 413 BP27_HIGH_v3 approved (sensitivity); 401 BP27_BASE_v1 superseded; 409 BP27_BASE_v2 superseded”

### SHARED-RULE-0006 · usdp-ci must be green before DAG sync

The Concourse pipeline usdp-ci must be green before the DAG is synced to Composer. ^SHARED-RULE-0006

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `usdp-ci`, `usdp_uk_weekly`
- **Tags:** #usdp #ci
- **Sources:**
    - [Confluence: BB-DOC-OPS uSDP Weekly Run Runbook](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163102947/BB-DOC-OPS+uSDP+Weekly+Run+Runbook) — “Concourse pipeline usdp-ci must be green before DAG sync.”

## Work practices and procedures

### SHARED-PRAC-0001 · Dashboard uses uniform 70% orange / 85% red utilisation thresholds

All five panels on the NDSS Capacity Overview dashboard use the same thresholds: green below 70%, orange from 70% and red from 85%. This includes the CDN cache hit ratio panel, where such thresholds look inappropriate. The dashboard is labelled SYNTHETIC. ^SHARED-PRAC-0001

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `ndss-kp-synthetic`, `uk_cdn_api_summary_daily`
- **Tags:** #thresholds #grafana
- **Sources:**
    - Grafana: ndss_capacity_overview_dashboard.json (`sample_pack/03_metrics/grafana/ndss_capacity_overview_dashboard.json`) — “"thresholds": {"mode": "absolute", "steps": [{"color": "green", "value": null}, {"color": "orange", "value": 70}, {"color": "red", "value": 85}]}”
    - Grafana: ndss_capacity_overview_dashboard.json (`sample_pack/03_metrics/grafana/ndss_capacity_overview_dashboard.json`) — “SELECT date, cdn_site, cache_hit_ratio FROM uk_cdn_api_summary_daily”

### SHARED-PRAC-0002 · usdp-ci runs a cross-domain pytest suite; one failure fails the build

The usdp-ci pipeline runs one pytest suite covering the metro, pop, supercore, pnt, cdn and common (Sauron client) domains. Build 1873 ran 58 tests, and 57 passed. Only the POP resilience test failed, and the build was marked failed. ^SHARED-PRAC-0002

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `usdp-ci`, `scripts/ci/test.sh`
- **Tags:** #ci #testing
- **Sources:**
    - Logs: concourse_usdp-ci_build_1873.log (`sample_pack/04_logs/ci/concourse_usdp-ci_build_1873.log`) — “collected 58 items ... tests/pop/test_resilience.py .....F ... 1 failed, 57 passed in 41.2s”

### SHARED-PRAC-0003 · PlanNet extract dedups swapped-endpoint interface-links, keeping lowest id

The weekly extract_plannet task de-duplicates interface-links that appear twice with swapped endpoints (A/B reversed). It keeps the record with the lowest id. In the 2026-11-30 run, link 300264 was dropped as a duplicate of 300007. ^SHARED-PRAC-0003

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `interface-link 300264`, `interface-link 300007`, `usdp_uk_weekly`, `extract_plannet`
- **Tags:** #data-quality #plannet #dedup
- **Sources:**
    - Logs: usdp_uk_weekly__extract_plannet__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__extract_plannet__2026-11-30.log`) — “interface-link 300264 duplicates 300007 with swapped endpoints; keeping lowest id”

### SHARED-PRAC-0004 · Automation accounts drive most routine syslog volume

Automated accounts generate most of the routine syslog volume. About 1030 config commits come from service user svc_dne, and about 1024 successful SSH logins come from the read-only user netops_ro. Both counts are close to the BGP Up (1050) and line-protocol Up (1029) counts. Together these four templates account for roughly 4100 of the 5207 lines, so analysts can filter them out when looking for real events. ^SHARED-PRAC-0004

- **Status:** proposed · **Confidence:** 0.45 · implicit
- **Keys:** `svc_dne`, `netops_ro`
- **Tags:** #syslog #automation #svc_dne
- **Sources:**
    - Logs: network_syslog_20261120_20261124.log (`sample_pack/04_logs/syslog/network_syslog_20261120_20261124.log`) — “1030 %MGBL-CONFIG-#-DB_COMMIT : Configuration committed by user 'svc_dne'; 1024 Successfully authenticated user 'netops_ro'”

### SHARED-PRAC-0005 · Upgrade action is templated by domain

Proposed actions follow a standard pattern by domain. POP LAGs get +1x400G, SuperCore LAGs get +2x400G, CDN links get AUGMENT_AGG_UPLINK, peer ports get ADD_100G_MEMBER, and the PNT-to-SC link gets AUGMENT_PT_SC. The BNG gets ADD_BNG_OR_LICENCE. ^SHARED-PRAC-0005

- **Status:** proposed · **Confidence:** 0.75 · implicit
- **Tags:** #upgrade-actions
- **Sources:**
    - Planning models: usdp_upgrade_plan_run412.csv (`sample_pack/05_models/usdp/usdp_upgrade_plan_run412.csv`) — “proposed_action: ADD_100G_MEMBER (41), AUGMENT_LAG_+1x400G (21), AUGMENT_AGG_UPLINK (19), AUGMENT_LAG_+2x400G (19), ADD_BNG_OR_LICENCE (1), AUGMENT_PT_SC (1)”

### SHARED-PRAC-0006 · Dorset 'no free ports' error: cause and action

A Dorset ERROR 'no free ports' is likely caused by a full line card or empty virtual stock. The action is to accept the proposed line card or seed virtual stock. ^SHARED-PRAC-0006

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Also relevant to:** [[POP]], [[SC]]
- **Tags:** #usdp #dorset #troubleshooting
- **Sources:**
    - [Confluence: BB-DOC-OPS uSDP Weekly Run Runbook](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163102947/BB-DOC-OPS+uSDP+Weekly+Run+Runbook) — “Dorset ERROR no free ports | Line card full / empty virtual stock | Accept proposed LC or seed virtual stock”

### SHARED-PRAC-0007 · USDP thresholds are loaded from config/thresholds.yaml and cached

USDP loads its planning thresholds from a single YAML file, config/thresholds.yaml, through load_thresholds() in usdp/common/config.py. The result is cached with lru_cache, so edits to the file take effect only after the process restarts. ^SHARED-PRAC-0007

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `usdp/common/config.py`, `config/thresholds.yaml`, `load_thresholds`
- **Tags:** #thresholds #usdp #config
- **Sources:**
    - GitHub (company repos): config.py (`sample_pack/07_repos/usdp/usdp/common/config.py`) — “@functools.lru_cache def load_thresholds(): return yaml.safe_load((pathlib.Path(__file__).parents[2] / "config" / "thresholds.yaml").read_text())”

### SHARED-PRAC-0008 · Run 412 is approved base scenario; use group_run_id_mapping

This table holds only _run_id 412, which is BP27_BASE_v3 (base scenario, approved 2026-11-30). The approved high scenario is run 413 and is not in this table. Runs 401, 409 and 410 are superseded. Check group_run_id_mapping before using forecast data. ^SHARED-PRAC-0008

- **Status:** proposed · **Confidence:** 0.80 · explicit · **Since:** 2026-11-30
- **Keys:** `run 412`, `run 413`, `BP27_BASE_v3`
- **Tags:** #run-id #governance #team:FCST
- **Sources:**
    - Sauron: uk_metro_forecast_gea_cablelink_utilisation_weekly_v.csv (`sample_pack/02_sauron/uk_metro_forecast_gea_cablelink_utilisation_weekly_v.csv`) — “run 412 BP27_BASE_v3 base approved 2026-11-30; 413 BP27_HIGH_v3 high approved; 401/409/410 superseded”

### SHARED-PRAC-0009 · tg_ref is populated only for planned capacity changes

Only the capacity-driven changes, the upgrade augment and the refresh, carry a tg_ref (trigger/TG). Operational changes such as the rollback and the GEA migration cutover have none. A TG link therefore identifies planned capacity work, and its absence is normal for operational changes. ^SHARED-PRAC-0009

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `TG0461`, `TG0457`, `CHG0331190`, `CHG0330987`
- **Tags:** #traceability
- **Sources:**
    - ITSM (Spark): spark_changes_export.csv (`sample_pack/04_logs/itsm/spark_changes_export.csv`) — “tg_ref: 2 distinct, 2 null; CHG0331190 and CHG0330987 have no tg_ref”

### SHARED-PRAC-0010 · Triage uSDP run via extract_plannet WARNING logs

To check a weekly run, read the task logs in the composer log bucket. WARNING lines on the extract_plannet task usually point to PlanNet data quality problems, such as duplicate links or NEs without a site. ^SHARED-PRAC-0010

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `extract_plannet`
- **Tags:** #usdp #troubleshooting #plannet
- **Sources:**
    - [Confluence: BB-DOC-OPS uSDP Weekly Run Runbook](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163102947/BB-DOC-OPS+uSDP+Weekly+Run+Runbook) — “WARNING lines on extract_plannet usually indicate PlanNet data quality (duplicate links, NEs without site).”

### SHARED-PRAC-0011 · Virtual stock enabled with empty initial stock

The Dorset planner has virtual stock enabled, with an empty initial inventory. Planned builds are therefore not limited by real optic or card stock unless stock is loaded elsewhere. ^SHARED-PRAC-0011

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `templates.json`
- **Tags:** #virtual-stock #dorset
- **Sources:**
    - GitHub (company repos): templates.json (`sample_pack/07_repos/dorset/templates.json`) — “"virtual_stock": {"enabled": true, "initial": {}}”

### SHARED-PRAC-0012 · USDP CI gates Composer 2 DAG deployment on unit tests

The USDP repo CI pipeline has two jobs. The 'test' job runs unit tests on every push to main. The 'deploy-composer2' job syncs DAGs to Composer 2 only after 'test' has passed, so a failing test blocks DAG deployment. ^SHARED-PRAC-0012

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `usdp`, `deploy-composer2`, `sync-dags`
- **Tags:** #ci #usdp #composer
- **Sources:**
    - GitHub (company repos): pipeline.yml (`sample_pack/07_repos/usdp/ci/pipeline.yml`) — “- name: deploy-composer2 plan: - get: usdp-repo passed: [test] - task: sync-dags file: usdp-repo/ci/tasks/sync_dags.yml”

## Decisions

### SHARED-DEC-0001 · v3 lowers 2028 base about 2% and brings Gigafast+ launch forward

From v2 to v3 the 2028 closing subscriber base was reduced by about 2% because the churn assumption was revised. The Gigafast+ launch moved earlier, from 2027-05 to 2027-03. Subscriber-driven traffic and capacity forecasts should reflect a lower long-term base but earlier Gigafast+ uptake. ^SHARED-DEC-0001

- **Status:** proposed · **Confidence:** 0.85 · explicit · **Since:** 2026-11-27
- **Also relevant to:** [[CDN]], [[METRO]], [[PNT]], [[POP]], [[SC]]
- **Keys:** `FIN_SUBS_BP27_v3`, `Gigafast+`
- **Tags:** #churn #gigafast+ #launch-date #team:FCST
- **Sources:**
    - Business files: FIN_SUBS_BP27_v3.xlsx / README (`sample_pack/08_business_logic/finance/FIN_SUBS_BP27_v3.xlsx`) — “Change v2->v3: 2028 closing base reduced ~2% (churn assumption revised); Gigafast+ launch moved from 2027-05 to 2027-03”

## Data sources and definitions

### SHARED-DEF-0001 · LAG capacity equals member count times member rate

In dcim_interface_links, capacity is in Mbps and equals member_count times the member rate (100G=100000, 400G=400000) for all 263 rows. Upgrading a LAG means adding members or raising the rate. All links are active, atg=2 and dtg is null. ^SHARED-DEF-0001

- **Status:** proposed · **Confidence:** 0.90 · implicit
- **Keys:** `dcim_interface_links`
- **Tags:** #capacity #lag
- **Sources:**
    - PlanNet: dcim_interface_links.json (`sample_pack/01_plannet/dcim_interface_links.json`) — “SELECT link_class, rate ... mismatch: capacity = member_count × rate (100000 or 400000 Mbps) for all 10 classes, 0 mismatches”

### SHARED-DEF-0002 · DCIM NE roles map one-to-one to planning domains

dcim_nes holds 166 network elements. Each role maps to exactly one planning domain. ma is metro. pr, ta, bng and ar-ws are pop. cdn-cache and cdn-agg are cdn. sc is supercore. pt is pnt. The table can be used to assign a device to a domain. ^SHARED-DEF-0002

- **Status:** proposed · **Confidence:** 0.85 · implicit
- **Keys:** `dcim_nes`
- **Tags:** #role-domain-mapping
- **Sources:**
    - PlanNet: dcim_nes.json (`sample_pack/01_plannet/dcim_nes.json`) — “ne_role counts: ma 70, pr 17, ta 16, bng 16, cdn-cache 16, sc 9, pt 8, ar-ws 8, cdn-agg 6; domains: metro 70, pop 57, cdn 22, supercore 9, pnt 8”

### SHARED-DEF-0003 · DCIM regions reference: UK, IT, ROI

The PlanNet DCIM table dcim_regions is a three-row reference list of regions: 1=UK, 2=IT, 3=ROI. Sites and other DCIM objects presumably reference these regions, so it is the top level of the geography hierarchy. ^SHARED-DEF-0003

- **Status:** proposed · **Confidence:** 0.70 · explicit
- **Keys:** `dcim_regions`, `dcim_sites`
- **Tags:** #reference-data #dcim
- **Sources:**
    - PlanNet: dcim_regions.json (`sample_pack/01_plannet/dcim_regions.json`) — “id,name 1,UK 2,IT 3,ROI”

### SHARED-DEF-0004 · Dorset request/response model semantics

Dorset input rows are capacity requests with action add or decommission. A decommission carries a negative add_gbps. The output allocates slots, ports and optics at each end and returns a status such as OK, NEEDS_LINE_CARD or RETURNED_TO_VIRTUAL_STOCK. Optics freed by decommissions can be reused by later adds in the same run. ^SHARED-DEF-0004

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Also relevant to:** [[CDN]], [[METRO]], [[PNT]], [[POP]], [[SC]]
- **Keys:** `dorset_input_run412`, `dorset_output_run412`
- **Tags:** #dorset #definition
- **Sources:**
    - Planning models: dorset_input_run412.csv (`sample_pack/05_models/dorset/dorset_input_run412.csv`) — “dorset_input columns: request_id, upgrade_id, ne_a, ne_b, add_gbps, date, action; output columns: ne, slot, ports, optic, new_hw, from_virtual_stock, status”

### SHARED-DEF-0005 · TG definition: dated bundle of planned changes

A TG (PlanNet Transition Group) is a dated bundle of planned changes in PlanNet, the network inventory of record. Planners use TGs to refer to scheduled change sets. ^SHARED-DEF-0005

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `TG`, `PlanNet`
- **Tags:** #glossary
- **Sources:**
    - [Confluence: BB-DOC Glossary](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163126704/BB-DOC+Glossary) — “TG | PlanNet Transition Group - dated bundle of planned changes”

### SHARED-DEF-0006 · Demand Forecast and NPA are cross-cutting teams, not domains

Demand Forecast (uChronia and Finance inputs) and NPA (monitoring, QoE, traffic engineering) are cross-cutting teams with their own wiki pages. They are not domains. Their knowledge should be filed under the domain it affects. ^SHARED-DEF-0006

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Tags:** #team:FCST #team:NPA #wiki-structure
- **Sources:**
    - [Confluence: BB-DOC NDSS Domains and Wiki Structure](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163158380/BB-DOC+NDSS+Domains+and+Wiki+Structure) — “Demand Forecast | uChronia, Finance inputs | Cross-cutting; NPA | Monitoring, QoE, traffic engineering | Cross-cutting”

### SHARED-DEF-0007 · Night's Watch scope and default thresholds

Night's Watch monitors link, port and BNG utilisation and cache hit ratio. Default thresholds are 85% utilisation for warning and 90% for critical (labelled PNT), and a cache hit ratio of 0.8. ^SHARED-DEF-0007

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Also relevant to:** [[CDN]], [[PNT]], [[POP]]
- **Keys:** `Night's Watch`
- **Tags:** #team:NPA #alerting #thresholds
- **Sources:**
    - [Confluence: BB-DOC-NPA Night's Watch and Kamara Alerting](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163118785/BB-DOC-NPA+Night's+Watch+and+Kamara+Alerting) — “Night's Watch | Link / port / BNG utilisation, cache hit ratio | util 85% warning, 90% critical (PNT); hit ratio 0.8”

### SHARED-DEF-0008 · USDP run 412 upgrade plan structure and scope

usdp_upgrade_plan_run412 is the USDP run 412 upgrade plan. It has 102 rows, and every row is a forecast threshold breach with a proposed action and a required-in-service date. The plan spans PNT (42), POP (22), CDN (19) and SuperCore (19) objects, with breach months from 2027-01 to 2029-12. ^SHARED-DEF-0008

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `run412`, `usdp_upgrade_plan_run412`
- **Tags:** #usdp #upgrade-plan #team:FCST
- **Sources:**
    - Planning models: usdp_upgrade_plan_run412.csv (`sample_pack/05_models/usdp/usdp_upgrade_plan_run412.csv`) — “102 rows; run_id 412 (1 distinct); breach true (1 distinct); domain PNT (42), POP (22), CDN (19), SUPERCORE (19)”

### SHARED-DEF-0009 · thresholds.yaml is the planning threshold source of truth

usdp/config/thresholds.yaml is the declared source of truth for per-domain planning thresholds and lead times. Other documents should be checked against it. Lead times: Metro 12, POP 16, SC 26, PNT 8 weeks. ^SHARED-DEF-0009

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Keys:** `thresholds.yaml`, `usdp`
- **Tags:** #source-of-truth
- **Sources:**
    - GitHub (company repos): thresholds.yaml (`sample_pack/07_repos/usdp/config/thresholds.yaml`) — “Source of truth for planning thresholds (v2.3...)”

### SHARED-DEF-0010 · Finance subscriber forecast units are month-end closing base

Values in FIN_SUBS_BP27_v3 are subscribers measured as the month-end closing base. They are not averages or gross adds. Align them with the period definition of any other subscriber source, such as weekly RADIUS actuals, before comparing. ^SHARED-DEF-0010

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `FIN_SUBS_BP27_v3`
- **Tags:** #units #subscriber-forecast #team:FCST
- **Sources:**
    - Business files: FIN_SUBS_BP27_v3.xlsx / README (`sample_pack/08_business_logic/finance/FIN_SUBS_BP27_v3.xlsx`) — “Units: subscribers, month-end closing base”

## Incidents and lessons

_None yet._

## Known issues and data quality

### SHARED-ISS-0001 · Duplicate reversed LAG row in dcim_interface_links

One Metro link, ma3.mrmer Bundle-Ether12 to ta1.bllon Bundle-Ether127, appears twice (ids 300007 and 300264) with the ends reversed. Anyone summing capacity or counting links by this table will double-count it. The correct count is 262 distinct links. ^SHARED-ISS-0001

- **Status:** proposed · **Confidence:** 0.83 · implicit
- **Keys:** `300007`, `300264`, `ma3.mrmer`, `ta1.bllon`, `NDSS-303`
- **Tags:** #data-quality #duplicate
- **Sources:**
    - PlanNet: dcim_interface_links.json (`sample_pack/01_plannet/dcim_interface_links.json`) — “Rows 300007 and 300264 both named LAG~ma3.mrmer:Bundle-Ether12~ta1.bllon:Bundle-Ether127 with ne_1/ne_2 swapped”
    - Jira: jira_ndss_issues_export.csv (`sample_pack/09_work_tracking/jira_ndss_issues_export.csv`) — “NDSS-303,Bug,PlanNet duplicate interface-link 300264 (dup of 300007),... Duplicate edge with swapped endpoints breaks topology graph.”

### SHARED-ISS-0002 · Software versions are mixed within roles

The estate runs four software versions. Within a single role and model, versions are mixed, for example ma, ta, bng, pr and pt. Only cdn-cache and ar-ws are uniformly on 24.3.R1. This is a software-standardisation and upgrade-risk consideration. ^SHARED-ISS-0002

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `7.9.2`, `7.11.2`, `24.2.11`, `24.3.R1`
- **Tags:** #software
- **Sources:**
    - PlanNet: dcim_nes.json (`sample_pack/01_plannet/dcim_nes.json`) — “software_version values: 7.9.2 (52), 7.11.2 (51), 24.2.11 (39), 24.3.R1 (24); 24.3.R1 only on cdn-cache and ar-ws”

### SHARED-ISS-0003 · Most alert rows lack duration and incident linkage

Only the 5 alerts from Nov-Dec 2026 have start/end windows, and only 3 carry linked_incident. The other 60 rows are single-value util_pct alerts with no duration or incident link, so they cannot be used for duration or incident analysis. ^SHARED-ISS-0003

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `nights_watch_kamara_alerts`
- **Tags:** #data-quality #team:NPA
- **Sources:**
    - Night's Watch alerts: nights_watch_kamara_alerts.jsonl (`sample_pack/04_logs/alerts/nights_watch_kamara_alerts.jsonl`) — “Only 3 of 65 rows have start/end and linked_incident; the other 62 have null start, end and incident.”

### SHARED-ISS-0004 · Alert severity inconsistent with value versus 85% threshold

Most util_pct alerts use an 85% threshold, but severity does not track the value. Info alerts occur at values above 85 (e.g. 87.9) while warnings occur at values below it (e.g. 70.1). Peer ports use 90%, session utilisation 95%, cache hit 0.8 and rebuffer 0.5. Severity on the bulk rows should not be used for prioritisation. ^SHARED-ISS-0004

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `NW-2026-09-21-1000`, `NW-2026-10-28-1001`, `ma2.crcro`, `ma2.chche`
- **Tags:** #alerting #threshold #team:NPA
- **Sources:**
    - Night's Watch alerts: nights_watch_kamara_alerts.jsonl (`sample_pack/04_logs/alerts/nights_watch_kamara_alerts.jsonl`) — “NW-2026-09-21-1000,nights_watch,info,PNT,ma2.crcro,,util_pct,85.8,85.0 ; NW-2026-10-28-1001,...,warning,METRO,ma2.chche,...,74.4,85.0”

### SHARED-ISS-0005 · Alert IDs carry future dates

Some alert IDs are dated 2026-12-21 to 2026-12-27, after the extract date of 2026-12-18. The timestamps are probably synthetic or wrongly encoded, which undermines trust in the alert dates. ^SHARED-ISS-0005

- **Status:** proposed · **Confidence:** 0.55 · implicit
- **Keys:** `NW-2026-12-23-1009`, `NW-2026-12-27-1044`, `NW-2026-12-26-1050`, `ma3.wdwat`, `ma2.sosol`
- **Tags:** #data-quality #team:NPA
- **Sources:**
    - Night's Watch alerts: nights_watch_kamara_alerts.jsonl (`sample_pack/04_logs/alerts/nights_watch_kamara_alerts.jsonl`) — “NW-2026-12-23-1009 ... ma3.wdwat; NW-2026-12-27-1044 ... ma2.sosol (current date 2026-12-18)”

### SHARED-ISS-0006 · Alert domain labels mismatch device roles

The alert domain label often does not match the device role. For example, bng0.ldlee is labelled CDN, the cache cdn-cache-03.thlon is labelled METRO and ma2 metro devices are labelled SUPERCORE, POP or PNT. The domain also uses SUPERCORE where the catalogue uses SC. Do not route alerts by the domain field alone. ^SHARED-ISS-0006

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `cdn-cache-03.thlon`, `bng0.ldlee`, `ma2.alalt`
- **Tags:** #data-quality #taxonomy #team:NPA
- **Sources:**
    - Night's Watch alerts: nights_watch_kamara_alerts.jsonl (`sample_pack/04_logs/alerts/nights_watch_kamara_alerts.jsonl`) — “domain SUPERCORE (10) vs hint SC; NW-2026-12-26-1050,...,METRO,cdn-cache-03.thlon; NW-2026-09-04-1005,...,CDN,bng0.ldlee”

### SHARED-ISS-0007 · Future-dated and duplicate incident records

Some incidents have opened_at dates after the export date of 2026-12-18, for example INC0871317 on 2026-12-28 and INC0865739 on 2026-12-20. Some of these are already Closed or Resolved. The number INC0875095 appears twice, on different CIs. The timestamps and key uniqueness are unreliable. ^SHARED-ISS-0007

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `INC0871317`, `INC0865739`, `INC0875095`, `INC0865730`, `INC0863327`, `INC0866832`
- **Tags:** #data-quality
- **Sources:**
    - ITSM (Spark): spark_incidents_export.csv (`sample_pack/04_logs/itsm/spark_incidents_export.csv`) — “opened_at range 2026-06-02 .. 2026-12-28 with current date 2026-12-18; e.g. INC0871317 opened 2026-12-28, INC0865739 2026-12-20; duplicate number INC0875095 (140 distinct of 141)”

### SHARED-ISS-0008 · Many BGP and interface Up events with no Down counterparts shown

The top templates include about 1050 BGP neighbor Up and 1029 interface line-protocol Up events over five days, with no matching Down events among them. This pattern suggests synthetic or incomplete logging, or very high flap and recovery rates. It should not be read as evidence of instability without checking the Down messages. ^SHARED-ISS-0008

- **Status:** approved · **Confidence:** 0.35 · implicit
- **Tags:** #syslog #data-quality #team:NPA
- **Verified by:** @itl609 (PR #3)
- **Sources:**
    - Logs: network_syslog_20261120_20261124.log (`sample_pack/04_logs/syslog/network_syslog_20261120_20261124.log`) — “1050 %ROUTING-BGP-#-ADJCHANGE : neighbor # Up; 1029 Line protocol ... changed state to Up”

### SHARED-ISS-0009 · Duplicate interface-links from swapped ends: dedupe on sorted endpoints

Duplicate interface-links come from a PlanNet load with swapped ends. Raise the problem with the PlanNet team, and dedupe on sorted endpoints. ^SHARED-ISS-0009

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Tags:** #plannet #data-quality #dedupe
- **Sources:**
    - [Confluence: BB-DOC-OPS uSDP Weekly Run Runbook](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163102947/BB-DOC-OPS+uSDP+Weekly+Run+Runbook) — “Duplicate interface-link | PlanNet load with swapped ends | Raise with PlanNet team; dedupe on sorted endpoints”

### SHARED-ISS-0010 · dcim_nes timestamps are bulk-load values, so not usable for change history

Every row has the same created and last_updated timestamp, which suggests a bulk load. dtg is always null. These timestamps cannot be used to date individual device changes. ^SHARED-ISS-0010

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `dcim_nes`
- **Tags:** #data-quality
- **Sources:**
    - PlanNet: dcim_nes.json (`sample_pack/01_plannet/dcim_nes.json`) — “created range 2024-03-01 09:00:00 only; last_updated 2026-12-01 03:12:44 only; dtg and _dq_note all null”

### SHARED-ISS-0011 · PlanNet NEs with null site excluded from topology graph

Network elements with a null site are excluded from the topology graph by extract_plannet, so any links or capacity attached to them silently drop out of downstream planning. NE id 20018 was excluded in the 2026-11-30 run. ^SHARED-ISS-0011

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `NE 20018`, `usdp_uk_weekly`, `extract_plannet`
- **Tags:** #data-quality #plannet #topology
- **Sources:**
    - Logs: usdp_uk_weekly__extract_plannet__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__extract_plannet__2026-11-30.log`) — “NE id 20018 has null site; excluded from topology graph”

### SHARED-ISS-0012 · Spark incident export lacks resolution and change linkage for almost all rows

In this export, resolved_at, related_change, problem and close_notes are populated only for INC0874412. 140 other incidents, including 66 Closed and 46 Resolved, have no resolution time or links. Incident-to-change correlation and MTTR cannot be derived from this export. ^SHARED-ISS-0012

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Keys:** `INC0874412`
- **Tags:** #data-quality #itsm
- **Sources:**
    - ITSM (Spark): spark_incidents_export.csv (`sample_pack/04_logs/itsm/spark_incidents_export.csv`) — “140 of 141 rows have null resolved_at, related_change and problem; only INC0874412 has CHG, PRB and close_notes populated”

### SHARED-ISS-0013 · Plans built on run 409 overstate 2028 demand by about 2%

Finance v3 lowered the 2028 closing subscriber base by about 2% compared with v2. Any capacity plan built on superseded run 409 overstates 2028 demand and should be rebased on run 412. ^SHARED-ISS-0013

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `409`, `412`, `FIN_SUBS_BP27_v3`
- **Tags:** #team:FCST #rebase-risk
- **Sources:**
    - [Confluence: BB-DOC-FC uChronia Demand Forecast Methodology](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163095028/BB-DOC-FC+uChronia+Demand+Forecast+Methodology) — “WARNING: Finance v3 reduced the 2028 closing base about 2% vs v2. Plans built on run 409 overstate 2028 demand.”

### SHARED-ISS-0015 · Sauron client does not paginate; large tables may be truncated

The client returns only the first page of 'results' and does not follow pagination links. It also has no retries. Large Sauron tables may be silently truncated if the API paginates. ^SHARED-ISS-0015

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `get_table`
- **Tags:** #sauron #data-quality #pagination
- **Sources:**
    - GitHub (company repos): sauron_client.py (`sample_pack/07_repos/usdp/usdp/common/sauron_client.py`) — “r.raise_for_status(); return r.json()["results"]”

## Contradictions under review

_None._

## Open questions for reviewers

_None._

## Answered questions

- **Q-SHARED-0001**: Is this new or a duplicate of SHARED-FACT-0003? Run 412 is approved base scenario; use group_run_id_mapping
    - **Answer** (@itl609 (PR #3)): New. SHARED-PRAC-0008 is a practice (always pick the run from group_run_id_mapping), while SHARED-FACT-0003 is the fact that run 412 is approved. Keep both.
- **Q-SHARED-0002**: Is this new or a duplicate of PNT-REL-0001? Spark incident export lacks resolution and change linkage for almost all rows
    - **Answer** (@itl609 (PR #3)): New, not a duplicate of PNT-REL-0001. It is a data-quality issue with the Spark incident export, so it belongs in SHARED.
- **Q-SHARED-0003**: Is this new or a duplicate of SHARED-PRAC-0003? DAG tasks are placeholder no-ops in this file
    - **Answer** (@itl609 (PR #3)): Duplicate of SHARED-PRAC-0003.
- **Q-SHARED-0004**: Is this new or a duplicate of SHARED-REL-0004? Sauron client does not paginate; large tables may be truncated
    - **Answer** (@itl609 (PR #3)): New and correct. The Sauron client does not paginate, so large tables can be truncated. Keep it.
- **Q-SHARED-0005**: Please confirm SHARED-FACT-0001:
    - **Answer** (@itl609 (PR #3)): SHARED-FACT-0001 has an empty statement, so it can't be confirmed.
- **Q-SHARED-0006**: Please confirm SHARED-ISS-0008: The top templates include about 1050 BGP neighbor Up and 1029 interface line-protocol Up events over five days, with no matching Down events among them. This pattern suggests synthetic or incomplete logging, or very high flap and recovery rates. It should not be read as evidence of instability without checking the Down messages.
    - **Answer** (@itl609 (PR #3)): Confirmed. It is an artefact of the synthetic or partial syslog export, not instability. The Down messages are not in the top templates.
- **Q-SHARED-0007**: Is the reversed duplicate row 300264 (ma3.mrmer to ta1.bllon) a deliberate bidirectional record or a load error that should be removed?
    - **Answer** (@itl609 (PR #3)): Load error. Interface-link 300264 duplicates 300007 with the endpoints swapped (NDSS-303). Remove it, and dedupe interface-links on sorted endpoints.
- **Q-SHARED-0008**: What do atg and dtg mean in DCIM, and why is sc2.thlon on atg 57 while every other device is on atg 2?
    - **Answer** (@itl609 (PR #3)): atg is the transition group that brings a device into service, and dtg is the one that decommissions it. TG id 2 is the "Default Start Transition" baseline, so every live device has atg 2. sc2.thlon is a planned device that arrives with TG id 57 (TG0457, SC Refresh THLON Wave 1, 2027-12-06).
- **Q-SHARED-0009**: Should ma2.gfgui have a site assigned, and which one?
    - **Answer** (@itl609 (PR #3)): Yes. ma2.gfgui (NE 20018) should be at site GFGUI (id 123), like ma3.gfgui. The null site is a PlanNet data-quality defect; raise it with the PlanNet team.
- **Q-SHARED-0010**: Are the IT and ROI regions in scope for NDSS capacity planning, or is planning restricted to UK region id 1?
    - **Answer** (@itl609 (PR #3)): NDSS capacity planning covers the UK only (region id 1). IT and ROI exist in PlanNet but are out of scope for now. (sample)
- **Q-SHARED-0011**: Is the high scenario (run 413) used for any planning outputs? Downstream tables only appear to exist for run 412.
    - **Answer** (@itl609 (PR #3)): Run 413 (BP27_HIGH_v3) is used only for sensitivity checks. Upgrade plans and downstream tables are built from the base run 412 only.
- **Q-SHARED-0012**: Are the four BT switches with two cablelinks each (e.g. BTSWCLB82 on GEA-CL-CLBER-005 and -007) genuine parallel links, or duplicated switch assignments?
    - **Answer** (@itl609 (PR #3)): Genuine parallel links, not duplicated assignments. Same answer as Q-METRO-0014.
- **Q-SHARED-0013**: Is _run_id=412 still the current forecast run for the CLBER panel, or should the dashboard select the latest run?
    - **Answer** (@itl609 (PR #3)): Run 412 is current today, but the CLBER panel should not hard-code it. Select the latest approved base run from group_run_id_mapping.

## Rejected by reviewers

Kept so the agents do not propose them again.

- ~~SHARED-FACT-0001 · ~~ (rejected by @itl609 (PR #3))
- ~~SHARED-ISS-0014 · DAG tasks are placeholder no-ops in this file~~ (rejected by @itl609 (PR #3))

## Reviewer rulings

Rules the agents follow in every run.

- **R-0010**: Metro GEA cablelink upgrades trigger at 80% forecast utilisation (thresholds.yaml, PF-2026-031). Any source that still says 70% is stale. _(@itl609 (PR #3))_
- **R-0025**: Peering and transit peer ports are upgraded at 70% peak utilisation by adding one 100G LAG member. _(@itl609 (PR #3))_
- **R-0029**: SuperCore has two capacity rules: SC-LINK-70 (steady state 70%) and SC-SRLG-N1 (no link above 100% after any single SRLG failure). Never merge them. _(@itl609 (PR #3))_
- **R-0033**: Always choose the forecast run from group_run_id_mapping: the latest run with status approved and scenario base. Never hard-code a run id. _(@itl609 (PR #3))_
- **R-0034**: Planning scope is the UK (region id 1) unless a reviewer says otherwise. _(@itl609 (PR #3))_

## Change log

- `run-20261218-1610`: updated 3
- `run-20261218-1236`: added 65
