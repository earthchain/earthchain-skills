# Earthchain Agent Skills

Agent Skills that help Claude use the **Earthchain** MCP server effectively.
Earthchain is a corporate carbon-accounting and ESG platform; its MCP server
exposes a **read-only**, account-scoped data connection (tools + prompt
playbooks) so you can analyse an organisation's emissions, energy, sites,
suppliers, products, targets and compliance posture with your own model.

These skills package the house rules and workflows that make those tools
reliable — most importantly the unit conventions, which are the single most
common source of error.

## Skills in this repository

| Folder | Skill | What it does |
|---|---|---|
| [`earthchain-footprint-analyst/`](earthchain-footprint-analyst/SKILL.md) | Earthchain Footprint Analyst | Answer numeric questions about emissions, energy and consumption — totals, top emitters, trends, anomalies, benchmarks. |
| [`earthchain-compliance-advisor/`](earthchain-compliance-advisor/SKILL.md) | Earthchain Compliance Advisor | Answer questions about reporting standards (GHG Protocol, CSRD/ESRS, IFRS S1/S2, SASB, GRI, SBTi, SECR), grounded in the compliance knowledge base. |
| [`earthchain-report-writer/`](earthchain-report-writer/SKILL.md) | Earthchain Report Writer | Draft cited narrative sections for a sustainability report. |

## Requirements

These skills assume the Earthchain MCP server is connected to your client
(Claude Desktop, Claude Code, etc.). They call the server's read-only tools and
follow its house rules — they never write or mutate data.
