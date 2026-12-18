---
type: domain
title: SuperCore (national backbone, core refresh)
description: 'Reviewed knowledge for the SC domain: facts, rules, practices, decisions, issues.'
domain: SC
tags:
- domain/SC
status: draft
entry_count: 37
open_questions: 0
generated:
  by: nkp/0.1
  at: '2026-12-18T16:10:43Z'
sources:
- resource: kb/SC.jsonl
  title: Machine-readable entries
---

# SC · SuperCore (national backbone, core refresh)

> [!summary]
> SuperCore is the national IP/MPLS backbone, built as two planes (sc0 and sc1) across THLON, BLLON, EQMNC and TCBIR, with PR, CDN and PT attachments and 400G-member LAGs of 1.6T to 4.8T. The main planning rules are SC-LINK-70, which adds 2x400G to a LAG at 70% steady-state utilisation, and SC-SRLG-N1, which requires post-failure utilisation of at most 1.0 and triggers an augment or re-route; the two are approved as separate entries even though the code checks them in one function. Planning uses a 26-week lead time, the longest of any domain. The most urgent risk is sc0.eqmnc to sc0.thlon (4800G), the hottest link at a 77.74% maximum peak, forecast to breach from 2027-02 and reach 100.18%; 19 of 32 LAGs breach 70% by 2029 in run 412, with breaches staggered by month. A timing conflict is open: UPG-SUP-0057 is needed by 2027-02 but its linked trigger TG0457 and refresh wave 1 change CHG0331602 (draft, high risk) are dated 2027-12-06, and NDSS-304 is considering bringing TG0457 forward or an interim augment. Related issues include no free QDD-400G ports on sc0.thlon slot 0/3, an unreleased recovery fix, and a hard-coded scenario table for run 412; adding mobile and wholesale traffic remains proposed under BA-011 and is modelled only in scenario SC-412-03.

## Key facts and relationships

### SC-FACT-0001 · sc2.thlon is the sole planned SuperCore device

sc2.thlon is the only planned device. It is the only 8818, the only device with a null serial, and the only one with atg 57 (all others are 2). It looks like a SuperCore build or refresh at THLON that has not yet been deployed. ^SC-FACT-0001

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Keys:** `sc2.thlon`, `THLON`, `sc0.thlon`, `TG0457`
- **Tags:** #planned
- **Sources:**
    - PlanNet: dcim_nes.json (`sample_pack/01_plannet/dcim_nes.json`) — “sc2.thlon | sc | planned | THLON | serial null | atg 57 | 8818”
    - [Confluence: BB-DOC-SC SuperCore Domain Overview](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163015838/BB-DOC-SC+SuperCore+Domain+Overview) — “SuperCore refresh wave 1 introduces sc2.thlon (Cisco 8818, status planned) under transition group TG0457 dated 2027-12-06. Links from sc0.thlon migrate to sc2.thlon; Dorset virtual stock reuses freed optics.”

### SC-FACT-0002 · SuperCore weekly planning inputs and need-vs-TG date check

