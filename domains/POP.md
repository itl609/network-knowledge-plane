---
type: domain
title: Point of Presence (TA, BNG, PR, AR at PoP sites)
description: 'Reviewed knowledge for the POP domain: facts, rules, practices, decisions, issues.'
domain: POP
tags:
- domain/POP
status: draft
entry_count: 24
open_questions: 0
generated:
  by: nkp/0.1
  at: '2026-12-18T16:10:43Z'
sources:
- resource: kb/POP.jsonl
  title: Machine-readable entries
---

# POP · Point of Presence (TA, BNG, PR, AR at PoP sites)

> [!summary]
> The POP domain covers TA switches, BNGs, PoP routers and the wholesale aggregation router at 8 UK PoPs, and its weekly planning runs after Metro GEA planning. The main rules are a 75% peak utilisation trigger that adds one 400G LAG member, an 85% BNG session utilisation trigger (against a flat 64,000 licence) that leads to adding a BNG or licence, and an N-1 rule that post-failure utilisation must not exceed 100%. The current risks are concentrated at THLON: bng1.thlon averages 89.2% session utilisation, peaked at 98.3% on 2026-11-22, and is forecast at 88.35% in 2027-01 under UPG-POP-0102, while bng0.thlon averages 60.2%. The N-1 test for ta1.thlon->pr1.thlon fails at 1.31 utilisation against a 1.0 limit, and UPG-POP-0039 (pr0.thlon to ta0.thlon, forecast 87.6%) is flagged LATE because its 2026-10-01 need date is past while CHG0331455 and TG0461 are dated 2027-04-12. One item is unresolved: the failing THLON N-1 test could indicate either a real resilience gap or a defect in the test. CPU and PPPoE failures do not track session load, so the session licence is the binding constraint on BNGs, and most entries in this domain are still at proposed status.

## Key facts and relationships

### POP-FACT-0001 · CPU and PPPoE failures do not track session utilisation

Peak CPU never exceeds 55% on any BNG. PPPoE setup failures are low (0-10 per day) and similar across BNGs, including the hot bng1.thlon. In this data, session licence count is the binding constraint rather than CPU. The uniform 55.0 ceiling looks synthetic or capped. ^POP-FACT-0001

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `cpu_peak_pct`, `pppoe_setup_failures`, `bng1.thlon`
- **Tags:** #data-quality #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_pop_bng_sessions_daily.csv (`sample_pack/03_metrics/bng/uk_pop_bng_sessions_daily.csv`) — “cpu_peak_pct range 25.0 .. 55.0; max cpu per BNG is 54.5-55.0 for all 16”

### POP-FACT-0002 · bng1.thlon session overload and pr0-ta0 thlon link breach

bng1.thlon breached the 95% session utilisation threshold at 98.3% for about 86 minutes on 2026-11-22, the day after INC0874412, with no linked incident. The pr0.thlon to ta0.thlon link hit 86.4% on 2026-12-03 for 75 minutes. Both are warnings at thlon. ^POP-FACT-0002

- **Status:** proposed · **Confidence:** 0.60 · explicit
- **Keys:** `bng1.thlon`, `pr0.thlon`, `ta0.thlon`, `NW-2026-11-22-0103`, `NW-2026-12-03-0007`, `INC0874412`
- **Tags:** #bng #thlon #team:NPA
- **Sources:**
    - Night's Watch alerts: nights_watch_kamara_alerts.jsonl (`sample_pack/04_logs/alerts/nights_watch_kamara_alerts.jsonl`) — “NW-2026-11-22-0103,...,POP,bng1.thlon,,session_util_pct,98.3,95.0,2026-11-22 21:14,2026-11-22 22:40; NW-2026-12-03-0007 pr0.thlon<->ta0.thlon 86.4 vs 85.0”

### POP-FACT-0003 · UPG-POP-0039 Dorset request fits existing hardware

