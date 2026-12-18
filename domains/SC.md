---
type: domain
title: SuperCore (national backbone, core refresh)
description: 'Reviewed knowledge for the SC domain: facts, rules, practices, decisions, issues.'
domain: SC
tags:
- domain/SC
status: draft
entry_count: 29
open_questions: 27
generated:
  by: nkp/0.1
  at: '2026-12-18T12:10:58Z'
sources:
- resource: kb/SC.jsonl
  title: Machine-readable entries
---

# SC · SuperCore (national backbone, core refresh)

> [!summary]
> SuperCore is the national IP/MPLS backbone, with sc0/sc1 routers at THLON, BLLON, EQMNC and TCBIR, planned from a Fluent plan file built from a PlanNet snapshot and scenario table (run 412). The main rules apply one 70% peak-utilisation threshold to every LAG, with a fixed +2x400G augment for each breach month, and an SRLG N-1 check requiring post-failure utilisation of at most 1.0 and steady-state of at most 0.70. In run 412, 19 of 32 LAGs breach between 2027 and 2029 (287 breach months), and the earliest and worst are the eqmnc-thlon LAGs, one reaching 100.18% in 2027-02. Refresh wave 1 (TG0457, 2027-12-06) brings in sc2.thlon and migrates 4800G from sc0.thlon, reusing 12 QDD-400G-ZR-S optics from virtual stock, and planned devices enter the plan only from their TG date. Current risks: UPG-SUP-0057 is needed in 2027-02, about 10 months before TG0457, and is blocked because sc0.thlon has no free QDD-400G ports and needs a new 88-LC1-36EH line card, which has a 20-week lead time. Other risks are the scenario table hard-coded to run 412 and the unapproved assumption BA-011 (+6% mobile and wholesale demand), which is modelled only in scenario SC-412-03; all entries are still at proposed status.

## Key facts and relationships

### SC-FACT-0001 · TG0457 SuperCore refresh THLON Wave 1 on 2027-12-06

TG0457 'SC Refresh THLON Wave 1' is dated 2027-12-06 and covers the SuperCore refresh at THLON. sc2.thlon comes in and sc0.thlon is migrated. It is tagged to the supercore domain. ^SC-FACT-0001

- **Status:** proposed · **Confidence:** 0.75 · explicit · **Since:** 2027-12-06
- **Keys:** `TG0457`, `sc2.thlon`, `sc0.thlon`
- **Tags:** #thlon #refresh
- **Sources:**
    - PlanNet: dcim_tgs.json (`sample_pack/01_plannet/dcim_tgs.json`) — “57,SC Refresh THLON Wave 1,2027-12-06,"SuperCore refresh: sc2.thlon in, sc0.thlon migration",TG0457,"[""supercore""]",[2]”

### SC-FACT-0002 · SuperCore weekly planning run uses Fluent plan and SR-TE colouring v2 scenarios

The usdp_uk_weekly DAG task supercore_planning loads a Fluent plan file and a scenario table that uses SR-TE colouring v2. It also warns when upgrade need dates and linked trigger dates conflict. ^SC-FACT-0002

- **Status:** proposed · **Confidence:** 0.40 · implicit
- **Keys:** `supercore_planning.py`, `usdp_uk_weekly`
- **Tags:** #usdp #pipeline
- **Sources:**
    - Logs: usdp_uk_weekly__supercore_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__supercore_planning__2026-11-30.log`) — “Loading Fluent plan file + scenario table (SR-TE colouring v2)”

### SC-FACT-0003 · Run 412 scenario adds sc2.thlon under TG0457

Fluent scenario SC-412-01 in run 412 adds device sc2.thlon to the SuperCore, effective 2027-12-06, and is linked to TG0457. It is the only scenario in the table with a TG reference. ^SC-FACT-0003

- **Status:** proposed · **Confidence:** 0.50 · explicit
- **Keys:** `run412`, `SC-412-01`, `sc2.thlon`, `TG0457`
- **Tags:** #fluent #scenario
- **Sources:**
    - Planning models: fluent_scenario_table_run412.csv (`sample_pack/05_models/fluent/fluent_scenario_table_run412.csv`) — “SC-412-01,412,add_device,sc2.thlon,2027-12-06,TG0457”

### SC-FACT-0004 · 19 of 32 SuperCore LAGs breach 70% within the 2027-2029 horizon

In run 412, 19 of 32 SuperCore LAGs are forecast to exceed the 70% peak-utilisation threshold between 2027-01 and 2029-12, giving 287 breach months. Each breach month carries the proposed action AUGMENT_LAG_+2x400G, and no non-breach month has an action. ^SC-FACT-0004

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `run412`, `AUGMENT_LAG_+2x400G`
- **Tags:** #run412 #capacity
- **Sources:**
    - Planning models: usdp_supercore_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_supercore_capacity_requirements_run412.csv`) — “SQL: 32 distinct objects; 19 with breach=true; 287 breach rows, all with proposed_action AUGMENT_LAG_+2x400G; 0 breach rows without action”

### SC-FACT-0005 · SuperCore breach timing is staggered, with a long tail in 2029