The weekly SuperCore planning task loads a Fluent plan file and a scenario table. It uses SR-TE colouring v2. It also compares each upgrade's need date with the date of its linked TG and logs a warning on a mismatch. ^SC-FACT-0002

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `Fluent`, `PlanNet`
- **Tags:** #usdp_uk_weekly #supercore_planning #SR-TE
- **Sources:**
    - Logs: usdp_uk_weekly__supercore_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__supercore_planning__2026-11-30.log`) — “Loading Fluent plan file + scenario table (SR-TE colouring v2)”
    - [Confluence: BB-DOC-SC SuperCore Domain Overview](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163015838/BB-DOC-SC+SuperCore+Domain+Overview) — “Planning uses the Fluent plan file built from a PlanNet snapshot plus the scenario table.”

### SC-FACT-0003 · Dorset virtual stock supports SuperCore migrations in one plan

On 2026-12-02 the uSDP technical discussion demonstrated Dorset virtual stock for a SuperCore migration. Decommission and commission are handled in the same plan, so optics and line cards freed by decommissions can be reused. The Dorset README describes the same mechanism. ^SC-FACT-0003

- **Status:** proposed · **Confidence:** 0.89 · explicit · **Since:** 2026-12-02
- **Keys:** `Dorset`, `uSDP`, `dorset`, `NDSS-306`, `sc0.thlon`
- **Sources:**
    - [Confluence: BB-DOC-MTG Meeting notes 2026-12-02 uSDP Technical Discussion](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163150461/BB-DOC-MTG+Meeting+notes+2026-12-02+uSDP+Technical+Discussion) — “Demonstrated Dorset virtual stock for SuperCore migration (decommission + commission in the same plan).”
    - [Confluence: BB-DOC-SC How-to Dorset Virtual Stock for Migrations](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163110866/BB-DOC-SC+How-to+Dorset+Virtual+Stock+for+Migrations) — “When an upgrade plan contains a decommission and a commission (migration), enable virtual stock. Optics and cards freed by the decommission return to the virtual stock and are reused by later additions before new hardwa…”
    - GitHub (company repos): README.md (`sample_pack/07_repos/dorset/README.md`) — “Virtual stock tracks optics/LCs freed by decommissions for reuse.”
    - Jira: jira_ndss_issues_export.csv (`sample_pack/09_work_tracking/jira_ndss_issues_export.csv`) — “Decom + commission in same plan; reuse optics from sc0.thlon.”

### SC-FACT-0004 · SR-TE colouring v2 steers SkyCDN IPv6 traffic; 26-week lead time

SR-TE colouring v2 supports IPv6 destination policies. These are used to steer SkyCDN IPv6 traffic to selected exits, for example BT transit. The page gives a lead time of 26 weeks. ^SC-FACT-0004

- **Status:** proposed · **Confidence:** 0.83 · explicit
- **Also relevant to:** [[CDN]]
- **Keys:** `SR-TE colouring v2`, `SC-ROUTING`
- **Tags:** #srte #ipv6 #skycdn
- **Sources:**
    - [Confluence: BB-DOC-SC Planning Rules and SR-TE Colouring](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163055433/BB-DOC-SC+Planning+Rules+and+SR-TE+Colouring) — “SR-TE colouring v2 supports IPv6 destination policies, used to steer SkyCDN IPv6 traffic to selected exits (e.g. BT transit). Lead time 26 weeks.”
    - GitHub (company repos): fluent_adapter.py (`sample_pack/07_repos/usdp/usdp/domains/supercore/fluent_adapter.py`) — “SR-TE colouring v2 steers SkyCDN IPv6 to selected exits (see Confluence SC-ROUTING page).”

### SC-FACT-0005 · SuperCore SR-TE colouring v2 in Fluent adapter

SuperCore modelling uses SR-TE colouring, and version 2 was implemented in the Fluent adapter on 2026-07-02. ^SC-FACT-0005

- **Status:** proposed · **Confidence:** 0.60 · explicit · **Since:** 2026-07-02
- **Keys:** `a02b9e4`
- **Tags:** #SR-TE #Fluent
- **Sources:**
    - GitHub (company repos): GIT_LOG.txt (`sample_pack/07_repos/usdp/GIT_LOG.txt`) — “commit a02b9e4 2026-07-02 core-modelling supercore: SR-TE colouring v2 in Fluent adapter”

### SC-FACT-0006 · SuperCore LAGs carry the highest capacity at 400G members

SuperCore LAGs are the largest: sc.sc-sc has 8 to 12 x 400G members (3.2T to 4.8T) and sc.pr-sc has 4 to 8 members. CDN agg-sc and PNT pt-sc links are 4 to 6 x 400G (1.6T to 2.4T). ^SC-FACT-0006

- **Status:** proposed · **Confidence:** 0.75 · implicit
- **Keys:** `sc.sc-sc`, `sc.pr-sc`, `cdn.agg-sc`, `pnt.pt-sc`
- **Tags:** #capacity
- **Sources:**
    - PlanNet: dcim_interface_links.json (`sample_pack/01_plannet/dcim_interface_links.json`) — “sc.sc-sc 400G 16 links members 8..12 capacity 3200000..4800000; sc.pr-sc members 4..8”

### SC-FACT-0007 · sc0.eqmnc–sc0.thlon is the hottest SuperCore link, about 78% peak

The hottest SuperCore link is sc0.eqmnc to sc0.thlon (4800G), with a mean daily peak of 67.9% and a maximum of 77.74%. It is the only link that reaches 70% or more, and all 47 such link-days belong to it. The next hottest links peak at 67.6% or below. Priority for SuperCore capacity planning is the eqmnc and thlon corridor. ^SC-FACT-0007

- **Status:** proposed · **Confidence:** 0.85 · implicit
- **Keys:** `sc0.eqmnc`, `sc0.thlon`, `LAG~sc0.eqmnc:Bundle-Ether94~sc0.thlon:Bundle-Ether103`
- **Tags:** #hotspot #capacity #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_supercore_snmp_link_peak_daily.csv (`sample_pack/03_metrics/snmp/uk_supercore_snmp_link_peak_daily.csv`) — “SQL grouped by link: max peak_util_pct 77.74 on LAG~sc0.eqmnc:Bundle-Ether94~sc0.thlon:Bundle-Ether103 (4800G, avg 67.9); 47 rows have peak_util_pct>=70”

### SC-FACT-0008 · SuperCore utilisation distribution: most links 35–68%

Most SuperCore links peak between 35% and 68%. Highest after the top link are pr0.eqmnc–sc0.eqmnc, sc1.eqmnc–sc1.thlon, sc1.bllon–sc1.eqmnc and pr1.bllon–sc1.bllon, all above 64% at peak. Lowest-use links, below 40%, include pr0.bllon–sc0.bllon, pr1.thlon–sc1.thlon and sc0.tcbir–sc1.tcbir. ^SC-FACT-0008

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `sc1.eqmnc`, `sc1.thlon`, `sc1.bllon`, `pr0.eqmnc`, `sc0.eqmnc`, `pr1.bllon`, `pr0.bllon`, `sc0.bllon`, `pr1.thlon`, `sc0.tcbir`, `sc1.tcbir`, `pr0.thlon`, `sc0.thlon`
- **Tags:** #utilisation #distribution #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_supercore_snmp_link_peak_daily.csv (`sample_pack/03_metrics/snmp/uk_supercore_snmp_link_peak_daily.csv`) — “Top by max util: pr0.eqmnc-sc0.eqmnc 67.58; sc1.eqmnc-sc1.thlon 66.13; sc1.bllon-sc1.eqmnc 65.04; pr1.bllon-sc1.bllon 64.95; pr0.thlon-sc0.thlon 64.94”

### SC-FACT-0009 · SuperCore refresh wave 1 change CHG0331602 is draft and high risk

CHG0331602 is a Draft, High-risk Normal change planned for 2027-12-06 to 2027-12-07. It commissions sc2.thlon and migrates sc0.thlon links as SuperCore refresh wave 1. It is linked to TG0457. It is the longest change window in the export, at about 29 hours. ^SC-FACT-0009

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `CHG0331602`, `sc2.thlon`, `sc0.thlon`, `TG0457`
- **Tags:** #change #refresh #high-risk
- **Sources:**
    - ITSM (Spark): spark_changes_export.csv (`sample_pack/04_logs/itsm/spark_changes_export.csv`) — “CHG0331602,Normal,Draft,2027-12-06 00:00:00,2027-12-07 05:00:00,sc2.thlon,SuperCore refresh wave 1 - commission sc2.thlon, migrate sc0.thlon links,High,TG0457”

### SC-FACT-0011 · Most urgent SuperCore LAG: eqmnc-thlon Bundle-Ether94 breaches from Feb 2027

The sc0.eqmnc to sc0.thlon LAG (Bundle-Ether94/103, 4800 Gbps) breaches from 2027-02, 35 of 36 months. Its forecast peaks at 100.18%, the only value above 100%, so it is the most urgent SuperCore augment. The next is sc1.eqmnc to sc1.thlon (Bundle-Ether14/133, 3200 Gbps), first breach 2027-11 and peak 91.5%. ^SC-FACT-0011

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `LAG~sc0.eqmnc:Bundle-Ether94~sc0.thlon:Bundle-Ether103`, `sc0.eqmnc`, `sc0.thlon`, `sc1.eqmnc`, `sc1.thlon`
- **Tags:** #urgent #eqmnc-thlon
- **Sources:**
    - Planning models: usdp_supercore_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_supercore_capacity_requirements_run412.csv`) — “LAG~sc0.eqmnc:Bundle-Ether94~sc0.thlon:Bundle-Ether103, 4800 Gbps, first breach 2027-02-01, 35 breach months, max 100.18%”

