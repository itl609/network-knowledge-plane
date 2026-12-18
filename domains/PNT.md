---
type: domain
title: Peering and Transit (PNI, IXP, transit contracts)
description: 'Reviewed knowledge for the PNT domain: facts, rules, practices, decisions, issues.'
domain: PNT
tags:
- domain/PNT
status: draft
entry_count: 32
open_questions: 0
generated:
  by: nkp/0.1
  at: '2026-12-18T16:10:43Z'
sources:
- resource: kb/PNT.jsonl
  title: Machine-readable entries
---

# PNT · Peering and Transit (PNI, IXP, transit contracts)

> [!summary]
> The PNT domain covers pt0/pt1 peering and transit routers at THLON, BLLON and EQMNC, with 59 circuits: 44 PNIs, 12 IP Transit and 3 IXP ports. The approved rules set a 70% peak-utilisation upgrade threshold (PNT-PORT-70, not 80%), and each trigger adds one 100G member, with the plan re-run weekly. Other proposed rules cap PNT LAGs at 8 x 100G members and set a maximum spill utilisation of 0.90 and an 8-week lead time. Three transit contracts (Telia, Lumen, Vodafone) total 500 Gbps commit and end on 2028-03-31, so notice must be served by about 2027-09-30, a date derived from the register rather than stated in it. The main current risk is Telia port PP-0003 at pt0.bllon, which peaked at 96.78% after INC0874412, where loss of CDN offload pushed traffic onto transit; it was relieved by an SR-TE re-steer to Lumen, is not yet in an upgrade plan (tracked under PF-2026-041 and NDSS-305), and has a November overage under Commercial review. Forecast run 412 shows 41 peer ports breaching 70% from 2028, mostly marginally, and the proposed ADD_100G_MEMBER action may not clear larger breaches. The three IXP ports are single-homed on pt0 routers. The capacity column is a LAG total in Mbps (2x or 4x the 100G member rate), and entry PNT-RULE-0001 describes a single 70% threshold with no contradiction to the approved rule.

## Key facts and relationships

### PNT-FACT-0001 · Peering footprint: THLON and BLLON full, EQMNC limited

Peering is paired across pt0 and pt1 at each site, and THLON and BLLON carry every provider. EQMNC (Manchester) has PNIs only for Google, Netflix, Meta and Amazon, plus a LINX MAN port on pt0 only. Akamai, Microsoft, Apple, BT and Cloudflare have no EQMNC presence. Transit is only at THLON and BLLON. ^PNT-FACT-0001

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Keys:** `AS15169`, `AS2906`, `AS32934`, `AS16509`, `AS20940`, `AS8075`, `AS714`, `AS2856`, `AS13335`
- **Tags:** #topology #resilience
- **Sources:**
    - PlanNet: circuits_circuits.json (`sample_pack/01_plannet/circuits_circuits.json`) — “Google PNI @ THLON/BLLON/EQMNC; Netflix, Meta and Amazon at the same three sites; Akamai, Microsoft, Apple, BT and Cloudflare only at THLON and BLLON”

### PNT-FACT-0002 · PNT port utilisation from peer_port_traffic_daily; PP-0003 is Telia BLLON

Peering and transit port utilisation comes from uk_pnt_peer_port_traffic_daily, keyed by peer_port_id. The dashboard titles PP-0003 as Telia transit at BLLON. ^PNT-FACT-0002

- **Status:** proposed · **Confidence:** 0.55 · implicit
- **Keys:** `PP-0003`, `uk_pnt_peer_port_traffic_daily`
- **Tags:** #tables
- **Sources:**
    - Grafana: ndss_capacity_overview_dashboard.json (`sample_pack/03_metrics/grafana/ndss_capacity_overview_dashboard.json`) — “SELECT date, peak_util_pct FROM uk_pnt_peer_port_traffic_daily WHERE peer_port_id='PP-0003'”

### PNT-FACT-0003 · PNI ports crossing 80% cluster in Nov 2026

