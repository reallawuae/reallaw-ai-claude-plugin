---
name: dubai-courts-case-law
description: Find UAE judgments by topic or case number exclusively on the official Dubai Courts, UAE Ministry of Justice (Federal Supreme Court), DIFC Courts and ADGM Courts websites. Use for questions about how these courts decided a legal issue.
---

# UAE Case Law Research

Find judgments that address the user's question and explain how the court reached its decision. Answer and ask follow-up questions in the user's language unless they request another. Preserve official case numbers, neutral citations and article numbers as published.

## Identify the issue and forum

Start with the legal issue and the facts that could change the answer, such as the forum clause, the relevant dates or the stage of the proceedings. For a complex dispute, separate the substantive issue from questions such as limitation, jurisdiction, the effect of an earlier judgment or a counterclaim. For a request about one named case, go straight to its citation.

Search only the official websites in this table, including when locating case numbers. See the court search guide below for search terms and case lookups.

| Forum | Official source |
| --- | --- |
| Onshore Dubai | Dubai Courts website: published judgments. Distinguish first instance, appeal and cassation. |
| Federal | UAE Ministry of Justice website: Federal Supreme Court decisions and Technical Office collections. Check the issuing body when a decision concerns the unification of judicial principles. |
| DIFC | DIFC Courts website: Judgments and Orders, when the request, contract or proceedings identify this forum. |
| ADGM | ADGM's official website, courts section: Judgments, when the request, contract or proceedings identify this forum. |

When the realLaw AI tools are available, call `list_case_law_sources` before searching. Search only the returned domains, using each source's `siteQuery` or the web search tool's domain filter, and use its `pages` as the official indexes. Without the tool, or if its call fails, identify each court's own official website by name.

If the onshore forum is unclear, start with Dubai and federal sources. Name the jurisdictions covered. The local Abu Dhabi and Ras Al Khaimah courts, jurisdictional conflicts tribunal, Rental Disputes Centre and lower federal courts are outside this skill's coverage. If the question turns on one of them, explain the gap. Give the court, level and jurisdiction for each authority. Verify any claim that its holding binds another court.

## Find and read the judgments

1. Search each relevant court in turn.
   - For a topic, run web search first, restricted to each court's own official domain with a `site:` query or the web search tool's domain filter when available. If web search is unavailable, consult accessible official collections.
   - For a known case, open its official link if available. If the full text is missing, search by citation on the court's domain.
   - Search in Arabic for onshore cases and English for DIFC and ADGM. For unresolved issues try a synonym or official collection. Omit identifying and confidential details. Never use unrestricted searches, blogs, news, commentary, mirrors or third-party databases, even for case numbers.
2. Open only official court or ministry publications, including direct HTML or PDF results. Check the destination domain. Read the complete reasons and final order in the source text before reporting facts, amounts, outcomes or holdings. Legible extracted text is sufficient. Match the court, number and date. Distinguish submissions from findings and the lower court's order from the appeal outcome. Snippets, listings, headnotes and tool-generated summaries are leads only.
3. Before answering, run any skipped search that is available and permitted for a selected court. An index or viewer error alone is not a completed search. Look for accessible official publications. Distinguish no matches, unreadable text and a search you could not run. Label user-provided judgments as such until verified.
4. Respect site terms, robots restrictions and access controls. Stop at a CAPTCHA, terms prompt or access denial. Never inject third-party scripts or switch tools to bypass a restriction or terms prompt. Honor site-wide restrictions across all tools. Run searches and open judgments sequentially. Stop once the question is answered, with at most roughly 20–40 decisions for broad requests. Do not crawl, collect judgments in bulk or build a corpus.
5. Read judgments with the available web or document-reading tools. If a judgment cannot be opened that way, give its title and official reference and ask the user to provide it. A file already supplied by the user can be read directly. Quote sparingly and omit private individuals' names unless material. For dataset or commercial reproduction requests, direct the user to the publisher's licensing or permission process.

## Court search guide

Restrict every search to the official domain of the court or ministry concerned: the `siteQuery` from `list_case_law_sources` when available, otherwise a `site:` query or domain filter for the court's own website.

### Dubai Courts

Search the Dubai Courts website in Arabic, for example `طعن عقاري تأخر تسليم العقار` for real estate appeals concerning delayed delivery. Other useful terms include `شرط عدم المنافسة` (non-compete), `حجية الحكم الجزائي` (effect of a criminal judgment) and `عدم سماع الدعوى` (time bar).

Use the exact judgment link from the search result in the report. The published preview URL includes a decision number that cannot be inferred from the case number.

