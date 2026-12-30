# Does the planning application data standard fit real records?

**Evidence from one council's open data, written up as four answers to a government consultation.**

In November 2026 the Ministry of Housing, Communities and Local Government (MHCLG) asked for views on a national data standard for planning applications. This project tests four of its proposals against real records: the London Borough of Camden's open planning applications data, 83,417 applications going back to 2010.

Every figure here can be checked. Each one has a counting rule, and the main ones have a full list of the records behind them, with a link to each record on Camden's own planning register.

The four answers: [Question 2](answers/question_2.md) (which applications are in scope), [Question 4](answers/question_4.md) (the scope of the decision standard), [Question 5](answers/question_5.md) (the facts a decision must carry) and [Question 7](answers/question_7.md) (applying the standard to past decisions).

## Key findings

These come from Camden's published data as updated on 15 December 2026. It is one council, so it shows what a real register looks like. It is not a national picture.

1. **Appeal results are missing from the published data.** 2,072 applications have an appeal status, and no field says whether the appeal was allowed or dismissed. An application refused by the council and later allowed on appeal can still read "Refused".
2. **Withdrawals are stored as if they were decisions.** 6,186 withdrawn applications carry a "decision" and a decision date, although the council neither granted nor refused them. Anyone counting decisions could get the wrong answer.
3. **Some real decisions are neither "grant" nor "refuse".** The draft standard allows only those two outcomes. Camden's data has 240 decisions that granted part of an application and refused the rest, and 58 where the council found that its approval was not required.
4. **The list of applications in scope is vague at the edges.** Most of Camden's applications are clearly covered. Three groups are not: 1,220 emergency tree notices, 1,561 follow-ups to listed building consents, and 845 of the 936 applications filed under permitted development labels.
5. **Some compulsory facts are not in today's published data.** The draft requires an outline of each site. No published Camden record has one: Camden says it captures outlines but publishes only points, because of map licensing. The draft also requires the date an application was received, and neither of the two dates Camden publishes is described as that.
6. **New applications keep relying on old permissions.** A 2026 application signs off a condition on a permission granted in 2011. One King's Cross permission, granted in 2006, is named by at least 230 later applications and is not in the published data at all.

![Bar chart: how many Camden records each gap touches. Withdrawals recorded as decisions 6,186; applications with an appeal status and no result field 2,072; listed building follow-ups 1,561; emergency tree notices 1,220; other permitted development records of a kind not named in Table 1 845; decisions part granted and part refused 240; prior approval not required 58.](charts/records_each_gap_touches.svg)