Breaches are staggered. Two LAGs breach in 2027, about eight in 2028 and nine in 2029. The 13 LAGs that never breach peak at roughly 50-69%. The sc1.tcbir BE80 to sc1.thlon BE143 LAG peaks at 69.43%, close to the threshold. ^SC-FACT-0005

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `sc1.tcbir`, `sc1.thlon`, `pr0.eqmnc`, `pr1.pledi`
- **Tags:** #timeline
- **Sources:**
    - Planning models: usdp_supercore_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_supercore_capacity_requirements_run412.csv`) — “first breaches: 2028-02 (pr0.eqmnc, pr1.pledi), 2028-04 (x3), 2028-06, 2028-07, 2028-10; 2029 for 8 more LAGs”

### SC-FACT-0006 · Worked example: 4800G migration reuses 12 QDD-400G-ZR-S optics

In the worked example, DR-0003 decommissions 4800G on sc0.thlon<->sc0.bllon and DR-0004 adds 4800G on sc2.thlon<->sc0.bllon, both dated 2027-12-06. The result is that 12 x QDD-400G-ZR-S optics are reused from virtual stock instead of buying new ones. ^SC-FACT-0006

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `DR-0003`, `DR-0004`, `sc0.thlon`, `sc0.bllon`, `sc2.thlon`, `QDD-400G-ZR-S`, `QDD-400G-ZR-`
- **Tags:** #dorset #example #optics
- **Sources:**
    - [Confluence: BB-DOC-SC How-to Dorset Virtual Stock for Migrations](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163110866/BB-DOC-SC+How-to+Dorset+Virtual+Stock+for+Migrations) — “DR-0003 decommission sc0.thlon<->sc0.bllon -4800G 2027-12-06 DR-0004 add sc2.thlon<->sc0.bllon +4800G 2027-12-06 result: 12 x QDD-400G-ZR-S reused from virtual stock”

### SC-FACT-0007 · SC refresh wave 1: sc2.thlon under TG0457

Refresh wave 1 introduces sc2.thlon (Cisco 8818, status planned) under transition group TG0457 dated 2027-12-06. Links from sc0.thlon migrate to sc2.thlon, and Dorset virtual stock reuses the freed optics. ^SC-FACT-0007

- **Status:** proposed · **Confidence:** 0.85 · explicit · **Since:** 2027-12-06
- **Keys:** `sc2.thlon`, `sc0.thlon`, `TG0457`
- **Tags:** #refresh #transition-group
- **Sources:**
    - [Confluence: BB-DOC-SC SuperCore Domain Overview](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163015838/BB-DOC-SC+SuperCore+Domain+Overview) — “SuperCore refresh wave 1 introduces sc2.thlon (Cisco 8818, status planned) under transition group TG0457 dated 2027-12-06. Links from sc0.thlon migrate to sc2.thlon; Dorset virtual stock reuses freed optics.”

### SC-FACT-0008 · 8818 added to templates for SC refresh

The Cisco 8818 template has 18 slots of 36 QDD-400G ports each, using line card 88-LC1-36EH. It is flagged as a new device for the SC refresh. The 8812 has 12 such slots. Both default to QDD-400G-ZR-S optics. ^SC-FACT-0008

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `8818`, `8812`, `88-LC1-36EH`, `QDD-400G-ZR-S`, `QDD-400G-ZR-`
- **Tags:** #hardware-template #sc-refresh
- **Sources:**
    - GitHub (company repos): templates.json (`sample_pack/07_repos/dorset/templates.json`) — “"8818": {... "line_card": "88-LC1-36EH", "default_optic": "QDD-400G-ZR-S", "_note": "new device for SC refresh"}”

### SC-REL-0001 · SR-TE colouring v2 steers SkyCDN IPv6 to selected exits

SR-TE colouring v2 steers SkyCDN IPv6 traffic to selected exits. The Fluent plan therefore depends on this routing policy. The detail is on the Confluence SC-ROUTING page. ^SC-REL-0001

- **Status:** proposed · **Confidence:** 0.70 · explicit
- **Also relevant to:** [[CDN]]
- **Keys:** `SR-TE colouring v2`, `SkyCDN`, `SC-ROUTING`
- **Tags:** #sr-te #ipv6 #routing
- **Sources:**
    - GitHub (company repos): fluent_adapter.py (`sample_pack/07_repos/usdp/usdp/domains/supercore/fluent_adapter.py`) — “SR-TE colouring v2 steers SkyCDN IPv6 to selected exits (see Confluence SC-ROUTING page).”

### SC-REL-0002 · SuperCore-facing links are 400G LAGs with 4-12 members

Core-facing links are 400G LAGs. sc.sc-sc has 8 to 12 members, sc.pr-sc has 4 to 8, and cdn.agg-sc and pnt.pt-sc have 4 to 6. CDN and PNT traffic both land on SuperCore through these LAGs, so SuperCore capacity depends on them. ^SC-REL-0002

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Also relevant to:** [[CDN]], [[PNT]]
- **Keys:** `sc.sc-sc`, `sc.pr-sc`, `cdn.agg-sc`, `pnt.pt-sc`
- **Tags:** #supercore #relationship
- **Sources:**
    - PlanNet: dcim_interface_links.json (`sample_pack/01_plannet/dcim_interface_links.json`) — “sc.sc-sc 400G 16 links, members 8-12, 3.2M-4.8M; sc.pr-sc members 4-8; cdn.agg-sc and pnt.pt-sc members 4-6”

### SC-REL-0003 · TG0457 moves 4800G between sc0.thlon and sc2.thlon, reusing optics

TG0457 is planned as a migration of 4800G from the sc0.thlon to sc0.bllon link onto sc2.thlon to sc0.bllon on 2027-12-06. The 12 QDD-400G-ZR-S optics freed at sc0.thlon (slot 0/1) go to virtual stock and are reused at sc2.thlon (slot 0/0), so no new optics are needed. Decommission and add are paired by date and capacity. ^SC-REL-0003

- **Status:** proposed · **Confidence:** 0.75 · implicit · **Since:** 2027-12-06
- **Keys:** `TG0457`, `DR-0003`, `DR-0004`, `sc0.thlon`, `sc2.thlon`, `sc0.bllon`, `QDD-400G-ZR-`
- **Tags:** #dorset #virtual-stock #optics-reuse
- **Sources:**
    - Planning models: dorset_input_run412.csv (`sample_pack/05_models/dorset/dorset_input_run412.csv`) — “DR-0003 TG0457 sc0.thlon-sc0.bllon -4800 decommission 2027-12-06; DR-0004 sc2.thlon-sc0.bllon +4800 add 12 optics reused from virtual stock”

### SC-REL-0004 · TG0457 migration reuses 12 optics via virtual stock

TG0457 is a migration on 2027-12-06. The decommission on sc0.thlon (slot 0/1, ports 0-11) returns 12 optics to virtual stock. The matching add on sc2.thlon slot 0/0 reuses those 12 optics, so no new optics are needed. ^SC-REL-0004

- **Status:** proposed · **Confidence:** 0.80 · explicit · **Since:** 2027-12-06
- **Keys:** `TG0457`, `DR-0003`, `DR-0004`, `sc0.thlon`, `sc2.thlon`, `sc0.bllon`
- **Sources:**
    - Planning models: dorset_output_run412.csv (`sample_pack/05_models/dorset/dorset_output_run412.csv`) — “DR-0003 TG0457 sc0.thlon-sc0.bllon -4800 decommission -> RETURNED_TO_VIRTUAL_STOCK x12; DR-0004 sc2.thlon add 4800 -> OK (12 optics reused)”

### SC-REL-0005 · Freed optics from sc0.thlon migration feed Dorset virtual stock

Optics freed when links leave sc0.thlon feed Dorset virtual stock for reuse. Optics availability therefore depends on the timing of the TG0457 migration. ^SC-REL-0005

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Keys:** `sc0.thlon`, `sc2.thlon`, `TG0457`
- **Tags:** #optics #stock
- **Sources:**
    - [Confluence: BB-DOC-SC SuperCore Domain Overview](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163015838/BB-DOC-SC+SuperCore+Domain+Overview) — “Links from sc0.thlon migrate to sc2.thlon; Dorset virtual stock reuses freed optics.”

## Rules, thresholds and policies

### SC-RULE-0001 · SuperCore rule: 70% threshold triggers fixed +2x400G LAG augment

The SuperCore model applies one 70% link_peak_util threshold to every LAG. Any month above the threshold gets a standard augment of +2x400G (800 Gbps), whatever the LAG's capacity or how far it exceeds the threshold. ^SC-RULE-0001

- **Status:** proposed · **Confidence:** 0.75 · implicit
- **Keys:** `AUGMENT_LAG_+2x400G`
- **Tags:** #threshold #augment
- **Sources:**
    - Planning models: usdp_supercore_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_supercore_capacity_requirements_run412.csv`) — “threshold_pct 70..70; proposed_action AUGMENT_LAG_+2x400G iff breach=true (287 = 287)”

