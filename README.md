# realLaw AI for Claude

**This plugin's AI-generated output is not professional legal advice.** Ask a qualified lawyer how the law applies to your situation.

The official [realLaw AI](https://reallaw.ai) plugin for Claude helps you research published legislation, legal updates and UAE court decisions. Ask in your language and get an explanation with source references.

Both skills search through your connected realLaw AI account. **Legislation Research** covers the UAE by default and other supported countries on request. **UAE Case Law Research** searches the realLaw AI index. Claude can analyze a judgment you supply directly. It looks up that decision only if you ask to locate or verify it.

## What you can do

- Find a law by its title, number, year, or citation.
- Research a legal topic and narrow results by jurisdiction, authority, document type, status, field of law, and release date.
- Get summaries, explanations, and comparisons of laws, with a link to every source document.
- Follow legislation news and digests for any period.
- Find UAE judgments by topic or decision date. Court and case number filters vary by source. Compare the material facts, reasoning and final orders across decisions.
- Check your account's access, how much of the monthly document limit is left (in percent), and when it resets.

## Example requests

- “Use realLaw AI to find Federal Decree-Law No. 47 of 2022 and summarize its key provisions.”
- “Find in-force federal UAE laws on private-sector employment termination and summarize up to two of them.”
- “Show recent UAE legislation digests and corporate tax updates for the last 14 days.”
- “Check my realLaw AI access and how much of my monthly document limit is left.”
- “Find Dubai judgments on non-compete clauses and explain which facts mattered to the court.”

In Claude Code, invoke either skill directly with `/reallaw-ai:uae-legislation-research` or `/reallaw-ai:dubai-courts-case-law`.

## How it works

For legislation, Claude searches realLaw AI, reads selected documents in full and cites their realLaw links. For a question about a past date, it considers current and repealed editions and checks their effective dates. When a question covers both a judgment and the applicable law, Claude checks the legislation separately and identifies any gaps in the evidence.

For case law, Claude checks available sources and filters before searching, typically with Arabic legal terms. Topic searches rank by relevance first. Searches using only filters show the newest decisions first. A case year may differ from the decision year.

Search results include metadata, links and short excerpts. Claude opens selected records separately and reads all available fragments to verify the reasons and final order before explaining a holding. It cites the court, case number, decision date and source link when available. Abu Dhabi Judicial Department (ADJD) links open a shared judgments catalogue. Use each decision's identifiers to locate it there.

Coverage varies by court. If a court is unavailable, a search finds no matches or the text is incomplete, Claude explains the gap. The skill does not search the public web for judgments. You can provide a copy for analysis.

## Account and plans

To connect your realLaw AI account, use the plugin's **Connectors** tab in Claude apps or select `reallaw-ai` under `/mcp` in Claude Code. Your organization may require an owner to enable the connector first.

All plans support the OAuth connection. Searches, filters, reference lookups and digest listings are free. On limited plans, legislation and judgments share one monthly allowance. The first successful read of each legislation edition or judgment record counts once per period. Reading three distinct records in the same case uses three points. You can finish or reread the same record in that period for free. A continuation in a new period can count again.

Ask Claude to check your current plan and access. If you have a monthly limit, Claude can also report the remaining percentage and reset date. The check cannot confirm a payment. The plugin does not create accounts or change plans.

## Tools

| Tool | Purpose |
| --- | --- |
| `get_access_status` | Check your current plan, whether you can open new legislation editions and judgment records and, if limited, the remaining percentage and reset date |
| `search_legislation_keywords` | Find English legal phrases used in the corpus |
| `list_legislation_filters` | Resolve supported countries and legislation filters |
| `search_legislation` | Search legislation by topic and filters |
| `find_law_document_by_reference` | Find a law by title, number, year or citation |
| `get_law_document` | Read a legislation document in full, in chunks if necessary |
| `get_legislation_news_digests` | Find legal updates and recent digests |
| `list_case_law_filters` | List indexed UAE judgment sources, counts and source-specific filters. One source can cover several courts |
| `search_case_law` | Find UAE judgments by metadata, dates and topic. Returns identifiers, excerpts and available links |
| `get_case_law_document` | Read a selected judgment by record ID, in fragments if necessary |

The tools retrieve realLaw AI content and your account's access status. They do not amend or publish legislation, change subscriptions, or make payments.

## Privacy

When Claude calls a tool at `https://api.reallaw.ai/mcp`, realLaw AI receives the arguments for that call. These may include search phrases, a court, a case number, dates, filters or a law citation. A judgment search returns candidates. A separate read request sends the selected record ID and can return the full text to Claude in fragments. The plugin does not request conversation history.

The case law tools do not take file uploads. For a separate search or verification, Claude can send case identifiers and relevant legal terms. The skill instructs Claude to omit party names, confidential facts and file contents from searches.

realLaw AI logs tool calls, including search queries, and tracks legislation editions and judgment records read on plans with a monthly limit. It keeps usage and diagnostic logs for as long as needed to operate and secure the service, meet legal obligations, or handle legal claims. It then deletes or anonymizes those logs.

The repository contains only instructions and connection settings: no local server, scripts, or credentials. Sign-in happens on the realLaw AI website; never paste passwords or access tokens into a conversation.

See the [realLaw AI Privacy Policy](https://reallaw.ai/privacy-policy) for data handling and retention. Claude's processing is governed by Anthropic's policies.

## Support

- **Sign-in or tools unavailable:** check the `reallaw-ai` connection in `/mcp` or in the plugin's Connectors tab, and reconnect if needed.
- **Wrong account connected:** disconnect and reconnect with the intended realLaw AI account. Changing your website login does not change an existing connection.
- **Document limit reached** — You can still search legislation and judgments, list digests and finish or reread records already counted in this period. You can open new documents on the reset date shown by the access check.

For account or connection help, or to request access to, correction of, or deletion of your personal data, email [support@reallaw.ai](mailto:support@reallaw.ai).

## License

The files in this repository are available under the [MIT License](LICENSE). The license does not cover the realLaw AI service or the documents it returns, grant account access, or change plan limits; use of the service is subject to the realLaw AI terms.
