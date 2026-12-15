# realLaw AI for Claude

**This plugin's AI-generated output is not professional legal advice.** Ask a qualified lawyer how the law applies to your situation.

The official [realLaw AI](https://reallaw.ai) plugin for Claude. realLaw AI is a research platform for published UAE legislation, legal news, and legislation digests. This plugin brings it into Claude: ask a legal question in your own language, and Claude finds the relevant laws in realLaw AI, reads them in full, and answers with links to the source documents.

The plugin includes two skills. Legislation Research uses a connected realLaw AI account on any plan. UAE Case Law Research searches only the official Dubai Courts, UAE Ministry of Justice (Federal Supreme Court), DIFC Courts and ADGM Courts websites. It can also analyze a judgment you provide. With the realLaw connection, it gets the list of official court websites and can check a law cited in a judgment. Both skills answer in your language.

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
- “Find DIFC Court judgments about non-compete clauses and explain which facts mattered to the court.”

In Claude Code, invoke either skill directly with `/reallaw-ai:uae-legislation-research` or `/reallaw-ai:dubai-courts-case-law`.

## How it works

For legislation, Claude searches the realLaw AI corpus, reads matching documents in full and cites their realLaw links. For case law, Claude searches the relevant courts, identifies the court level and case number, and explains the reasoning in the judgments it can read in full. If a court document is inaccessible, you can supply a copy.

If a document cannot be read completely, Claude says so instead of summarizing partial text.

## Account and plans

To connect your realLaw AI account for legislation research, use the plugin's **Connectors** tab in Claude apps or select `reallaw-ai` under `/mcp` in Claude Code. Your organization may require an owner to enable the connector first.

The plugin works with a realLaw AI account on any plan, connected through OAuth. Search, filters, reference lookups, and news digest listings are always available. Reading full documents is unlimited on some plans and limited to a monthly number of documents on others; reading the same document again in the same period, or continuing a long document, does not count again.

Ask Claude to check your access at any time to see how much of the monthly limit is left and when it resets. The plugin does not create an account or change your plan.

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
| `list_case_law_sources` | List the official court and Ministry of Justice websites for case law web search |

The tools retrieve realLaw AI content and your account's access status. They do not amend or publish legislation, change subscriptions, or make payments.

## Privacy

Case law searches use public citations and legal terms with the available search provider and court websites. When the realLaw AI connector is available, the skill first gets the list of official court websites from realLaw AI; that call sends no search terms or case details.

Claude reads the judgment using the web or document-reading tools available in your session. If a cited law needs verification and the realLaw AI connector is available, Claude sends the law citation to realLaw AI and uses the returned document reference to retrieve the statutory text. The judgment file stays outside that MCP exchange.

When Claude calls a realLaw AI tool at `https://api.reallaw.ai/mcp`, it sends the arguments for that call, such as search phrases, document references, filters, and dates. The plugin does not request your conversation history. Avoid including confidential or personal information that the research does not need.

realLaw AI logs tool calls and, on plans with a monthly limit, records which documents your account reads. It keeps usage and diagnostic logs for as long as needed to operate and secure the service, meet legal obligations, or handle legal claims. It then deletes or anonymizes those logs.

The repository contains only instructions and connection settings: no local server, scripts, or credentials. Sign-in happens on the realLaw AI website; never paste passwords or access tokens into a conversation.

See the [realLaw AI Privacy Policy](https://reallaw.ai/privacy-policy) for data handling and retention. Claude's processing is governed by Anthropic's policies.

## Support

- **Sign-in or tools unavailable:** check the `reallaw-ai` connection in `/mcp` or in the plugin's Connectors tab, and reconnect if needed.
- **Wrong account connected:** disconnect and reconnect with the intended realLaw AI account. Changing your website login does not change an existing connection.
- **Document limit reached:** search and digest listings keep working; full documents are available again on the reset date shown by the access check.

For account or connection help, or to request access to, correction of, or deletion of your personal data, email [support@reallaw.ai](mailto:support@reallaw.ai).

## License

The files in this repository are available under the [MIT License](LICENSE). The license does not cover the realLaw AI service or the documents it returns, grant account access, or change plan limits; use of the service is subject to the realLaw AI terms.