PNI ports reaching 80% include BT PP-0054 (200G, max 84.73%), Netflix PP-0023 at EQMNC, Microsoft, Apple, Meta and Amazon. Most first passed 80% in Nov 2026, which suggests a seasonal or growth trend. Several of these are on the BLLON ports, and the 200G ports have less headroom. ^PNT-FACT-0003

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Keys:** `PP-0054`, `PP-0023`, `PP-0044`, `PP-0052`, `PP-0048`, `PP-0027`, `PP-0033`, `PP-0021`
- **Tags:** #pni #growth #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_pnt_peer_port_traffic_daily.csv (`sample_pack/03_metrics/netflow/uk_pnt_peer_port_traffic_daily.csv`) — “first80 dates: PP-0054 2026-08-30, PP-0023 2026-08-27, PP-0044 2026-11-13, PP-0052 2026-11-12, PP-0048 2026-11-05”

### PNT-FACT-0004 · PNT failover matrix includes Vodafone Transit

The USDP PNT failover matrix was extended on 2026-05-19 to include Vodafone Transit. ^PNT-FACT-0004

- **Status:** proposed · **Confidence:** 0.70 · explicit · **Since:** 2026-05-19
- **Keys:** `6d4410c`
- **Tags:** #failover #transit
- **Sources:**
    - GitHub (company repos): GIT_LOG.txt (`sample_pack/07_repos/usdp/GIT_LOG.txt`) — “commit 6d4410c 2026-05-19 cds-modelling pnt: failover matrix adds Vodafone Transit”

### PNT-FACT-0005 · Three IP Transit contracts total 500 Gbps commit, expiring 2028-03-31

There are three IP Transit contracts: Telia Carrier CT-1299 (200 Gbps commit, £0.078/Mbps), Lumen CT-3356 (200 Gbps, £0.046/Mbps) and Vodafone Transit CT-1273 (100 Gbps, £0.083/Mbps). All are billed on the 95th percentile monthly, all end on 2028-03-31, and all require 6 months' notice. Total committed transit is 500 Gbps. ^PNT-FACT-0005

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `CT-1299`, `CT-3356`, `CT-1273`
- **Tags:** #transit #commercial #contract
- **Sources:**
    - Business files: pnt_contract_register.csv (`sample_pack/08_business_logic/commercial/pnt_contract_register.csv`) — “CT-1299,Telia Carrier,1299,IP Transit,200,0.078,95th percentile monthly,2028-03-31,6; CT-3356,Lumen,3356,IP Transit,200,0.046,...; CT-1273,Vodafone Transit,1273,IP Transit,100,0.083,...”

### PNT-FACT-0006 · Commit rates exist only on IP Transit; no circuit is protected

Only the 12 IP Transit circuits carry a commit. Telia (AS1299) and Lumen (AS3356) are at 50000 Mbps and Vodafone Transit (AS1273) at 25000 Mbps. All PNIs and IXP ports have a zero commit. All circuits are marked is_protected=false, so resilience comes from pt0/pt1 pairing, not from circuit protection. ^PNT-FACT-0006

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `AS1299`, `AS3356`, `AS1273`
- **Tags:** #transit #commit #contracts
- **Sources:**
    - PlanNet: circuits_circuits.json (`sample_pack/01_plannet/circuits_circuits.json`) — “commit_rate_mbps: Telia/Lumen 50000, Vodafone Transit 25000, all peering and IXP 0; is_protected false for all 59”

### PNT-FACT-0007 · Few peer ports exceed 80% utilisation; IXP has headroom

Between 2026-06-15 and 2026-12-13, only 10 of 59 peer ports reached 80% peak utilisation or more. Most of the 46 port-days at or above 80% are on PNI ports. The 3 IXP ports peaked at 47.79%, so they have headroom. ^PNT-FACT-0007

