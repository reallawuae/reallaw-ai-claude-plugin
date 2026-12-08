---
name: dubai-courts-case-law
description: Use when the user asks for UAE case law, a judgment by case number, or how Dubai Courts, the UAE Federal Supreme Court, DIFC Courts, or ADGM Courts have decided a particular legal issue.
---

# UAE Case Law Research

Find judgments that address the user's question and explain how the court reached its decision. Answer and ask follow-up questions in the user's language unless they request another. Preserve official case numbers, neutral citations and article numbers as published.

## Identify the issue and forum

Start with the legal issue and the facts that could change the answer, such as the forum clause, the relevant dates or the stage of the proceedings. For a complex dispute, separate the substantive issue from questions such as limitation, jurisdiction, the effect of an earlier judgment or a counterclaim. For a request about one named case, go straight to its citation.

Use the [court search guide](references/court-search.md) for the official indexes, Arabic search terms, filters and ways to read the decisions.

| Forum | Where to start |
| --- | --- |
| Onshore Dubai | Dubai Courts. Distinguish first instance, appeal and cassation. |
| Federal | UAE Ministry of Justice, including Federal Supreme Court decisions and Technical Office collections. Check the issuing body when a decision concerns the unification of judicial principles. |
| DIFC or ADGM | Search the relevant court when the request, contract or proceedings identify that forum. Distinguish first instance from appeal. |

If an onshore forum is unclear, begin with Dubai and federal sources and state the scope of the search. The local Abu Dhabi and Ras Al Khaimah courts, jurisdictional conflicts tribunal, Rental Disputes Centre and lower federal courts are outside this skill's coverage. If the question turns on one of them, explain the gap. Give the court, level and jurisdiction for each authority. Verify any claim that its holding binds another court.

## Find and read the judgments

1. Use available web search, browser, page-reading or PDF tools. Search in Arabic for onshore cases and English for DIFC and ADGM. Use general legal terms and public citations. Keep confidential facts and identifying details from the user's matter out of external queries. If browsing is unavailable, work from judgments the user attaches or pastes.
2. Use court indexes, case updates, news and commentary to locate case numbers. Open the judgment from the court or read a user-supplied copy. Check the court, date, case number, parties' roles, relevant facts, issue, reasoning and order. Distinguish a party's submission from a finding and a first-instance order from its disposition on appeal.
3. Read the complete judgment before attributing a holding or applying it to the user's facts. A search snippet, headnote, automatic summary or partial PDF is a lead. List its citation and reading status separately. If full text is inaccessible, link to the item if available and ask for a copy. If no relevant decision can be verified, identify what was searched and where coverage ran out.
4. Keep the search targeted. Open decisions sequentially and stop once the question can be answered. Even for a broad session, keep the working set to at most a few dozen decisions (roughly 20–40). Avoid bulk downloads, crawling or building a corpus. Respect site terms, robots restrictions and access controls. If a CAPTCHA or access block appears, stop at that source. If Dubai Courts asks for acceptance of terms, ask whether the user wants to accept personally or explicitly authorizes acceptance for this session.
5. Before downloading a file through a browser, give its title and source and obtain consent for that file. A file already supplied by the user can be read directly. Quote sparingly and omit private individuals' names unless material. For dataset or commercial reproduction requests, direct the user to the publisher's licensing or permission process.

## Verify cited legislation when tools are available

Researching judgments requires no realLaw account. When a statutory provision matters to the answer and realLaw legislation tools are available, use them for this part:

1. Call `find_law_document_by_reference` with the published law title or number and year. Check the identity of the returned document or candidates. Resolve ambiguity before citing a provision.
2. Call `get_law_document` with the selected `documentRef` and `maxCharacters=50000`. Omit `language` and the initial `cursor`. While `hasMore=true`, pass the returned `nextCursor` unchanged as `cursor` with the same document and country. On `invalid_cursor`, restart that document without a cursor.
3. After `hasMore=false`, check the article and cite the returned `sourceUrl`. Distinguish the provision applied by the court on the relevant date from any later version. Mark the applicable version as unverified if the source does not establish it.

If the tools are absent, access is limited or the text is incomplete, continue with the court evidence. Attribute a statutory reference found in a judgment to that judgment. Mark independent verification as outstanding unless you have read the applicable official text. Respect document limits and avoid estimating deadlines from memory.

## Report the findings

Lead with the answer supported by the decisions. Give the search scope and the number of judgments read in full. For each relevant case, in order of relevance, include:

- Court and level, date, case number or neutral citation, and a direct judgment link if available. Identify any translation or user-supplied copy used.
- The material facts, the court's reasoning and the outcome, with paragraph or page references where available.
- How the facts support or distinguish the user's position, any contrary authority, and which facts or evidence would affect the comparison.

Separate unread leads from verified holdings. Identify checked statutes, important gaps and any deadline that still needs verification. Describe the result as research for legal review. Deliver it in chat unless the user requests a document. If an open issue matters, close with the specific next step that would resolve it.