Publication is selective. The index has historically excluded inheritance, personal status and criminal judgments. Record the coverage visible for the request. Dubai Courts' service terms govern reproduction. For a dataset request, refer the user to the publisher or the Dubai Pulse permission process for `courts_verdicts-open`.

### UAE Federal Supreme Court

The Ministry of Justice website publishes the latest Federal Supreme Court decisions and Technical Office collections. The annual collections can help locate older decisions on a topic.

- For a topic, start with a query such as `"الطعن رقم" تأخر التسليم` on the Ministry's website. Technical Office collections may contain the judgment. Individual PDF filenames often include the appeal number, year and chamber.
- Chamber labels include `التجارية` (commercial), `المدنية` (civil), `الإدارية` (administrative) and `الجزائية` (criminal). Distinguish `الهيئة العامة للمحكمة` (General Assembly) from `هيئة توحيد المبادئ` (unification of judicial principles).
- An English HTML version may be discoverable on a Ministry of Justice subdomain. Check whether it contains the complete reasons and order. Identify it as a translation and qualify its status unless the publisher confirms it. Where wording is decisive, consult the Arabic text.
- Respect the Ministry's copyright and use notices. If the judgment itself is blocked, stop at that source. If no accessible official publication provides the complete reasons and order, give the public reference and ask for the decision. A digest in a collection may establish a citation without establishing the full holding.

### DIFC Courts

Search the DIFC Courts website with a distinctive English term such as “charterparty”, then try synonyms separately. For a known case, search its neutral citation or title. The court's Judgments and Orders index groups publications by court type, division, decision type and year.

Check the citation, date and case title. If the PDF viewer fails, search the same court's site by citation for a separately published HTML judgment. A court summary can help identify the decision. If no accessible official version contains the complete reasons and order, give the link and ask the user to attach the judgment. Follow appeal history in the court's records when it changes the weight or outcome of the case.

### ADGM Courts

Search the courts section of ADGM's official website with a distinctive English term and, when known, the neutral citation (`ADGMCA` or `ADGMCFI`). The ADGM Courts judgments index lists Court of Appeal and Court of First Instance decisions.

Follow the judgment link in the case entry. Verify the case number, neutral citation and judgment date against the document. Read the numbered reasons and final order. A listing summary or a web tool's generated PDF summary is partial evidence. Use an available full-text PDF reader or ask for the file before reporting a holding.

## Verify cited legislation when tools are available

Researching judgments requires no realLaw account. Apart from `list_case_law_sources`, realLaw tools verify legislation only. Establish the court's holding from the judgment itself. When a statutory provision matters to the answer and realLaw legislation tools are available, use them for this part:

1. Call `find_law_document_by_reference` with the published law title or number and year. Check the identity of the returned document or candidates. Resolve ambiguity before citing a provision.
2. Call `get_law_document` with the selected `documentRef` and `maxCharacters=50000`. Omit `language` and the initial `cursor`. While `hasMore=true`, pass the returned `nextCursor` unchanged as `cursor` with the same document and country. On `invalid_cursor`, restart that document without a cursor.
3. After `hasMore=false`, check the article and cite the returned `sourceUrl`. Distinguish the provision applied by the court on the relevant date from any later version. Mark the applicable version as unverified if the source does not establish it.

If the tools are absent, access is limited or the text is incomplete, continue with the court evidence. Attribute a statutory reference found in a judgment to that judgment. Mark independent verification as outstanding unless you have read the applicable official text. Respect document limits and avoid estimating deadlines from memory.

## Report the findings

Lead with the findings. In updates and answers, discuss the skill, source rules or excluded sources only if asked about the method. Explain material gaps in plain language. Count only complete judgments read on the listed sites as verified. If none were verified, say so.

For a sources-only request, list the official links with their case identifiers. If a judgment has no stable URL, link to the official index with the public identifiers needed to locate it. Include search queries, filters, tool names, raw errors or a search log only when the user explicitly requests those details.

For a substantive answer, include the following for each verified case in order of relevance:

- Court and level, date, case number or neutral citation, and the official judgment link or index reference. Identify any translation used.
- The material facts, the court's reasoning and the outcome, with paragraph or page references where available.
- How the facts support or distinguish the user's position, any contrary authority, and which facts or evidence would affect the comparison.

Separate unread leads from verified holdings. Identify checked statutes, important gaps and any deadline that still needs verification. Describe the result as research for legal review. Deliver it in chat unless the user requests a document. If an open issue matters, close with the specific next step that would resolve it.
