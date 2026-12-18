---
type: domain
title: Peering and Transit (PNI, IXP, transit contracts)
description: 'Reviewed knowledge for the PNT domain: facts, rules, practices, decisions, issues.'
domain: PNT
tags:
- domain/PNT
status: draft
entry_count: 36
open_questions: 27
generated:
  by: nkp/0.1
  at: '2026-12-18T12:10:58Z'
sources:
- resource: kb/PNT.jsonl
  title: Machine-readable entries
---

# PNT · Peering and Transit (PNI, IXP, transit contracts)

> [!summary]
> The P&T domain covers pt0/pt1 peering and transit routers at THLON, BLLON and EQMNC, with 59 circuits: 44 PNIs, 12 IP transit and 3 IXP ports, plus transit from Telia Carrier, Lumen and Vodafone Transit. Key rules are PNT-PORT-70, which adds a 100G member when peak utilisation reaches 70%, PNT-SPILL-90, which requires the transit port receiving spilled traffic to stay at or below 90% after a PNI loss, and a LAG limit of 8 x 100G members (800G). Transit is billed at monthly p95 against per-circuit commits, and every transit port's p95 exceeds its commit. The main current risk comes from INC0874412, where loss of BLLON CDN offload pushed Telia port PP-0003 to about 96.8% and p95 to 360.04G against a 50G commit, with the November overage awaiting Commercial review. Telia is the first or only spill target for Netflix, Meta and SkyCDN origin, so a Telia failure would hit several failover cases at once, and pt0/pt1 pairs are often asymmetric in capacity. The plan forecasts 41 of 59 peer ports breaching 70% between 2028-01 and 2029-12, with margins as small as 70.01 to 70.75%, and one PT-SC link breaching in 2029-12. The failover matrix is hardcoded, marked synthetic and covers only 5 peers, so its results may not reflect real routing policy or contracts, and all entries are still proposed.

## Key facts and relationships

### PNT-FACT-0001 · PNT circuit estate composition and site footprint

The PlanNet circuit register holds 59 PNT circuits: 44 Private Peering (PNIs), 12 IP Transit and 3 IXP ports. All terminate on pt0/pt1 peering routers at three sites: THLON, BLLON and EQMNC. Transit and most PNIs are at THLON and BLLON, and EQMNC carries only Google, Netflix, Meta, Amazon and the LINX MAN port. ^PNT-FACT-0001

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Also relevant to:** [[POP]]
- **Keys:** `pt0.thlon`, `pt1.thlon`, `pt0.bllon`, `pt1.bllon`, `pt0.eqmnc`, `pt1.eqmnc`
- **Tags:** #inventory-summary #sites
- **Sources:**
    - PlanNet: circuits_circuits.json (`sample_pack/01_plannet/circuits_circuits.json`) — “type: Private Peering (44), IP Transit (12), IXP Port (3)”

### PNT-FACT-0002 · PNT port utilisation from peer port traffic daily table

Transit and peering port load is monitored from uk_pnt_peer_port_traffic_daily, using peak_util_pct per peer_port_id. The dashboard maps PP-0003 to Telia transit at BLLON. ^PNT-FACT-0002

- **Status:** proposed · **Confidence:** 0.55 · implicit
- **Keys:** `PP-0003`, `uk_pnt_peer_port_traffic_daily`
- **Tags:** #metrics
- **Sources:**
    - Grafana: ndss_capacity_overview_dashboard.json (`sample_pack/03_metrics/grafana/ndss_capacity_overview_dashboard.json`) — “WHERE peer_port_id='PP-0003'”

### PNT-FACT-0003 · Transit commits are always exceeded by p95 billing

Commit_gbps is non-zero only for transit ports (25 to 50 Gbps). Every transit row has p95 billing above its commit, so billing is driven by usage, not the commit floor. PNI and IXP ports have commit 0. ^PNT-FACT-0003

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `commit_gbps`, `p95_billing_gbps`
- **Tags:** #billing #commit
- **Sources:**
    - Metrics (BigQuery): uk_pnt_peer_port_traffic_daily.csv (`sample_pack/03_metrics/netflow/uk_pnt_peer_port_traffic_daily.csv`) — “SQL: transit over_commit count 2184 = all transit rows; commit_gbps 25..50 for transit, 0 for pni/ixp”

### PNT-FACT-0004 · Transit is pure opex; PNI is much cheaper per year

A 100G IP transit port has zero capex but £42k/yr opex and an 8-week lead time. A 100G PNI cross-connect costs £1.5k capex and £2.4k/yr opex with a 6-week lead time. Moving traffic from transit to PNI saves substantial opex. ^PNT-FACT-0004

- **Status:** proposed · **Confidence:** 0.70 · explicit
- **Keys:** `TRANSIT-100G`, `PNI-100G`
- **Tags:** #transit #pni #opex
- **Sources:**
    - Business files: capex_unit_costs_and_budget_FY27.xlsx / Unit_Costs (`sample_pack/08_business_logic/finance/capex_unit_costs_and_budget_FY27.xlsx`) — “TRANSIT-100G,IP transit 100G port,PNT,each,0,42000,8; PNI-100G,...,1500,2400,6”

### PNT-FACT-0005 · Commit rates apply only to transit circuits

Only IP Transit circuits carry a commit_rate_mbps: 50000 for Telia Carrier and Lumen, and 25000 for Vodafone Transit. All PNIs and IXP ports have commit 0, which fits settlement-free peering. Commits are per circuit, so each transit provider's total commit is 4x that figure across its four circuits. ^PNT-FACT-0005

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Keys:** `PP-0001`, `PP-0005`, `PP-0009`
- **Tags:** #commercial #transit
- **Sources:**
    - PlanNet: circuits_circuits.json (`sample_pack/01_plannet/circuits_circuits.json`) — “commit_rate_mbps: Telia/Lumen 50000, Vodafone Transit 25000, all peering and IXP 0”

