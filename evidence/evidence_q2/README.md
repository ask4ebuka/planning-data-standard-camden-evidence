# Question 2: references to the data

Every claim checked for Question 2, with where it comes from and how a reader can check it. Made on 30 December 2026 from the raw Camden file, which was not changed. The raw file is not republished here: see [CREDITS.md](../../CREDITS.md) for where to get it.

The answer these figures support is in [answers/question_2.md](../../answers/question_2.md).

## How to cite the source

**The dataset**

> London Borough of Camden. *Planning Applications* (dataset 2eiu-s2cw). Camden Open Data. Open Government Licence v3.0. Data as updated 15 December 2026, downloaded the same day. https://opendata.camden.gov.uk/resource/2eiu-s2cw.json

- 83,459 rows, 83,417 different application numbers. 42 applications are published twice, so figures here count applications.
- The live dataset changes daily. A reader checking today will get slightly different counts, which is why the snapshot date is given.

**A single record**

> Camden planning application 2026/2916/T (Camden *Planning Applications* dataset, column "Application Type": "(CA) Notification of Emergency Works to Dead/Dangerous Tree(s)").

- The application number is the reference. Anyone can search for it on Camden's planning register.
- Each record also has a direct register link in the dataset's "Full Application" column. Those links are copied into the CSV files here. Most were not opened. The four in the Question 4 answer were.

**The proposal being tested**

> MHCLG. *Data standard for planning applications*, consultation document, Table 1. Published 18 November 2026.

## The method, so a reader can repeat it

1. Take the column "Application Type". Camden uses 62 different labels.
2. For each label, decide: named in Table 1, unclear, not mentioned, or not on the list.
3. Add up the applications under each call.

All 62 calls are in [q2_label_matching.csv](q2_label_matching.csv). Anyone who disagrees with a call can change it and re-add. That is the point of publishing the table.

## Claim by claim

| # | Claim | Figure | How it was counted | Full list | Example records |
|---|---|---|---|---|---|
| 1 | Table 1 covers most of Camden's applications on a strict reading | 77,312 of 83,417 (92.7%) | 18 labels that Table 1 names | [q2_label_matching.csv](q2_label_matching.csv) | 2026/5374/P (householder) |
| 2 | On a wider reading it covers more | 80,938 of 83,417 (97.0%) | Claim 1 plus the three unclear groups (claims 3 to 5) | [q2_label_matching.csv](q2_label_matching.csv) | |
| 3 | "Tree works" does not say whether emergency notices count | 1,220 | "Application Type" contains "Emergency Works" (2 labels: 988 conservation area, 232 TPO). Not all are five-day notices of felling: about 670 descriptions mention five days, and some are for smaller work such as removing branches | [q2_emergency_tree_notices.csv](q2_emergency_tree_notices.csv) | 2026/2916/T, 2026/4887/T, 2026/3963/T |
| 4 | Follow-ups to a listed building consent are not clearly covered | 1,561 | "Application Type" is "Approval of Details (Listed Building)" | [q2_listed_building_followups.csv](q2_listed_building_followups.csv) | 2026/1430/L |
| 5 | "Prior approval including..." leaves other permitted development records unclear | 845 unclear, 91 named | "Application Type" starts "GPDO" (14 labels, 936 applications). 91 are "Class A Householder extensions". 662 are "GPDO Prior Approval Determination" with no kind given. 19 are under two notification labels ("GPDO Notification" and "GPDO notification Class DA"), not prior approval labels | [q2_prior_approvals.csv](q2_prior_approvals.csv) | 2025/4724/P (demolition) |
| 6 | Additional storeys, which Table 1 names, are filed under a catch-all label | 111 | "Application Type" is "Historic application" and the description contains "additional stor" | [q2_additional_storeys_filed_as_historic.csv](q2_additional_storeys_filed_as_historic.csv) | 2022/5360/P |
| 7 | The council's own applications are not mentioned | 552, of which 394 under Regulation 3 or 4 | "Application Type" starts "Councils Own" (6 labels) | [q2_council_own_applications.csv](q2_council_own_applications.csv) | 2026/2211/P |

A note on claim 1. Table 1's description mentions conservation area consent, but its list of application types does not. The label table follows the list, so Camden's 253 applications labelled "Conservation Area Consent" are called "not on the list". Counting them as named would make the strict figure 77,565 (93.0%).

## Register links for the example records

| Application | What it is | Register link |
| --- | --- | --- |
| 2026/5374/P | Householder application | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=693264 |
| 2026/2916/T | Emergency tree notice, conservation area | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=682755 |
| 2026/4887/T | Emergency tree notice, conservation area | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=690470 |
| 2026/3963/T | Emergency tree notice, TPO tree | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=686950 |
| 2026/1430/L | Approval of details under a listed building consent | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=677226 |
| 2025/4724/P | Prior approval for demolition | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=666985 |
| 2022/5360/P | Additional storey, filed as "Historic application" | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=609510 |
| 2026/2211/P | Council's own application, Regulation 3 | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=679928 |

## What is in the CSV files

Each list has one row per application, with: application number, application type, registered date, decision type, decision date, and register link. Every column is explained in [data-dictionary.md](../../data-dictionary.md).

The lists are references only. The address, the description and the map point are in the source data but were left out on purpose, and so were applicant names and case officer names. Follow a row's register link to read the full record on Camden's own register.

## Limits to state alongside any figure

- One council's published data. It is not a national sample.
- The calls in the label table are a reading of Table 1's wording. Where the wording is unclear, the call says "unclear" rather than guessing.
- Camden's own labels are sometimes wrong for the record (claim 6 is an example), so a count by label is a count of how Camden filed things.
