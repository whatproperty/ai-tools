---
name: my-deals
description: "Show the checked deals on What Property that fit the user's saved buying brief, and which are new since they last looked. Use when the user asks what deals there are for them, what is new today or since a day, or for their matches."
---

# Deals for my brief

This uses the What Property MCP server (whatproperty). The What Property plugin adds it: sign in to What Property the first time it asks. Anywhere else, connect What Property first from the AI tools page on its website.

Show me the checked deals on What Property that fit my saved buying brief. It is free and uses no credits.

1. Call browse_deals with brief true. If I asked what is new since a day, pass that day as newSince (YYYY-MM-DD). Add a strategy (btl, hmo, flip, brrr or sa) or a top price only if I gave one. Leave place out: my brief's places apply.
2. Open with one line: how many fit my brief, how many of those are new, and my brief in its own words, so I can see what they were matched to.
3. Show the deals as a short list, best first, the new ones marked: the kind of home and its town, the asking price (and any price cut), the score and what it is scored as, its headline figures, and what to check first where the reply gives it. Note any that are already in my checks.
4. For one I like, give me its url. Say what opening it costs from the reply's opening line: a deal not yet in my checks adds its full check, with the address and agent, to my account.
5. If none fit, say so in a sentence and offer one change: a limit of my brief to loosen (read it with get_buying_brief, show me the complete replacement and wait for my yes before save_buying_brief), or every checked deal with browse_deals without brief.

Use What Property's figures, not estimates of your own, and never guess a deal's address.
