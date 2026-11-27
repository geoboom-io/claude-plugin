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

## Safety

Claude asks before anything leaves GEOboom. That includes sending email, scheduling pitches, launching a campaign, spending credits, and publishing to WordPress. Every send carries an idempotency key, so a retry never sends twice. Tools that delete something are marked destructive.

Some things can only be done in the GEOboom app: billing and buying credits or mailboxes, managing members, deleting projects or campaigns, and connecting WordPress.

## Data

The plugin itself contains no code and sends nothing anywhere: it is the connector's address, instructions (skills) and one command. Everything goes through the GEOboom connector, under the permissions an owner approved, as described in the [privacy policy](https://www.geoboom.io/privacy).

- Documentation: https://www.geoboom.io/docs/mcp
- Support: support@geoboom.io
- Terms: https://www.geoboom.io/terms
