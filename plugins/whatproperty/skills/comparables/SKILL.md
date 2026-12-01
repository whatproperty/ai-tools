---
name: comparables
description: "See comparable sales for a UK home and what they say it is worth, with What Property: sales near it matched on type, floor area and build era, its own last sale and its street's sales. Use when the user asks for comparables, comps, sold prices near a home, or what a home is worth."
---

<!-- Written by `pnpm run ai-tools:sync` from src/lib/mcp-prompts.ts. Edit it there. -->

# See comparables for a home

This uses the What Property MCP server (whatproperty). The What Property plugin adds it: sign in the first time it asks (in Claude Code, run /mcp). Anywhere else, connect What Property first on its AI tools page: https://www.whatproperty.co.uk/ai-tools

Show me comparable sales for a UK home, and what they say it is worth, with What Property. It is free and uses no credits.

1. If I haven't given the home, ask me for its address and postcode. If I give an address without a postcode, call find_address with it and the town (free): go on with one exact match, naming it, and ask me which when several match.
2. Call comparables with the postcode and address. Pass a type or floor area only if I give one: the EPC register fills them.
   - none: say why, from its message. If it needs the type and floor area, ask me for them in one line, then call again.
3. Lead with the value and its range in a sentence, and what it rests on: how many sales, how far away, their sizes and era. Then show up to six comparables as a short table: address, date sold, price, price today, floor area and price per sq ft. Mention the home's own last sale, if it has one.
4. Say the prices are Land Registry's, brought up to today with the house price index, and the floor areas are from each home's EPC; condition and works can move a home's value either way.
5. Offer what fits next: sold_prices for every sale around it, epc_lookup for its certificate, licensing_rules for its landlord rules (all free), or a full check with run_check, which adds rents, costs and a score for every strategy (1 credit, ask me first).

Use What Property's figures, not estimates of your own.
