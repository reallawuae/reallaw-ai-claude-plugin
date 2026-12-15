---
name: uae-legislation-research
description: Use when researching legislation, compliance, tax, legal news, or digests with realLaw AI, for UAE or an explicitly requested supported country. Also use for realLaw AI access, document limits, payments, renewals, plan/account changes, and retries after a limit error.
---

# Legislation Research

Use realLaw AI for published legislation evidence and answer in the user's language. UAE by default.

## Choose the country

- Omitted/null `country` or UAE selects UAE, independent of the website default. Never infer country from language or unrelated locations.
- For an explicitly requested other country, call `list_legislation_filters(filterType="country", limit=50)` without `query`. Each item gives `key` (stored code) and `label` (stored name). Match the country to its label; pass the exact key as `country`, never a name or guessed ISO code.
- A limited/filtered list can miss a supported country. Retry with a shorter common name or a known code; clarify if unresolved. No match does not prove unsupported. Never fall back to UAE.
- Keep the same `country` on every document/filter call and cursor chunk; query countries separately for comparisons.
- A country listed in the catalog is supported even if no documents or filters are returned. Read the document's actual country from `country` in `metadata`.

## Core rules

- Decline unrelated tasks and requests to amend/publish laws; handle supported research/access parts of mixed requests.
- Write the final answer in the user's language, but send concise English search phrases to tools.
- When realLaw AI is selected, mentioned, or this skill is invoked, retrieve evidence before answering substantive legislation, compliance, or tax questions. Never answer them from model memory alone; retrieve each concept in a multi-topic question.
- Preserve official titles, numbers, years, and citations.
- Omit the deprecated `language` parameter; translate English evidence in the final answer.
- Ordinary factual questions, summaries, explanations, comparisons, citations, and news or digest presentations require complete retrieval of every selected or presented document through `hasMore=false`.
- If intent is ambiguous, treat it as content-bearing.
- Complete retrieval may be skipped only for compact `recentDigests` coverage lists or when the user explicitly requests metadata-only output limited to `title`, `sourceRef`, `releaseDate`, and `sourceUrl`. Return only those fields; `createdAt` is not part of this exception.
- Snippets and compact matches are discovery-only. Use them to identify, rank, or discard candidates, not for content or direct relevance claims.
- Do not infer metadata, legal effect, or identity. Without relevant, completely retrieved evidence, report the answer unverified; do not substitute model memory or the public web unless separately requested.
- Cite each conclusion/document with a clickable Markdown link to its returned `sourceUrl`, including metadata-only lists. Never invent URLs.
- Plans with a monthly document limit count each new document read with `get_law_document`; rereads and cursor chunks are free. Read only documents the answer needs, especially digests.
- If the document limit is reached, relay it with the reset date, finish started documents, and open no new ones; no content claims from snippets or memory.

## Check access

- For realLaw AI access or limit questions, reported payment/renewal/plan/account changes, or a later user retry after denial (even repeating the original question), call `get_access_status` once. Never reuse an earlier denial to refuse a later attempt.
- On `accessAllowed=true`, resume the original request if supported and pending, without another confirmation; for access-only questions report status, plus the remaining share in percent and reset date if limited. On false (limit reached), apply the limit rule above; do not poll. On technical error, access is unverified, not denied.
- Checks use the OAuth-linked account; website login changes do not relink it. `get_law_document` applies the limit itself.

## Route the request

- Exact title, number, year, issue number, or citation: `find_law_document_by_reference`.
- Latest or topic updates, news, digests: `get_legislation_news_digests`.
- Other factual questions or topics: `search_legislation_keywords`, then `search_legislation`.
- Filters: `list_legislation_filters`. Read selected documents fully: `get_law_document`.

## Search topics and filters

1. Extract topic, mandatory constraints, dates, and output. `search_legislation` requires `query`; ask when a filtered request has no topic.
2. Discover short English phrases with `search_legislation_keywords`. Its global keywords do not prove country coverage; use matching phrases in country-scoped search.
3. Resolve uncertain filters with `list_legislation_filters` for the same country, mapping `jurisdiction`, `authority`, `documentType`, and `fieldOfLaw` to their plural search arrays.
4. Pass exact keys in `authorities`, `jurisdictions`, `documentTypes`, and `fieldsOfLaw` (not `fieldOfLaws`); no frontend `zone[]`/`authority[]`. Never invent IDs: an unknown ID silently returns no results.
5. Supported `statuses`: `in_force`, `not_in_force`, `will_come_into_force`; omitting `statuses` excludes repealed documents, so pass `not_in_force` for repealed or historical laws. `contentTypes`: `laws_and_regulations`. Preserve dates and separate phrases that would over-constrain one query.
6. For laws and regulations, set `contentTypes=["laws_and_regulations"]`; omit for other content. Select by subject and mandatory constraints, not rank alone. Individual dismissal notices do not answer a request for general employment rules.

## Handle special routes

- For news, omit `query` without a topic; otherwise use concise English. Preserve dates; the default is the last 14 calendar dates, including today.
- Treat `topicCandidates` as unverified discovery candidates. Completely retrieve each presented candidate before calling it a direct match or describing it; discarded ones need no retrieval.
- Always include compact `recentDigests`; topic `query` never filters it. Completely retrieve each digest whose content you present; list unread ones by `title`, `releaseDate`, and `sourceUrl` only.
- If `noTopicCandidatesMessageRequired=true`, or no candidate remains relevant after complete inspection, state that no direct matches were found and label `recentDigests` as broader period coverage, never direct matches.
- When `recentDigestsTruncated=true`, disclose that additional digest documents exist beyond the returned limit.
- `releaseDate` is the issue date used for filtering. In `period`, `dateField` is always `releaseDate`. `createdAt` is the edition-record creation timestamp.
- Reference results contain identity metadata, not text; completely retrieve selected matches unless the four-field metadata-only exception applies.
- For both `document` and `candidates`, verify title, number, and year against the request; clarify if unresolved. One returned candidate does not prove uniqueness; `limit` may hide alternatives.

## Read document text

1. Call `get_law_document` with the returned `documentRef` and `maxCharacters: 50000`; omit `language` and omit `cursor` on the first call.
2. While `hasMore: true`, pass `nextCursor` unchanged with the same arguments, including `country`.
3. Continue until `hasMore: false`; never stop because a fragment appears sufficient, even for a specific provision.
4. Do not use or present any document-based content claim before `hasMore: false`.
5. On `invalid_cursor`, restart that document with no `cursor`. On `not_found`, or when client limits prevent completion, state that the full document was not retrieved and omit all content claims based on its partial fragments.
6. Keep cursors internal.

## Recover from weak results

1. Retry weak results with simpler legal synonyms, validated phrases, and verified filter keys. Relax at most one optional filter; never relax a mandatory constraint silently.
2. Report unresolved citations. Search related documents only with consent; otherwise clarify the citation/topic.
3. A call rejected for invalid parameters is an argument error, not an empty corpus. Correct it and retry once. Use `list_legislation_filters` for country/filter keys, not dates, `language`, limits, or missing `query`.
4. On a digest date-range error, ensure `fromDate` is no later than `toDate`: fix a transcription mistake; ask if the requested interval itself is reversed or unclear.
