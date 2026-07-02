# Priority Tier Rubric

entity-matrix loads this during SKILL.md Step 8, after the entity × page matrix is built, to classify every row into a priority tier and order the final prioritized list.

## Tier thresholds

Based on the entity's **weighted frequency** — competitor pages count as 1 each, the SERP Page counts as 2 (see "SERP Page weighting" below), and "Your Page" is never counted toward frequency in either mode:

| Tier | Frequency | Meaning |
|---|---|---|
| **Must-Have** | ≥ 70% of the weighted total | Nearly universal on the SERP — omitting it signals thin coverage relative to what's already ranking |
| **Recommended** | 40-69% | Common enough that its absence would be noticeable to a competitive reviewer |
| **Opportunity** | 10-39% | Rare on the SERP — a differentiation angle, not yet table-stakes |

Compute the integer page-count bands with this general method, so the three tiers always come out as non-overlapping, gap-free bands for any denominator N':

1. Must-Have floor = ceiling(0.70 × N')
2. Recommended floor = ceiling(0.40 × N')
3. Recommended's ceiling is always (Must-Have floor − 1); Opportunity's ceiling is always (Recommended floor − 1); Opportunity's floor is always 1.

**Example at N'=8 (8 competitor pages, no SERP Page available):** Must-Have floor = ceiling(5.6) = 6, so Must-Have is 6-8. Recommended floor = ceiling(3.2) = 4, so Recommended is 4-5 (since Must-Have starts at 6). Opportunity is 1-3.

**Example at N'=9 (odd N', the harder case):** Must-Have floor = ceiling(6.3) = 7, so Must-Have is 7-9. Recommended floor = ceiling(3.6) = 4, so Recommended is 4-6. Opportunity is 1-3.

There is no tier for 0-occurrence entities — every row in the matrix came from at least one fetched source by construction, so a true "appears nowhere" entity can't be represented here. (Entities present only on "Your Page" and absent from every competitor and the SERP Page are surfaced in the Gap Analysis section instead, as an existing strength — not as a matrix tier.)

## SERP Page weighting

The SERP Page (SKILL.md Step 3 — entities logged directly from the live search results themselves, before clicking through to any competitor page) counts for **2** toward an entity's frequency, not 1. Google surfacing an entity directly on the results page — in a title or snippet — is a stronger relevance signal than any single competitor's independent editorial choice to include it on their own page, so it should pull harder toward Must-Have.

This changes both the numerator and the denominator used in "Tier thresholds" above:

- **N** = the number of competitor pages successfully fetched (up to 10) — same as before this weighting existed.
- **N'** (the denominator actually used for tier bands) = N + 2, if the SERP Page was successfully logged in Step 3. If Step 3 failed or returned no usable entities, N' = N (no bonus) and no entity gets the weighting bonus below.
- For each entity, its **weighted count** = (number of competitor pages containing it) + 2, if the entity is present on the SERP Page, else just the raw competitor-page count.
- Compute the entity's tier from weighted count ÷ N', using the ceiling-based bands from "Tier thresholds" with N' as the denominator.

**Worked example:** N=10 competitor pages, SERP Page successfully logged, so N'=12. Must-Have floor = ceiling(0.70×12) = ceiling(8.4) = 9, so Must-Have is 9-12. Recommended floor = ceiling(0.40×12) = ceiling(4.8) = 5, so Recommended is 5-8. Opportunity is 1-4.

An entity appears on 3 competitor pages AND on the SERP Page: weighted count = 3 + 2 = 5. 5 falls in the Recommended band (5-8) at N'=12. Without the SERP Page's weight, this same entity would only be 3/10 = 30% → Opportunity under the old N=10 bands. The SERP Page's presence is what pulls it up a full tier — this is the mechanism, not just a cosmetic label.

An entity appears on 7 competitor pages but NOT on the SERP Page: weighted count = 7 + 0 = 7. 7 falls in the Recommended band (5-8) at N'=12, even though 7/10 = 70% would have been Must-Have under the old N=10 bands. This is an intentional consequence of introducing a stronger, google-sourced signal into the same scale — a purely editorial 7/10 entity is no longer automatically Must-Have once the SERP Page's own recognition signal is part of the denominator.

When reporting an entity's evidence in the Prioritized Entity List, always show both the weighted count and its components, e.g. "5/12 (3 competitor pages + SERP Page)" — never show only the weighted number without the breakdown, since the breakdown is what makes the SERP Page's contribution legible to the reader.

## Salience scoring, for tie-breaking

When ordering entities *within* a tier, break ties using average salience across the pages where the entity appears. Convert each page's salience rating to a number, average across the pages containing the entity, and rank descending:

| Salience | Score |
|---|---|
| Primary | 4 |
| High | 3 |
| Medium | 2 |
| Low | 1 |

### Worked example

Two Must-Have entities, both present on 8/10 pages:

- **Entity A**: salience ratings across its 8 pages = Primary, High, High, Primary, High, Medium, High, Primary → average = (4+3+3+4+3+2+3+4)/8 = 3.25
- **Entity B**: salience ratings = Medium, Medium, High, Low, Medium, Medium, High, Medium → average = (2+2+3+1+2+2+3+2)/8 = 2.125

Entity A ranks above Entity B in the Must-Have list, despite identical page-frequency, because it's more prominent where it appears.

## Applying this to the final list

Order the "Prioritized Entity List" section of the output as: all Must-Have entities (by descending avg. salience), then all Recommended entities (by descending avg. salience), then all Opportunity entities (by descending avg. salience). Per SKILL.md's Style guidance, each tier is a table row, not a prose sentence — but every row must still show its weighted page-count breakdown and tier; never present a ranked entity without that evidence just because the format is more compact.