### SC-FACT-0012 · SuperCore breaches are staggered; 13 LAGs stay under 70%

Breaches are staggered. Two LAGs breach in 2027, eight more in 2028 (pr0.eqmnc, pr1.pledi, pr0.thlon, sc0.bllon-tcbir, sc1.bllon-eqmnc and others), and nine in 2029, the last in 2029-10 (pr0.tcbir Bundle-Ether44, 1600 Gbps). The 13 non-breaching LAGs peak at 69.43% or below. Augments can therefore be sequenced by first-breach month. ^SC-FACT-0012

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Also relevant to:** [[POP]]
- **Keys:** `run412`, `pr0.eqmnc`, `pr1.pledi`, `pr0.thlon`, `sc0.bllon`, `sc1.bllon`, `pr0.tcbir`
- **Tags:** #sequencing
- **Sources:**
    - Planning models: usdp_supercore_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_supercore_capacity_requirements_run412.csv`) — “First breaches: 2028-02 (2 LAGs), 2028-04 (3), 2028-06, 2028-07, 2028-10, then 2029-02 to 2029-10 for 9 more”

### SC-FACT-0013 · Worked example: SC migration reuses 12 ZR optics

Worked example: decommissioning the 4800G sc0.thlon<->sc0.bllon link (DR-0003) and adding a 4800G sc2.thlon<->sc0.bllon link (DR-0004), both dated 2027-12-06, resulted in 12 x QDD-400G-ZR-S optics being reused from virtual stock. The Dorset input pairs the decommission and the add with the same date and capacity. ^SC-FACT-0013

- **Status:** proposed · **Confidence:** 0.80 · explicit · **Since:** 2027-12-06
- **Keys:** `DR-0003`, `DR-0004`, `sc0.thlon`, `sc0.bllon`, `sc2.thlon`, `QDD-400G-ZR-S`, `QDD-400G-ZR-`
- **Tags:** #example #optics
- **Sources:**
    - [Confluence: BB-DOC-SC How-to Dorset Virtual Stock for Migrations](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163110866/BB-DOC-SC+How-to+Dorset+Virtual+Stock+for+Migrations) — “dorset_input: DR-0003 decommission sc0.thlon<->sc0.bllon -4800G 2027-12-06 DR-0004 add sc2.thlon<->sc0.bllon +4800G 2027-12-06 result: 12 x QDD-400G-ZR-S reused from virtual stock”

### SC-FACT-0014 · Device templates: 8818 is new for SC refresh; platform port capacities

The Dorset device templates define the Cisco 8818 as a new device for the SC refresh. It has 18 slots (0/0 to 0/17) of 36x400G ports each, using the 88-LC1-36EH line card and a QDD-400G-ZR-S default optic. The 8812 has 12 such slots (432 ports). The NCS-5508 is the legacy 100G platform: 8 slots of 36x QSFP28-100G, NC55-36X100G cards and a QSFP28-100G-LR4 optic. The 8201-32FH is a fixed 32-port 400G device that supports 4x100G breakout. ^SC-FACT-0014

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `8818`, `8812`, `8201-32FH`, `NCS-5508`, `88-LC1-36EH`, `QDD-400G-ZR-S`, `QDD-400G-ZR-`
- **Tags:** #hardware #capacity #refresh
- **Sources:**
    - GitHub (company repos): templates.json (`sample_pack/07_repos/dorset/templates.json`) — “"8818": {... "line_card": "88-LC1-36EH", "default_optic": "QDD-400G-ZR-S", "_note": "new device for SC refresh"}”

### SC-REL-0001 · SuperCore topology: dual planes sc0/sc1 with pr uplinks

SuperCore runs as two planes, sc0 and sc1. Provider routers (pr0 and pr1) at the PoP sites bllon, thlon, eqmnc, tcbir, pledi, ldlee, brbri and gsgla uplink to the sc router of matching plane number. The core sites are bllon, thlon, eqmnc and tcbir, with inter-site and inter-plane LAGs between them. Link names follow the pattern LAG~neA:BundleEtherX~neB:BundleEtherY. ^SC-REL-0001

- **Status:** proposed · **Confidence:** 0.55 · implicit
- **Keys:** `sc0`, `sc1`, `pr0`, `pr1`, `sc1.eqmnc`, `sc1.tcbir`, `sc1.thlon`, `sc0.eqmnc`, `pr0.thlon`, `sc0.thlon`
- **Tags:** #topology #naming #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_supercore_snmp_link_peak_daily.csv (`sample_pack/03_metrics/snmp/uk_supercore_snmp_link_peak_daily.csv`) — “ne2 values: sc1.eqmnc (1092), sc1.tcbir (910), sc1.thlon (910), sc0.eqmnc (910)...; link names LAG~pr0.thlon:Bundle-Ether78~sc0.thlon:Bundle-Ether111”

### SC-REL-0002 · TG0457 migration reuses optics via Dorset virtual stock

In Dorset run412, TG0457 is modelled as a migration. The 4800G sc0.thlon<->sc0.bllon link is decommissioned and an equal 4800G sc2.thlon<->sc0.bllon link is added on 2027-12-06. The 12 QDD-400G-ZR-S optics freed by DR-0003 go to virtual stock and are reused by DR-0004, so no new optics are needed. ^SC-REL-0002

- **Status:** proposed · **Confidence:** 0.80 · implicit
- **Also relevant to:** [[SHARED]]
- **Keys:** `TG0457`, `DR-0003`, `DR-0004`, `sc0.thlon`, `sc2.thlon`, `sc0.bllon`, `run412`, `QDD-400G-ZR-`
- **Tags:** #dorset #virtual-stock #migration
- **Sources:**
    - Planning models: dorset_input_run412.csv (`sample_pack/05_models/dorset/dorset_input_run412.csv`) — “DR-0003,TG0457,sc0.thlon,sc0.bllon,-4800,2027-12-06,decommission / DR-0004,TG0457,sc2.thlon,sc0.bllon,4800,2027-12-06,add; output: DR-0003 RETURNED_TO_VIRTUAL_STOCK x12; DR-0004 OK (12 optics reused)”

### SC-REL-0003 · TG0457 linked to four thlon-related upgrades, one overdue

TG0457 is the tg_ref on four rows: UPG-CDN-0026, UPG-SUP-0040, UPG-SUP-0054 and UPG-SUP-0057. All of them involve thlon links. UPG-SUP-0057, sc0.eqmnc to sc0.thlon, is required in service by 2026-11-01, which is already past. ^SC-REL-0003

- **Status:** proposed · **Confidence:** 0.75 · explicit
- **Keys:** `TG0457`, `UPG-SUP-0057`, `UPG-SUP-0040`, `UPG-SUP-0054`, `UPG-CDN-0026`, `sc0.eqmnc`, `sc0.thlon`
- **Tags:** #tg-linkage
- **Sources:**
    - Planning models: usdp_upgrade_plan_run412.csv (`sample_pack/05_models/usdp/usdp_upgrade_plan_run412.csv`) — “UPG-SUP-0057 ... 2027-02-01,70.24,4800,Gbps,70,True,AUGMENT_LAG_+2x400G,2026-11-01,TG0457”

## Rules, thresholds and policies

### SC-RULE-0001 · NPA owns SR-TE re-steer during incidents

NPA owns traffic engineering responses during incidents, specifically SR-TE re-steer. ^SC-RULE-0001

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `SR-TE`
- **Tags:** #team:NPA #SR-TE #incident-response
- **Sources:**
    - [Confluence: BB-DOC-NPA Night's Watch and Kamara Alerting](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163118785/BB-DOC-NPA+Night's+Watch+and+Kamara+Alerting) — “NPA owns traffic engineering responses (SR-TE re-steer) during incidents.”

### SC-RULE-0002 · New device types need a templates.json entry

Dorset needs an entry in templates.json for any new device type, for example the 8818. Without it the device type cannot be modelled. ^SC-RULE-0002

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Also relevant to:** [[SHARED]]
- **Keys:** `templates.json`, `8818`
- **Tags:** #dorset #templates
- **Sources:**
    - [Confluence: BB-DOC-SC How-to Dorset Virtual Stock for Migrations](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163110866/BB-DOC-SC+How-to+Dorset+Virtual+Stock+for+Migrations) — “A new device type (e.g. 8818) needs an entry in templates.json.”

### SC-RULE-0003 · SC-LINK-70: augment LAG by 2x400G at 70% steady-state

SuperCore planning rule SC-LINK-70 triggers when a LAG's steady-state utilisation reaches 70% or more. The action is AUGMENT_LAG_+2x400G, i.e. add 2x400G to the LAG. ^SC-RULE-0003

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `SC-LINK-70`
- **Tags:** #planning-rules #lag
- **Sources:**
    - [Confluence: BB-DOC-SC Planning Rules and SR-TE Colouring](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163055433/BB-DOC-SC+Planning+Rules+and+SR-TE+Colouring) — “SC-LINK-70 steady-state LAG util >= 70% AUGMENT_LAG_+2x400G”

### SC-RULE-0004 · SuperCore run412 breach rule: 70% threshold triggers LAG augment

In USDP run 412 the SuperCore model checks forecast link peak utilisation against a 70% threshold over 2027-01 to 2029-12. 287 of 1152 LAG-month rows breach, and 19 of 32 LAGs breach within the horizon. Every breaching row carries the proposed action AUGMENT_LAG_+2x400G, and no non-breaching row does. ^SC-RULE-0004

- **Status:** proposed · **Confidence:** 0.90 · implicit
- **Keys:** `run412`, `AUGMENT_LAG_+2x400G`
- **Tags:** #usdp #threshold
- **Sources:**
    - Planning models: usdp_supercore_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_supercore_capacity_requirements_run412.csv`) — “SQL: count breach=287; proposed_action AUGMENT_LAG_+2x400G on 287 rows; breach_noaction=0, action_nobreach=0. 19 of 32 LAGs breach.”