Dorset run412 handles one POP request, DR-0002. It adds 400G between ta0.thlon and pr0.thlon on 2027-04-12 using one QDD-400G-ZR-S in slot 0/6, port 0/6/0/30. It needs no new hardware and has status OK. ^POP-FACT-0003

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `UPG-POP-0039`, `DR-0002`, `ta0.thlon`, `pr0.thlon`, `QDD-400G-ZR-`
- **Tags:** #dorset
- **Sources:**
    - Planning models: dorset_input_run412.csv (`sample_pack/05_models/dorset/dorset_input_run412.csv`) — “DR-0002,UPG-POP-0039,ta0.thlon,pr0.thlon,400,2027-04-12,add; output DR-0002 ta0.thlon 0/6 QDD-400G-ZR-S OK”

### POP-REL-0001 · POP planning depends on Metro GEA planning; other domains do not

POP planning runs only after Metro GEA planning, so it consumes Metro planning outputs. The SC, CDN and PNT planning tasks do not depend on Metro planning in the DAG. ^POP-REL-0001

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Keys:** `metro_gea_planning`, `pop_planning`
- **Tags:** #pipeline #dependency
- **Sources:**
    - GitHub (company repos): usdp_uk_weekly.py (`sample_pack/07_repos/usdp/dags/usdp_uk_weekly.py`) — “tasks["metro_gea_planning"] >> tasks["pop_planning"]”

### POP-REL-0002 · Metro MAs dual-home to ta0/ta1 with 50/50 demand split

Each Metro aggregation (MA) node homes dual to ta0 and ta1 at its parent PoP, as recorded in group_metro_topology_edge. In normal state its demand is split 50/50 between the two TAs when Metro traffic is aggregated to TA. ^POP-REL-0002

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `group_metro_topology_edge`, `ta0`, `ta1`
- **Tags:** #metro-to-pop #aggregation
- **Sources:**
    - GitHub (company repos): planning.py (`sample_pack/07_repos/usdp/usdp/domains/pop/planning.py`) — “Each MA homes dual to ta0/ta1 at its parent PoP (group_metro_topology_edge). Demand is split 50/50 in normal state.”

### POP-REL-0003 · THLON BNG pair is badly imbalanced

The two THLON BNGs are very unevenly loaded: bng0.thlon averages 60.2% and bng1.thlon averages 89.2%. Rebalancing subscribers between them could defer a licence or hardware upgrade at THLON. ^POP-REL-0003

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `bng0.thlon`, `bng1.thlon`, `THLON`
- **Tags:** #load-balancing #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_pop_bng_sessions_daily.csv (`sample_pack/03_metrics/bng/uk_pop_bng_sessions_daily.csv`) — “bng0.thlon avg 60.2% vs bng1.thlon avg 89.2%, both at THLON”

### POP-REL-0004 · CHG0331455 implements UPG-POP-0039 bundle augment on ta0.thlon-pr0.thlon

CHG0331455 is a Normal, Scheduled, Low-risk change planned for 2027-04-12 00:00-05:00. It adds 1x400G to Bundle-Ether114 between ta0.thlon and pr0.thlon. It implements upgrade UPG-POP-0039 and is linked to TG0461. ^POP-REL-0004

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `CHG0331455`, `ta0.thlon`, `pr0.thlon`, `Bundle-Ether114`, `UPG-POP-0039`, `TG0461`
- **Tags:** #change #upgrade
- **Sources:**
    - ITSM (Spark): spark_changes_export.csv (`sample_pack/04_logs/itsm/spark_changes_export.csv`) — “CHG0331455,Normal,Scheduled,2027-04-12 00:00:00,2027-04-12 05:00:00,ta0.thlon,Augment ta0.thlon-pr0.thlon Bundle-Ether114 +1x400G (UPG-POP-0039),Low,TG0461”

## Rules, thresholds and policies

### POP-RULE-0001 · POP-LINK-75 LAG augment trigger at 75% peak utilisation