### PNT-FACT-0006 · Run 412 SR-TE policy steers SkyCDN v6 to BT transit

Scenario SC-412-02 applies an SR-TE policy steering SkyCDN IPv6 traffic to BT transit, effective 2026-06-01. It has no TG reference. That date is before this extraction date (2026-12-18), so the policy may already be in effect. ^PNT-FACT-0006

- **Status:** proposed · **Confidence:** 0.50 · explicit
- **Keys:** `run412`, `SC-412-02`
- **Tags:** #fluent #srte
- **Sources:**
    - Planning models: fluent_scenario_table_run412.csv (`sample_pack/05_models/fluent/fluent_scenario_table_run412.csv`) — “SC-412-02,412,srte_policy,SkyCDN-v6->BT-transit,2026-06-01,”

### PNT-FACT-0007 · Peer ports breach 70% from Jan 2028, small ports first

41 of 59 peer ports breach 70% within the horizon. The first breaches come in 2028-01 on 200G ports (Akamai pt1.bllon, LINX LON1 pt0.bllon). Smaller 200G and 400G ports breach earliest, and peak forecasts reach about 90%. Peer-port growth, not PT-SC links, drives PNT capacity need. ^PNT-FACT-0007

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `PP-0040`, `PP-0050`, `PP-0010`, `PP-0008`, `PP-0011`, `pt1.bllon`, `pt0.bllon`
- **Tags:** #peer-port #breach
- **Sources:**
    - Planning models: usdp_pnt_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_pnt_capacity_requirements_run412.csv`) — “541 breach rows with ADD_100G_MEMBER; 41 distinct peer-port objects breach; first breach 2028-01-01 on PP-0040|Akamai|pt1.bllon and PP-0050|LINX LON1|pt0.bllon (200 Gbps)”

### PNT-FACT-0008 · Single PT-SC link breach late in 2029

Only one PT-SC link breaches in the horizon. It is the pt1.eqmnc to sc1.eqmnc LAG (1600G), at 70.72% in 2029-12, the last month, and it gets AUGMENT_PT_SC. The other five PT-SC links stay under 70%, so there is no near-term PT-SC pressure. ^PNT-FACT-0008

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `LAG~pt1.eqmnc:Bundle-Ether69~sc1.eqmnc:Bundle-Ether118`, `pt1.eqmnc`, `sc1.eqmnc`
- **Tags:** #pt-sc #augment
- **Sources:**
    - Planning models: usdp_pnt_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_pnt_capacity_requirements_run412.csv`) — “LAG~pt1.eqmnc:Bundle-Ether69~sc1.eqmnc:Bundle-Ether118, 2029-12-01, 70.72%, 1600 Gbps, AUGMENT_PT_SC”

### PNT-FACT-0009 · PNT plan is dominated by 100G member adds on peer ports

41 peer ports (Telia, Lumen, Vodafone, Google, Netflix, Amazon, Akamai, Microsoft, Apple, Meta, Cloudflare, BT and LINX) are all forecast to breach 70% between 2028-01 and 2029-12. Each gets ADD_100G_MEMBER, and port capacities are 200G or 400G. Breach forecasts sit just above the threshold (70.01 to 70.75%), so small forecast shifts would move dates. ^PNT-FACT-0009

- **Status:** proposed · **Confidence:** 0.75 · implicit
- **Keys:** `ADD_100G_MEMBER`, `PP-0002`, `pt1.thlon`
- **Tags:** #peering
- **Sources:**
    - Planning models: usdp_upgrade_plan_run412.csv (`sample_pack/05_models/usdp/usdp_upgrade_plan_run412.csv`) — “peer_port_peak_util (41), ADD_100G_MEMBER (41); e.g. PP-0002|Telia Carrier|pt1.thlon 70.7 capacity 400”

### PNT-REL-0001 · PNI-loss spill order per content provider

When a PNI is lost, traffic spills to transit providers in an ordered list. Netflix: Telia Carrier, then Lumen. Google: Lumen, then Telia Carrier. Meta: Telia Carrier, then Vodafone Transit. Amazon: Lumen, then Vodafone Transit. SkyCDN origin: Telia Carrier only. ^PNT-REL-0001

- **Status:** proposed · **Confidence:** 0.98 · explicit
- **Keys:** `Telia Carrier`, `Lumen`, `Vodafone Transit`, `FAILOVER`, `SkyCDN-origin`
- **Tags:** #failover #spill
- **Sources:**
    - [Confluence: BB-DOC-PNT Peering and Transit Planning Policy](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163071271/BB-DOC-PNT+Peering+and+Transit+Planning+Policy) — “Netflix Telia Carrier, Lumen | Google Lumen, Telia Carrier | Meta Telia Carrier, Vodafone Transit | Amazon Lumen, Vodafone Transit | SkyCDN origin Telia Carrier”
    - GitHub (company repos): failover_matrix.py (`sample_pack/07_repos/usdp/usdp/domains/pnt/failover_matrix.py`) — “"Netflix": ["Telia Carrier", "Lumen"], "Google": ["Lumen", "Telia Carrier"], "Meta": ["Telia Carrier", "Vodafone Transit"], "Amazon": ["Lumen", "Vodafone Transit"]”
    - GitHub (company repos): failover_matrix.py (`sample_pack/07_repos/usdp/usdp/domains/pnt/failover_matrix.py`) — “"SkyCDN-origin": ["Telia Carrier"], # origin fetch when cache offload drops”

### PNT-REL-0002 · Resilience via pt0/pt1 pairing, not circuit protection

