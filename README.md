# GEOboom for Claude

GEOboom gets your brand mentioned on the pages that ChatGPT, Perplexity and Google's AI Overviews cite when your buyers ask about your market. The same outreach also wins links for traditional SEO. It finds the publishers whose pages rank and get cited for your keywords. It then pitches each one a personal email from your own mailboxes, answers the replies, and records the mentions and links you agree.

This plugin connects Claude to GEOboom and teaches it how to run that work well.

- **The GEOboom connector** (`https://api.geoboom.io/mcp`). It uses the same operations as the GEOboom app, so Claude sees what you see and follows the same rules.
- **Three skills.**
  - `run-campaign`: from a brand to scheduled pitches. It covers choosing keywords or AI prompts, finding and deciding prospects, testing a template, and scheduling.
  - `work-inbox`: reading publishers' replies and giving each thread its next step, whether that's replying, snoozing, passing or forwarding.
  - `record-deals`: writing the brand's entry for a publisher's article, turning an agreed thread into a deal, and checking placements stay live.
- **One command.** `/geoboom:today` gives a read-only morning briefing: what needs you, how campaigns are doing, and payments owed.

## Getting started

In Claude, install GEOboom from the directory. In Claude Code:

```
/plugin install geoboom --marketplace geoboom-io/claude-plugin
```

You need a GEOboom account: [geoboom.io](https://www.geoboom.io). After installing, Claude asks you to sign in to GEOboom. An owner of the organisation then approves the connection and chooses what Claude may do. Reading, editing campaigns, spending credits, sending email and recording deals are separate permissions, and spending and sending start switched off.

Then ask things like:

- "How are my GEOboom campaigns doing?"
- "Find prospects for 'best AI visibility tools' and show me the best ones."
- "Which publishers replied, and what do they want?"
- "The publisher agreed. Record the deal from the thread."

## Results

- **30 publisher offers in 10 days, for 10 minutes of the client's time.** That was 215 publishers contacted for a global IT services brand, with a 14% reply rate. [Case study](https://www.geoboom.io/case-studies/it-services-brand-mentions)
- **Named 2nd in Google's AI Overview and 1st on Perplexity's shortlist.** It took one email and 18 days from pitch to live placement, and the placement cost $0.50 with no publisher fee. [Case study](https://www.geoboom.io/case-studies/growpad-ai-overview)
- **38 publisher offers in 39 days, with DR 70+ sites from $60.** That came from 433 publishers contacted for a software studio, and 32 of the offers named a price. [Case study](https://www.geoboom.io/case-studies/software-studio-publisher-prices)

## How it compares

- [Best AI link building and outreach software: 7 tools compared](https://www.geoboom.io/blog/best-ai-link-building-outreach-software)
- [10 best MCP servers for link building and outreach](https://www.geoboom.io/blog/best-mcp-servers-for-link-building)
- [12 best GEO tools: track, create, earn mentions](https://www.geoboom.io/blog/best-geo-tools)

### Learn more

- [Link building MCP: outreach from Claude, ChatGPT or Cursor](https://www.geoboom.io/blog/link-building-mcp): a campaign run from chat, from an empty account to a recorded deal.
- [GEOboom MCP docs](https://www.geoboom.io/docs/mcp): connecting, permissions, and every tool.
- [How to rank in ChatGPT and AI Overviews: 7 steps](https://www.geoboom.io/blog/how-to-rank-in-chatgpt)

## Safety

Claude asks before anything leaves GEOboom. That includes sending email, scheduling pitches, launching a campaign, spending credits, and publishing to WordPress. Every send carries an idempotency key, so a retry never sends twice. Tools that delete something are marked destructive.

Some things can only be done in the GEOboom app: billing and buying credits or mailboxes, managing members, deleting projects or campaigns, and connecting WordPress.

## Data

The plugin itself contains no code and sends nothing anywhere: it is the connector's address, instructions (skills) and one command. Everything goes through the GEOboom connector, under the permissions an owner approved, as described in the [privacy policy](https://www.geoboom.io/privacy).

- Documentation: https://www.geoboom.io/docs/mcp
- Support: https://www.geoboom.io/support (support@geoboom.io)
- Terms: https://www.geoboom.io/terms
