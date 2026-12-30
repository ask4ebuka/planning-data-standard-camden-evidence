# Question 7: references to the data

Every claim checked for Question 7, with where it comes from and how a reader can check it. Made on 30 December 2026 from the raw file, which was not changed. The raw file is not republished here: see [CREDITS.md](../../CREDITS.md) for where to get it.

The answer these figures support is in [answers/question_7.md](../../answers/question_7.md). Every column in the lists is explained in [data-dictionary.md](../../data-dictionary.md). The lists are references only: the address, the description, the map point and all names were left out on purpose.

How to cite the Camden dataset and a single record: see [evidence_q2/README.md](../evidence_q2/README.md).

**What "historic" means here.** The consultation defines it as any application submitted before the new rules start. On that definition every record in Camden's data today is historic.

**How far back Camden's published data goes.** It starts with applications registered in 2010 (4,813 that year). Only one decision is dated before 2010: reference 21214, dated 1975. So the data says nothing about microfiche or paper records.

## Claim by claim

| # | Claim | Figure | How it was counted | Full list | Example records |
|---|---|---|---|---|---|
| 1 | New follow-up applications keep relying on older permissions | See the table below | Follow-ups are approval of details, non-material amendments, variations of condition and reserved matters. Each description was searched for the reference of another application. The year in that reference number was compared with an imagined start date of 1 January 2022. This is not the date permission was granted: of the 165 from 2026, 60 name only applications decided in 2022 or later. For example, 2026/1264/P names 2021/3343/P, which was granted on 18/04/2024 | [q7_2026_followups_relying_on_pre2022_permissions.csv](q7_2026_followups_relying_on_pre2022_permissions.csv) (the 165 from 2026) | 2026/3084/P relies on 2011/0723/P |
| 2 | Many applications are decided in a later year than they were registered | 927 of 4,375 outcomes dated 2026 | "Decision Date" in 2026 and "Registered Date" before 2026. Includes withdrawals. 813 were registered in 2025; 114 earlier, back to 2017 | [q7_decided_in_2026_registered_earlier.csv](q7_decided_in_2026_registered_earlier.csv) | 2012/6476/P (registered 2012, granted 2024, so not in this list but the clearest case) |
| 3 | Some applications are still undecided | 1,060, of which 180 were registered before 2026 and 7 before 2022 | "System Status" is "Registered" | [q7_still_undecided.csv](q7_still_undecided.csv) | 2018/5206/P |
| 4 | Applications name older permissions that are not in the published data at all | 1,946 applications name one or more of 759 such permissions | A reference dated 2009 or earlier appears in the description, and no record with that reference exists in the data | [q7_applications_naming_pre2010_permissions_not_in_data.csv](q7_applications_naming_pre2010_permissions_not_in_data.csv) | 2013/2027/P names 2004/2307/P |
| 5 | One King's Cross permission is named by at least 230 applications | 230 | The description contains "2004/2307/P". Another 13 give the number without the final "/P", which makes 243. That permission is not itself in the data | [q7_applications_naming_kings_cross_2004_2307_P.csv](q7_applications_naming_kings_cross_2004_2307_P.csv) | 2013/2027/P |
| 6 | A basic record already exists for nearly every completed application | 74,087 of 74,093 | Completed applications that have a reference, address, description, type, decision, decision date and web link | | |
| 7 | The draft standard has no field marking a record as converted, or saying where it came from | No such field | The draft's specification and documentation were searched for "legacy", "historic", "provenance" and "migrat". The words appear in places, but none describes such a field | | |

### The start-date test (claim 1)

Imagine the new rules had started on 1 January 2022, for new applications only.

| Year registered | Follow-ups that name another application | Of those, naming one with a reference number from 2021 or earlier | Share |
|---|---|---|---|
| 2022 | 657 | 620 | 94% |
| 2023 | 707 | 499 | 71% |
| 2024 | 718 | 324 | 45% |
| 2025 | 716 | 179 | 25% |
| 2026 (to mid-December) | 805 | 165 | 20% |

The year is the one in the reference number. Some of the applications counted in the third column were granted in 2022 or later.

### The older permissions named most often (claim 4)

| Permission not in the data | Named by |
|---|---|
| 2004/2307/P (King's Cross outline permission) | 230 applications |
| 2006/3394/L | 96 |
| 2007/5230/L | 61 |
| 2007/0823/P | 26 |
| 2004/2311/P | 25 |

## Register links for the example records

| Application | What it shows | Register link |
| --- | --- | --- |
| 2026/3084/P | Granted 16/11/2026. Signs off condition 4 (green wall) of 2011/0723/P | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=683460 |
| 2011/0723/P | The original permission, granted 20/06/2011 | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=260062 |
| 2012/6476/P | Registered 18/12/2012, granted 15/07/2024 | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=341599 |
| 2018/5206/P | Registered 02/11/2018, still undecided | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=490538 |
| 2013/2027/P | Signs off condition 55 of 2004/2307/P, which is not in the data | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=354166 |
| 21214 | The only decision dated before 2010: 05/09/1975 | https://planningrecords.camden.gov.uk/NECSWS/Redirection/redirect.aspx?linkid=EXDC&PARAM0=110441 |

The register links were copied from the data and not opened.

## Limits to state alongside any figure

- **Nothing here is about microfiche.** The data holds no paper-era records.
- **Nothing here measures staff time or cost.** "A basic record exists" is not an estimate of effort.
- **Filled in does not mean correct.** The audit found duplicates, wrong map points and impossible dates in this same data.
- Claims 1, 4 and 5 rest on text searches of the description. A follow-up that names its parent in some other way is missed.
- One council's published data. Not a national sample.