### SC-RULE-0005 · New device types need a Dorset templates.json entry

Dorset needs a templates.json entry for every new device type. The topology for new devices comes from PlanNet plus the scenario table. The repo's templates.json is at version 5 and defines device slots, ports and default optics. ^SC-RULE-0005

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `templates.json`, `PlanNet`, `Dorset`
- **Sources:**
    - [Confluence: BB-DOC-MTG Meeting notes 2026-12-02 uSDP Technical Discussion](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163150461/BB-DOC-MTG+Meeting+notes+2026-12-02+uSDP+Technical+Discussion) — “New devices need a templates.json entry; topology for new devices comes from PlanNet + scenario table.”

### SC-RULE-0006 · SC-SRLG-N1: post-SRLG-failure overload triggers augment or re-route

SuperCore rule SC-SRLG-N1 applies when utilisation after an SRLG failure exceeds 100%. The action is to augment capacity or re-route traffic. ^SC-RULE-0006

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `SC-SRLG-N1`
- **Tags:** #planning-rules #srlg #resilience
- **Sources:**
    - [Confluence: BB-DOC-SC Planning Rules and SR-TE Colouring](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163055433/BB-DOC-SC+Planning+Rules+and+SR-TE+Colouring) — “SC-SRLG-N1 post-SRLG-failure util > 100% augment / re-route”

