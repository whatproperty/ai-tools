---
name: browse-deals
description: "Show UK homes for sale that What Property's daily listings scan has already checked in full and scored Pursue, by place, strategy and budget, from its public deal directory. Use when the user asks for property deals, investment properties or below-market homes for sale, or what deals there are in a place."
---

# Browse checked deals

This uses the What Property MCP server (whatproperty). The What Property plugin adds it: sign in to What Property the first time it asks. Anywhere else, connect What Property first from the AI tools page on its website.

Show me UK property deals that What Property has already checked, from its deal directory. It is free and uses no credits.

1. From my words, take a place (a region, city or town; leave it out for the whole UK), a strategy (btl, hmo, flip, brrr or sa) and a top price, then call browse_deals. If it names the places with deals today because it didn't know mine, offer me the nearest of them.
2. Show me the deals as a short list, best first: the kind of home and its town, the asking price (and any price cut), the score and what it is scored as, and its headline figures. Use scoredAs for the figures even when the preview leads with a different strategy. If figuresUnavailable is true, say the figures are missing. Say how many were found, and give me the directory page for the rest.
3. Say each was checked on standard investor assumptions, so my own deposit, rate and costs can change the score, and that a listing can sell or change price after it was checked.
4. For one I like, give me its url: its preview adds the full check, with the address and agent, to my What Property account (the first is free, then each uses a check credit).
5. If none fit, offer what fits next: a wider place or a higher budget, or a search of every home for sale for my goal, which What Property's Deal Finder does: the find-property skill if you have it, otherwise on What Property's website.

Use What Property's figures, not estimates of your own, and never guess a deal's address.
