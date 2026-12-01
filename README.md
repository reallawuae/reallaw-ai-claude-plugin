# realLaw AI for Claude

The official [realLaw AI](https://reallaw.ai) plugin for Claude. realLaw AI is a research platform for published UAE legislation, legal news, and legislation digests. This plugin brings it into Claude: ask a legal question in your own language, and Claude finds the relevant laws in realLaw AI, reads them in full, and answers with links to the source documents.

The plugin includes the UAE Legislation Research skill and a connection to the realLaw AI server. All you need is a realLaw AI account on any plan.

## Installation

### Claude Code

Install the plugin with one command (Claude Code 2.1.275 or later):

```sh
claude plugin install reallaw-ai --marketplace reallawuae/reallaw-ai-claude-plugin
```

Inside a Claude Code session, the same works as `/plugin install reallaw-ai --marketplace reallawuae/reallaw-ai-claude-plugin`.

Then connect your account: run `/mcp`, select `reallaw-ai`, and choose **Authenticate**. Your browser opens the realLaw AI sign-in page; sign in and approve access.

### Claude apps

1. Create a ZIP of the plugin files with `.claude-plugin/plugin.json` at the archive root. Include `.mcp.json`, `skills/`, this README, and the license.
2. In Claude, open **Customize > Plugins > Add > Upload plugin** and select the ZIP.
3. Open the plugin's **Connectors** tab, choose **Connect**, then sign in to realLaw AI and approve access.

Your organization may require an owner to enable the connector first.

## What you can do

- Find a law by its title, number, year, or citation.
- Research a legal topic and narrow results by jurisdiction, authority, document type, status, field of law, and release date.
- Get summaries, explanations, and comparisons of laws, with a link to every source document.
- Follow legislation news and digests for any period.
- Check your account's access, how much of the monthly document limit is left (in percent), and when it resets.

## Example requests

- “Use realLaw AI to find Federal Decree-Law No. 47 of 2022 and summarize its key provisions.”
- “Find in-force federal UAE laws on private-sector employment termination and summarize up to two of them.”
- “Show recent UAE legislation digests and corporate tax updates for the last 14 days.”
- “Check my realLaw AI access and how much of my monthly document limit is left.”

In Claude Code, you can also invoke the skill directly with `/reallaw-ai:uae-legislation-research`.

## How it works

Claude searches the realLaw AI corpus, selects the documents that match your request, and reads each of them completely before describing its content. Search snippets are used only to find candidates, never as evidence. The corpus is in English; Claude explains the findings in the language you write in, keeps official titles and numbers as published, and cites the realLaw AI link for each conclusion.

If a document cannot be read completely, Claude says so instead of summarizing partial text.

## Account and plans

The plugin works with a realLaw AI account on any plan, connected through OAuth. Search, filters, reference lookups, and news digest listings are always available. Reading full documents is unlimited on some plans and limited to a monthly number of documents on others; reading the same document again in the same period, or continuing a long document, does not count again.

Ask Claude to check your access at any time to see how much of the monthly limit is left and when it resets. Installing the plugin does not create an account or change your plan.

## Tools

| Tool | Purpose |
| --- | --- |
| `get_access_status` | Check access, the share of the monthly document limit left, and the reset date |
| `search_legislation_keywords` | Find English legal phrases used in the corpus |
| `list_legislation_filters` | Resolve supported filter keys |
| `search_legislation` | Search documents by topic and filters |
| `find_law_document_by_reference` | Find a document by title, number, year, or citation |
| `get_law_document` | Read document text; on limited plans each new document counts toward the monthly limit |
| `get_legislation_news_digests` | Find legal updates and recent digests |

The tools retrieve realLaw AI content and your account's access status. They do not amend or publish legislation, change subscriptions, or make payments.

## Privacy

The plugin connects to `https://api.reallaw.ai/mcp`. Claude sends only the arguments a tool needs, such as search phrases, document references, filters, and dates; the plugin does not request your conversation history. realLaw AI keeps operational logs of tool calls and, on plans with a monthly limit, records which documents your account reads. Avoid including confidential or personal information that the research does not need.

The repository contains only instructions and connection settings: no local server, scripts, or credentials. Sign-in happens on the realLaw AI website; never paste passwords or access tokens into a conversation.

See the [realLaw AI Privacy Policy](https://reallaw.ai/privacy-policy) for data handling and retention. Claude's processing is governed by Anthropic's policies.

## Support

- **Sign-in or tools unavailable:** check the `reallaw-ai` connection in `/mcp` or in the plugin's Connectors tab, and reconnect if needed.
- **Wrong account connected:** disconnect and reconnect with the intended realLaw AI account. Changing your website login does not change an existing connection.
- **Document limit reached:** search and digest listings keep working; full documents are available again on the reset date shown by the access check.

For account and connection help, contact [support@reallaw.ai](mailto:support@reallaw.ai).

## License

The files in this repository are available under the [MIT License](LICENSE). The license does not cover the realLaw AI service or the documents it returns, grant account access, or change plan limits; use of the service is subject to the realLaw AI terms.