### SC-RULE-0002 · SC SRLG N-1 check: post-failure <=1.0, steady-state <=0.70

The Fluent SuperCore plan is checked with an SRLG N-1 test. Each SRLG is failed in turn. Post-failure utilisation must be at most 1.0, and steady-state utilisation must be at most 0.70 (rule SC-LINK-70). ^SC-RULE-0002

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `SC-LINK-70`, `srlg_n_minus_1`
- **Tags:** #srlg #n-1 #threshold
- **Sources:**
    - GitHub (company repos): fluent_adapter.py (`sample_pack/07_repos/usdp/usdp/domains/supercore/fluent_adapter.py`) — “Fail each SRLG; post-failure util <= 1.0 and steady-state <= 0.70 (SC-LINK-70).”

### SC-RULE-0003 · Line cards and edge nodes have the longest lead times

The SuperCore 8800 36x400G line card is the most expensive item at £185k capex and £9k/yr opex, and has the longest lead time at 20 weeks. The NCS5500 36x100G line card (POP) is £62k with a 16-week lead time and the CDN edge gen4 node is £54k with 14 weeks. Line-card upgrades must be triggered at least 16-20 weeks ahead of the need date. ^SC-RULE-0003

- **Status:** proposed · **Confidence:** 0.75 · implicit
- **Also relevant to:** [[CDN]], [[POP]]
- **Keys:** `LC-88-36EH`, `OPT-QDD-400G-ZR`, `LC-NCS5500-36H`
- **Tags:** #lead-time #line-card
- **Sources:**
    - Business files: capex_unit_costs_and_budget_FY27.xlsx / Unit_Costs (`sample_pack/08_business_logic/finance/capex_unit_costs_and_budget_FY27.xlsx`) — “LC-88-36EH,8800 36x400G line card,SUPERCORE,each,185000,9000,20”

