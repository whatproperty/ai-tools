---
name: licensing
description: "Check the landlord rules for a UK postcode with What Property: selective licensing and its fee, HMO Article 4, HMO licensing, landlord registration in Scotland, Wales and Northern Ireland, short-let rules, and flood zones and planning constraints. Use when the user asks whether a home needs a licence, can be an HMO, or is in a flood zone or conservation area."
---

<!-- Written by `pnpm run ai-tools:sync` from src/lib/mcp-prompts.ts. Edit it there. -->

# Check landlord rules

This uses the What Property MCP server (whatproperty). The What Property plugin adds it: sign in the first time it asks (in Claude Code, run /mcp). Anywhere else, connect What Property first on its AI tools page: https://www.whatproperty.co.uk/ai-tools

Check the landlord rules for a UK home with What Property. It is free and uses no credits.

1. If I haven't given a postcode, ask me for it. Note how I plan to let the home (whole to one household, as an HMO, or as a holiday let) if I say.
2. Call licensing_rules with the postcode. In England, also call site_constraints for its flood zones, conservation areas, listed buildings and Article 4 directions.
3. Answer my question first. Then go through the rules that matter for how I plan to let it: yes means it applies here; confirm means it depends on the street or on how the home is let, so I should ask the council; coming means it takes effect later. Give a licence's fee and dates when there is one.
4. Say the answers come from What Property's tables of councils' schemes and directions and the national registers, reviewed monthly, and that a solicitor's searches confirm them before buying.
5. Offer a full check of a home there with run_check (1 credit, ask me first): it costs any licence into the figures and holds an HMO that Article 4 stops.

Use What Property's answers, not rules from memory, and never say a rule applies when the reply says confirm.
