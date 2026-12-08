# Court search guide

## Dubai Courts

In the [published judgments search](https://www.dc.gov.ae/PublicServices/LatestVerdicts.aspx?lang=en), look up a known case by number, year and type. For a topic, try the type and subject filters. With web search, use `site:dc.gov.ae` for both topics and citations. For example, search `site:dc.gov.ae طعن عقاري تأخر تسليم العقار` for real estate appeals concerning delayed delivery. Other useful terms include `شرط عدم المنافسة` (non-compete), `حجية الحكم الجزائي` (effect of a criminal judgment) and `عدم سماع الدعوى` (time bar).

1. In the public form, select the court level, case type, subtype and year, then enter the serial number. Wait for the dependent subtype choices to refresh after selecting the type. The form displays identifiers in subtype / year / serial order. For example, `455 / 2021 / 32` identifies labour cassation appeal 32 of 2021.
2. Activate the visible **بحث** (Search) button and wait for the results. Check the result count or first row against the requested filters. If the list appears unchanged, check for a terms dialog. **شروط الخدمة** means terms of service and **أوافق** means “I agree”. Obtain the user's choice before accepting in a new session.
3. Open the judgment link shown in the matching row. Use that exact link in the report. The published preview URL includes a decision number that cannot be inferred from the case number. Read the judgment body through the final order.

In an interactive browser, select options and click the visible Search button. The type and subtype controls refresh asynchronously. If a screenshot times out, inspect the visible page text or accessibility tree. When the client exposes form identifiers, the controls have used `LitigationStageInput`, `CaseMainTypeSearch`, `CaseSubtypeSearch`, `CaseYearSearch` and `KeywordInput`. If identifiers change, locate controls by label. Open the result's `VerdictPreview` link in a separate tab to keep the filtered list.

Use the live Arabic labels to confirm the filters. Common values from the public form are listed here as lookup aids.

| Filter | Labels and values |
| --- | --- |
| Stage | First instance `1 الابتدائية`, appeal `3 محكمة الاستئناف`, cassation `5 محكمة التمييز`, special judicial committees `7 اللجان القضائية الخاصة` |
| Type | Civil `1 مدني`, labour `4 عمالي`, property `6 عقاري`, commercial `7 تجاري` |
| Cassation subtype | Civil 440, administrative 441, commercial 445, labour 455, property 458, General Assembly 585/586 |
| Appeal subtype | Civil 300, administrative 303, commercial 305, labour 315/316, insolvency/bankruptcy 307/308, insurance dispute 311, property 322 |
| First-instance subtype | Civil 22/11, commercial 20/16, banking 39/38, labour 23/13, property 26/18, annulment of arbitral award 393, challenge to enforcement or refusal of enforcement of award 394 |
| Subject tags | Some narrower tags include patents 22, e-commerce 27, trademark cancellation 46, exceptional circumstances 52, force majeure 62 and commercial competition 75. Broad tags such as contracts 53 and labour 55 need additional filters. |

Publication and tagging are selective. The index has historically excluded inheritance, personal status and criminal judgments. Record the coverage visible for the request. Dubai Courts' service terms govern reproduction. For a dataset request, refer the user to the publisher or the Dubai Pulse permission process for `courts_verdicts-open`.

## UAE Federal Supreme Court

The Ministry of Justice publishes [latest decisions](https://www.moj.gov.ae/ar/about-moj/union-supreme-court/e-services/latest-court-interpretations.aspx) and [Technical Office collections](https://www.moj.gov.ae/ar/about-moj/union-supreme-court/e-services/court-technical-office-publications.aspx). The annual collections can help locate older decisions on a topic.

- In the ministry index, search by number, year and chamber. For a topic, use the Technical Office collections or a query confined to `site:moj.gov.ae`, such as `site:moj.gov.ae "الطعن رقم" تأخر التسليم`. Decisions may be listed by month under a PDF filename containing the appeal number, year and chamber. On the ministry page, use the chamber and year filters, activate **بحث** and check the changed list.
- Chamber labels include `التجارية` (commercial, 456), `المدنية` (civil, 460), `الإدارية` (administrative, 454) and `الجزائية` (criminal, 458). Distinguish `الهيئة العامة للمحكمة` (General Assembly, 483) from `هيئة توحيد المبادئ` (unification of judicial principles, 542). Confirm the label in the current form.
- An English HTML version may be discoverable at `elaws.moj.gov.ae`. Check whether it contains the complete reasons and order. Identify it as a translation and qualify its status unless the publisher confirms it. Where wording is decisive, consult the Arabic text.
- Respect the Ministry's copyright and use notices. If the judgment itself is blocked, stop at that source. If no accessible official publication provides the complete reasons and order, give the public reference and ask for the decision. A digest in a collection may establish a citation without establishing the full holding.

## DIFC Courts

Use [Judgments and Orders](https://www.difccourts.ae/rules-and-decisions/judgements-orders/). Start with one distinctive English term such as “charterparty”, then try synonyms separately. Narrow by court type, division, decision type or year. For a known case, search its neutral citation or title with `site:difccourts.ae`.

Check the citation, date and case title. If the PDF viewer fails, search the same court's site by citation for a separately published HTML judgment. A court summary can help identify the decision. If no accessible official version contains the complete reasons and order, give the link and ask the user to attach the judgment. Follow appeal history in the court's records when it changes the weight or outcome of the case.

## ADGM Courts

Use [ADGM Courts' judgments](https://www.adgm.com/adgm-courts/judgments). Check the Court of Appeal and Court of First Instance lists. For older cases, search `site:adgm.com` with a distinctive term and the relevant neutral citation prefix (`ADGMCA` or `ADGMCFI`).

Follow the judgment link in the case entry. Verify the case number, neutral citation and judgment date against the document. Read the numbered reasons and final order. A listing summary or a web tool's generated PDF summary is partial evidence. Use an available full-text PDF reader or ask for the file before reporting a holding.