For TA->PR, TA->BNG and BNG->PR LAGs, peak utilisation at or above 75% triggers an augment of one additional 400G member (AUGMENT_LAG_+1x400G). ^POP-RULE-0001

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `POP-LINK-75`
- **Tags:** #planning-rule #lag
- **Sources:**
    - [Confluence: BB-DOC-POP Planning and Resilience Rules](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163047514/BB-DOC-POP+Planning+and+Resilience+Rules) — “POP-LINK-75 | TA->PR, TA->BNG, BNG->PR LAG | peak util >= 75% | AUGMENT_LAG_+1x400G”

### POP-RULE-0002 · POP planning thresholds

POP planning thresholds: link utilisation 0.75, BNG session utilisation 0.85, N-1 resilience, 16-week lead time. ^POP-RULE-0002

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `thresholds.yaml`
- **Tags:** #threshold
- **Sources:**
    - GitHub (company repos): thresholds.yaml (`sample_pack/07_repos/usdp/config/thresholds.yaml`) — “pop: link_util: 0.75 bng_session_util: 0.85 resilience: n_minus_1 lead_time_weeks: 16”

### POP-RULE-0003 · BNG session utilisation threshold of 0.85 triggers add BNG or licence

A BNG needs action when its forecast session utilisation is 0.85 or higher (threshold bng_session_util from the pop thresholds config). The resulting action is ADD_BNG_OR_LICENCE, meaning add a BNG or session licence. ^POP-RULE-0003

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `bng_session_util`, `ADD_BNG_OR_LICENCE`
- **Tags:** #threshold #bng
- **Sources:**
    - GitHub (company repos): planning.py (`sample_pack/07_repos/usdp/usdp/domains/pop/planning.py`) — “th = load_thresholds()["pop"]["bng_session_util"] # 0.85 ... return sessions_forecast[sessions_forecast.session_util >= th] # -> ADD_BNG_OR_LICENCE”

### POP-RULE-0004 · POP-N1: PoP TA N-1 post-failure utilisation must not exceed 100%

Rule POP-N1 requires that after failing any one TA at a site, all load moves to the surviving TA->PR path and post-failure utilisation must stay at or below 1.0 (100%). ^POP-RULE-0004

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `POP-N1`
- **Tags:** #n-1 #resilience
- **Sources:**
    - GitHub (company repos): planning.py (`sample_pack/07_repos/usdp/usdp/domains/pop/planning.py`) — “Post-failure util must stay <= 1.0 (rule POP-N1).”
    - GitHub (company repos): planning.py (`sample_pack/07_repos/usdp/usdp/domains/pop/planning.py`) — “results[(failed, u, v)] = (d["load"] + graph.nodes[failed]["load"]) / d["capacity"]”

### POP-RULE-0005 · N-1 rule: post-failure utilisation must not exceed 1.0

The test name suggests the planning rule that, when any single element at the thlon PoP fails, post-failure utilisation on surviving links must stay at or below 1.0, that is 100% of capacity. The CI test enforces this rule. ^POP-RULE-0005

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `test_n_minus_1_thlon_within_limits`
- **Tags:** #n-1 #rule
- **Sources:**
    - Logs: concourse_usdp-ci_build_1873.log (`sample_pack/04_logs/ci/concourse_usdp-ci_build_1873.log`) — “test_n_minus_1_thlon_within_limits”

### POP-RULE-0006 · TA LAG members planned at 400G

The Dorset planning rules set the TA (PoP aggregation) LAG member rate to 400G. No maximum member count is defined for TA. ^POP-RULE-0006

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `templates.json`
- **Tags:** #lag #dorset #TA
- **Sources:**
    - GitHub (company repos): templates.json (`sample_pack/07_repos/dorset/templates.json`) — “"TA": {"lag_member_rate": "400G"}”

### POP-RULE-0007 · BNG session utilisation upgrade threshold is 85%; bng1.thlon planned under UPG-POP-0102