- **Status:** proposed · **Confidence:** 0.85 · implicit
- **Keys:** `PP-0003`, `PP-0054`
- **Tags:** #capacity #utilisation #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_pnt_peer_port_traffic_daily.csv (`sample_pack/03_metrics/netflow/uk_pnt_peer_port_traffic_daily.csv`) — “SELECT ... max(peak_util_pct) ... group by peer_type: transit 12 ports, max 96.78; pni 44 ports, max 84.73, 46 port-days >=80%; ixp 3 ports, max 47.79”

### PNT-FACT-0008 · Run 412 PNT breaches are almost all peer ports from 2028

In USDP run 412 the PNT forecast covers 65 objects over 36 months (2027-01 to 2029-12). These are 59 peer ports and 6 PT-SC link LAGs. Peer ports drive nearly all breaches: 541 port-months across 41 ports breach 70%, and the first breach is in 2028-01 (PP-0050 LINX LON1 and PP-0040 Akamai on pt0/pt1.bllon, both on 200 Gbps ports). No port breaches in 2027. ^PNT-FACT-0008

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `run412`, `PP-0050|LINX LON1|pt0.bllon`, `PP-0040|Akamai|pt1.bllon`, `PP-0050`, `PP-0040`, `pt1.bllon`
- **Tags:** #capacity-forecast #breach #team:FCST
- **Sources:**
    - Planning models: usdp_pnt_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_pnt_capacity_requirements_run412.csv`) — “SQL: group by metric -> peer_port_peak_util 59 objects, 541 breaches, 41 breach objects, first breach 2028-01-01; link_peak_util 6 objects, 1 breach”

### PNT-FACT-0009 · Only one PT-SC link breaches, in Dec 2029

Of the 6 PT-SC link LAGs, only one breaches in the 3-year horizon: pt1.eqmnc to sc1.eqmnc, which is 1600 Gbps and reaches 70.72% in 2029-12. It is the only AUGMENT_PT_SC action. Link upgrades are therefore a late, minor need compared with peer-port growth. ^PNT-FACT-0009

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Also relevant to:** [[SC]]
- **Keys:** `LAG~pt1.eqmnc:Bundle-Ether69~sc1.eqmnc:Bundle-Ether118`, `AUGMENT_PT_SC`, `pt1.eqmnc`, `sc1.eqmnc`
- **Tags:** #pt-sc #augment
- **Sources:**
    - Planning models: usdp_pnt_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_pnt_capacity_requirements_run412.csv`) — “LAG~pt1.eqmnc:Bundle-Ether69~sc1.eqmnc:Bundle-Ether118, 2029-12-01, 70.72, 1600, AUGMENT_PT_SC”

### PNT-FACT-0010 · Peer port breaches are marginal and cluster on a few networks

41 peer ports on pt0/pt1 at thlon, bllon and eqmnc breach 70% between 2028 and 2029, mostly by a small margin (forecast 70.0 to 70.8%). Each gets an ADD_100G_MEMBER action, and the plan shows capacity of only 200 or 400 Gbps per port. Networks with several ports include Netflix, Amazon, Cloudflare, Google and Vodafone Transit. The earliest required-in-service date is 2027-10-01 (PP-0040 Akamai, PP-0050 LINX). ^PNT-FACT-0010

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Keys:** `ADD_100G_MEMBER`, `PP-0040`, `PP-0050`, `PP-0002`, `pt1.thlon`
- **Tags:** #peering
- **Sources:**
    - Planning models: usdp_upgrade_plan_run412.csv (`sample_pack/05_models/usdp/usdp_upgrade_plan_run412.csv`) — “PP-0002|Telia Carrier|pt1.thlon ... ADD_100G_MEMBER; 41 peer_port_peak_util rows, forecast 70.01-70.75”

### PNT-FACT-0011 · Nine settlement-free PNIs: no commit, no billing, evergreen, 3-month notice

