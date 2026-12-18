---
type: domain
title: Mobile (mobile network; joining NDSS, may have no data yet)
description: 'Reviewed knowledge for the MOBILE domain: facts, rules, practices, decisions, issues.'
domain: MOBILE
tags:
- domain/MOBILE
status: draft
entry_count: 3
open_questions: 2
generated:
  by: nkp/0.1
  at: '2026-12-18T12:10:57Z'
sources:
- resource: kb/MOBILE.jsonl
  title: Machine-readable entries
---

# MOBILE · Mobile (mobile network; joining NDSS, may have no data yet)

> [!summary]
> The Mobile domain covers the mobile network and is joining NDSS, so it may have little or no data yet. The entries describe three proposed issues and no established rules. One issue is a contradiction under review: a page says Mobile is out of scope for NDSS and sits with NSDS, while the domain list given to the extractor says Mobile is joining NDSS. A second issue is that CODEOWNERS has no usdp/domains/mobile/ path, so Mobile has no assigned code owner, which is consistent with it only now joining. A third issue is that the 2026 planning policy has no Mobile thresholds, lead times or resilience rules, so Mobile currently has no policy basis.

## Key facts and relationships

_None yet._

## Rules, thresholds and policies

_None yet._

## Work practices and procedures

_None yet._

## Decisions

_None yet._

## Data sources and definitions

_None yet._

## Incidents and lessons

_None yet._

## Known issues and data quality

### MOBILE-ISS-0001 · Mobile scope: out of NDSS per page, but listed as joining

This page says Mobile is out of scope for NDSS in the synthetic pack and sits with NSDS. That conflicts with the domain list given to the extractor, which says Mobile is joining NDSS and may have no data yet. ^MOBILE-ISS-0001

- **Status:** proposed · **Confidence:** 0.60 · explicit
- **Tags:** #scope #conflict
- **Sources:**
    - [Confluence: BB-DOC NDSS Domains and Wiki Structure](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163158380/BB-DOC+NDSS+Domains+and+Wiki+Structure) — “NOTE: Mobile is out of scope for NDSS in this synthetic pack (sits with NSDS).”

### MOBILE-ISS-0002 · Mobile has no USDP code owner

CODEOWNERS lists no usdp/domains/mobile/ path, so Mobile has no assigned code owner. This is consistent with Mobile only now joining NDSS. ^MOBILE-ISS-0002

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `usdp`
- **Tags:** #gap #ownership
- **Sources:**
    - GitHub (company repos): CODEOWNERS (`sample_pack/07_repos/usdp/CODEOWNERS`) — “No usdp/domains/mobile/ path in CODEOWNERS”

### MOBILE-ISS-0003 · Mobile absent from 2026 planning policy

The policy has no Mobile thresholds, lead times or resilience rules, so Mobile has no policy basis yet. ^MOBILE-ISS-0003

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Also relevant to:** [[SHARED]]
- **Keys:** `NDSS-PLAN-POLICY-2026`
- **Tags:** #gap
- **Sources:**
    - Business files: planning_policy_2026.json (`sample_pack/08_business_logic/strategy/planning_policy_2026.json`) — “thresholds and lead_times keys: METRO, POP, SUPERCORE, CDN, PNT only”

## Contradictions under review

_None._

## Open questions for reviewers

- **Q-MOBILE-0001**: Is this new or a duplicate of SHARED-REL-0005? Mobile has no USDP code owner (about [[MOBILE#^MOBILE-ISS-0002|MOBILE-ISS-0002]])
- **Q-MOBILE-0002**: Is this new or a duplicate of SHARED-RULE-0004? Mobile absent from 2026 planning policy (about [[MOBILE#^MOBILE-ISS-0003|MOBILE-ISS-0003]])

## Change log

- `run-20261218-1204`: added 3
