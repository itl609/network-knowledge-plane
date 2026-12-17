---
type: reference
title: Source systems
description: Systems the agents read and how items are counted
---
# Source systems

| System | Items seen in the last run |
| --- | --- |
| Business files | 5 |
| Confluence | 21 |
| GitHub (company repos) | 15 |
| Grafana | 1 |
| ITSM (Spark) | 2 |
| Jira | 1 |
| Logs | 10 |
| Metrics (BigQuery) | 9 |
| Night's Watch alerts | 1 |
| PlanNet | 7 |
| Planning models | 9 |
| Sauron | 17 |

## Join keys

Identifiers that link the same object across systems:

- **device**: PlanNet nes.name == Sauron site/site1/site2 == SNMP ne1/ne2 == syslog host == ITSM cmdb_ci
- **link**: PlanNet interface-links.id == metrics interface_link_id; LAG~ne1:if~ne2:if == uSDP object
- **cablelink**: cablelink_reference / _cablelink_id across Sauron metro tables
- **peer_port**: peer_port_id == PlanNet circuits.cct_no == netflow peer_port_id
- **forecast_run**: _run_id / run_id -> group_run_id_mapping
- **change**: tg_ref (PlanNet TG) <-> upgrade plan <-> ITSM changes
- **incident**: INC number across alerts, ITSM, Confluence PIR, Jira