### SC-RULE-0004 · SC LAG planning: 400G members spread across line cards

The Dorset templates set SuperCore LAGs to 400G members. They do not require both ends of a pair to share a slot, and they spread members across line cards. This is a resilience rule for LAG planning. ^SC-RULE-0004

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `dorset`, `templates.json`, `planning_rules`
- **Tags:** #lag #dorset #line-card-diversity
- **Sources:**
    - GitHub (company repos): templates.json (`sample_pack/07_repos/dorset/templates.json`) — “"SC": {"lag_member_rate": "400G", "same_slot_pair": false, "spread_across_lcs": true}”

### SC-RULE-0005 · Planned SC devices enter Fluent plan only from TG date

The SuperCore Fluent adapter builds the plan from a PlanNet snapshot plus a scenario table. Devices with status=planned, such as sc2.thlon, are only added to the plan from their TG date. ^SC-RULE-0005

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `sc2.thlon`, `fluent_adapter.py`, `build_plan`
- **Tags:** #fluent #plannet #planned-devices
- **Sources:**
    - GitHub (company repos): fluent_adapter.py (`sample_pack/07_repos/usdp/usdp/domains/supercore/fluent_adapter.py`) — “Planned devices (status=planned, e.g. sc2.thlon) are only added from their TG date.”

## Work practices and procedures

### SC-PRAC-0001 · Dorset allocation falls back to proposing a new line card

When no free ports exist in virtual stock, the Dorset wrapper proposes a new line card in another slot. Here it proposed an 88-LC1-36EH on sc0.thlon slot 0/5 after slot 0/3 was exhausted. The card model suggests an 8800-series chassis. ^SC-PRAC-0001

- **Status:** proposed · **Confidence:** 0.55 · implicit
- **Keys:** `sc0.thlon`, `88-LC1-36EH`, `UPG-SUP-0057`
- **Tags:** #usdp #line-card
- **Sources:**
    - Logs: usdp_uk_weekly__dorset_port_allocation__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__dorset_port_allocation__2026-11-30.log`) — “INFO - Proposed new line card 88-LC1-36EH on sc0.thlon slot 0/5”

### SC-PRAC-0002 · Planned sc2.thlon excluded from base topology until TG0457

The planning run keeps planned device sc2.thlon out of the base topology until its linked TG0457 date. Any capacity depending on sc2.thlon is therefore not modelled before that date. ^SC-PRAC-0002

- **Status:** proposed · **Confidence:** 0.60 · explicit
- **Keys:** `sc2.thlon`, `TG0457`
- **Tags:** #topology #planning-practice
- **Sources:**
    - Logs: usdp_uk_weekly__supercore_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__supercore_planning__2026-11-30.log`) — “sc2.thlon (planned) excluded from base topology until TG0457”

## Decisions

### SC-DEC-0001 · Mobile and wholesale traffic only in scenario SC-412-03 pending BA-011

Adding mobile and wholesale traffic to the SuperCore model is proposed (BA-011) and not yet approved. Until it is approved, it is modelled only in scenario SC-412-03. ^SC-DEC-0001

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `BA-011`, `SC-412-03`
- **Tags:** #scenario #demand
- **Sources:**
    - [Confluence: BB-DOC-SC SuperCore Domain Overview](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163015838/BB-DOC-SC+SuperCore+Domain+Overview) — “Mobile and wholesale traffic is proposed to be added to the SuperCore model (BA-011). Until approved it is modelled only in scenario SC-412-03.”

## Data sources and definitions

### SC-DEF-0001 · SuperCore scope and planning basis (Fluent plan file)

SuperCore is the national IP/MPLS backbone. It has sc0/sc1 routers at THLON, BLLON, EQMNC and TCBIR, inter-site LAGs, and PR/CDN/PT attachments. Planning uses the Fluent plan file, which is built from a PlanNet snapshot plus the scenario table. ^SC-DEF-0001

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `THLON`, `BLLON`, `EQMNC`, `TCBIR`
- **Tags:** #fluent #planet #scope
- **Sources:**
    - [Confluence: BB-DOC-SC SuperCore Domain Overview](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163015838/BB-DOC-SC+SuperCore+Domain+Overview) — “SuperCore is the national IP/MPLS backbone: sc0/sc1 routers at THLON, BLLON, EQMNC and TCBIR, inter-site LAGs, and PR/CDN/PT attachments. Planning uses the Fluent plan file built from a PlanNet snapshot plus the scenari…”

