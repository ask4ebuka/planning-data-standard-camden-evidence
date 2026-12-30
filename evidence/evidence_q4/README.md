# Question 4: references to the data

Every claim checked for Question 4, with where it comes from and how a reader can check it. Made on 30 December 2026 from the raw Camden file, which was not changed. The raw file is not republished here: see [CREDITS.md](../../CREDITS.md) for where to get it.

The answer these figures support is in [answers/question_4.md](../../answers/question_4.md).

How to cite the dataset and a single record: see [evidence_q2/README.md](../evidence_q2/README.md). The same rules apply here.

**The proposal being tested**

> MHCLG. *Data standard for planning applications*, consultation document, Table 2 (the eight datasets of the planning decision specification). Published 18 November 2026.

## Claim by claim

| # | Claim | Figure | How it was counted | Full list | Example records |
|---|---|---|---|---|---|
| 1 | Applications with an appeal status show no appeal result | 2,072 | "System Status" is "Appeal Decided" (2,043) or "Appeal Lodged" (29). No column holds an appeal outcome. Not every one has a council decision: "Decision Type" is blank on 47 and a non-determination on 83. Four have the "Decision Level" value "Decision from Appeal", which Camden does not define | [q4_appeals.csv](q4_appeals.csv) | 2014/6046/P |
| 2 | Over a third of refusals went to appeal | 1,917 of 5,466 | Refusals are "Decision Type" starting "Refus", plus "Prior Approval Required - Approval Refused". 1,917 of them have an appeal status | [q4_appeals.csv](q4_appeals.csv) | 2014/6046/P |
| 3 | Some records still say "Refused" although a later application says the scheme was allowed on appeal | About 100. **An estimate** | Text search: a later description says "allowed on appeal" (or similar) and names an application that shows a refusal and an appeal status. The search found 98 | [q4_refused_but_described_as_allowed_on_appeal.csv](q4_refused_but_described_as_allowed_on_appeal.csv) | 2014/6046/P, contradicted by 2026/2120/P |
| 4 | Conditions are heavily used but not published | 9,170 follow-ups | "Application Type" contains "Approval of Details" (5 labels) | [q4_condition_followups.csv](q4_condition_followups.csv) | 2026/5182/P |
| 5 | The only council publishing conditions on the national test site gives no wording | 5,305 of 5,305 blank | MHCLG's staging (test) file `planning-application-condition.csv`, copy of 1 December 2026: all rows are Doncaster's, and "description" is blank on every one | (source file not republished here; see [CREDITS.md](../../CREDITS.md)) | 23/00002/FUL-1 |
| 6 | Permissions granted with a legal agreement give no reference to it | 3,653 | "Decision Type" mentions "106", leaving out the 6 that only agree a variation | [q4_granted_with_legal_agreement.csv](q4_granted_with_legal_agreement.csv) | 2026/3361/P |
| 7 | Some applications are about changing a legal agreement | 45 | "Application Type" is "Section 106A", "S106 Deed of Variation" or "Section 106BA" | [q4_changes_to_legal_agreements.csv](q4_changes_to_legal_agreements.csv) | 2026/3526/P |
| 8 | Withdrawals are recorded as decisions | 6,186 | "Decision Type" is "Withdrawn Decision". Each has a date in "Decision Date". "Decision Level" is "Withdrawn" on 4,316, "Withdrawn-Council" on 1,782, "Delegated" on 87 and committee on 1. Camden does not define "Withdrawn-Council" | [q4_withdrawn.csv](q4_withdrawn.csv) | 2025/5715/P |
| 9 | The draft standard can hold an inspector's decision, but has no appeal event or appeal reference | See right | Read in MHCLG's draft specification as it stood on 14 December 2026 (not republished here; see [CREDITS.md](../../CREDITS.md)): `specification/guidance/dataset/decision-notice/field/decision-maker.md` says that for an appeal decision the notice's organisation is the Planning Inspectorate and the decision-maker is `planning-inspector`. `data/codelist/permission-process-event.csv` lists 16 timeline events and none is an appeal. `specification/dataset/decision-notice.schema.md` has no field for an appeal reference | | |

## The worked example: application 2014/6046/P

| Application | What the record shows | Register link |
|---|---|---|
| 2014/6046/P | Full planning permission. Decision "Refused", 03/03/2015, by an officer. Status "Appeal Decided". No appeal result | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=394960 |
| 2016/1434/P | Variation of condition 6. Its description says 2014/6046/P was "allowed on appeal under APP/X5210/W/15/3011324 dated 19/08/2015". Registered 21/03/2016, granted 22/04/2016 | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=432835 |
| 2026/2120/P | Variation of condition 3 (hours of use). Its description says 2014/6046/P was "allowed on appeal on 19/08/2015" and gives the appeal reference APP/X5210/W/15/3011324. Granted 19/10/2026 by committee | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=679586 |

The only places Camden's data records that this appeal was allowed are the descriptions of two later applications, 2016/1434/P and 2026/2120/P.

## Register links for the other example records

| Application | What it is | Register link |
| --- | --- | --- |
| 2026/5182/P | Signs off condition 5 of permission 2025/2970/P | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=692039 |
| 2026/3361/P | Granted subject to a section 106 legal agreement | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=684381 |
| 2026/3526/P | Asks to change a legal agreement. Not yet decided | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=685026 |
| 2025/5715/P | Withdrawn, recorded as "Withdrawn Decision" on 12/03/2026 | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=669609 |

The register links were copied from the data. Most were not opened. The exception is the four refused applications named in the answer (2014/6046/P, 2014/1617/P, 2023/0093/P and 2025/3220/P): their register pages were read on 30 December 2026, and each shows the appeal as allowed. On two of them the register's date is later than the date given in the later application's description: 19/02/2016 against 18/02/2016 for 2014/1617/P, and 26/11/2025 against 05/11/2025 for 2025/3220/P.

## What is in the CSV files

One row per application, with: application number, application type, registered date, decision type, decision date, decision level, system status, and register link. Every column is explained in [data-dictionary.md](../../data-dictionary.md).

The lists are references only. The address, the description and the map point were left out on purpose, and so were applicant and officer names.

The file for claim 3 is different. Each row is a pair: the refused application, and the later application whose description says it was allowed on appeal. One refused application can appear in several rows.

## Limits to state alongside any figure

- One council's published data.
- Claim 3 is a text search. A description that names several applications can pair the wrong one, so a pair is reliable only once both records have been read. The pair 2014/6046/P and 2026/2120/P has been read and is sound.
- An appeal is decided by a planning inspector or, in recovered cases such as 100 Avenue Road (2014/1617/P), by the Secretary of State. It is not decided by the council. The data shows the result is missing. It does not show who ought to publish it.
- Claim 5 is one council on a test site, not a live national service.
