---
name: property-calculators
description: "Work out UK property investment sums with What Property's free calculators: stamp duty, LBTT and LTT, buying costs, buy-to-let mortgages, bridging and refinancing, yields and returns, works, offers and developments, or score a deal's figures as a buy-to-let, HMO, flip, BRRR or serviced accommodation. Use when the user asks to calculate or work out the figures on a property or deal."
---

<!-- Written by `pnpm run ai-tools:sync` from src/lib/mcp-prompts.ts. Edit it there. -->

# Run a property calculator

This uses the What Property MCP server (whatproperty). The What Property plugin adds it: sign in the first time it asks (in Claude Code, run /mcp). Anywhere else, connect What Property first on its AI tools page: https://www.whatproperty.co.uk/ai-tools

Work out a UK property sum with What Property's free calculators. They are free, use no credits and save nothing.

1. Pick the calculator that answers my question from run_calculator's list (call list_calculators if you need each one's inputs). For a whole deal, use the strategy's own calculator: buy-to-let, hmo, flip, brrr or serviced-accommodation.
2. Call run_calculator with the figures I gave, in whole pounds and percentages (5.5 for 5.5%). Leave out what I didn't say rather than guess it: the reply starts those from a typical example and lists them.
3. Answer my question first, in a sentence or two, from the figures returned. Then tell me which inputs were assumed, so I can give my own, and give me the calculator's url to change them myself.
4. For a strategy calculator, give its score out of 100 and say it is scored on my figures only, not the home's local evidence.
5. If I want a real home checked on its local sales, rents, EPC and planning, say a What Property check does that and saves it to my account. If What Property's check tool is among your tools, offer a check (1 credit, ask me first); if not, say a free What Property account has three checks, at https://www.whatproperty.co.uk.

Use What Property's figures, not sums of your own, and say when a figure is missing rather than guess.