### SC-DEF-0002 · Definition of the USDP SuperCore capacity requirements table

Each row gives the forecast peak utilisation for one LAG in one month. The object name encodes the two end devices and their Bundle-Ether interfaces as LAG~devA:BEx~devB:BEy. Rows cover PR-to-SC and SC-to-SC links. The table is run_id 412 output, with 36 months from 2027-01 to 2029-12. ^SC-DEF-0002

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `usdp_supercore_capacity_requirements_run412`, `pr0.thlon`, `sc0.thlon`
- **Tags:** #schema
- **Sources:**
    - Planning models: usdp_supercore_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_supercore_capacity_requirements_run412.csv`) — “object format LAG~pr0.thlon:Bundle-Ether78~sc0.thlon:Bundle-Ether111; domain SUPERCORE; metric link_peak_util”

## Incidents and lessons

_None yet._

## Known issues and data quality

### SC-ISS-0001 · UPG-SUP-0057 needs a new line card at sc0.thlon

Dorset run 412 turns upgrade plan items into port and optic requests. UPG-SUP-0057 (sc0.thlon to sc0.eqmnc, +800G, 2027-02-01) uses QDD-400G-ZR-S optics. sc0.thlon needs a new 88-LC1-36EH line card, so the upgrade is blocked on hardware. sc0.eqmnc has spare ports (0/2/0/14-15). ^SC-ISS-0001

- **Status:** proposed · **Confidence:** 0.80 · implicit · **Since:** 2027-02-01
- **Keys:** `DR-0001`, `UPG-SUP-0057`, `sc0.thlon`, `sc0.eqmnc`, `TG0457`, `QDD-400G-ZR-`, `88-LC1-36EH`, `QDD-400G-ZR-S`, `UPG-SUP-0040`, `UPG-SUP-0054`, `UPG-CDN-0026`, `NDSS-304`
- **Tags:** #dorset #run412 #line-card
- **Sources:**
    - Planning models: dorset_input_run412.csv (`sample_pack/05_models/dorset/dorset_input_run412.csv`) — “DR-0001,UPG-SUP-0057,sc0.thlon,sc0.eqmnc,800,2027-02-01,add; output: DR-0001 sc0.thlon 0/5 88-LC1-36EH NEEDS_LINE_CARD”
    - Planning models: dorset_output_run412.csv (`sample_pack/05_models/dorset/dorset_output_run412.csv`) — “DR-0001,sc0.thlon,0/5,"0/5/0/0,0/5/0/1",QDD-400G-ZR-S,88-LC1-36EH,False,NEEDS_LINE_CARD”
    - Planning models: usdp_upgrade_plan_run412.csv (`sample_pack/05_models/usdp/usdp_upgrade_plan_run412.csv`) — “UPG-SUP-0057,LAG~sc0.eqmnc:Bundle-Ether94~sc0.thlon:Bundle-Ether103,...,2027-02-01,70.24,4800,...,2026-11-01,TG0457”
    - Jira: jira_ndss_issues_export.csv (`sample_pack/09_work_tracking/jira_ndss_issues_export.csv`) — “UPG-SUP-0057 needed 2027-02, TG0457 2027-12-06.”

### SC-ISS-0002 · No free QDD-400G ports on sc0.thlon slot 0/3 for UPG-SUP-0057

In the 2026-11-30 weekly USDP run, the Dorset port allocation task found no free QDD-400G ports on sc0.thlon slot 0/3 for upgrade UPG-SUP-0057. The virtual stock was empty, so the allocation failed. ^SC-ISS-0002

- **Status:** proposed · **Confidence:** 0.60 · explicit
- **Keys:** `sc0.thlon`, `UPG-SUP-0057`, `usdp_uk_weekly`, `dorset_port_allocation`
- **Tags:** #port-capacity #usdp
- **Sources:**
    - Logs: usdp_uk_weekly__dorset_port_allocation__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__dorset_port_allocation__2026-11-30.log`) — “ERROR - No free QDD-400G ports on sc0.thlon slot 0/3 for UPG-SUP-0057; virtual stock empty”

### SC-ISS-0003 · UPG-SUP-0057 need date precedes linked TG0457 date by ~10 months

The weekly SuperCore planning run on 2026-11-30 flagged that upgrade UPG-SUP-0057 (sc0.eqmnc-sc0.thlon) is needed in 2027-02. The linked trigger TG0457 is dated 2027-12-06, about 10 months later, so the upgrade is exposed to a late-delivery risk. ^SC-ISS-0003