Each provider is deployed in a pt0/pt1 pair at each site for resilience, because is_protected is false for all circuits. Resilience therefore comes from parallel circuits on separate routers, not from circuit-level protection. Failure planning should treat the pt0/pt1 pair as the protection group. LINX ports are the exception, with a single pt0 port per IXP site. ^PNT-REL-0002

- **Status:** proposed · **Confidence:** 0.75 · implicit
- **Also relevant to:** [[POP]]
- **Keys:** `pt0.thlon`, `pt1.thlon`, `pt0.bllon`, `pt1.bllon`, `PP-0001`, `PP-0004`
- **Tags:** #resilience #design-pattern
- **Sources:**
    - PlanNet: circuits_circuits.json (`sample_pack/01_plannet/circuits_circuits.json`) — “termination_a pt0.thlon/pt1.thlon, pt0.bllon/pt1.bllon per provider; PP-0001..PP-0004 Telia @ THLON x2, BLLON x2”

### PNT-REL-0003 · INC0874412 chain: Telia port saturation, CDN cache hit drop, London rebuffering

Three alerts from 21-23 Nov 2026 are linked to INC0874412. They are a critical 96.1% util alert (threshold 90) on the Telia Carrier port pt0.bllon HundredGigE0/0/0/7, a major CDN cache_hit_ratio of 0.57 (threshold 0.8) at BLLON, and a major Kamara rebuffer ratio of 0.79% (threshold 0.5) for region London. Together they show a PNT peer port saturation spreading to CDN offload and viewer QoE. ^PNT-REL-0003

- **Status:** proposed · **Confidence:** 0.85 · explicit · **Since:** 2026-11-21
- **Keys:** `INC0874412`, `NW-2026-11-21-0091`, `NW-2026-11-21-0088`, `KAM-2026-11-21-0012`, `pt0.bllon`, `BLLON`
- **Tags:** #incident #cross-domain #team:NPA
- **Sources:**
    - Night's Watch alerts: nights_watch_kamara_alerts.jsonl (`sample_pack/04_logs/alerts/nights_watch_kamara_alerts.jsonl`) — “NW-2026-11-21-0091,nights_watch,critical,PNT,pt0.bllon:HundredGigE0/0/0/7,Telia Carrier,util_pct,96.1,90.0,2026-11-21 18:52:00+00:00,2026-11-23 11:10:00+00:00,INC0874412”

### PNT-REL-0004 · CDN offload loss drives rapid transit port congestion (Telia BLLON)

When BLLON CDN offload fell on 2026-11-21, origin traffic shifted to transit. Telia port pt0.bllon Hu0/0/0/7 reached 96% within about 14 minutes of the first evictions. Loss of CDN offload therefore creates immediate transit congestion risk. ^PNT-REL-0004

- **Status:** proposed · **Confidence:** 0.85 · implicit
- **Also relevant to:** [[CDN]]
- **Keys:** `INC0874412`, `pt0.bllon`, `Hu0/0/0/7`, `cda0.bllon`
- **Tags:** #transit #congestion #team:NPA
- **Sources:**
    - [Confluence: BB-DOC-PIR PIR INC0874412 BLLON CDN Offload Drop and Telia Congestion](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163142542/BB-DOC-PIR+PIR+INC0874412+BLLON+CDN+Offload+Drop+and+Telia+Congestion) — “18:40 BLLON hit ratio drops below 0.6; cda0.bllon member link down 18:52 Telia Carrier port pt0.bllon Hu0/0/0/7 congested (96%)”

### PNT-REL-0005 · P&T data sources and the peer_port_id join key

P&T peer ports and circuits come from PlanNet /circuits/circuits/, where cct_no equals peer_port_id. Daily peak and p95 billing traffic is in uk_pnt_peer_port_traffic_daily, built from Netflow and SNMP. Commercial terms are in pnt_contract_register.csv. Failover logic is in usdp/domains/pnt/failover_matrix.py. ^PNT-REL-0005

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `uk_pnt_peer_port_traffic_daily`, `pnt_contract_register.csv`, `usdp/domains/pnt/failover_matrix.py`, `PlanNet`
- **Tags:** #data-sources #join-key
- **Sources:**
    - [Confluence: BB-DOC-PNT Peering and Transit Domain Overview](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163031676/BB-DOC-PNT+Peering+and+Transit+Domain+Overview) — “Peer ports / circuits PlanNet /circuits/circuits/ (cct_no = peer_port_id); Daily peak & p95 billing uk_pnt_peer_port_traffic_daily (Netflow+SNMP); Commercials pnt_contract_register.csv; Failover logic usdp/domains/pnt/f…”

## Rules, thresholds and policies

### PNT-RULE-0001 · PNT-PORT-70 peer port 70% triggers 100G member add

Rule PNT-PORT-70: when a peer port's peak utilisation reaches 70% or more, the planning action is ADD_100G_MEMBER, i.e. add a 100G member to the port. ^PNT-RULE-0001

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `PNT-PORT-70`
- **Tags:** #planning-rules #capacity
- **Sources:**
    - [Confluence: BB-DOC-PNT Peering and Transit Planning Policy](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163071271/BB-DOC-PNT+Peering+and+Transit+Planning+Policy) — “PNT-PORT-70 peer port peak util >= 70% ADD_100G_MEMBER”

### PNT-RULE-0002 · PNT-SPILL-90 failover rule caps receiving transit port at 90%

