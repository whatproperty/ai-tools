# What Property

Finds and scores UK property deals (BTL, HMO, flip, BRRR, SA): search for homes or check a listing. Search homes for sale by goal, place and budget with Deal Finder, or browse the deals What Property's daily listings scan has already checked. Give it a Rightmove, Zoopla or OnTheMarket link, or a home's address and price, and it scores the home as a buy-to-let, HMO, serviced accommodation, flip and BRRR, with a verdict for each (Pursue, Borderline or Avoid) and every figure behind it: EPC, Land Registry sold prices, planning constraints, flood risk, crime and local rents.

It signs in with your What Property account (OAuth, the first time a tool is used). A free account has three checks from AI tools; reading saved checks, the deal sheet, the checked deals, area figures and the calculators are free. It is decision support, not regulated financial advice.

What Property's own promotion: when an account's free checks are used, or a tool is on a paid plan, the reply says so and links to What Property's free trial and plans. There are no affiliate links or third-party adverts.

It adds the What Property MCP server (`https://www.whatproperty.co.uk/mcp`) and these skills:

- **check-property**: Check a UK property deal with What Property: run a check from a listing link or the address, show the headline card and a short summary, and answer questions about it. Use when the user asks to check, analyse or score a property, or pastes a Rightmove, Zoopla or OnTheMarket link.
- **find-property**: Find UK homes for sale that fit what the user wants a property to do, with What Property's Deal Finder: search in plain words by goal, place, budget and bedrooms, see the homes ranked and tested, and check the best. Use when the user asks to find, search for or suggest a property or deal to buy.
- **area-market**: Research a UK area's property market with What Property's Market Atlas: prices by type, rents by bedrooms, yields, price growth, towns and postcode districts, the housing allowance and landlord rules, or rank councils on one figure. Use when the user asks about house prices, rents, yields or the market in a place, or where to invest.
- **verify-deal**: Challenge the rent, refurbishment, fees, end value and returns in a UK buy-to-let, flip or BRRR advert, screenshot or deal pack against a saved What Property check.
- **review-documents**: Review a UK auction pack, lease, survey or management accounts for risks and extra costs. Test their impact on a completed What Property check.
- **comparables**: See comparable sales for a UK home and what they say it is worth, with What Property: sales near it matched on type, floor area and build era, its own last sale and its street's sales. Use when the user asks for comparables, comps, sold prices near a home, or what a home is worth.
- **licensing**: Check the landlord rules for a UK postcode with What Property: selective licensing and its fee, HMO Article 4, HMO licensing, landlord registration in Scotland, Wales and Northern Ireland, short-let rules, and flood zones and planning constraints. Use when the user asks whether a home needs a licence, can be an HMO, or is in a flood zone or conservation area.
- **browse-deals**: Show UK homes for sale that What Property's daily listings scan has already checked in full and scored Pursue, by place, strategy and budget, from its public deal directory. Use when the user asks for property deals, investment properties or below-market homes for sale, or what deals there are in a place.
- **my-deals**: Show the checked deals on What Property that fit the user's saved buying brief, and which are new since they last looked. Use when the user asks what deals there are for them, what is new today or since a day, or for their matches.
- **property-calculators**: Work out UK property investment sums with What Property's free calculators: stamp duty, LBTT and LTT, buying costs, buy-to-let mortgages, bridging and refinancing, yields and returns, works, offers and developments, or score a deal's figures as a buy-to-let, HMO, flip, BRRR or serviced accommodation. Use when the user asks to calculate or work out the figures on a property or deal.

## Install

In Claude Code:

```
/plugin install whatproperty --marketplace whatproperty/ai-tools
```

Then run `/mcp` and sign in to What Property when it asks. For Cursor, Codex and other tools, see the [repository's README](../../README.md).

Use What Property Calculators to browse checked deals, research an area and run calculations without signing in. Connect What Property to check a listing, compare saved deals or review documents too. The other plugin in this repository is `whatproperty-calculators` (What Property Calculators).

- Website: https://www.whatproperty.co.uk/ai-assistants
- Documentation: https://www.whatproperty.co.uk/docs/mcp
- Privacy policy: https://www.whatproperty.co.uk/privacy
- Terms: https://www.whatproperty.co.uk/terms
- Support: support@whatproperty.co.uk