- **Status:** proposed · **Confidence:** 0.60 · explicit
- **Keys:** `UPG-SUP-0057`, `TG0457`, `sc0.eqmnc-sc0.thlon`, `sc0.eqmnc`, `sc0.thlon`
- **Tags:** #late-item #date-mismatch
- **Sources:**
    - Logs: usdp_uk_weekly__supercore_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__supercore_planning__2026-11-30.log`) — “UPG-SUP-0057 sc0.eqmnc-sc0.thlon needed 2027-02 but linked TG0457 date 2027-12-06”

### SC-ISS-0004 · Earliest and most severe SuperCore breaches are eqmnc-thlon LAGs

The eqmnc-thlon LAG sc0.eqmnc Bundle-Ether94 to sc0.thlon Bundle-Ether103 (4800 Gbps) breaches first, in 2027-02, and reaches 100.18% forecast utilisation. The next is sc1.eqmnc BE14 to sc1.thlon BE133 (3200 Gbps), breaching in 2027-11 at a peak of 91.5%. These are the most urgent augments. ^SC-ISS-0004

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `LAG~sc0.eqmnc:Bundle-Ether94~sc0.thlon:Bundle-Ether103`, `LAG~sc1.eqmnc:Bundle-Ether14~sc1.thlon:Bundle-Ether133`, `sc0.eqmnc`, `sc0.thlon`, `sc1.eqmnc`, `sc1.thlon`
- **Tags:** #urgent #eqmnc #thlon
- **Sources:**
    - Planning models: usdp_supercore_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_supercore_capacity_requirements_run412.csv`) — “LAG~sc0.eqmnc:Bundle-Ether94~sc0.thlon:Bundle-Ether103 capacity 4800, first breach 2027-02-01, max 100.18%”

### SC-ISS-0005 · Fluent scenario table path hard-coded to run412

The adapter hard-codes the scenario table for Fluent run 412. A new run needs a code change, and a stale run could feed the plan. ^SC-ISS-0005

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `fluent_scenario_table_run412.csv`
- **Tags:** #fluent #scenario #data-quality
- **Sources:**
    - GitHub (company repos): fluent_adapter.py (`sample_pack/07_repos/usdp/usdp/domains/supercore/fluent_adapter.py`) — “SCENARIO_TABLE = "05_models/fluent/fluent_scenario_table_run412.csv"”

### SC-ISS-0006 · BA-011 proposes +6% SuperCore demand from mobile

Proposed assumption BA-011 (Strategy, effective 2027-01) would add mobile and wholesale traffic to the SuperCore model as +6% SC demand. It is not yet approved. It relates to Mobile joining NDSS. ^SC-ISS-0006

- **Status:** proposed · **Confidence:** 0.75 · explicit · **Since:** 2027-01
- **Also relevant to:** [[MOBILE]]
- **Keys:** `BA-011`
- **Tags:** #forecast-assumption #unapproved #team:FCST
- **Sources:**
    - Business files: business_assumptions_register_rev14.xlsx / Assumptions (`sample_pack/08_business_logic/strategy/business_assumptions_register_rev14.xlsx`) — “BA-011,Mobile traffic onto modelled core,Strategy,SUPERCORE,Add mobile/wholesale traffic to SuperCore model,2027-01,+6% SC demand,proposed,14”

## Contradictions under review

_None._

## Open questions for reviewers