A BNG session licence upgrade is triggered at 85% session utilisation of the licence (thresholds.yaml pop.bng_session_util 0.85). bng1.thlon is already planned under UPG-POP-0102 in run 412, with a forecast of 88.35% in 2027-01; it peaked at 98% on 2026-11-22. ^POP-RULE-0007

- **Status:** approved · **Confidence:** 0.95 · explicit
- **Keys:** `UPG-POP-0102`, `bng1.thlon`
- **Verified by:** @itl609 (PR #3)
- **Sources:**
    - reviewer: Answer to Q-POP-0002 (`@itl609 (PR #3)`) — “85% of the session licence (thresholds.yaml pop.bng_session_util 0.85). bng1.thlon is already planned under UPG-POP-0102 in run 412 (88.35% forecast in 2027-01; it peaked at 98% on 2026-11-22).”

## Work practices and procedures

### POP-PRAC-0001 · POP planning aggregates Metro demand to TA uplinks, then runs checks

The weekly pop_planning task of the usdp_uk_weekly DAG (02:00 UTC schedule) first aggregates Metro demand onto TA uplinks. It then runs upgrade-need date checks against TG dates, BNG session utilisation checks and N-1 resilience checks. ^POP-PRAC-0001

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Tags:** #usdp_uk_weekly #pipeline
- **Sources:**
    - Logs: usdp_uk_weekly__pop_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__pop_planning__2026-11-30.log`) — “Aggregating Metro demand to TA uplinks”

## Decisions

_None yet._

## Data sources and definitions

### POP-DEF-0001 · uk_pop_bng_sessions_daily definition: session utilisation against a flat 64k licence

The table holds one row per BNG per day, covering 16 BNGs at 8 sites. session_util_pct is the daily peak active PPPoE sessions divided by the licence cap, which is 64,000 on every BNG. Use it to judge licence headroom, not throughput capacity. ^POP-DEF-0001

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `session_util_pct`, `session_licence_cap`, `active_sessions_peak`
- **Tags:** #metric-definition #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_pop_bng_sessions_daily.csv (`sample_pack/03_metrics/bng/uk_pop_bng_sessions_daily.csv`) — “session_licence_cap: 1 distinct; range 64000 .. 64000; session_util_pct = active_sessions_peak / cap”

### POP-DEF-0002 · POP capacity sources: SNMP link peak daily and BNG sessions daily

PoP link capacity is tracked from daily peak utilisation in uk_pop_snmp_link_peak_daily, keyed by the ne1/ne2 device pair (here the THLON TA to PR link). BNG capacity is tracked separately as session_util_pct per BNG in uk_pop_bng_sessions_daily. ^POP-DEF-0002

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `uk_pop_snmp_link_peak_daily`, `uk_pop_bng_sessions_daily`, `pr0.thlon`, `ta0.thlon`
- **Tags:** #tables
- **Sources:**
    - Grafana: ndss_capacity_overview_dashboard.json (`sample_pack/03_metrics/grafana/ndss_capacity_overview_dashboard.json`) — “SELECT date, peak_util_pct FROM uk_pop_snmp_link_peak_daily WHERE ne1='pr0.thlon' AND ne2='ta0.thlon'”

### POP-DEF-0003 · PoP domain scope: device roles at 8 UK PoPs

The PoP domain covers TA switches (ta0/ta1), BNGs (bng0/bng1), PoP routers (pr0/pr1) and the wholesale aggregation router (ar0-ws) at each of 8 UK PoPs: THLON, BLLON, EQMNC, TCBIR, PLEDI, BRBRI, LDLEE and GSGLA. ^POP-DEF-0003

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `THLON`, `BLLON`, `EQMNC`, `TCBIR`, `PLEDI`, `BRBRI`, `LDLEE`, `GSGLA`
- **Tags:** #scope #pop
- **Sources:**
    - [Confluence: BB-DOC-POP PoP Domain Overview](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163007919/BB-DOC-POP+PoP+Domain+Overview) — “PoP covers TA switches (ta0/ta1), BNGs (bng0/bng1), PoP routers (pr0/pr1) and the wholesale aggregation router (ar0-ws) at each of 8 UK PoPs: THLON, BLLON, EQMNC, TCBIR, PLEDI, BRBRI, LDLEE, GSGLA.”

## Incidents and lessons

_None yet._

## Known issues and data quality

### POP-ISS-0001 · N-1 resilience test fails for ta1.thlon->pr1.thlon (util 1.31)

In usdp-ci build 1873, the POP resilience test test_n_minus_1_thlon_within_limits failed. After an N-1 failure, the ta1.thlon->pr1.thlon link is predicted to run at 1.31 utilisation against a limit of 1.0. That is a possible capacity risk at the thlon PoP. ^POP-ISS-0001

- **Status:** proposed · **Confidence:** 0.83 · explicit
- **Keys:** `ta1.thlon`, `pr1.thlon`, `test_n_minus_1_thlon_within_limits`, `concourse_usdp-ci_build_1873`, `ta0.thlon`, `NDSS-301`, `UPG-POP-0039`, `TG0461`
- **Tags:** #n-1 #resilience #ci
- **Sources:**
    - Logs: concourse_usdp-ci_build_1873.log (`sample_pack/04_logs/ci/concourse_usdp-ci_build_1873.log`) — “AssertionError: ta1.thlon->pr1.thlon post-failure util 1.31 > 1.0”
    - Logs: usdp_uk_weekly__pop_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__pop_planning__2026-11-30.log`) — “N-1 resilience check: ta0.thlon failure pushes ta1.thlon->pr1.thlon to 131% - FAIL”
    - Jira: jira_ndss_issues_export.csv (`sample_pack/09_work_tracking/jira_ndss_issues_export.csv`) — “NDSS-301,Story,Fix N-1 resilience failure at THLON (ta1->pr1 131%),POP,To Do,... Concourse build 1873 failing test_n_minus_1_thlon_within_limits; UPG-POP-0039 marked LATE vs TG0461.”

