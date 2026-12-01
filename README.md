# What Property for AI tools

Plugins for [What Property](https://www.whatproperty.co.uk), the UK property investor toolkit, for Claude (Claude Code, Cowork and claude.ai), Cursor and Codex. Each plugin adds one of What Property's hosted MCP servers and the skills that use it. There is no code to run: the servers are hosted at whatproperty.co.uk, and this repository holds only their addresses, manifests and skills.

| Plugin | MCP server | Sign-in | Skills |
| --- | --- | --- | --- |
| [`whatproperty`](plugins/whatproperty) | What Property, `https://www.whatproperty.co.uk/mcp` | Your What Property account (OAuth); 3 free checks | check-property, find-property, area-market, comparables, licensing, browse-deals, property-calculators |
| [`whatproperty-calculators`](plugins/whatproperty-calculators) | What Property Calculators, `https://www.whatproperty.co.uk/mcp/calculators` | None | property-calculators, comparables, licensing, area-market, browse-deals |

Just want the sums or an area's figures? Use What Property Calculators, no account needed. Want a home scored and saved? Use What Property, which includes the calculators too.

## Install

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

**Anywhere else** (Claude and ChatGPT connectors, VS Code, Windsurf and other MCP clients): add the server by its address. See https://www.whatproperty.co.uk/ai-assistants for each tool's steps.

## About this repository

The files here are written by What Property's own build from the same text the servers use, so a skill here always matches the server it calls. Please open an issue rather than a pull request, or email support@whatproperty.co.uk.

What Property is decision support, not regulated financial advice.
