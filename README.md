# What Property for AI tools

Plugins and MCP servers for [What Property](https://www.whatproperty.co.uk), the UK property investor toolkit, for Claude (Claude Code, Cowork and claude.ai), VS Code and GitHub Copilot, Cursor and Codex. Each plugin adds one of What Property's hosted MCP servers and the skills that use it. There is no code to run: the servers are hosted at whatproperty.co.uk, and this repository holds only their addresses, manifests and skills.

| Plugin | MCP server | Sign-in | Skills |
| --- | --- | --- | --- |
| [`whatproperty`](plugins/whatproperty) | What Property, `https://www.whatproperty.co.uk/mcp` | Your What Property account (OAuth); 3 free checks | check-property, find-property, area-market, verify-deal, review-documents, comparables, licensing, browse-deals, my-deals, property-calculators |
| [`whatproperty-calculators`](plugins/whatproperty-calculators) | What Property Calculators, `https://www.whatproperty.co.uk/mcp/calculators` | None | property-calculators, comparables, licensing, area-market, browse-deals |

Use What Property Calculators to browse checked deals, research an area and run calculations without signing in. Connect What Property to check a listing, compare saved deals or review documents too.

## The MCP servers

Both servers are remote and hosted by What Property: connect to the address over Streamable HTTP, with nothing to install or run. They are in the official MCP Registry as `uk.co.whatproperty/mcp` and `uk.co.whatproperty/calculators`.

### What Property

`https://www.whatproperty.co.uk/mcp`, signed in with your What Property account (OAuth, the first time a tool is used).

Finds and scores UK property deals (BTL, HMO, flip, BRRR, SA): search for homes or check a listing. Search homes for sale by goal, place and budget with Deal Finder, or browse the deals What Property's daily listings scan has already checked. Give it a Rightmove, Zoopla or OnTheMarket link, or a home's address and price, and it scores the home as a buy-to-let, HMO, serviced accommodation, flip and BRRR, with a verdict for each (Pursue, Borderline or Avoid) and every figure behind it: EPC, Land Registry sold prices, planning constraints, flood risk, crime and local rents.

| For | Tools |
| --- | --- |
| Your deal steps | `record_deal_step`, `list_deal_steps` |
| Your buying brief | `get_buying_brief`, `save_buying_brief`, `deal_alerts` |
| Find homes | `find_deals`, `browse_deals`, `nearby_listings`, `find_address` |
| Check a deal | `run_check`, `reanalyse_check`, `list_checks`, `get_check`, `compare_checks`, `verify_deal`, `review_documents`, `model_scenario`, `calculate_offer`, `get_check_image`, `get_report`, `share_check` |
| Research an area | `area_market`, `rank_areas`, `comparables`, `estimate_rent`, `sold_prices`, `epc_lookup`, `licensing_rules`, `site_constraints` |
| Run the numbers | `list_calculators`, `run_calculator` |
| Share a deal | `make_deal_image` |
| Your account | `get_account` |

A free account has three checks from AI tools. `run_check`, `reanalyse_check` and a `find_deals` search that finds homes each use a credit, and the assistant says so before it runs one; every other tool is free.

### What Property Calculators

`https://www.whatproperty.co.uk/mcp/calculators`, with no sign-in. Nothing is saved but the deal images you make.

Free UK property calculators, checked deals, and house prices, rents and yields by area. No sign-in. Work out stamp duty, LBTT and LTT, buying costs, buy-to-let mortgages, bridging and refinancing, yields and returns, works and offers, or score a deal's own figures as a buy-to-let, HMO, flip, BRRR or serviced accommodation. Ask about any UK council, town or postcode's prices, rents, yields and landlord rules from What Property's Market Atlas, built on open government data.

| For | Tools |
| --- | --- |
| Check a deal | `preview_check` |
| Run the numbers | `list_calculators`, `run_calculator` |
| Research an area | `area_market`, `rank_areas`, `estimate_rent`, `sold_prices`, `epc_lookup`, `licensing_rules`, `site_constraints` |
| Find homes | `browse_deals` |
| Share a deal | `make_deal_image` |

## Use them

Ask in your own words, and the assistant picks the tools. For example:

- Is this a good buy-to-let? (paste a Rightmove, Zoopla or OnTheMarket link)
- Find a 3-bed buy-to-let around Sunderland under £120k
- What are rents and yields like in Leeds for a 2-bed flat?
- How much stamp duty on a £180,000 second home?
- Work out the yield on a £95,000 terrace let at £650 a month
- Where do terraces yield most in the North West under £150k?

A check answers with a verdict for each strategy and the figures behind it, and links to the full check on whatproperty.co.uk.

## Install

**VS Code and GitHub Copilot**

Add either server, or both, to `.vscode/mcp.json` (or your user `mcp.json`):

```json
{
  "servers": {
    "whatproperty": {
      "type": "http",
      "url": "https://www.whatproperty.co.uk/mcp"
    },
    "whatproperty-calculators": {
      "type": "http",
      "url": "https://www.whatproperty.co.uk/mcp/calculators"
    }
  }
}
```

Start the server, and VS Code opens What Property's sign-in the first time (the Calculators need none). Then ask Copilot Chat in agent mode.

**Claude Code**

```
/plugin install whatproperty --marketplace whatproperty/ai-tools
/plugin install whatproperty-calculators --marketplace whatproperty/ai-tools
```

Then run `/mcp` and sign in to What Property when it asks (the Calculators need no sign-in).

**Codex**

```
codex plugin marketplace add whatproperty/ai-tools
```

Then install either plugin from the What Property marketplace.

**Cursor**: install from the Cursor Marketplace, or add this repository as a team marketplace.

**Anywhere else** (Claude and ChatGPT connectors, Windsurf and other MCP clients): add the server by its address. See https://www.whatproperty.co.uk/ai-assistants for each tool's steps.

## About this repository

The files here are written by What Property's own build from the same text the servers use, so a skill here always matches the server it calls. Please open an issue rather than a pull request, or email support@whatproperty.co.uk.

What Property is decision support, not regulated financial advice.
