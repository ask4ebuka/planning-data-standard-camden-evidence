# Data dictionary: what each column means

This page explains every column in the record lists in the [evidence](evidence/) folder.

All the lists were made on 30 December 2026 from one download of the London Borough of Camden's "Planning Applications" dataset, as updated on 15 December 2026. See [CREDITS.md](CREDITS.md) for the source and its licence.

## Things that are true of every list

- **Format.** Plain CSV files: comma-separated, every value in double quotes, first row is the column names. They open in Excel, Google Sheets or any text editor.
- **One row per application**, unless the file's entry below says otherwise.
- **Dates** are written day/month/year, for example `15/07/2024`.
- **A blank value** means Camden's data had nothing in that column for that application. For example, an application that is still waiting for a decision has no decision type and no decision date.
- **Column names are Camden's own**, copied unchanged, except where the entry below says "made for this project".
- **The values are Camden's own**, copied unchanged. Nothing was corrected, tidied or filled in.
- **Camden does not publish a definition of its columns.** The meanings given here are a plain reading of the column names and of the values in them. Where a meaning is not certain, the entry says so.

## What was left out of every list, on purpose

The source data has 33 columns. These lists keep only the ones below. Left out are:

- the applicant's name and the case officer's name;
- the development address;
- the development description, which is free text;
- the map point.

To see the full record for any row, follow its register link.

## Columns copied from Camden's data

| Column | What it holds | Notes |
|---|---|---|
| `Application Number` | Camden's reference for the application, for example `2026/4887/T`. This is the number to search for on Camden's planning register. | Most follow the pattern year / number / letter. The letter is Camden's own code. In the examples used here, `T` is on tree notices, `L` on listed building applications and `A` on an advertisement application. A small number of references follow other patterns. Where an application is published twice, the first copy in the file is used, so the 42 applications that Camden publishes twice appear once in these lists. The two copies have different decision dates in 36 of the 42 cases. |
| `Application Type` | Camden's label for the kind of application, for example `Full Planning Permission` or `Approval of Details`. | Camden uses 62 different labels. All 62 are listed in `q2_label_matching.csv`. A label shows how Camden filed the application, which is not always what the application really was. |
| `Valid From Date` | The date Camden gives as the date the application was valid from. | Camden does not define this. It is not described as the date the application was received. |
| `Registered Date` | The date Camden gives as the date the application was registered. | Camden does not define this either. It is often later than the valid date. |
| `Decision Type` | Camden's label for the outcome, for example `Granted`, `Refused`, `Withdrawn Decision` or `Part Granted/Refused`. | Blank when no outcome is recorded. A withdrawal appears here as if it were a decision, although the council neither granted nor refused the application. |
| `Decision Date` | The date recorded against the outcome. | For a withdrawal, this is the date recorded for the withdrawal. |
| `Decision Level` | Camden's label for the level at which the outcome was reached, for example `Delegated` (decided by an officer), `Development Control Committee` or `Members Briefing`. | A fixed set of categories, not free text. The values in these lists are: `Delegated`, `Development Control Committee`, `Members Briefing`, `Withdrawn`, `Withdrawn-Council`, `Awaiting Legal Agreement`, `Decision from Appeal`, `Government Office for London`, `Secretary of State` and `UNKNOWN`. `Members Briefing` does not say who made the decision. |
| `System Status` | Where the application stands in Camden's system: `Registered` (not yet decided), `Final Decision`, `Withdrawn`, `Appeal Lodged` or `Appeal Decided`, or blank on a few rows. | A fixed set of categories. `Appeal Decided` says an appeal was decided. It does not say what the result was. |
| `Full Application` | A link to the application's page on Camden's online planning register. | Copied from the data. Most links go to `planningrecords.camden.gov.uk`, and 45 rows across 7 lists go to `planningregister.org`. Most were not opened when the lists were made, so check a link in your browser before relying on it. |

## Columns made for this project

| Column | In which file | What it holds | How it was made |
|---|---|---|---|
| `Days from valid to registered` | `q5_registered_over_28_days_after_valid.csv` | The number of days from the valid date to the registered date. | Registered date minus valid date. Only applications with more than 28 days are listed. |
| `Pre-2022 applications named` | `q7_2026_followups_relying_on_pre2022_permissions.csv` | The references of other applications, with a reference number from 2021 or earlier, that this application's description names. Two or more are separated by a semicolon. | A text search of the description for anything shaped like an application reference. The year is the one in the reference number, not the date of the decision: some of these were granted in 2022 or later. The description itself is not published here. |
| `Older applications named (not in the data)` | `q7_applications_naming_pre2010_permissions_not_in_data.csv` | The references, dated 2009 or earlier, that this application's description names and that have no record of their own in Camden's data. Two or more are separated by a semicolon. | The same kind of text search, followed by a check that no record with that reference exists. |

## Two files with their own layout

### `q2_label_matching.csv`: the label table

One row for each of Camden's 62 application type labels.

| Column | What it holds |
|---|---|
| `Camden Application Type` | The label, copied from Camden's data. |
| `Applications` | How many applications carry that label. |
| `Call against Table 1` | This project's reading of whether Table 1 of the consultation covers that label. One of six values, listed below. |

