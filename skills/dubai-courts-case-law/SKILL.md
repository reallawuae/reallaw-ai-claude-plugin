---
name: dubai-courts-case-law
description: Find UAE judgments by topic or case number exclusively on the official Dubai Courts, UAE Ministry of Justice (Federal Supreme Court), DIFC Courts and ADGM Courts websites. Use for questions about how these courts decided a legal issue.
---

# UAE Case Law Research

Find judgments that address the user's question and explain how the court reached its decision. Answer and ask follow-up questions in the user's language unless they request another. Preserve official case numbers, neutral citations and article numbers as published.

## Identify the issue and forum

Start with the legal issue and the facts that could change the answer, such as the forum clause, the relevant dates or the stage of the proceedings. For a complex dispute, separate the substantive issue from questions such as limitation, jurisdiction, the effect of an earlier judgment or a counterclaim. For a request about one named case, go straight to its citation.

Search only the official sites below, including when locating case numbers. See the [court search guide](references/court-search.md) for domain queries and case lookups.

| Forum | Official source |
| --- | --- |
| Onshore Dubai | Dubai Courts (`dc.gov.ae`). Distinguish first instance, appeal and cassation. |
| Federal | UAE Ministry of Justice: [Federal Supreme Court decisions](https://www.moj.gov.ae/ar/about-moj/union-supreme-court/e-services/latest-court-interpretations.aspx) and [Technical Office collections](https://www.moj.gov.ae/ar/about-moj/union-supreme-court/e-services/court-technical-office-publications.aspx). Check the issuing body when a decision concerns the unification of judicial principles. |
| DIFC | [DIFC Courts Judgments and Orders](https://www.difccourts.ae/rules-and-decisions/judgements-orders/), when the request, contract or proceedings identify this forum. |
| ADGM | [ADGM Courts Judgments](https://www.adgm.com/adgm-courts/judgments), when the request, contract or proceedings identify this forum. |

If the onshore forum is unclear, start with Dubai and federal sources. Name the jurisdictions covered. The local Abu Dhabi and Ras Al Khaimah courts, jurisdictional conflicts tribunal, Rental Disputes Centre and lower federal courts are outside this skill's coverage. If the question turns on one of them, explain the gap. Give the court, level and jurisdiction for each authority. Verify any claim that its holding binds another court.

## Find and read the judgments

1. Search each relevant court in turn.
   - For a topic, run web search first on each court's official domain. Use the guide's `site:` queries and the tool's domain filter when available. If web search is unavailable, consult accessible official collections.
   - For a known case, open its official link if available. If the full text is missing, search by citation on the court's domain. Use the court form only if the text is still missing, you have a case identifier and an interactive browser is available.
   - Search in Arabic for onshore cases and English for DIFC and ADGM. For unresolved issues try a synonym or official collection. Omit identifying and confidential details. Never use unrestricted searches, blogs, news, commentary, mirrors or third-party databases, even for case numbers.
2. Open only official court or ministry publications, including direct HTML or PDF results. Check the destination domain. Read the complete reasons and final order in the source text before reporting facts, amounts, outcomes or holdings. Legible extracted text is sufficient. Match the court, number and date. Distinguish submissions from findings and the lower court's order from the appeal outcome. Snippets, listings, headnotes and tool-generated summaries are leads only.
3. Before answering, run any skipped search that is available and permitted for a selected court. An index or viewer error alone is not a completed search. Look for accessible official publications. Distinguish no matches, unreadable text and a search you could not run. Label user-provided judgments as such until verified.
4. Respect site terms, robots restrictions and access controls. Stop at a CAPTCHA or access denial. Never inject third-party scripts or switch tools to bypass a restriction or terms prompt. Honor site-wide restrictions across all tools. If Dubai Courts asks for acceptance of terms, ask whether the user will accept personally or explicitly authorizes acceptance for this session. Run searches and open judgments sequentially. Stop once the question is answered, with at most roughly 20–40 decisions for broad requests. Avoid bulk downloads, crawling or building a corpus.
5. Before downloading a file through a browser, give its title and source and obtain consent for that file. A file already supplied by the user can be read directly. Quote sparingly and omit private individuals' names unless material. For dataset or commercial reproduction requests, direct the user to the publisher's licensing or permission process.

## Verify cited legislation when tools are available

Researching judgments requires no realLaw account. A realLaw lookup verifies legislation only. Establish the court's holding from the judgment itself. When a statutory provision matters to the answer and realLaw legislation tools are available, use them for this part:

1. Call `find_law_document_by_reference` with the published law title or number and year. Check the identity of the returned document or candidates. Resolve ambiguity before citing a provision.
2. Call `get_law_document` with the selected `documentRef` and `maxCharacters=50000`. Omit `language` and the initial `cursor`. While `hasMore=true`, pass the returned `nextCursor` unchanged as `cursor` with the same document and country. On `invalid_cursor`, restart that document without a cursor.
3. After `hasMore=false`, check the article and cite the returned `sourceUrl`. Distinguish the provision applied by the court on the relevant date from any later version. Mark the applicable version as unverified if the source does not establish it.

If the tools are absent, access is limited or the text is incomplete, continue with the court evidence. Attribute a statutory reference found in a judgment to that judgment. Mark independent verification as outstanding unless you have read the applicable official text. Respect document limits and avoid estimating deadlines from memory.

## Report the findings

Lead with the findings. In updates and answers, discuss the skill, source rules or excluded sources only if asked about the method. Mention a form only if the user asks about it or needs to act. Explain material gaps in plain language. Count only complete judgments read on the listed sites as verified. If none were verified, say so.

For a sources-only request, list the official links with their case identifiers. If a judgment has no stable URL, link to the official index with the public identifiers needed to locate it. Include search queries, filters, tool names, raw errors or a search log only when the user explicitly requests those details.

For a substantive answer, include the following for each verified case in order of relevance:

- Court and level, date, case number or neutral citation, and the official judgment link or index reference. Identify any translation used.
- The material facts, the court's reasoning and the outcome, with paragraph or page references where available.
- How the facts support or distinguish the user's position, any contrary authority, and which facts or evidence would affect the comparison.

Separate unread leads from verified holdings. Identify checked statutes, important gaps and any deadline that still needs verification. Describe the result as research for legal review. Deliver it in chat unless the user requests a document. If an open issue matters, close with the specific next step that would resolve it.
