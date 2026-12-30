# Credits and sources

This project rests on data and documents published by others. This page says what was used, where to get it, and on what terms.

## 1. London Borough of Camden: "Planning Applications"

The main source. Every record list in the [evidence](evidence/) folder comes from it.

- **Dataset:** "Planning Applications", dataset `2eiu-s2cw`, Camden Open Data.
- **Where to get it:** https://opendata.camden.gov.uk/resource/2eiu-s2cw.json This address returns 1,000 rows at a time. Use `$limit` and `$offset` to get the rest.
- **Camden's own description of it:** https://opendata.camden.gov.uk/api/views/2eiu-s2cw.json
- **The copy used:** the data as updated on 15 December 2026, downloaded the same day. 83,459 rows, which hold 83,417 different application numbers.
- **Licence:** [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

Contains public sector information licensed under the Open Government Licence v3.0.

Contains OS data © Crown copyright and database right 2026

The second line is the statement Camden requires from anyone who uses this dataset.

The dataset changes daily. Anyone who downloads it today will get slightly different counts from the ones here. The raw download is not republished in this project: see "What is deliberately not included" in the [README](README.md).

## 2. Camden's online planning register

Each row in the record lists carries a link to the application's page on Camden's planning register. Most links go to `planningrecords.camden.gov.uk`, and 45 rows go to `planningregister.org`. The links are Camden's, copied from the dataset above. Nothing from the register is republished here. The register pages for four applications named in the Question 4 answer were read on 30 December 2026 to confirm their appeal results.

## 3. MHCLG: the consultation

The proposals the data was tested against.

- Ministry of Housing, Communities and Local Government. *Data standard for planning applications*. Consultation, published 18 November 2026, closing at 11:59pm on 30 December 2026.
- **Consultation page:** https://www.gov.uk/government/consultations/data-standard-for-planning-applications
- **Consultation document:** https://www.gov.uk/government/consultations/data-standard-for-planning-applications/data-standard-for-planning-applications

The consultation is published under the Open Government Licence v3.0, except where otherwise stated. This project quotes the four questions it answers and a few short phrases from the document's tables. It does not republish the document.

## 4. MHCLG: the draft specification

- Ministry of Housing, Communities and Local Government. *Planning application data specification* (draft).
- **Where to read it:** https://digital-land.github.io/planning-application-data-specification/
- **The copy used:** the draft as it stood on 14 December 2026.

The draft's website states the Open Government Licence v3.0, except where otherwise stated. Its GitHub repository has no licence file, so the draft is linked and not copied. Where a reference sheet gives a file path such as `data/codelist/decision.csv`, that is a path inside MHCLG's draft.

## 5. MHCLG: the Planning Data platform's test site

Used for a small number of comparisons in the reference sheets for Questions 4 and 5. It is not used in the four answers.

- MHCLG's public staging (test) site for the Planning Data platform: the `planning-application` and `planning-application-condition` datasets, as last changed on 1 December 2026 and downloaded on 29 December 2026.
- **Where they were:** https://files.staging.planning.data.gov.uk/dataset/planning-application.csv and https://files.staging.planning.data.gov.uk/dataset/planning-application-condition.csv
- **Licence stated by the platform:** Open Government Licence v3.0 "except where otherwise stated", with the attribution "© Crown copyright and database right 2026".

This is a test environment and not a published service. Nothing from it is republished here.

## The licence for this project's own work

See [LICENSE](LICENSE). In short: the writing, the charts and the record lists as arranged here are under Creative Commons Attribution 4.0. The Camden data inside the record lists stays under the Open Government Licence v3.0, and anyone who reuses the lists should credit Camden under that licence and keep the Ordnance Survey line in section 1, which Camden requires.

The Open Government Licence does not cover personal data. That is one reason the lists carry no names, addresses or descriptions.

## Similar projects that shaped the layout

The layout of this project borrows from public projects that publish evidence built on government data, among them mySociety's `composite_uk_imd` (for its way of stating separate licences) and several one-person projects on planning data. None of their content is used here.

## If something here should not be published

Please open an issue on this repository and say which file and which row. It will be looked at and, where the concern is sound, removed.