The six calls:

| Call | Meaning | Labels |
|---|---|---|
| `named in Table 1` | Table 1 names this kind of application. | 18 |
| `unclear: emergency tree notice` | Table 1 says "tree works" and does not say whether emergency notices count. | 2 |
| `unclear: listed building follow-up` | Table 1 covers approval of details, and does not say whether that includes details under a listed building consent. | 1 |
| `unclear: other prior approval` | Table 1 says "prior approval including..." and names some kinds. This label is a different kind, or names no kind. | 13 |
| `not mentioned: council own application` | The council's own applications, which Table 1 does not mention. | 6 |
| `not on the list` | Not in Table 1. | 22 |

These calls are a reading of Table 1's wording. Anyone who disagrees with a call can change it and add the figures up again. That is why the table is published.

### `q4_refused_but_described_as_allowed_on_appeal.csv`: the pairs

Each row is a pair of applications, not a single one. The first was refused. The second is a later application whose description says the first was allowed on appeal. One refused application can appear in several rows.

| Column | What it holds |
|---|---|
| `Refused application` | The reference of the application that shows a refusal. |
| `Its decision` | Camden's decision type for it. |
| `Its decision date` | The date of that decision. |
| `Its status` | Its system status, which shows that an appeal was lodged or decided. |
| `Its register link` | The link to its page on Camden's register. |
| `Later application` | The reference of the later application that describes the first as allowed on appeal. |
| `Later registered` | The date the later application was registered. |
| `Later register link` | The link to the later application's page on Camden's register. |

This list comes from a text search, so it is an estimate. A description that names several applications can pair the wrong one. Read both records before citing a pair.

## Every file, with its number of rows

The row counts below do not include the row of column names.

### Question 2 ([reference sheet](evidence/evidence_q2/README.md))

| File | Rows | What it lists |
|---|---|---|
| `q2_label_matching.csv` | 62 | Camden's application type labels, each with a call against Table 1 |
| `q2_emergency_tree_notices.csv` | 1,220 | Emergency notices of work to dead or dangerous trees |
| `q2_listed_building_followups.csv` | 1,561 | Approvals of details under a listed building consent |
| `q2_prior_approvals.csv` | 936 | Applications under permitted development labels |
| `q2_additional_storeys_filed_as_historic.csv` | 111 | Additional-storey applications filed under a catch-all label |
| `q2_council_own_applications.csv` | 552 | The council's own applications |

### Question 4 ([reference sheet](evidence/evidence_q4/README.md))

| File | Rows | What it lists |
|---|---|---|
| `q4_appeals.csv` | 2,072 | Applications with an appeal status |
| `q4_refused_but_described_as_allowed_on_appeal.csv` | 260 | Pairs: a refused application, and a later one that says it was allowed on appeal |
| `q4_condition_followups.csv` | 9,170 | Applications to approve details required by a condition |
| `q4_granted_with_legal_agreement.csv` | 3,653 | Permissions granted subject to a section 106 legal agreement |
| `q4_changes_to_legal_agreements.csv` | 45 | Applications to change a legal agreement |
| `q4_withdrawn.csv` | 6,186 | Withdrawals recorded as decisions |

### Question 5 ([reference sheet](evidence/evidence_q5/README.md))

| File | Rows | What it lists |
|---|---|---|
| `q5_no_location_at_all.csv` | 8 | Applications with no map point |
| `q5_split_decisions.csv` | 240 | Decisions that part granted and part refused |
| `q5_prior_approval_not_required.csv` | 58 | Decisions of "prior approval not required" |
| `q5_tree_notice_replies.csv` | 16,261 | Replies to tree notices, which are neither a grant nor a refusal |
| `q5_registered_over_28_days_after_valid.csv` | 10,521 | Applications registered more than 28 days after their valid date |
| `q5_followups_naming_no_other_application.csv` | 265 | Follow-up applications where the search found no reference to another application. At least 29 do name one, written in an unusual way |
| `q5_conditions_signed_off_in_parts.csv` | 456 | Candidates, not checked one by one: applications whose description suggests a condition signed off in parts |
| `q5_members_briefing.csv` | 5,982 | Decisions with the level "Members Briefing" |

### Question 7 ([reference sheet](evidence/evidence_q7/README.md))

| File | Rows | What it lists |
|---|---|---|
| `q7_2026_followups_relying_on_pre2022_permissions.csv` | 165 | Follow-up applications registered in 2026 that name an application with a reference number from 2021 or earlier |
| `q7_decided_in_2026_registered_earlier.csv` | 927 | Applications with an outcome dated 2026 that were registered in an earlier year |
| `q7_still_undecided.csv` | 1,060 | Applications still without a decision |
| `q7_applications_naming_pre2010_permissions_not_in_data.csv` | 1,946 | Applications that name an older permission that is not in Camden's data |
| `q7_applications_naming_kings_cross_2004_2307_P.csv` | 230 | Applications that name permission 2004/2307/P, the outline permission for King's Cross |
