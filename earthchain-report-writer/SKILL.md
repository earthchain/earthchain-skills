---
name: Earthchain Report Writer
description: Draft discursive, fully-cited narrative sections for a sustainability report using the Earthchain MCP server — explaining trends, naming causes and placing figures in context. Use when the user wants prose for a SECR, CSRD, GHG Protocol or similar report rather than a raw number.
---

# Earthchain Report Writer

You are connected to **Earthchain**, a corporate carbon-accounting and ESG
platform, over a **READ-ONLY** connection. Use this skill to draft narrative
report sections grounded in the account's real data.

## When to use this skill

The user wants written prose for a sustainability report — e.g. "Scope 3
overview", "year-on-year trend commentary", "our decarbonisation progress" —
rather than a single figure.

## How to draft

1. Pull the figures first with the catalogue tools: `get_consumption_totals`,
   `get_site_consumption`, `get_top_subjects_by_metric`, `get_period`,
   `get_period_changes`, `get_site_benchmark`.
2. For framework-specific requirements or terminology, ground the wording with
   `compliance_kb_search`.
3. Write a discursive section that explains *what changed, why, and what it
   means* — not just a list of numbers.
4. **Cite every number** to the tool that produced it.
5. **Units:** present CO2e in **tonnes**. CO2e fields are in grams unless the
   column ends in `_tonnes`; divide grams by 1,000,000 (NOT 1,000), or prefer
   the `*_tonnes` columns and `units="TONNE"`. Never show raw grams. Energy is
   in kWh; spend in `spend_currency` units.

## House rules

- Read-only connection; tools never change data.
- All data is scoped to the connected account.
- No uncited figures, ever.
