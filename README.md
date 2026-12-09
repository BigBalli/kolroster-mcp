# KOL Roster for Claude and other MCP clients

![KOL Roster](assets/icon.svg)

Ask an AI assistant who leads research in a diabetes or cardiometabolic topic, in a country or a US state, and get answers from public records instead of guesswork: who publishes most as lead author, who runs the active trials, who is rising, and what industry payments are on file.

This repository holds:

- the connection details for the **KOL Roster remote MCP server** at `https://kolroster.com/mcp`,
- a **Claude plugin** that adds that server plus a `kol-research` skill, which teaches Claude how to read the rankings.

The server is run by [KOL Roster](https://kolroster.com), a database of researchers, clinicians and trial investigators in diabetes, obesity, fatty liver, kidney disease and heart failure, built from PubMed, ClinicalTrials.gov and US CMS Open Payments. How the scores work: [kolroster.com/app/about](https://kolroster.com/app/about).

## What you can ask

- "Who are the most active type 1 diabetes researchers in Texas?"
- "Which US investigators are leading GLP-1 trials right now?"
- "Show me Peter Rossing's profile: recent papers, trials and industry payments."
- "Who are the rising researchers in fatty liver disease?"
- "Who is on my advisory board list?"

## Tools

All tools are read-only (`readOnlyHint: true`). Each answer holds at most 10 people.

| Tool | What it answers |
|---|---|
| `search_kols` | The top 10 of a ranking by topic, country, US state, a name, institution or city, with filters for trial roles, rising researchers and Open Payments, and sorts by influence, trials, papers or payments. |
| `get_profile` | One person by name: institution, topic ranks, recent papers, trial roles, industry sponsors, co-authors and US Open Payments by company and type, with other people of the same name. |
| `rising_researchers` | Early-career researchers whose output is growing fastest, overall or in one topic. |
| `list_topics` | The 19 topics plus "all", database size and when each source was last updated. |
| `my_lists` | The lists saved on your KOL Roster account, and the people and notes on one. |

## Setup

The server signs in with OAuth: you never paste a key.

- **Claude**: Settings, Connectors, Add custom connector, then paste `https://kolroster.com/mcp`. Or install this plugin in Claude Code:

  ```
  /plugin install kolroster --marketplace BigBalli/kolroster-mcp
  ```

- **ChatGPT**: once KOL Roster is in ChatGPT's app directory, connect it there. Until then, developer mode can add a custom MCP server with the same address and OAuth sign-in.
- **Other MCP clients**: add a Streamable HTTP server at `https://kolroster.com/mcp`; the client discovers the OAuth server from the 401 it gets on the first request.

Signing in opens a KOL Roster page: enter your email, open the link it sends, and allow the connection. A new address gets a free account, which shows the top 10 of any ranking and 5 profiles a month without trial roles, payments or co-authors; the Pro plan opens everything. Searches and profiles count toward the same daily limits as the website. Disconnect any time under Connected apps on your [account page](https://kolroster.com/app/account).

Full instructions: [kolroster.com/connect](https://kolroster.com/connect/).

## Privacy

The server receives each tool request (a topic, a region, a name) and answers it without storing it. It never sees your conversation. It keeps the connection record and hashed tokens, and counts requests per day by tool and app. Full policy: [kolroster.com/privacy](https://kolroster.com/privacy/).

## Support

Email hello@kolroster.com, or see [kolroster.com/connect](https://kolroster.com/connect/).

## License

The contents of this repository are released under the MIT License. The data served by the KOL Roster MCP server is not part of this repository and is not covered by that license.