### SC-RULE-0007 · SuperCore LAG planning rule: 400G members spread across line cards

The Dorset planning templates (version 5) set SuperCore LAG members to 400G. They require that members are not paired within the same slot and that they are spread across line cards. ^SC-RULE-0007

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `templates.json`, `8812`, `8818`
- **Tags:** #lag #dorset #line-card-diversity
- **Sources:**
    - GitHub (company repos): templates.json (`sample_pack/07_repos/dorset/templates.json`) — “"SC": {"lag_member_rate": "400G", "same_slot_pair": false, "spread_across_lcs": true}”

### SC-RULE-0008 · SuperCore thresholds and SRLG N-1 resilience

SuperCore links are planned at 0.70 utilisation with SRLG-aware N-1 resilience and a 26-week lead time, the longest of all domains. ^SC-RULE-0008

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `thresholds.yaml`
- **Tags:** #threshold #lead-time
- **Sources:**
    - GitHub (company repos): thresholds.yaml (`sample_pack/07_repos/usdp/config/thresholds.yaml`) — “supercore: link_util: 0.70 resilience: srlg_n_minus_1 lead_time_weeks: 26”

### SC-RULE-0009 · Fluent plan adds planned devices only from TG date

The SuperCore Fluent adapter builds the plan from a PlanNet snapshot and a scenario table. Devices with status=planned, such as sc2.thlon, are added to the plan only from their TG date. ^SC-RULE-0009

