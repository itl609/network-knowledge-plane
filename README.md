# NDSS Network Knowledge Plane (wiki)

This repository is written by the knowledge-plane agents and reviewed by people.
Open it as an Obsidian vault, or read it on GitHub.

- `domains/<CODE>.md`: one page per domain (METRO, CDN, SC, POP, PNT, MOBILE) plus SHARED.
- `kb/*.jsonl`: the same entries as JSON lines, for other agents.
- `index.md`, `log.md`, `sources.md`: generated navigation.
- `.nkp/`: agent state and memory. Do not edit by hand.

## How to review a knowledge pull request

1. Read the contradictions and questions in the PR description first.
2. Answer a question in a PR comment that starts with its id, for example
   `Q-METRO-0002: 80% is correct, the Confluence page is stale.`
3. Approve or reject entries by id: `approve METRO-RULE-0003` or `reject CDN-FACT-0010: not true any more`.
4. State a general rule the agents should follow next time: `ruling: thresholds in thresholds.yaml win over Confluence.`
5. Merge the PR. Merged entries become `approved` on the next run, and your answers become rulings the agents remember.