### POP-ISS-0002 · UPG-POP-0039 flagged LATE: need date 2026-10-01 vs TG0461 2027-04-12

The usdp_uk_weekly pop_planning run of 2026-11-30 flagged UPG-POP-0039 as LATE. Its required_in_service date of 2026-10-01 is already past, while the TG0461 date is 2027-04-12, so delivery lags the need by about six months. ^POP-ISS-0002

- **Status:** proposed · **Confidence:** 0.85 · explicit · **Since:** 2026-11-30
- **Keys:** `UPG-POP-0039`, `TG0461`
- **Tags:** #late-upgrade #usdp_uk_weekly
- **Sources:**
    - Logs: usdp_uk_weekly__pop_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__pop_planning__2026-11-30.log`) — “UPG-POP-0039 required_in_service 2026-10-01 is in the past (TG0461 date 2027-04-12) - flag LATE”

### POP-ISS-0003 · bng1.thlon is the session-licence hotspot (93% peak)

bng1.thlon is the only BNG above 80% of its 64,000 session licence. It averages 89.2% and peaked at 93.45% (59,805 sessions). It was above 80% on all 182 days from 2026-06-15 to 2026-12-13 and above 90% on 64 days. The next highest BNG, bng1.brbri, peaked at 79.69%. ^POP-ISS-0003

- **Status:** proposed · **Confidence:** 0.90 · implicit · **Since:** 2026-06-15
- **Keys:** `bng1.thlon`, `bng0.thlon`, `THLON`, `uk_pop_bng_sessions_daily`, `bng1.brbri`
- **Tags:** #session-licence #capacity #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_pop_bng_sessions_daily.csv (`sample_pack/03_metrics/bng/uk_pop_bng_sessions_daily.csv`) — “SQL grouped by bng: bng1.thlon avg_util 89.2, max 93.45, max sessions 59805, d80=182, d90=64 of 182 days; next highest bng1.brbri max 79.69”

### POP-ISS-0004 · bng1.thlon session utilisation forecast breaches 85% in January 2027

The forecast BNG session utilisation for bng1.thlon is 88.35% in 2027-01, above the 85% threshold, and this triggered upgrade UPG-POP-0102. This implies 85% is the BNG session utilisation planning trigger. ^POP-ISS-0004

- **Status:** proposed · **Confidence:** 0.85 · explicit · **Since:** 2026-11-30
- **Keys:** `UPG-POP-0102`, `bng1.thlon`
- **Tags:** #bng #threshold #team:FCST
- **Sources:**
    - Logs: usdp_uk_weekly__pop_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__pop_planning__2026-11-30.log`) — “UPG-POP-0102 bng1.thlon session util forecast 88.35% > 85% in 2027-01”