Nine peers have settlement-free PNI agreements, with zero commit, zero price, no billing, evergreen term and 3 months' notice. The peers are Google, Netflix, Meta, Amazon, Akamai, Microsoft, Apple, BT and Cloudflare. Because there is no commit, capacity on these PNIs is driven by traffic demand and not by a contractual minimum. ^PNT-FACT-0011

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `PA-15169`, `PA-2906`, `PA-32934`, `PA-16509`, `PA-20940`, `PA-8075`, `PA-714`, `PA-2856`, `PA-13335`
- **Tags:** #PNI #peering #commercial
- **Sources:**
    - Business files: pnt_contract_register.csv (`sample_pack/08_business_logic/commercial/pnt_contract_register.csv`) — “PA-15169,Google,15169,Settlement-free PNI,0,0.0,none,evergreen,3 (9 rows of Settlement-free PNI)”

### PNT-FACT-0012 · Transit price spread: Lumen cheapest, Vodafone Transit most expensive

Transit unit prices vary by 1.8x, from Lumen at £0.046 to Vodafone Transit at £0.083 per Mbps. Where traffic can be steered, the cheaper Lumen transit is the cost-efficient option. Commit levels also affect the cost. ^PNT-FACT-0012

- **Status:** proposed · **Confidence:** 0.55 · implicit
- **Keys:** `CT-3356`, `CT-1299`, `CT-1273`
- **Tags:** #cost #transit
- **Sources:**
    - Business files: pnt_contract_register.csv (`sample_pack/08_business_logic/commercial/pnt_contract_register.csv`) — “price_per_mbps_gbp: Lumen 0.046, Telia 0.078, Vodafone Transit 0.083”

### PNT-REL-0001 · INC0874412 correlates Telia peer saturation, CDN cache miss and London rebuffering

Three alerts from 2026-11-21 to 2026-11-23 link to INC0874412. They are the Telia Carrier peer port pt0.bllon HundredGigE0/0/0/7 at 96.1% (threshold 90), the BLLON CDN cache hit ratio at 0.57 (threshold 0.8) and Kamara London rebuffer ratio at 0.79% (threshold 0.5). Their windows overlap (about 18:40 to 19:05 start, ending 11:05 to 12:00 on 23 Nov). This indicates a peering port saturation that caused a CDN cache-fill/offload problem and degraded video QoE. ^PNT-REL-0001

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `INC0874412`, `pt0.bllon`, `NW-2026-11-21-0091`, `NW-2026-11-21-0088`, `KAM-2026-11-21-0012`, `BLLON`
- **Tags:** #incident #cross-domain #team:NPA
- **Sources:**
    - Night's Watch alerts: nights_watch_kamara_alerts.jsonl (`sample_pack/04_logs/alerts/nights_watch_kamara_alerts.jsonl`) — “NW-2026-11-21-0091,nights_watch,critical,PNT,pt0.bllon:HundredGigE0/0/0/7,Telia Carrier,util_pct,96.1,90.0,... INC0874412”

### PNT-REL-0002 · CDN offload loss shifts load onto transit; mitigated by SR-TE re-steer

A fall in CDN cache offload at a site pushes traffic onto transit. Congested transit such as Telia can be relieved by SR-TE re-steering to an alternate transit such as Lumen. CDN release regressions therefore show up as PNT congestion. ^PNT-REL-0002

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `INC0874412`, `NDSS-305`, `PP-0003`
- **Tags:** #cdn-offload #sr-te
- **Sources:**
    - ITSM (Spark): spark_incidents_export.csv (`sample_pack/04_logs/itsm/spark_incidents_export.csv`) — “VOD rebuffering London - BLLON CDN offload drop causing Telia transit congestion ... Traffic re-steered to Lumen via SR-TE policy”
    - Jira: jira_ndss_issues_export.csv (`sample_pack/09_work_tracking/jira_ndss_issues_export.csv`) — “INC0874412 showed BLLON offload drop pushed Telia PP-0003 to 96.8%.”

## Rules, thresholds and policies

### PNT-RULE-0001 · PNT 70% threshold triggers ADD_100G_MEMBER for peer ports

