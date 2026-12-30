# Question 5: references to the data

Every claim checked for Question 5, with where it comes from and how a reader can check it. Made on 30 December 2026 from the raw files, which were not changed. The raw files are not republished here: see [CREDITS.md](../../CREDITS.md) for where to get them.

The answer these figures support is in [answers/question_5.md](../../answers/question_5.md). Every column in the lists is explained in [data-dictionary.md](../../data-dictionary.md). The lists are references only: the address, the description, the map point and all names were left out on purpose.

How to cite the Camden dataset and a single record: see [evidence_q2/README.md](../evidence_q2/README.md).

**The proposal being tested**

The consultation document does not list the data requirements. They are set out in MHCLG's draft specification, which the consultation links to. The copy used was the draft as it stood on 14 December 2026. It is not republished here. The file paths below are paths inside that draft.

> MHCLG. *Planning application data specification* (draft). https://digital-land.github.io/planning-application-data-specification/

**The second source: MHCLG's test site**

> MHCLG. *planning-application* dataset, public staging (test) site, copy of 1 December 2026. 100,914 records from four councils.

This is a test environment, not a published service.

## What the draft requires (read from the draft itself)

| Fact | Strength | Allowed answers | Where in the draft |
|---|---|---|---|
| Site boundary (geometry) | MUST | An outline of the land | `specification/dataset/site.schema.md` |
| Decision outcome | MUST | `grant` or `refuse` only | `data/codelist/decision.csv` |
| Date received | MUST | A date | `specification/dataset/planning-application.schema.md` |
| Linked applications | MUST | References to other applications | `specification/dataset/planning-application.schema.md` |
| Who decided (decision-maker) | MUST | `planning-officer`, `committee`, `secretary-of-state`, `planning-inspector`, `mayor` | `data/codelist/decision-maker.csv` |
| Withdrawal date | SHOULD | A date | `specification/dataset/planning-application.schema.md` |

The draft also says, in `documentation/requirement-levels.md`, that it "does not yet define general conditional applicability rules": there is no general way yet to say that a MUST fact does not apply to a particular record.

## Claim by claim

| # | Claim | Figure | How it was counted | Full list | Example records |
|---|---|---|---|---|---|
| 1 | No published Camden record has a site boundary | 0 of 83,417. 83,409 have a single point, 8 have no map point | Column "Location" starts "POINT" or is blank. None holds a polygon | [q5_no_location_at_all.csv](q5_no_location_at_all.csv) (the 8) | 2016/2458/P (point only), 2010/3060/C (no map point) |
| 2 | No council on the test site has one either | 0 of 100,914 | Staging file, column "geometry" is blank on every row | (source file not republished here) | |
| 3 | Camden says boundaries exist but are not published, because of map licensing | A statement, not a count | Camden's own description of the dataset, at https://opendata.camden.gov.uk/api/views/2eiu-s2cw.json | | |
| 4 | Some decisions are part granted and part refused | 240 | "Decision Type" starts "Part Granted/Refused" | [q5_split_decisions.csv](q5_split_decisions.csv) | 2022/4007/A |
| 5 | Some decisions are "prior approval not required" | 58 | "Decision Type" is "Prior Approval not required" | [q5_prior_approval_not_required.csv](q5_prior_approval_not_required.csv) | 2025/5021/P |
| 6 | Two other councils record the same two outcomes | 1,070 of 20,088 decisions | Staging file, Adur and Worthing, column "planning-decision": "Split" (78) and "Prior not required - prior approval not required" (992), out of 20,088 decisions once withdrawals are left out | (source file not republished here) | |
| 7 | Replies to tree notices are neither grant nor refuse | 16,261 | "Decision Type" is one of four "No Objection" / "Objection" tree values | [q5_tree_notice_replies.csv](q5_tree_notice_replies.csv) | 2023/4423/T |
| 8 | Camden's two dates usually differ | 70,057 of 83,417 | "Valid From Date" is not the same day as "Registered Date" | | 2022/1224/P |
| 9 | Registration is often more than four weeks after the valid date | 10,521 | "Registered Date" more than 28 days after "Valid From Date" | [q5_registered_over_28_days_after_valid.csv](q5_registered_over_28_days_after_valid.csv) | 2022/1224/P, 2016/2458/P |
| 10 | Follow-up applications name their parent only in free text | 13,419 of 13,684 | Follow-ups are approval of details, non-material amendments, variations of condition and reserved matters. A reference to another application was searched for in the description. There is no link column | [q5_followups_naming_no_other_application.csv](q5_followups_naming_no_other_application.csv) (the 265 where the search found none. At least 29 of them do name one, written in an unusual way, such as with a small letter or a space) | 2026/5182/P |
| 11 | A condition can be signed off in parts by separate applications | One confirmed case. Count uncertain | The pair 2026/1450/P and 2026/2536/P was read. A broad text search for "partial discharge" and similar wording finds 456 candidates, which were not checked one by one. The count is not reliable; the example is | [q5_conditions_signed_off_in_parts.csv](q5_conditions_signed_off_in_parts.csv) (candidates, unchecked) | 2026/1450/P and 2026/2536/P |
| 12 | "Members Briefing" does not say who decided | 5,982 | "Decision Level" is "Members Briefing" | [q5_members_briefing.csv](q5_members_briefing.csv) | 2022/4829/L |
| 13 | On the test site, one column holds different things for different councils | See right | Staging file, column "planning-decision-type": for Camden it holds outcomes ("Granted", "Refused"); for Adur and Worthing it holds who decided ("Delegated", "Committee") | (source file not republished here) | |

## Register links for the example records

| Application | What it shows | Register link |
| --- | --- | --- |
| 2022/4007/A | Signs: some approved, some refused, in one decision | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=605080 |
| 2025/5021/P | "Prior Approval not required" | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=667702 |
| 2022/1224/P | Valid 23/03/2022, registered 30/06/2022, decided 01/07/2022 | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=586442 |
| 2016/2458/P | A single map point, no boundary | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=437103 |
| 2010/3060/C | An address but no map point | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=232716 |
| 2026/1450/P | Signs off parts A and C of condition 5 | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=677388 |
| 2026/2536/P | Signs off part B of the same condition | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=680950 |
| 2022/4829/L | Decision level "Members Briefing" | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=608412 |
| 2023/4423/T | Tree notice answered "No Objection" | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=622999 |

The register links were copied from the data and not opened.

## Limits to state alongside any figure

- One council's published data, plus a test site. Neither is a national sample.
- Published is not the same as held. Camden says it captures site boundaries and does not publish them (claim 3), and it may hold received dates and more. These are gaps in what is published.
- "How many MUST facts Camden fails" is not a meaningful count. Some facts do not apply to every record, so a blank is not always a failure.
- Claims 10 and 11 rest on text searches. Claim 11's count is not reliable; its example is.
