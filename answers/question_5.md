# Question 5: the data requirements for decisions

An answer to the MHCLG consultation "Data standard for planning applications" (published 18 November 2026, closing 11:59pm on 30 December 2026). The text is as prepared on 30 December 2026.

## The question

> Do you agree with the list of proposed data requirements that will be in scope for the planning decision specification? If not, please provide further details of why.

## The answer

I agree with the list of data requirements, with reservations. The consultation document does not set out the individual requirements, so I have used the draft specification it links to, as it stood on 14 December 2026. I have tested it against open data published by the London Borough of Camden. That is one council's data, so it shows what a real register looks like and is not a national picture.

My first reservation is that the decision outcome allows only two answers, "grant" or "refuse". The draft describes these as initial values that can be extended where evidence of other outcomes requires it. The records below are that evidence. Some real decisions are neither. Application 2022/4007/A, at 26 Tolmers Square, asked for several signs. The council approved some and refused others in a single decision, recorded as "Part Granted/Refused". It is one of 240 such decisions in the data. Recording it as "grant" would make the refused signs look approved, and "refuse" would make the approved signs look refused.

Prior approvals show the same problem. Application 2025/5021/P, at 376 Finchley Road, was decided as "Prior Approval not required": the council looked and found its approval was not needed. That is neither a grant nor a refusal, and it is one of 58. Application 2022/5360/P, at 54 Hawtrey Road, was decided as "Grant Prior Approval" but is filed under a catch-all application type. Only the decision wording shows that it was a prior approval and not a planning permission. Recorded simply as "grant", that would be lost.

I ask MHCLG to widen the decision outcomes in the specification: to include a "split decision" outcome, and to keep prior approval outcomes distinct from the grant or refusal of planning permission. I expect this to add little work for the officer. For a split decision, one value is recorded, and the decision notice then declares what was granted and what was refused.

My second reservation is that the list will be difficult to meet when existing records are converted into the new format. Some facts marked as compulsory are not in the data published today. Application 2016/2458/P, at the Stables Market, has a single map point where the list requires an outline of the site, and no application in the data has an outline. Camden says it captures site outlines but publishes only points, because of map licensing. Application 2022/1224/P, at 124 Theobald's Road, has a valid date of 23 March 2022 and a registered date of 30 June 2022. Neither is described as the date received, which the list requires.

The draft says a compulsory fact is needed only when it applies, but it has no general rules yet for when that is. I ask MHCLG to set them, and to say what to record when a fact does apply but an older record does not hold it, so that an honest blank is not counted as an error. Without that, councils converting existing records will be pushed to guess or invent values.

Source: London Borough of Camden, "Planning Applications" (dataset 2eiu-s2cw), Camden Open Data, as updated 15 December 2026.

## Check it yourself

- How each figure was counted, with a register link for each example record: [evidence/evidence_q5/README.md](../evidence/evidence_q5/README.md)
- The full record lists behind the figures: [evidence/evidence_q5](../evidence/evidence_q5)
- What each column in the lists means: [data-dictionary.md](../data-dictionary.md)
