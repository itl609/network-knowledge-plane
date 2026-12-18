---
type: domain
title: Mobile (mobile network; joining NDSS, may have no data yet)
description: 'Reviewed knowledge for the MOBILE domain: facts, rules, practices, decisions, issues.'
domain: MOBILE
tags:
- domain/MOBILE
status: draft
entry_count: 2
open_questions: 0
generated:
  by: nkp/0.1
  at: '2026-12-18T12:41:48Z'
sources:
- resource: kb/MOBILE.jsonl
  title: Machine-readable entries
---

# MOBILE · Mobile (mobile network; joining NDSS, may have no data yet)

> [!summary]
> The Mobile domain covers the mobile network and is described in the domain brief as joining NDSS, with possibly no data yet. Only two entries exist, and both are issues with proposed status. No rules or other entry types are recorded for this domain. MOBILE-ISS-0001 reports a contradiction under review: one page says Mobile is out of scope for NDSS and sits with NSDS, while the domain brief says Mobile is joining NDSS. MOBILE-ISS-0002 reports that CODEOWNERS in usdp has no entry for a mobile domain directory and no catch-all owner, so the domain may have no code or owner there yet.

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

### MOBILE-ISS-0001 · Mobile is out of scope for NDSS, sits with NSDS

This page says Mobile is out of scope for NDSS in this synthetic pack and sits with NSDS. That conflicts with the domain brief, which describes Mobile as joining NDSS and possibly having no data yet. ^MOBILE-ISS-0001

- **Status:** proposed · **Confidence:** 0.70 · explicit
- **Tags:** #scope #conflict
- **Sources:**
    - [Confluence: BB-DOC NDSS Domains and Wiki Structure](https://sky-group.atlassian.net.example-test/wiki/spaces/GNDSAS/pages/163158380/BB-DOC+NDSS+Domains+and+Wiki+Structure) — “NOTE: Mobile is out of scope for NDSS in this synthetic pack (sits with NSDS).”

### MOBILE-ISS-0002 · No CODEOWNERS entry for Mobile domain in usdp

CODEOWNERS has no entry for a mobile domain directory. Mobile is joining NDSS, so it may have no code or owner in usdp yet. It also has no catch-all owner. ^MOBILE-ISS-0002

- **Status:** proposed · **Confidence:** 0.50 · implicit
- **Keys:** `usdp/domains/cdn`, `usdp/domains/pnt`
- **Tags:** #gap #mobile #ownership
- **Sources:**
    - GitHub (company repos): CODEOWNERS (`sample_pack/07_repos/usdp/CODEOWNERS`) — “usdp/domains/cdn/ @cds-modelling usdp/domains/pnt/ @cds-modelling”

## Contradictions under review

_None._

## Open questions for reviewers

_None._

## Change log

- `run-20261218-1236`: added 2