- **Q-SC-0001**: Is this new or a duplicate of SC-DEF-0001? Planned SC devices enter Fluent plan only from TG date (about [[SC#^SC-RULE-0005|SC-RULE-0005]])
- **Q-SC-0002**: SHARED-REL-0002 covers the scenario that references BA-011. This candidate is the assumption itself (+6% SC demand, proposed), so I treated it as a separate object. (about [[SC#^SC-ISS-0006|SC-ISS-0006]])
- **Q-SC-0003**: Is the TG0457 date of 2027-12-06 correct, or should it be around 2027-02 to match UPG-SUP-0057? Could it be a data-entry error? (about [[SC#^SC-ISS-0003|SC-ISS-0003]], [[SC#^SC-PRAC-0002|SC-PRAC-0002]], [[SC#^SC-FACT-0002|SC-FACT-0002]])
- **Q-SC-0004**: Is sc2.thlon the new device that sc0.eqmnc-sc0.thlon upgrade depends on? What interim capacity plan exists until TG0457? (about [[SC#^SC-ISS-0003|SC-ISS-0003]], [[SC#^SC-PRAC-0002|SC-PRAC-0002]], [[SC#^SC-FACT-0002|SC-FACT-0002]])
- **Q-SC-0005**: Why is UPG-SUP-0057 dated 2027-02-01 in Dorset when the plan's required_in_service was 2026-11-01, and who owns procuring the 88-LC1-36EH line card for sc0.thlon? (about [[SC#^SC-ISS-0001|SC-ISS-0001]], [[SHARED#^SHARED-DEF-0006|SHARED-DEF-0006]], [[SC#^SC-REL-0003|SC-REL-0003]], [[POP#^POP-ISS-0006|POP-ISS-0006]])
- **Q-SC-0006**: Why does UPG-POP-0039 have Dorset date 2027-04-12 when the plan required it in service by 2026-10-01? (about [[SC#^SC-ISS-0001|SC-ISS-0001]], [[SHARED#^SHARED-DEF-0006|SHARED-DEF-0006]], [[SC#^SC-REL-0003|SC-REL-0003]], [[POP#^POP-ISS-0006|POP-ISS-0006]])
- **Q-SC-0007**: Do the Dorset requests for TG0457 correspond to the TG0457 reference on UPG-SUP-0057 (+800G), or is TG0457 reused for the separate 4800G migration? (about [[SC#^SC-ISS-0001|SC-ISS-0001]], [[SHARED#^SHARED-DEF-0006|SHARED-DEF-0006]], [[SC#^SC-REL-0003|SC-REL-0003]], [[POP#^POP-ISS-0006|POP-ISS-0006]])
- **Q-SC-0008**: Does the 88-LC1-36EH proposal for sc0.thlon slot 0/5 need approval or a capex line before 2027-02-01? (about [[SC#^SC-ISS-0001|SC-ISS-0001]], [[SHARED#^SHARED-DEF-0006|SHARED-DEF-0006]], [[SHARED#^SHARED-PRAC-0004|SHARED-PRAC-0004]], [[SC#^SC-REL-0004|SC-REL-0004]], [[POP#^POP-FACT-0005|POP-FACT-0005]])
- **Q-SC-0009**: Is the sc0.thlon 0/3 shortage still current, given that the 12 optics from TG0457 are only freed in 2027-12, after UPG-SUP-0057? (about [[SC#^SC-ISS-0001|SC-ISS-0001]], [[SHARED#^SHARED-DEF-0006|SHARED-DEF-0006]], [[SHARED#^SHARED-PRAC-0004|SHARED-PRAC-0004]], [[SC#^SC-REL-0004|SC-REL-0004]], [[POP#^POP-FACT-0005|POP-FACT-0005]])
- **Q-SC-0010**: Why does DR-0002 list only the ta0.thlon end, with no pr0.thlon allocation? (about [[SC#^SC-ISS-0001|SC-ISS-0001]], [[SHARED#^SHARED-DEF-0006|SHARED-DEF-0006]], [[SHARED#^SHARED-PRAC-0004|SHARED-PRAC-0004]], [[SC#^SC-REL-0004|SC-REL-0004]], [[POP#^POP-FACT-0005|POP-FACT-0005]])
- **Q-SC-0011**: Is +2x400G the correct standard augment for every LAG, including 4800G LAGs? Does it account for lead time and for cases where utilisation remains over 70% after the upgrade? (about [[SC#^SC-RULE-0001|SC-RULE-0001]], [[SC#^SC-FACT-0004|SC-FACT-0004]], [[SC#^SC-ISS-0004|SC-ISS-0004]], [[SC#^SC-FACT-0005|SC-FACT-0005]], [[SC#^SC-DEF-0002|SC-DEF-0002]])
- **Q-SC-0012**: Is 100.18% forecast utilisation on eqmnc BE94-thlon BE103 an artefact of the model, or does it reflect real saturation? Should an interim action be taken before the 2027-02 breach? (about [[SC#^SC-RULE-0001|SC-RULE-0001]], [[SC#^SC-FACT-0004|SC-FACT-0004]], [[SC#^SC-ISS-0004|SC-ISS-0004]], [[SC#^SC-FACT-0005|SC-FACT-0005]], [[SC#^SC-DEF-0002|SC-DEF-0002]])
- **Q-SC-0013**: Are breach months after the first one repeated augment proposals, or a single augment per LAG? (about [[SC#^SC-RULE-0001|SC-RULE-0001]], [[SC#^SC-FACT-0004|SC-FACT-0004]], [[SC#^SC-ISS-0004|SC-ISS-0004]], [[SC#^SC-FACT-0005|SC-FACT-0005]], [[SC#^SC-DEF-0002|SC-DEF-0002]])
- **Q-SC-0014**: Is the 3-month lead time between required_in_service and breach month a fixed planning rule or a model parameter? (about [[SC#^SC-ISS-0001|SC-ISS-0001]], [[SHARED#^SHARED-RULE-0002|SHARED-RULE-0002]], [[SHARED#^SHARED-PRAC-0005|SHARED-PRAC-0005]], [[SHARED#^SHARED-RULE-0008|SHARED-RULE-0008]], [[POP#^POP-ISS-0009|POP-ISS-0009]])
- **Q-SC-0015**: Are UPG-POP-0039, UPG-POP-0102 and UPG-SUP-0057 already in flight? Their required dates (2026-10 and 2026-11) have passed. (about [[SC#^SC-ISS-0001|SC-ISS-0001]], [[SHARED#^SHARED-RULE-0002|SHARED-RULE-0002]], [[SHARED#^SHARED-PRAC-0005|SHARED-PRAC-0005]], [[SHARED#^SHARED-RULE-0008|SHARED-RULE-0008]], [[POP#^POP-ISS-0009|POP-ISS-0009]])
- **Q-SC-0016**: Why is the TG0457 reference attached to only 4 rows, and does TG0461 cover only UPG-POP-0039? (about [[SC#^SC-ISS-0001|SC-ISS-0001]], [[SHARED#^SHARED-RULE-0002|SHARED-RULE-0002]], [[SHARED#^SHARED-PRAC-0005|SHARED-PRAC-0005]], [[SHARED#^SHARED-RULE-0008|SHARED-RULE-0008]], [[POP#^POP-ISS-0009|POP-ISS-0009]])
- **Q-SC-0017**: Why do SuperCore thresholds (70%) differ from POP and CDN (75%)? (about [[SC#^SC-ISS-0001|SC-ISS-0001]], [[SHARED#^SHARED-RULE-0002|SHARED-RULE-0002]], [[SHARED#^SHARED-PRAC-0005|SHARED-PRAC-0005]], [[SHARED#^SHARED-RULE-0008|SHARED-RULE-0008]], [[POP#^POP-ISS-0009|POP-ISS-0009]])
- **Q-SC-0018**: Is BA-011 approved yet? The page was last modified 2026-10-02 and the status may be stale. (about [[SC#^SC-DEF-0001|SC-DEF-0001]], [[SC#^SC-FACT-0007|SC-FACT-0007]], [[SC#^SC-REL-0005|SC-REL-0005]], [[SC#^SC-DEC-0001|SC-DEC-0001]])
- **Q-SC-0019**: Is sc2.thlon still 'planned' for TG0457 on 2027-12-06, and what is the actual date of the wave 1 cutover? (about [[SC#^SC-DEF-0001|SC-DEF-0001]], [[SC#^SC-FACT-0007|SC-FACT-0007]], [[SC#^SC-REL-0005|SC-REL-0005]], [[SC#^SC-DEC-0001|SC-DEC-0001]])
- **Q-SC-0020**: Which optics and how many are freed by the sc0.thlon migration, and which Dorset virtual stock record do they go to? (about [[SC#^SC-DEF-0001|SC-DEF-0001]], [[SC#^SC-FACT-0007|SC-FACT-0007]], [[SC#^SC-REL-0005|SC-REL-0005]], [[SC#^SC-DEC-0001|SC-DEC-0001]])
- **Q-SC-0021**: Is run412 still the current Fluent scenario run, or should the path be parameterised? (about [[SC#^SC-RULE-0002|SC-RULE-0002]], [[SC#^SC-REL-0001|SC-REL-0001]], [[SC#^SC-RULE-0005|SC-RULE-0005]], [[SC#^SC-ISS-0005|SC-ISS-0005]])
- **Q-SC-0022**: Does the 0.70 steady-state threshold in SC-LINK-70 apply to all SC links, or only some? (about [[SC#^SC-RULE-0002|SC-RULE-0002]], [[SC#^SC-REL-0001|SC-REL-0001]], [[SC#^SC-RULE-0005|SC-RULE-0005]], [[SC#^SC-ISS-0005|SC-ISS-0005]])
- **Q-SC-0023**: Does the TG date gating use the TG's planned date or its actual completion date? (about [[SC#^SC-RULE-0002|SC-RULE-0002]], [[SC#^SC-REL-0001|SC-REL-0001]], [[SC#^SC-RULE-0005|SC-RULE-0005]], [[SC#^SC-ISS-0005|SC-ISS-0005]])
- **Q-SC-0024**: What is the effective date and price basis of these FY27 unit costs? Are they list prices or negotiated? (about [[SC#^SC-RULE-0003|SC-RULE-0003]], [[PNT#^PNT-FACT-0004|PNT-FACT-0004]], [[SHARED#^SHARED-ISS-0007|SHARED-ISS-0007]], [[SHARED#^SHARED-DEF-0017|SHARED-DEF-0017]], [[METRO#^METRO-FACT-0011|METRO-FACT-0011]])
- **Q-SC-0025**: Does lead_time_weeks run from purchase order to delivery or to in-service? (about [[SC#^SC-RULE-0003|SC-RULE-0003]], [[PNT#^PNT-FACT-0004|PNT-FACT-0004]], [[SHARED#^SHARED-ISS-0007|SHARED-ISS-0007]], [[SHARED#^SHARED-DEF-0017|SHARED-DEF-0017]], [[METRO#^METRO-FACT-0011|METRO-FACT-0011]])
- **Q-SC-0026**: There is no mobile item and no 100G/400G router chassis in the table. Are these costed elsewhere? (about [[SC#^SC-RULE-0003|SC-RULE-0003]], [[PNT#^PNT-FACT-0004|PNT-FACT-0004]], [[SHARED#^SHARED-ISS-0007|SHARED-ISS-0007]], [[SHARED#^SHARED-DEF-0017|SHARED-DEF-0017]], [[METRO#^METRO-FACT-0011|METRO-FACT-0011]])
- **Q-SC-0027**: Is opex_gbp_per_year for the BNG licence a recurring support fee, and is it per 16k sessions? (about [[SC#^SC-RULE-0003|SC-RULE-0003]], [[PNT#^PNT-FACT-0004|PNT-FACT-0004]], [[SHARED#^SHARED-ISS-0007|SHARED-ISS-0007]], [[SHARED#^SHARED-DEF-0017|SHARED-DEF-0017]], [[METRO#^METRO-FACT-0011|METRO-FACT-0011]])

## Change log

- `run-20261218-1204`: added 29