Rule PNT-SPILL-90 is a failover test. After a PNI is lost, the transit port receiving the spilled traffic must stay at or below 90% utilisation. If it would not, the action is to augment transit or add a PNI. ^PNT-RULE-0002

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `PNT-SPILL-90`
- **Tags:** #planning-rules #failover
- **Sources:**
    - [Confluence: BB-DOC-PNT Peering and Transit Planning Policy](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163071271/BB-DOC-PNT+Peering+and+Transit+Planning+Policy) — “PNT-SPILL-90 after losing a PNI, receiving transit port <= 90% | augment transit / add PNI”
    - GitHub (company repos): failover_matrix.py (`sample_pack/07_repos/usdp/usdp/domains/pnt/failover_matrix.py`) — “"""PNT-SPILL-90: after spill, receiving transit port util must be <= 0.90."""”

### PNT-RULE-0003 · PNT LAG rule: 100G members, max 8

PNT LAGs use 100G members with a maximum of 8 members. That caps a LAG at 800G. Growth beyond 800G needs a different approach, such as a higher member rate or a second LAG. ^PNT-RULE-0003

- **Status:** proposed · **Confidence:** 0.75 · explicit
- **Keys:** `dorset`, `templates.json`
- **Tags:** #lag #dorset
- **Sources:**
    - GitHub (company repos): templates.json (`sample_pack/07_repos/dorset/templates.json`) — “"PNT": {"lag_member_rate": "100G", "max_lag_members": 8}”

## Work practices and procedures

### PNT-PRAC-0001 · ADD_100G_MEMBER is repeated on every breach-month row

The model's remedy for a breaching peer port is ADD_100G_MEMBER, applied on every breach month. The action recurs each month, so it is a flag and not a count of upgrades. Deduplicate per port before building an upgrade list or costing it. ^PNT-PRAC-0001

- **Status:** proposed · **Confidence:** 0.75 · implicit
- **Keys:** `ADD_100G_MEMBER`
- **Tags:** #upgrade #costing
- **Sources:**
    - Planning models: usdp_pnt_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_pnt_capacity_requirements_run412.csv`) — “proposed_action: ADD_100G_MEMBER (541), AUGMENT_PT_SC (1), None (1798); every breach row has an action”

### PNT-PRAC-0002 · PNT planning uses PNI-to-transit failover spill matrix

The usdp_uk_weekly DAG task pnt_planning forecasts peer ports using a failover matrix that models PNI traffic spilling to transit. It then writes PNT upgrade candidates, 42 in the 2026-11-30 run. ^PNT-PRAC-0002

- **Status:** proposed · **Confidence:** 0.60 · explicit
- **Keys:** `pnt_planning.py`, `usdp_uk_weekly`
- **Tags:** #failover #spill #weekly-run
- **Sources:**
    - Logs: usdp_uk_weekly__pnt_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__pnt_planning__2026-11-30.log`) — “Peer port forecasts with failover matrix (PNI->transit spill)”

### PNT-PRAC-0003 · Mitigation practice: NPA re-steers origin traffic to alternate transit via SR-TE

During INC0874412, NPA mitigated Telia congestion by re-steering part of the origin traffic to Lumen using SR-TE. This was done about 2.5 hours after the incident began. The impact was a London rebuffer ratio of 0.79%, reported by Kamara. ^PNT-PRAC-0003

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Also relevant to:** [[SC]]
- **Keys:** `INC0874412`, `SR-TE`
- **Tags:** #team:NPA #mitigation
- **Sources:**
    - [Confluence: BB-DOC-PIR PIR INC0874412 BLLON CDN Offload Drop and Telia Congestion](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163142542/BB-DOC-PIR+PIR+INC0874412+BLLON+CDN+Offload+Drop+and+Telia+Congestion) — “19:30 NPA re-steers part of origin traffic to Lumen via SR-TE”

## Decisions

### PNT-DEC-0001 · BA-013 targets 20% of transit moved to PNI by 2027-Q4

Strategy BA-013 targets shifting 20% of transit traffic to PNI by 2027-Q4. This should drive PNI capacity planning and reduce transit demand. ^PNT-DEC-0001

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `BA-013`
- **Tags:** #strategy
- **Sources:**
    - [Confluence: BB-DOC-PNT Peering and Transit Domain Overview](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163031676/BB-DOC-PNT+Peering+and+Transit+Domain+Overview) — “Strategy BA-013: shift 20% of transit to PNI by 2027-Q4.”
    - Business files: business_assumptions_register_rev14.xlsx / Assumptions (`sample_pack/08_business_logic/strategy/business_assumptions_register_rev14.xlsx`) — “BA-013,Transit cost reduction,Commercial,PNT,Shift 20% of transit to PNI by 2027-Q4,2027-10,-20% transit Gbps,approved”

### PNT-DEC-0002 · Action: PF-2026-041 CDN-to-transit spill scenario (NDSS-305)

A follow-up action from INC0874412 is the PF-2026-041 spill scenario, tracked in Jira NDSS-305. It will model CDN offload loss as extra transit demand. ^PNT-DEC-0002

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Also relevant to:** [[CDN]]
- **Keys:** `PF-2026-041`, `NDSS-305`, `INC0874412`
- **Tags:** #team:NPA #action
- **Sources:**
    - [Confluence: BB-DOC-PIR PIR INC0874412 BLLON CDN Offload Drop and Telia Congestion](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163142542/BB-DOC-PIR+PIR+INC0874412+BLLON+CDN+Offload+Drop+and+Telia+Congestion) — “PF-2026-041 spill scenario (Jira NDSS-305).”

## Data sources and definitions

### PNT-DEF-0001 · Circuit rate is per-member 100G; capacity is a 2x/4x bundle