PNT capacity uses a single 70% peak-utilisation threshold. Any month above 70% is flagged as a breach. Every breaching peer-port month gets the proposed action ADD_100G_MEMBER, and there are no breaches without an action. ^PNT-RULE-0001

- **Status:** proposed · **Confidence:** 0.85 · implicit
- **Keys:** `run412`, `ADD_100G_MEMBER`
- **Tags:** #threshold #rule
- **Sources:**
    - Planning models: usdp_pnt_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_pnt_capacity_requirements_run412.csv`) — “threshold_pct range 70..70; ADD_100G_MEMBER 541 rows, all breach, forecast 70.01..90.74; non-actioned rows max 69.98”

### PNT-RULE-0002 · PNT LAG rule: 100G members, max 8 per LAG

For Peering and Transit, the Dorset templates plan LAG members at 100G with a maximum of 8 members per LAG. This caps a PNT LAG at 800G in total. The PNT rule has no line-card spread constraint. ^PNT-RULE-0002

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `templates.json`
- **Tags:** #lag #dorset
- **Sources:**
    - GitHub (company repos): templates.json (`sample_pack/07_repos/dorset/templates.json`) — “"PNT": {"lag_member_rate": "100G", "max_lag_members": 8}”

### PNT-RULE-0003 · Peering and Transit thresholds

PNT thresholds: peer port utilisation 0.70, maximum spill utilisation 0.90, lead time 8 weeks (shortest). ^PNT-RULE-0003

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `thresholds.yaml`
- **Tags:** #threshold #lead-time
- **Sources:**
    - GitHub (company repos): thresholds.yaml (`sample_pack/07_repos/usdp/config/thresholds.yaml`) — “pnt: peer_port_util: 0.70 spill_max_util: 0.90 lead_time_weeks: 8”

### PNT-RULE-0004 · Transit renewal notice deadline is about 2027-09-30

With a 6-month notice period and a 2028-03-31 term end, notice to exit or renegotiate the transit contracts must be served by about 2027-09-30. Capacity and renewal planning for transit should be completed before that date. The date is derived from the register and is not stated in it. ^PNT-RULE-0004

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `CT-1299`, `CT-3356`, `CT-1273`
- **Tags:** #lead-time #renewal
- **Sources:**
    - Business files: pnt_contract_register.csv (`sample_pack/08_business_logic/commercial/pnt_contract_register.csv`) — “IP Transit notice_months 6, term_end 2028-03-31”

### PNT-RULE-0005 · PNT-PORT-70 adds one 100G member per trigger

Policy PNT-PORT-70 adds one 100G member per trigger, regardless of how far over threshold a port is. The plan is re-run weekly, so a port still above threshold after one member gets another in the next run. ^PNT-RULE-0005

- **Status:** approved · **Confidence:** 0.95 · explicit
- **Keys:** `PNT-PORT-70`
- **Verified by:** @itl609 (PR #3)
- **Sources:**
    - reviewer: Answer to Q-PNT-0001 (`@itl609 (PR #3)`) — “No. Policy PNT-PORT-70 adds one 100G member per trigger. The plan is re-run weekly, so a port that is still above threshold after one member gets another in the next run.”

### PNT-RULE-0006 · Peer port upgrade threshold is 70% peak utilisation (PNT-PORT-70)

Peer ports trigger an upgrade at 70% peak utilisation (rule PNT-PORT-70, thresholds.yaml pnt.peer_port_util 0.70), not 80%. PP-0003 (Telia, pt0.bllon) is not yet in an upgrade plan; it is tracked under PF-2026-041 and NDSS-305 after INC0874412. ^PNT-RULE-0006

- **Status:** approved · **Confidence:** 0.95 · explicit
- **Keys:** `INC0874412`, `PF-2026-041`, `NDSS-305`, `PP-0003`, `pt0.bllon`, `PNT-PORT-70`
- **Verified by:** @itl609 (PR #3)
- **Sources:**
    - reviewer: Answer to Q-PNT-0003 (`@itl609 (PR #3)`) — “Peer ports trigger at 70% peak utilisation (PNT-PORT-70, thresholds.yaml pnt.peer_port_util 0.70), not 80%. PP-0003 (Telia, pt0.bllon) is not yet in an upgrade plan. It is tracked under PF-2026-041 and NDSS-305 after IN…”

## Work practices and procedures

### PNT-PRAC-0001 · Mitigation: SR-TE re-steer of origin traffic from Telia to Lumen

During the incident NPA relieved the congested Telia port by re-steering part of the origin traffic to Lumen using SR-TE. This took about 1.5 hours from first congestion to mitigation. ^PNT-PRAC-0001

- **Status:** proposed · **Confidence:** 0.75 · implicit
- **Also relevant to:** [[CDN]], [[SC]]
- **Keys:** `INC0874412`, `pt0.bllon`
- **Tags:** #team:NPA #mitigation
- **Sources:**
    - [Confluence: BB-DOC-PIR PIR INC0874412 BLLON CDN Offload Drop and Telia Congestion](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163142542/BB-DOC-PIR+PIR+INC0874412+BLLON+CDN+Offload+Drop+and+Telia+Congestion) — “19:30 NPA re-steers part of origin traffic to Lumen via SR-TE”

## Decisions

_None yet._

## Data sources and definitions

### PNT-DEF-0001 · PlanNet circuits table is the PNT circuit inventory

The PlanNet circuits table holds 59 PNT circuits: 44 Private Peering (PNIs), 12 IP Transit and 3 IXP ports. Each one terminates on a pt0/pt1 peering router at THLON, BLLON or EQMNC. The table covers only the peering and transit estate. ^PNT-DEF-0001

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `circuits_circuits`, `pt0.thlon`, `pt1.thlon`, `pt0.bllon`, `pt1.bllon`, `pt0.eqmnc`, `pt1.eqmnc`
- **Tags:** #circuits #peering #inventory
- **Sources:**
    - PlanNet: circuits_circuits.json (`sample_pack/01_plannet/circuits_circuits.json`) — “59 rows; type: Private Peering (44), IP Transit (12), IXP Port (3); rate 100G (59); termination_a.ne values pt0/pt1 at thlon, bllon, eqmnc”

### PNT-DEF-0002 · Peer port daily table definition and commit semantics

The table is daily per peer port. It has capacity, peak inbound, peak utilisation, p95 billing rate and commit. Commits are set only on transit ports (25 to 50 Gbps) and are 0 on PNI and IXP. In this period p95 never fell below commit. ^PNT-DEF-0002

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Tags:** #billing #commit
- **Sources:**
    - Metrics (BigQuery): uk_pnt_peer_port_traffic_daily.csv (`sample_pack/03_metrics/netflow/uk_pnt_peer_port_traffic_daily.csv`) — “Columns: peak_in_gbps, peak_util_pct, p95_billing_gbps, commit_gbps; transit commit 25..50, pni/ixp 0”

### PNT-DEF-0003 · P&T domain scope: routers, PNIs, IXPs, transit

The P&T domain covers pt0/pt1 peering and transit routers at THLON, BLLON and EQMNC. It also covers nine PNI partners, two IXPs (LINX LON1, LINX MAN) and three IP transit providers (Telia AS1299, Lumen AS3356, Vodafone AS1273). ^PNT-DEF-0003

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `pt0`, `pt1`, `THLON`, `BLLON`, `EQMNC`, `LINX LON1`, `LINX MAN`, `AS1299`, `AS3356`, `AS1273`
- **Tags:** #scope
- **Sources:**
    - [Confluence: BB-DOC-PNT Peering and Transit Domain Overview](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163031676/BB-DOC-PNT+Peering+and+Transit+Domain+Overview) — “P&T covers peering/transit routers pt0/pt1 at THLON, BLLON, EQMNC; PNIs (Google, Netflix, Meta, Amazon, Akamai, Microsoft, Apple, BT, Cloudflare), IXPs (LINX LON1, LINX MAN) and IP transit (Telia Carrier AS1299, Lumen A…”

### PNT-DEF-0004 · PNT capacity is LAG total in Mbps; rate is per member

Capacity is in Mbps: 200000 is a 2x100G LAG and 400000 is a 4x100G LAG. The rate column is the speed of each member. ^PNT-DEF-0004

- **Status:** approved · **Confidence:** 0.95 · explicit
- **Verified by:** @itl609 (PR #3)
- **Sources:**
    - reviewer: Answer to Q-PNT-0002 (`@itl609 (PR #3)`) — “Yes. Capacity is in Mbps: 200000 is a 2x100G LAG and 400000 is a 4x100G LAG. rate is the speed of each member.”

## Incidents and lessons

### PNT-LES-0001 · CDN offload loss not modelled as transit demand

Planning did not treat loss of CDN offload as extra transit demand, so a cache failure pushed origin traffic onto transit. This congested Telia Carrier port pt0.bllon Hu0/0/0/7 (96%). The follow-up is a spill scenario, PF-2026-041 (Jira NDSS-305). ^PNT-LES-0001

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Also relevant to:** [[CDN]]
- **Keys:** `INC0874412`, `pt0.bllon`, `PF-2026-041`, `NDSS-305`
- **Tags:** #planning-gap #team:NPA
- **Sources:**
    - [Confluence: BB-DOC-PIR PIR INC0874412 BLLON CDN Offload Drop and Telia Congestion](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163142542/BB-DOC-PIR+PIR+INC0874412+BLLON+CDN+Offload+Drop+and+Telia+Congestion) — “Contributing factor: planning did not model CDN offload loss as extra transit demand.”

## Known issues and data quality

### PNT-ISS-0001 · Capacity is 2-4x the nominal 100G rate

Every circuit has rate 100G, but capacity is either 200000 or 400000 (presumably Mbps). Capacity is therefore 2x or 4x the nominal port rate. It probably reflects a bundle of 2 or 4 x 100G members, or a different unit. Do not read capacity as a single 100G port. ^PNT-ISS-0001

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `PP-0001`, `PP-0004`
- **Tags:** #capacity #data-quality
- **Sources:**
    - PlanNet: circuits_circuits.json (`sample_pack/01_plannet/circuits_circuits.json`) — “rate: 100G (59 rows); capacity values 200000 and 400000; e.g. PP-0004 capacity 200000, PP-0001 capacity 400000”

### PNT-ISS-0002 · IXP ports are single-homed on pt0 routers

All three IXP ports (LINX LON1 at THLON and BLLON, LINX MAN at EQMNC) sit on pt0 routers only, with no pt1 counterpart. Each site's IXP connectivity depends on a single router. ^PNT-ISS-0002

- **Status:** proposed · **Confidence:** 0.55 · implicit
- **Keys:** `PP-0049`, `PP-0050`, `PP-0051`, `AS5459`, `pt0.thlon`, `pt0.bllon`, `pt0.eqmnc`
- **Tags:** #ixp #resilience #risk
- **Sources:**
    - PlanNet: circuits_circuits.json (`sample_pack/01_plannet/circuits_circuits.json`) — “LIN-536655 pt0.thlon, LIN-507377 pt0.bllon, LIN-120917 pt0.eqmnc; no pt1 IXP rows”

### PNT-ISS-0003 · Telia transit port PP-0003 near saturation

Transit port PP-0003 (Telia Carrier, pt0.bllon, 400G) reached 96.78% peak utilisation, first passing 80% on 2026-11-21. It is the hottest peer port in the dataset and needs an upgrade or traffic rebalancing. ^PNT-ISS-0003

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `PP-0003`, `pt0.bllon`
- **Tags:** #transit #congestion #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_pnt_peer_port_traffic_daily.csv (`sample_pack/03_metrics/netflow/uk_pnt_peer_port_traffic_daily.csv`) — “PP-0003 Telia Carrier pt0.bllon 400G max 96.78 first80 2026-11-21”

### PNT-ISS-0004 · Telia PP-0003 p95 billing far exceeds 50G commit

The 2026-11-30 usdp_uk_weekly pnt_planning run warned that Telia port PP-0003 on pt0.bllon had a p95 billing of 360.04G on 2026-11-21. That is far above its 50G commit, so it is flagged as an overage. ^PNT-ISS-0004

- **Status:** proposed · **Confidence:** 0.50 · explicit
- **Keys:** `PP-0003`, `pt0.bllon`, `Telia`
- **Tags:** #overage #commit #transit
- **Sources:**
    - Logs: usdp_uk_weekly__pnt_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__pnt_planning__2026-11-30.log`) — “PP-0003 Telia pt0.bllon p95 billing 360.04G exceeds commit 50G on 2026-11-21 (overage)”

### PNT-ISS-0005 · ADD_100G_MEMBER is repeated every breach month and may be insufficient

The proposed action does not scale with how far a port is over threshold. It is always ADD_100G_MEMBER, even for ports forecast up to 90.74%. One 100G member may not clear the breach on small LAGs, and the same action repeats for every breaching month. ^PNT-ISS-0005

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `ADD_100G_MEMBER`
- **Tags:** #data-quality #actions
- **Sources:**
    - Planning models: usdp_pnt_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_pnt_capacity_requirements_run412.csv`) — “ADD_100G_MEMBER on 200 Gbps ports with forecasts up to 90.74%; capacity values only 200..2400”

### PNT-ISS-0006 · Telia PP-0003 November transit overage under Commercial review

The incident's transit spill is expected to cause a November overage on Telia PP-0003. Commercial is to review it. ^PNT-ISS-0006

- **Status:** proposed · **Confidence:** 0.70 · explicit
- **Also relevant to:** [[CDN]]
- **Keys:** `PP-0003`, `INC0874412`
- **Tags:** #commercial
- **Sources:**
    - [Confluence: BB-DOC-PIR PIR INC0874412 BLLON CDN Offload Drop and Telia Congestion](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163142542/BB-DOC-PIR+PIR+INC0874412+BLLON+CDN+Offload+Drop+and+Telia+Congestion) — “Transit overage on Telia PP-0003 for November to be reviewed by Commercial.”

## Contradictions under review

_None._

## Open questions for reviewers

_None._

## Answered questions

- **Q-PNT-0001**: Should the PNT proposed action scale with how far a port is over threshold (for example, add more than one 100G member for small LAGs), instead of always using ADD_100G_MEMBER?
    - **Answer** (@itl609 (PR #3)): No. Policy PNT-PORT-70 adds one 100G member per trigger. The plan is re-run weekly, so a port that is still above threshold after one member gets another in the next run. → [[PNT#^PNT-RULE-0005|PNT-RULE-0005]]
- **Q-PNT-0002**: Is the capacity column (200000/400000) in Mbps, and does it represent a LAG of 2x or 4x 100G members, given that rate is 100G on all rows?
    - **Answer** (@itl609 (PR #3)): Yes. Capacity is in Mbps: 200000 is a 2x100G LAG and 400000 is a 4x100G LAG. rate is the speed of each member. → [[PNT#^PNT-DEF-0004|PNT-DEF-0004]]
- **Q-PNT-0003**: What upgrade threshold applies to peer ports (80% peak utilisation?), and is PP-0003 already in an upgrade plan?
    - **Answer** (@itl609 (PR #3)): Peer ports trigger at 70% peak utilisation (PNT-PORT-70, thresholds.yaml pnt.peer_port_util 0.70), not 80%. PP-0003 (Telia, pt0.bllon) is not yet in an upgrade plan. It is tracked under PF-2026-041 and NDSS-305 after INC0874412. → [[PNT#^PNT-RULE-0006|PNT-RULE-0006]]

## Change log

- `run-20261218-1610`: added 3
- `run-20261218-1236`: added 29