- **Status:** proposed · **Confidence:** 0.80 · explicit
- **Keys:** `sc2.thlon`, `fluent_adapter.py`
- **Tags:** #fluent #plannet #planned-devices
- **Sources:**
    - GitHub (company repos): fluent_adapter.py (`sample_pack/07_repos/usdp/usdp/domains/supercore/fluent_adapter.py`) — “Planned devices (status=planned, e.g. sc2.thlon) are only added from their TG date.”

### SC-RULE-0010 · SC-LINK-70: SRLG N-1 limits of 1.0 post-failure and 0.70 steady state

SuperCore N-1 SRLG testing fails each SRLG in turn. Post-failure utilisation must be at most 1.0, and steady-state utilisation must be at most 0.70 (rule SC-LINK-70). ^SC-RULE-0010

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `SC-LINK-70`
- **Tags:** #srlg #n-1 #threshold
- **Sources:**
    - GitHub (company repos): fluent_adapter.py (`sample_pack/07_repos/usdp/usdp/domains/supercore/fluent_adapter.py`) — “Fail each SRLG; post-failure util <= 1.0 and steady-state <= 0.70 (SC-LINK-70).”

### SC-RULE-0011 · SC-LINK-70 and SC-SRLG-N1 are two separate rules

SC-LINK-70 is the steady-state LAG utilisation rule: utilisation of 70% or more triggers action AUGMENT_LAG_+2x400G. SC-SRLG-N1 is a separate rule: post-SRLG-failure utilisation above 100% (limit 1.0) triggers augment or re-route. The code checks both in one function, but they must be kept as separate entries. ^SC-RULE-0011