In circuits_circuits every one of the 59 PNT circuits has rate 100G, but the capacity column holds either 200000 or 400000. This suggests capacity is in Mbps and reflects a bundle of 2 or 4 x 100G members, so rate is the member speed and not the circuit capacity. Use capacity, not rate, for headroom calculations. ^PNT-DEF-0001

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `circuits_circuits`, `PP-0001`, `PP-0059`
- **Tags:** #data-quality #capacity
- **Sources:**
    - PlanNet: circuits_circuits.json (`sample_pack/01_plannet/circuits_circuits.json`) — “rate=100G for all 59 rows; capacity values 200000 and 400000; e.g. 107002,TEL-464092,PP-0001,Telia Carrier,IP Transit,,100G,400000”

### PNT-DEF-0002 · Transit billed at monthly p95 with overage above commit

Transit is billed on the monthly 95th percentile of traffic. If p95 exceeds the committed rate, overage charges apply. Commit values are in pnt_contract_register.csv. ^PNT-DEF-0002

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `pnt_contract_register.csv`, `overage`
- **Tags:** #billing #contracts
- **Sources:**
    - [Confluence: BB-DOC-PNT Peering and Transit Planning Policy](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163071271/BB-DOC-PNT+Peering+and+Transit+Planning+Policy) — “Transit is billed at the monthly 95th percentile; p95 above commit incurs overage (see pnt_contract_register.csv).”
    - GitHub (company repos): failover_matrix.py (`sample_pack/07_repos/usdp/usdp/domains/pnt/failover_matrix.py`) — “return max(0.0, p95_billing_gbps - commit_gbps) * 1000 * price_per_mbps”

### PNT-DEF-0003 · Peer port daily traffic table definition and coverage

uk_pnt_peer_port_traffic_daily holds one row per peer port per day, from 2026-06-15 to 2026-12-13. It covers 59 ports (PP-0001..PP-0059): 44 PNI, 12 transit and 3 IXP. They sit on pt0/pt1 peering routers at BLLON, THLON and EQMNC. Each row gives capacity, peak inbound Gbps, peak utilisation %, p95 billing Gbps and commit Gbps. ^PNT-DEF-0003

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `uk_pnt_peer_port_traffic_daily`, `pt0.bllon`, `pt1.bllon`, `pt0.thlon`, `pt1.thlon`, `pt0.eqmnc`, `pt1.eqmnc`, `PP-0001`, `PP-0059`
- **Tags:** #peering #table-profile
- **Sources:**
    - Metrics (BigQuery): uk_pnt_peer_port_traffic_daily.csv (`sample_pack/03_metrics/netflow/uk_pnt_peer_port_traffic_daily.csv`) — “date range 2026-06-15..2026-12-13; 59 peer_port_ids; peer_type pni 8008, transit 2184, ixp 546; ne pt0/pt1 at bllon, thlon, eqmnc”

### PNT-DEF-0004 · Peak utilisation is inbound peak over port capacity

peak_util_pct is peak_in_gbps divided by capacity_gbps. It measures inbound traffic only. p95_billing_gbps is a separate billing measure and is lower than the daily peak. ^PNT-DEF-0004

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `peak_in_gbps`, `peak_util_pct`, `p95_billing_gbps`, `PP-0001`
- **Tags:** #metric-definition
- **Sources:**
    - Metrics (BigQuery): uk_pnt_peer_port_traffic_daily.csv (`sample_pack/03_metrics/netflow/uk_pnt_peer_port_traffic_daily.csv`) — “sample rows: PP-0001 peak_in 148.19 vs p95_billing 137.81 on 400G”

### PNT-DEF-0005 · USDP run412 PNT requirements structure and 70% threshold

Run 412 PNT output covers 65 objects over 36 months (2027-01 to 2029-12). There are 59 peer ports (peer_port_peak_util) and 6 pt-to-sc LAG links (link_peak_util). A uniform 70% threshold applies, and breach is flagged when forecast utilisation exceeds it. ^PNT-DEF-0005

