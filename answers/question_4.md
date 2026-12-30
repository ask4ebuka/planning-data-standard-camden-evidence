# Question 4: the scope of the decision specification

An answer to the MHCLG consultation "Data standard for planning applications" (published 18 November 2026, closing 11:59pm on 30 December 2026). The text is as prepared on 30 December 2026.

## The question

> Do you agree with the proposed scope of the planning decision specification? If not, please provide further details of why.

## The answer

I agree with the proposed scope, with reservations. My main reservation is that it does not deal with appeals. Table 2 lists eight kinds of record and does not mention appeals at all. The draft specification does allow a decision notice to be issued by the Planning Inspectorate, but it does not say who must publish it, and it has no event or reference for the appeal itself.

I have tested this against open data published by the London Borough of Camden. That is one council's data, so it shows what a real register looks like and is not a national picture.

In that data, 2,072 applications have an appeal status: 2,043 are marked "Appeal Decided" and 29 "Appeal Lodged". The data has no field that says whether an appeal was allowed or dismissed. Where the council made a decision, the record still shows that decision. So an application that was refused by the council and then allowed on appeal still reads as "Refused". Each of these is a real application that anyone can look up by its number:

- 2014/6046/P, KFC, 239 Camden High Street. Shows "Refused", 3 March 2015. A later application, 2026/2120/P, describes it as allowed on appeal on 19 August 2015 (appeal reference APP/X5210/W/15/3011324).

- 2014/1617/P, 100 Avenue Road. A 24-storey building and a second building of part seven and part five storeys, with 184 homes in total. Shows "Refused" by committee, 3 October 2014. A later application, 2026/0312/P, describes it as allowed at appeal on 18 February 2016 (APP/X5210/W/14/3001616).

- 2023/0093/P, Alpha House, Regis Road. Shows "Refused", 25 August 2023. A later application, 2026/5089/P, describes it as allowed at appeal on 5 July 2024 (APP/X5210/W/24/3337347).

- 2025/3220/P, 1 Well Road. Shows "Refused", 11 September 2025. A later application, 2025/5765/P, describes the appeal as allowed on 5 November 2025 (APP/X5210/D/25/3374744).

In each case the only trace of the appeal result in the published data is free text in the descriptions of one or more later applications, made months or years afterwards. Anyone relying on the published data could believe the scheme was turned down. Camden's own online planning register does show that all four appeals were allowed. So the council holds the result. It is the published data that leaves it out.

I ask MHCLG to link each appeal to the application it concerns, so that the result of the appeal is easy to reach from the council's record. That needs three things:

- a clear statement that appeal decisions are in scope;

- a clear statement of who publishes them;

- a place for the appeal reference, so that the council's record and the appeal decision point to each other.

I expect this to add little work to the systems already in place. The council already records the appeal and its result on its own register, and the Planning Inspectorate records it too. The draft already lets a decision notice from an inspector or the Secretary of State point to the application.

A second, smaller point concerns withdrawals. When an application is withdrawn, the council neither grants nor refuses it. But in Camden's data a withdrawal is stored as if it were a decision. Application 2025/5715/P, at 94-97 Great Russell Street, shows the decision "Withdrawn Decision" with a decision date of 12 March 2026, although nobody granted or refused it. It is one of 6,186.

This matters as soon as the data is used. Anyone counting how many applications a council decides, or how quickly it decides them, could count these as decisions and get the wrong answer. The draft standard already treats a withdrawal as separate from a decision, and I support that. I ask that the withdrawal date be required whenever an application has been withdrawn, so that a withdrawal always has its own place and is never recorded as a decision.

Source: London Borough of Camden, "Planning Applications" (dataset 2eiu-s2cw), Camden Open Data, as updated 15 December 2026.

## Check it yourself

- How each figure was counted, with a register link for each example record: [evidence/evidence_q4/README.md](../evidence/evidence_q4/README.md)
- The full record lists behind the figures: [evidence/evidence_q4](../evidence/evidence_q4)
- What each column in the lists means: [data-dictionary.md](../data-dictionary.md)