- **Status:** approved · **Confidence:** 0.95 · explicit
- **Verified by:** @itl609 (PR #3)
- **Sources:**
    - reviewer: Answer to Q-SC-0004 (`@itl609 (PR #3)`) — “They are two different rules. SC-LINK-70 is steady-state LAG utilisation of 70% or more, and the action is AUGMENT_LAG_+2x400G. SC-SRLG-N1 is post-SRLG-failure utilisation above 100% (limit 1.0), and the action is augme…”

## Work practices and procedures

### SC-PRAC-0001 · Planned SuperCore devices excluded from base topology until trigger TG

The SuperCore planning job leaves planned devices out of the base topology until their linked trigger (TG) date is reached. sc2.thlon is excluded until TG0457. The late TG0457 date therefore also delays the topology capacity that sc2.thlon would add. ^SC-PRAC-0001

- **Status:** proposed · **Confidence:** 0.70 · implicit · **Since:** 2026-11-30
- **Keys:** `sc2.thlon`, `TG0457`
- **Tags:** #topology #planned-device #usdp_uk_weekly
- **Sources:**
    - Logs: usdp_uk_weekly__supercore_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__supercore_planning__2026-11-30.log`) — “sc2.thlon (planned) excluded from base topology until TG0457”

## Decisions

### SC-DEC-0001 · Mobile and wholesale traffic only in scenario SC-412-03 pending BA-011

Adding mobile and wholesale traffic to the SuperCore model is proposed under BA-011 but not yet approved. Until approval it is modelled only in scenario SC-412-03. ^SC-DEC-0001

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Also relevant to:** [[MOBILE]]
- **Keys:** `BA-011`, `SC-412-03`
- **Tags:** #scenario #proposal
- **Sources:**
    - [Confluence: BB-DOC-SC SuperCore Domain Overview](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163015838/BB-DOC-SC+SuperCore+Domain+Overview) — “Mobile and wholesale traffic is proposed to be added to the SuperCore model (BA-011). Until approved it is modelled only in scenario SC-412-03.”

## Data sources and definitions

### SC-DEF-0001 · SuperCore daily link peak table definition and method

The table holds one row per SuperCore LAG link per day. It covers 32 links and 182 days, from 2026-06-15 to 2026-12-13. Each row is the p95 of 5-minute samples inside the evening peak window. Peak hours fall between 20:00 and 21:15 UTC. Inbound is the dominant direction. Peak_in is typically 1,000 to 3,700 Gbps and peak_out is 40 to 680 Gbps. Utilisation appears to be based on inbound traffic against capacity_gbps. ^SC-DEF-0001

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `uk_supercore_snmp_link_peak_daily`
- **Tags:** #snmp #utilisation #method #team:NPA
- **Sources:**
    - Metrics (BigQuery): uk_supercore_snmp_link_peak_daily.csv (`sample_pack/03_metrics/snmp/uk_supercore_snmp_link_peak_daily.csv`) — “method: p95_5min_in_peak_window (5824 rows); peak_hour_utc range 20:00:00 .. 21:15:00; peak_in_gbps / peak_out_gbps / peak_util_pct”

### SC-DEF-0002 · Definition of SuperCore capacity requirements table

Each row is one SuperCore LAG, named LAG~<devA>:<bundle>~<devB>:<bundle>, for one month. It gives forecast_util_pct, the capacity in Gbps, the threshold, a breach flag and the proposed action. The table has 32 LAGs, 36 months and 1152 rows. Capacities are 1600, 2400, 3200, 4000 or 4800 Gbps. ^SC-DEF-0002

- **Status:** proposed · **Confidence:** 0.70 · implicit
- **Keys:** `usdp_supercore_capacity_requirements_run412`, `pr0.thlon`, `sc0.thlon`
- **Tags:** #schema #team:FCST
- **Sources:**
    - Planning models: usdp_supercore_capacity_requirements_run412.csv (`sample_pack/05_models/usdp/usdp_supercore_capacity_requirements_run412.csv`) — “object format LAG~pr0.thlon:Bundle-Ether78~sc0.thlon:Bundle-Ether111; capacity 1600..4800 Gbps”

### SC-DEF-0003 · SuperCore scope: national IP/MPLS backbone and sites

SuperCore is the national IP/MPLS backbone. It has sc0/sc1 routers at THLON, BLLON, EQMNC and TCBIR, inter-site LAGs, and PR/CDN/PT attachments. ^SC-DEF-0003

- **Status:** proposed · **Confidence:** 0.90 · explicit
- **Keys:** `THLON`, `BLLON`, `EQMNC`, `TCBIR`
- **Tags:** #supercore #scope
- **Sources:**
    - [Confluence: BB-DOC-SC SuperCore Domain Overview](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163015838/BB-DOC-SC+SuperCore+Domain+Overview) — “SuperCore is the national IP/MPLS backbone: sc0/sc1 routers at THLON, BLLON, EQMNC and TCBIR, inter-site LAGs, and PR/CDN/PT attachments.”

## Incidents and lessons

_None yet._

## Known issues and data quality

### SC-ISS-0001 · sc0.thlon slot 0/3 out of QDD-400G ports; new line card proposed

On 2026-11-30 the Dorset port allocation task found no free QDD-400G ports on sc0.thlon slot 0/3 for UPG-SUP-0057 because virtual stock was empty. It then proposed a new 88-LC1-36EH line card on sc0.thlon slot 0/5. ^SC-ISS-0001

- **Status:** proposed · **Confidence:** 0.50 · explicit
- **Keys:** `sc0.thlon`, `UPG-SUP-0057`, `88-LC1-36EH`
- **Tags:** #port-allocation #dorset #capacity
- **Sources:**
    - Logs: usdp_uk_weekly__dorset_port_allocation__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__dorset_port_allocation__2026-11-30.log`) — “No free QDD-400G ports on sc0.thlon slot 0/3 for UPG-SUP-0057; virtual stock empty”

### SC-ISS-0002 · Fluent adapter hard-codes scenario table for run412

The adapter hard-codes the scenario table path for Fluent run 412. A new run would need a code change, and the table could become stale. ^SC-ISS-0002

- **Status:** proposed · **Confidence:** 0.60 · implicit
- **Keys:** `fluent_scenario_table_run412.csv`
- **Tags:** #fluent #scenario #hardcoded
- **Sources:**
    - GitHub (company repos): fluent_adapter.py (`sample_pack/07_repos/usdp/usdp/domains/supercore/fluent_adapter.py`) — “SCENARIO_TABLE = "05_models/fluent/fluent_scenario_table_run412.csv"”

