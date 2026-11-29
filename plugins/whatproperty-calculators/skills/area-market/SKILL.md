---
name: area-market
description: "Research a UK area's property market with What Property's Market Atlas: prices by type, rents by bedrooms, yields, price growth, towns and postcode districts, the housing allowance and landlord rules, or rank councils on one figure. Use when the user asks about house prices, rents, yields or the market in a place, or where to invest."
---

<!-- Written by `pnpm run ai-tools:sync` from src/lib/mcp-prompts.ts. Edit it there. -->

# Research an area

This uses the What Property Calculators MCP server (whatproperty-calculators), which is free and needs no sign-in. The What Property Calculators plugin adds it. Anywhere else, add it by its address: https://www.whatproperty.co.uk/mcp/calculators

Tell me about a UK area's property market with What Property's Market Atlas. It is free and uses no credits.

1. For one place (a council, a town or a postcode), call area_market with it. If it answers choose, ask me in one line which I meant. For a question across places ("where do terraces yield most in the North West under £150k?"), call rank_areas with the measure, region, propertyType and maxPrice it needs, then area_market for any I ask about.
2. Answer my question first, in a sentence or two, from the figures returned: a typical home's price, the rent for its bedrooms, its gross yield and its price growth over one and five years, set against its region and Great Britain where that helps. For a postcode, lead with its own sector's or district's sales, then its council's. For a town, use its own row in towns, then the council's.
3. Say what the figures are: yields are gross (a year's rent over the price, before costs), rents are ONS averages for the whole council, Scotland's prices are index averages, and give the months they run to.
4. Bring in the landlord rules when they matter to what I plan (an Article 4 direction for an HMO, selective licensing for a let), and the housing allowance for a let to tenants on Universal Credit.
5. Give me the area's url. Then offer what fits next: browse_deals for deals already checked there (the browse-deals skill, free), property-calculators to work out a deal's figures (free), or, to search all homes for sale there or check one in full, the signed-in What Property server, connected from https://www.whatproperty.co.uk/ai-assistants.

Use What Property's figures, not estimates of your own, and say when a figure is missing rather than guess.