![Column chart: if the standard had started on 1 January 2022 for new applications only, the share of each year's follow-up applications naming an application with a reference number from 2021 or earlier would be 94% in 2022, 71% in 2023, 45% in 2024, 25% in 2025 and 20% in 2026.](charts/reliance_on_older_permissions.svg)

The figures behind the second chart:

| Year registered | Follow-ups that name another application | Of those, naming one with a reference number from 2021 or earlier | Share |
|---|---|---|---|
| 2022 | 657 | 620 | 94% |
| 2023 | 707 | 499 | 71% |
| 2024 | 718 | 324 | 45% |
| 2025 | 716 | 179 | 25% |
| 2026 (to mid-December) | 805 | 165 | 20% |

The test uses the year in the reference number, not the date permission was granted. Some of those applications were granted in 2022 or later: of the 165 counted for 2026, 60 name only applications decided in 2022 or later.

## The problem in plain words

Every council in England keeps a register of planning applications. Each council's computer system records them in its own way, with its own labels. That makes the records hard to compare, combine or count across the country.

MHCLG proposes a single standard: a fixed list of facts that every application and every decision must carry, written the same way everywhere.

A standard is easy to agree with on paper. The real test is whether records that already exist can be fitted into it without losing meaning or inventing values. This project runs that test on one council's data, for four of the consultation's questions.

## What is in this project

| Where | What it is |
|---|---|
| [answers/](answers/) | The four consultation answers, one file each: [Question 2](answers/question_2.md) (which applications are in scope), [Question 4](answers/question_4.md) (the scope of the decision standard), [Question 5](answers/question_5.md) (the facts a decision must carry) and [Question 7](answers/question_7.md) (applying the standard to past decisions) |
| [evidence/](evidence/) | For each question, a reference sheet and the record lists. The sheet gives every claim, its figure, how it was counted, and example records. Start with [evidence_q2](evidence/evidence_q2/README.md), [evidence_q4](evidence/evidence_q4/README.md), [evidence_q5](evidence/evidence_q5/README.md) or [evidence_q7](evidence/evidence_q7/README.md) |
| [data-dictionary.md](data-dictionary.md) | What every column in the record lists means, and how many rows each list has |
| [charts/](charts/) | The two charts above |
| [CREDITS.md](CREDITS.md) | The sources, their licences, and the credit lines they require |
| [LICENSE](LICENSE) and [CITATION.cff](CITATION.cff) | The terms for reusing this work, and how to cite it |

There are 25 record lists, about 15 MB in total: 23 lists of applications, one table of labels and one table of pairs. In the lists of applications, each row is a reference to one application: its number, type, decision, dates and a link to Camden's register.

## How the work was done

1. **One dated copy of the data.** Camden's "Planning Applications" dataset was downloaded on 15 December 2026. It changes daily, so every figure here belongs to that date.
2. **The download was checked.** The number of rows received, 83,459, matched the number Camden's portal reported. A second download matched the first.
3. **Applications were counted, not rows.** The 83,459 rows hold 83,417 different application numbers, because 42 applications are published twice. Every figure counts applications.
4. **The raw file was never edited.** Every count was made from the file as received.
5. **Each claim has a written counting rule.** For example: "Decision Type is Withdrawn Decision". The rule is in the reference sheet. Counts by label can be repeated from the rule. Counts that come from searching text are estimates, because the exact search patterns are not published here.
6. **Most claims have their full list.** The 6,186 withdrawals are not just a number. They are a file with 6,186 rows. Where a claim has no list, its reference sheet leaves the list column empty.
7. **Each claim has example records.** A reader can look up a single application and see the problem for themselves.
8. **Estimates are labelled as estimates.** Some figures come from searching text for a phrase. Those are marked, and the reference sheets say when to trust the example and not the count.
9. **Everything was checked a second time.** Before the answers were finalised, every record, date and count in them was looked up again in the raw data, and mistakes found that way were corrected.

## How this was made

The positions taken in the answers, and the requests made to MHCLG, are the author's own.

An AI assistant (Claude, made by Anthropic) was used throughout. It downloaded and checked the data, ran the counts, and wrote up the answers from the author's spoken views. The author reviewed each answer and asked for the evidence to be checked again before the text was finalised.

## Limits

- **One council.** Camden is a single inner London borough. Nothing here is a national sample, and no figure should be scaled up to England.
- **Published data only.** These are gaps in what Camden publishes. Camden may hold more than it publishes, and for appeal results and site outlines it says or shows that it does.
- **A snapshot.** The live dataset changes daily. A reader checking today will get slightly different counts.
- **Camden's labels are taken as filed.** A count by label is a count of how Camden filed things. Some labels are wrong for the record they sit on.
- **Text searches miss things.** Figures that rest on searching descriptions, such as which older permissions are named, will miss a reference written in an unusual way, and can pair the wrong records.
- **Reading the proposals involves judgement.** Deciding whether a label is "named in Table 1" is a reading of MHCLG's wording. The full table of calls is published so that anyone can disagree and count again.
- **Nothing here is about paper or microfiche records.** Camden says its published data goes back to 1 January 2010.
- **Nothing here measures cost or staff time.**
- **Appeal results were not checked with the Planning Inspectorate.** Its casework portal was offline on every attempt. The four refused-then-allowed applications in the Question 4 answer were looked up on Camden's own online planning register on 30 December 2026, and all four show the appeal as allowed. For two of the four, the date on the register is later than the date quoted in the answer, which comes from a later application's description: 19 February 2016 against 18 February 2016, and 26 November 2025 against 5 November 2025.
- **Most register links were not opened.** They were copied from Camden's data.
- **This is not an official statistic,** and it is not the view of Camden or of MHCLG.

## What is deliberately not included, and why

| Left out | Why |
|---|---|
| Applicant names and case officer names | Camden's data includes them. They are personal data, and nothing in this work needs them. They appear nowhere in this project. |
| Addresses, descriptions and map points in the record lists | Descriptions are free text, and free text can hold a person's name. So the lists are references only: number, type, decision, dates and register link. Anyone can still reach the full record through the link. |
| The raw download from Camden | It contains the names above, and one file is too large for GitHub. It is linked in [CREDITS.md](CREDITS.md). |
| The working files of the wider data check | They quote values from the name columns as evidence. |
| MHCLG's draft specification | Its website states the Open Government Licence v3.0, except where otherwise stated. Its GitHub repository has no licence file, so it is linked and not copied. |
| The consultation document | Only the four questions and a few short phrases are quoted. |

One thing to know: the four answers name the addresses of thirteen example properties, some of them private homes, because that is the text as written for the consultation. All are on Camden's public register. No applicant or officer is named anywhere in this project.

## Data and rights

- **Camden's data** is published under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). The record lists here are taken from it.
- Contains public sector information licensed under the Open Government Licence v3.0.
- Contains OS data © Crown copyright and database right 2026
- **The Open Government Licence does not cover personal data.** That is why names were left out, and why the lists are references only.
- **This project's own work** (the answers, this page, the charts and the lists as arranged here) is © 2026 Onyebuchi Emenike, under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). You may reuse it if you give credit.
- Full details are in [LICENSE](LICENSE) and [CREDITS.md](CREDITS.md). Nothing here is legal advice.

## How to cite

> Emenike, Onyebuchi (2026). *Does the planning application data standard fit real records? Evidence from Camden's open data.* Built on: London Borough of Camden, "Planning Applications" (dataset 2eiu-s2cw), Camden Open Data, as updated 15 December 2026.

A machine-readable version is in [CITATION.cff](CITATION.cff).

## Corrections

If you find a mistake, or think something here should not be published, please open an issue on this repository and say which file and which row.

## About

By Onyebuchi Emenike. The answers were prepared for the MHCLG consultation "Data standard for planning applications", closing at 11:59pm on 30 December 2026.