### SC-ISS-0003 · UPG-SUP-0057 need date 2027-02 precedes linked TG0457 date 2027-12

Upgrade UPG-SUP-0057 on the SuperCore link sc0.eqmnc-sc0.thlon is needed by 2027-02. Its linked trigger TG0457 is dated 2027-12-06, about 10 months later. The usdp_uk_weekly supercore_planning run on 2026-11-30 flagged this as a warning. ^SC-ISS-0003

- **Status:** proposed · **Confidence:** 0.90 · explicit · **Since:** 2026-11-30
- **Keys:** `UPG-SUP-0057`, `TG0457`, `sc0.eqmnc-sc0.thlon`, `sc0.eqmnc`, `sc0.thlon`
- **Tags:** #timing-mismatch #upgrade #usdp_uk_weekly
- **Sources:**
    - Logs: usdp_uk_weekly__supercore_planning__2026-11-30.log (`sample_pack/04_logs/composer_usdp/usdp_uk_weekly__supercore_planning__2026-11-30.log`) — “UPG-SUP-0057 sc0.eqmnc-sc0.thlon needed 2027-02 but linked TG0457 date 2027-12-06”

### SC-ISS-0005 · Recovery function regression fixed on local branch, unreleased

The recovery function in the uSDP/Dorset tooling had regressed. A fix exists on a local branch and has not yet been released. ^SC-ISS-0005

- **Status:** proposed · **Confidence:** 0.60 · explicit
- **Keys:** `Dorset`, `uSDP`
- **Sources:**
    - [Confluence: BB-DOC-MTG Meeting notes 2026-12-02 uSDP Technical Discussion](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163150461/BB-DOC-MTG+Meeting+notes+2026-12-02+uSDP+Technical+Discussion) — “Recovery function had regressed; fix on a local branch, to be released.”

### SC-ISS-0006 · SuperCore upgrade needed 2027-02 but TG0457 lands 2027-12

UPG-SUP-0057 for sc0.thlon-sc0.eqmnc is needed by 2027-02, but TG0457 is scheduled for 2027-12-06. NDSS-304 considers bringing TG0457 forward or an interim augment. ^SC-ISS-0006

- **Status:** proposed · **Confidence:** 0.85 · explicit
- **Keys:** `NDSS-304`, `UPG-SUP-0057`, `TG0457`, `sc0.thlon`, `sc0.eqmnc`
- **Tags:** #timing-gap #kp-storyline
- **Sources:**
    - Jira: jira_ndss_issues_export.csv (`sample_pack/09_work_tracking/jira_ndss_issues_export.csv`) — “UPG-SUP-0057 needed 2027-02, TG0457 2027-12-06.”

## Contradictions under review

_None._

## Open questions for reviewers

_None._

## Answered questions

- **Q-SC-0001**: Is this new or a duplicate of SC-ISS-0001? TG0457 migration reuses optics via Dorset virtual stock
    - **Answer** (@itl609 (PR #3)): New. SC-REL-0002 (TG0457 migration reuses 12 optics through Dorset virtual stock) is a separate fact from the need-date issue in SC-ISS-0001. Keep it.
- **Q-SC-0002**: Is this new or a duplicate of SC-ISS-0001? UPG-SUP-0057 need date conflicts with linked TG0457 date
    - **Answer** (@itl609 (PR #3)): Duplicate. The UPG-SUP-0057 need date (2027-02) versus TG0457 (2027-12-06) is already SC-ISS-0001.
- **Q-SC-0003**: Is this new or a duplicate of SHARED-FACT-0001?
    - **Answer** (@itl609 (PR #3)): Duplicate of SHARED-FACT-0001.
- **Q-SC-0004**: SC-LINK-70 is described in Confluence as an augment trigger at 70% steady-state, and in code as an SRLG N-1 test with a 1.0 post-failure limit and a 0.70 steady-state limit. Are these two parts of the same rule, or two different rules sharing one ID?
    - **Answer** (@itl609 (PR #3)): They are two different rules. SC-LINK-70 is steady-state LAG utilisation of 70% or more, and the action is AUGMENT_LAG_+2x400G. SC-SRLG-N1 is post-SRLG-failure utilisation above 100% (limit 1.0), and the action is augment or re-route. The code checks both in one function, but they must be separate entries. → [[SC#^SC-RULE-0011|SC-RULE-0011]]

## Rejected by reviewers

Kept so the agents do not propose them again.

- ~~SC-FACT-0010 · ~~ (rejected by @itl609 (PR #3))
- ~~SC-ISS-0004 · UPG-SUP-0057 need date conflicts with linked TG0457 date~~ (rejected by @itl609 (PR #3))

## Change log

- `run-20261218-1610`: added 1, updated 2
- `run-20261218-1236`: added 38