- **Status:** proposed · **Confidence:** 0.85 · implicit
- **Keys:** `run412`
- **Tags:** #usdp #run412 #threshold
- **Sources:**
    - Planning models: usdp_pnt_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_pnt_capacity_requirements_run412.csv`) — “SELECT metric, count(distinct object), sum(breach) ... -> peer_port_peak_util: 59 objects, 541 breach-months; link_peak_util: 6 objects, 1 breach-month. Columns: threshold_pct=70 for all rows.”

### PNT-DEF-0006 · P&T domain scope: routers, PNIs, IXPs and transit providers

The P&T domain covers pt0/pt1 peering and transit routers at THLON, BLLON and EQMNC. It also covers PNIs with nine named content and network partners, the IXPs LINX LON1 and LINX MAN, and IP transit from Telia Carrier (AS1299), Lumen (AS3356) and Vodafone Transit (AS1273). ^PNT-DEF-0006

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `pt0`, `pt1`, `THLON`, `BLLON`, `EQMNC`, `LINX LON1`, `LINX MAN`, `AS1299`, `AS3356`, `AS1273`
- **Tags:** #scope
- **Sources:**
    - [Confluence: BB-DOC-PNT Peering and Transit Domain Overview](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163031676/BB-DOC-PNT+Peering+and+Transit+Domain+Overview) — “P&T covers peering/transit routers pt0/pt1 at THLON, BLLON, EQMNC; PNIs (Google, Netflix, Meta, Amazon, Akamai, Microsoft, Apple, BT, Cloudflare), IXPs (LINX LON1, LINX MAN) and IP transit (Telia Carrier AS1299, Lumen A…”

## Incidents and lessons

### PNT-LES-0001 · CDN offload loss spills onto Telia transit (INC0874412)

INC0874412 showed that a BLLON CDN offload drop spilled traffic onto transit and pushed the Telia port PP-0003 to 96.8%. NDSS-305 models this spill in planning. ^PNT-LES-0001

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Also relevant to:** [[CDN]], [[POP]]
- **Keys:** `NDSS-305`, `INC0874412`, `PP-0003`
- **Tags:** #incident #offload #spill #team:NPA
- **Sources:**
    - Jira: jira_ndss_issues_export.csv (`sample_pack/09_work_tracking/jira_ndss_issues_export.csv`) — “INC0874412 showed BLLON offload drop pushed Telia PP-0003 to 96.8%.”

## Known issues and data quality

### PNT-ISS-0001 · Asymmetric capacity across pt0/pt1 pairs

Within the same provider and site, the pt0 and pt1 circuits often have different capacities. Examples are Telia @ BLLON (400000 vs 200000) and Lumen at THLON and BLLON. The pair is then asymmetric, so if the larger member fails, the remaining one may not carry the load. This is an issue to check for failure headroom. ^PNT-ISS-0001

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `PP-0004`, `PP-0006`, `PP-0008`
- **Tags:** #capacity #risk #team:NPA
- **Sources:**
    - PlanNet: circuits_circuits.json (`sample_pack/01_plannet/circuits_circuits.json`) — “107005 TEL-914659 capacity 200000 vs 107002 TEL-464092 capacity 400000, same provider and site”

### PNT-ISS-0002 · Failover matrix is hardcoded and synthetic

The failover matrix is hardcoded in code and marked SYNTHETIC. It has only 5 peers, and the spill_check body is elided. It may not reflect real routing policy or contracts. ^PNT-ISS-0002

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `failover_matrix.py`
- **Tags:** #data-quality #hardcoded
- **Sources:**
    - GitHub (company repos): failover_matrix.py (`sample_pack/07_repos/usdp/usdp/domains/pnt/failover_matrix.py`) — “"""P&T: peer port forecasts and failover spill. SYNTHETIC."""”

### PNT-ISS-0003 · Unpopulated columns; parent_ref holds peer ASN

The subtype column is entirely null, is_protected is always false and tenant is always 1. These columns carry no information in this extract. The parent_ref column holds the peer ASN, e.g. AS1299 for Telia and AS15169 for Google, and is the usable key for joining to peer traffic data. ^PNT-ISS-0003

- **Status:** proposed · **Confidence:** 0.55 · implicit
- **Also relevant to:** [[SHARED]]
- **Keys:** `circuits_circuits`
- **Tags:** #data-quality
- **Sources:**
    - PlanNet: circuits_circuits.json (`sample_pack/01_plannet/circuits_circuits.json`) — “subtype: 0 distinct, 59 null; is_protected all false; tenant all 1”

### PNT-ISS-0004 · Peer ports breaching 80% utilisation, led by PP-0003 transit

Only a few peer ports reached 80% peak utilisation in the window. Transit port PP-0003 (Telia Carrier, pt0.bllon, 400G) peaked at 96.78%, first reaching 80% or more on 2026-11-21. About 10 PNI ports exceeded 80%, led by PP-0054 (BT, pt0.bllon, 200G) at 84.73% from 2026-08-30. Others include Microsoft PP-0044 and PP-0042, Netflix PP-0023 and PP-0021, BT PP-0052, Apple PP-0048, Amazon PP-0033 and Meta PP-0027. IXP ports peaked at 47.79%. ^PNT-ISS-0004

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `PP-0003`, `PP-0054`, `PP-0044`, `PP-0023`, `PP-0052`, `PP-0042`, `PP-0021`, `PP-0048`, `PP-0033`, `PP-0027`, `pt0.bllon`
- **Tags:** #utilisation #hotspots
- **Sources:**
    - Metrics (BigQuery): uk_pnt_peer_port_traffic_daily.csv (`sample_pack/03_metrics/netflow/uk_pnt_peer_port_traffic_daily.csv`) — “SQL: peer_type pni ports 44, days>=80% 46, max 84.73; transit 12 ports, 3 days>=80%, max 96.78; ixp max 47.79”

### PNT-ISS-0005 · Telia PP-0003 p95 far exceeds 50G commit

The weekly PNT planning run on 2026-11-30 warned that Telia port PP-0003 on pt0.bllon had p95 billing of 360.04G against a 50G commit on 2026-11-21, which is an overage. The size of the gap is about 7x the commit. ^PNT-ISS-0005

- **Status:** proposed · **Confidence:** 0.50 · explicit
- **Keys:** `PP-0003`, `pt0.bllon`, `Telia`
- **Tags:** #overage #transit #commit #team:NPA
- **Sources:**
    - Logs: usdp_uk_weekly__pnt_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__pnt_planning__2026-11-30.log`) — “PP-0003 Telia pt0.bllon p95 billing 360.04G exceeds commit 50G on 2026-11-21 (overage)”

### PNT-ISS-0006 · Telia PP-0003 November overage pending Commercial review

The November transit overage on Telia PP-0003 caused by the incident is to be reviewed by Commercial. The outcome is not stated. ^PNT-ISS-0006

- **Status:** proposed · **Confidence:** 0.70 · explicit
- **Keys:** `PP-0003`, `INC0874412`
- **Tags:** #commercial #open
- **Sources:**
    - [Confluence: BB-DOC-PIR PIR INC0874412 BLLON CDN Offload Drop and Telia Congestion](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163142542/BB-DOC-PIR+PIR+INC0874412+BLLON+CDN+Offload+Drop+and+Telia+Congestion) — “Transit overage on Telia PP-0003 for November to be reviewed by Commercial.”

### PNT-ISS-0007 · Telia Carrier is a concentration point in failover spill

Telia Carrier is the first or only spill target for Netflix, Meta and SkyCDN origin. A Telia Carrier port failure or saturation would therefore affect several PNI failover cases at once, and SkyCDN origin has no second option. ^PNT-ISS-0007

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Keys:** `Telia Carrier`
- **Tags:** #risk #concentration
- **Sources:**
    - [Confluence: BB-DOC-PNT Peering and Transit Planning Policy](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163071271/BB-DOC-PNT+Peering+and+Transit+Planning+Policy) — “SkyCDN origin Telia Carrier”