### POP-ISS-0005 · Thlon PoP items already overdue and well above threshold

The most urgent items in run 412 are both at Thornton (thlon) PoP. UPG-POP-0039, the pr0.thlon to ta0.thlon LAG, is forecast at 87.6% against a 75% threshold in 2027-01. UPG-POP-0102, bng1.thlon, is at 88.35% session utilisation against 85% of 64000 sessions. Both are required in service by 2026-10-01, which is already past, and UPG-POP-0039 is linked to TG0461. ^POP-ISS-0005

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `UPG-POP-0039`, `UPG-POP-0102`, `TG0461`, `pr0.thlon`, `bng1.thlon`, `ta0.thlon`
- **Tags:** #urgent #overdue
- **Sources:**
    - Planning models: usdp_upgrade_plan_run412.csv (`sample_pack/05_models/usdp/usdp_upgrade_plan_run412.csv`) — “UPG-POP-0039,LAG~pr0.thlon:Bundle-Ether49~ta0.thlon:Bundle-Ether114,...,2027-01-01,87.6,1200,...,2026-10-01,TG0461; UPG-POP-0102,bng1.thlon,...,88.35,64000,sessions,85,...,2026-10-01”

### POP-ISS-0006 · THLON PoP N-1 resilience test added and failing

An N-1 resilience test for the THLON PoP was added to USDP on 2026-11-28. The commit message says the test is currently failing, which indicates a possible N-1 resilience gap at THLON or a defect in the test. ^POP-ISS-0006

- **Status:** proposed · **Confidence:** 0.80 · explicit · **Since:** 2026-11-28
- **Keys:** `THLON`, `9c1e2a7`
- **Tags:** #N-1 #resilience
- **Sources:**
    - GitHub (company repos): GIT_LOG.txt (`sample_pack/07_repos/usdp/GIT_LOG.txt`) — “commit 9c1e2a7 2026-11-28 core-modelling pop: add N-1 resilience test for THLON (currently failing)”

## Contradictions under review

_None._

## Open questions for reviewers

_None._

## Answered questions

- **Q-POP-0001**: Is this new or a duplicate of POP-ISS-0002? UPG-POP-0039 Dorset request fits existing hardware
    - **Answer** (@itl609 (PR #3)): New, not a duplicate. POP-ISS-0002 is about UPG-POP-0039 being late (needed in service 2026-10-01, TG0461 dated 2027-04-12). POP-FACT-0003 records that Dorset fits the request on existing hardware. Keep both.
- **Q-POP-0002**: What session-utilisation threshold triggers a BNG licence or capacity upgrade in POP planning (e.g. 80%), and is an upgrade or rebalance already planned for bng1.thlon?
    - **Answer** (@itl609 (PR #3)): 85% of the session licence (thresholds.yaml pop.bng_session_util 0.85). bng1.thlon is already planned under UPG-POP-0102 in run 412 (88.35% forecast in 2027-01; it peaked at 98% on 2026-11-22). → [[POP#^POP-RULE-0007|POP-RULE-0007]]

## Change log

- `run-20261218-1610`: added 1
- `run-20261218-1236`: added 23