## Contradictions under review

_None._

## Open questions for reviewers

- **Q-PNT-0001**: Is this new or a duplicate of CDN-FACT-0004? USDP run412 PNT requirements structure and 70% threshold (about [[PNT#^PNT-DEF-0005|PNT-DEF-0005]])
- **Q-PNT-0002**: Is this new or a duplicate of PNT-FACT-0001? Peer ports breach 70% from Jan 2028, small ports first (about [[PNT#^PNT-FACT-0007|PNT-FACT-0007]])
- **Q-PNT-0003**: Is this new or a duplicate of PNT-FACT-0001? Single PT-SC link breach late in 2029 (about [[PNT#^PNT-FACT-0008|PNT-FACT-0008]])
- **Q-PNT-0004**: Is capacity in Mbps and is it the sum of 100G members (2x or 4x)? Which table holds the member counts? (about [[PNT#^PNT-DEF-0001|PNT-DEF-0001]], [[PNT#^PNT-FACT-0001|PNT-FACT-0001]], [[PNT#^PNT-ISS-0001|PNT-ISS-0001]], [[PNT#^PNT-REL-0002|PNT-REL-0002]], [[PNT#^PNT-FACT-0005|PNT-FACT-0005]])
- **Q-PNT-0005**: Do the 200000 vs 400000 capacity differences within a pt0/pt1 pair reflect real build or stale data? (about [[PNT#^PNT-DEF-0001|PNT-DEF-0001]], [[PNT#^PNT-FACT-0001|PNT-FACT-0001]], [[PNT#^PNT-ISS-0001|PNT-ISS-0001]], [[PNT#^PNT-REL-0002|PNT-REL-0002]], [[PNT#^PNT-FACT-0005|PNT-FACT-0005]])
- **Q-PNT-0006**: Is the LINX MAN port at EQMNC the only IXP connection, and is it intentionally single-homed? (about [[PNT#^PNT-DEF-0001|PNT-DEF-0001]], [[PNT#^PNT-FACT-0001|PNT-FACT-0001]], [[PNT#^PNT-ISS-0001|PNT-ISS-0001]], [[PNT#^PNT-REL-0002|PNT-REL-0002]], [[PNT#^PNT-FACT-0005|PNT-FACT-0005]])
- **Q-PNT-0007**: Are the commit rates per circuit or per provider aggregate? (about [[PNT#^PNT-DEF-0001|PNT-DEF-0001]], [[PNT#^PNT-FACT-0001|PNT-FACT-0001]], [[PNT#^PNT-ISS-0001|PNT-ISS-0001]], [[PNT#^PNT-REL-0002|PNT-REL-0002]], [[PNT#^PNT-FACT-0005|PNT-FACT-0005]])
- **Q-PNT-0008**: Is peak_util_pct inbound-only, and should the 80% planning threshold apply to peer ports as it does to other domains? (about [[PNT#^PNT-FACT-0003|PNT-FACT-0003]], [[PNT#^PNT-DEF-0003|PNT-DEF-0003]], [[PNT#^PNT-ISS-0004|PNT-ISS-0004]], [[PNT#^PNT-DEF-0004|PNT-DEF-0004]])
- **Q-PNT-0009**: Is p95_billing_gbps a daily figure or a rolling monthly p95? Its units and window are unclear. (about [[PNT#^PNT-FACT-0003|PNT-FACT-0003]], [[PNT#^PNT-DEF-0003|PNT-DEF-0003]], [[PNT#^PNT-ISS-0004|PNT-ISS-0004]], [[PNT#^PNT-DEF-0004|PNT-DEF-0004]])
- **Q-PNT-0010**: Does transit commit_gbps exceeding p95 apply per port or per aggregate contract? Check against pnt_contract_register. (about [[PNT#^PNT-FACT-0003|PNT-FACT-0003]], [[PNT#^PNT-DEF-0003|PNT-DEF-0003]], [[PNT#^PNT-ISS-0004|PNT-ISS-0004]], [[PNT#^PNT-DEF-0004|PNT-DEF-0004]])
- **Q-PNT-0011**: Is PP-0003's rise to 96.78% from November a one-off event, such as a reroute or failover, or sustained growth? (about [[PNT#^PNT-FACT-0003|PNT-FACT-0003]], [[PNT#^PNT-DEF-0003|PNT-DEF-0003]], [[PNT#^PNT-ISS-0004|PNT-ISS-0004]], [[PNT#^PNT-DEF-0004|PNT-DEF-0004]])
- **Q-PNT-0012**: Is the 360.04G p95 vs 50G commit on PP-0003 real traffic, a commit data error, or a failover spill effect? (about [[PNT#^PNT-ISS-0005|PNT-ISS-0005]], [[PNT#^PNT-PRAC-0002|PNT-PRAC-0002]])
- **Q-PNT-0013**: What criteria are used to select the 42 PNT upgrade candidates? (about [[PNT#^PNT-ISS-0005|PNT-ISS-0005]], [[PNT#^PNT-PRAC-0002|PNT-PRAC-0002]])
- **Q-PNT-0014**: Is the 70% threshold for peer ports and PT-SC links a policy value? Should it differ by port size or by peer type (transit vs PNI)? (about [[PNT#^PNT-PRAC-0001|PNT-PRAC-0001]], [[PNT#^PNT-DEF-0005|PNT-DEF-0005]], [[PNT#^PNT-FACT-0007|PNT-FACT-0007]], [[PNT#^PNT-FACT-0008|PNT-FACT-0008]])
- **Q-PNT-0015**: Does ADD_100G_MEMBER take account of the LAG's maximum member count or of available optics and ports? A 200G port at 90% may need more than one member. (about [[PNT#^PNT-PRAC-0001|PNT-PRAC-0001]], [[PNT#^PNT-DEF-0005|PNT-DEF-0005]], [[PNT#^PNT-FACT-0007|PNT-FACT-0007]], [[PNT#^PNT-FACT-0008|PNT-FACT-0008]])
- **Q-PNT-0016**: Should the single 70.72% breach in 2029-12 trigger AUGMENT_PT_SC, given it is marginal and 3 years out? (about [[PNT#^PNT-PRAC-0001|PNT-PRAC-0001]], [[PNT#^PNT-DEF-0005|PNT-DEF-0005]], [[PNT#^PNT-FACT-0007|PNT-FACT-0007]], [[PNT#^PNT-FACT-0008|PNT-FACT-0008]])
- **Q-PNT-0017**: Is BA-013's 20% measured by traffic volume or by committed capacity, and against which baseline date? (about [[PNT#^PNT-DEC-0001|PNT-DEC-0001]], [[PNT#^PNT-DEF-0006|PNT-DEF-0006]], [[PNT#^PNT-REL-0005|PNT-REL-0005]])
- **Q-PNT-0018**: Which forum approved BA-013, and is the 2027-Q4 date still current? The page was last modified 2026-11-26. (about [[PNT#^PNT-DEC-0001|PNT-DEC-0001]], [[PNT#^PNT-DEF-0006|PNT-DEF-0006]], [[PNT#^PNT-REL-0005|PNT-REL-0005]])
- **Q-PNT-0019**: Does the failover_matrix.py logic cover all three sites (THLON, BLLON, EQMNC)? (about [[PNT#^PNT-DEC-0001|PNT-DEC-0001]], [[PNT#^PNT-DEF-0006|PNT-DEF-0006]], [[PNT#^PNT-REL-0005|PNT-REL-0005]])
- **Q-PNT-0020**: Is PNT-SPILL-90 evaluated at peak or p95 utilisation, and does the 90% apply per port or per provider aggregate? (about [[PNT#^PNT-RULE-0001|PNT-RULE-0001]], [[PNT#^PNT-RULE-0002|PNT-RULE-0002]], [[PNT#^PNT-REL-0001|PNT-REL-0001]], [[PNT#^PNT-DEF-0002|PNT-DEF-0002]], [[PNT#^PNT-ISS-0007|PNT-ISS-0007]])
- **Q-PNT-0021**: Is spill split across the listed providers or sent to the first with overflow to the second? (about [[PNT#^PNT-RULE-0001|PNT-RULE-0001]], [[PNT#^PNT-RULE-0002|PNT-RULE-0002]], [[PNT#^PNT-REL-0001|PNT-REL-0001]], [[PNT#^PNT-DEF-0002|PNT-DEF-0002]], [[PNT#^PNT-ISS-0007|PNT-ISS-0007]])
- **Q-PNT-0022**: Does ADD_100G_MEMBER under PNT-PORT-70 apply to transit ports as well as peering ports? (about [[PNT#^PNT-RULE-0001|PNT-RULE-0001]], [[PNT#^PNT-RULE-0002|PNT-RULE-0002]], [[PNT#^PNT-REL-0001|PNT-REL-0001]], [[PNT#^PNT-DEF-0002|PNT-DEF-0002]], [[PNT#^PNT-ISS-0007|PNT-ISS-0007]])
- **Q-PNT-0023**: The page was last modified 2026-11-26, version 11. Are the spill orders still current? (about [[PNT#^PNT-RULE-0001|PNT-RULE-0001]], [[PNT#^PNT-RULE-0002|PNT-RULE-0002]], [[PNT#^PNT-REL-0001|PNT-REL-0001]], [[PNT#^PNT-DEF-0002|PNT-DEF-0002]], [[PNT#^PNT-ISS-0007|PNT-ISS-0007]])
- **Q-PNT-0024**: Is the failover order real routing policy (e.g. local-pref) or just a planning assumption? (about [[PNT#^PNT-RULE-0002|PNT-RULE-0002]], [[PNT#^PNT-REL-0001|PNT-REL-0001]], [[PNT#^PNT-DEF-0002|PNT-DEF-0002]], [[PNT#^PNT-ISS-0002|PNT-ISS-0002]])
- **Q-PNT-0025**: Does spill_check consider spill from several simultaneous PNI losses onto the same transit port? (about [[PNT#^PNT-RULE-0002|PNT-RULE-0002]], [[PNT#^PNT-REL-0001|PNT-REL-0001]], [[PNT#^PNT-DEF-0002|PNT-DEF-0002]], [[PNT#^PNT-ISS-0002|PNT-ISS-0002]])
- **Q-PNT-0026**: Which port or capacity data does spill_check use, and is the 0.90 threshold the same for every transit provider? (about [[PNT#^PNT-RULE-0002|PNT-RULE-0002]], [[PNT#^PNT-REL-0001|PNT-REL-0001]], [[PNT#^PNT-DEF-0002|PNT-DEF-0002]], [[PNT#^PNT-ISS-0002|PNT-ISS-0002]])
- **Q-PNT-0027**: Is the SkyCDN-origin single-provider path intentional, or should it have a backup? (about [[PNT#^PNT-RULE-0002|PNT-RULE-0002]], [[PNT#^PNT-REL-0001|PNT-REL-0001]], [[PNT#^PNT-DEF-0002|PNT-DEF-0002]], [[PNT#^PNT-ISS-0002|PNT-ISS-0002]])

## Change log

- `run-20261218-1204`: added 36
