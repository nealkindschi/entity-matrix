# Priority Tier Rubric

entity-matrix loads this during SKILL.md Step 7, after the entity × page matrix is built, to classify every row into a priority tier and order the final prioritized list.

## Tier thresholds

Based on the number of *competitor* pages (up to 10, plus Your Page in URL mode which is never counted toward frequency) that contain the entity:

| Tier | Frequency | Meaning |
|---|---|---|
| **Must-Have** | ≥ 70% of pages analyzed (7-10 out of 10) | Nearly universal on the SERP — omitting it signals thin coverage relative to what's already ranking |
| **Recommended** | 40-69% (4-6 out of 10) | Common enough that its absence would be noticeable to a competitive reviewer |
| **Opportunity** | 10-39% (1-3 out of 10) | Rare on the SERP — a differentiation angle, not yet table-stakes |

If fewer than 10 pages were successfully fetched (see SKILL.md error handling), recompute the percentage thresholds against the actual number of pages analyzed, not a fixed denominator of 10. Use this method so the three tiers always come out as non-overlapping, gap-free integer bands:

1. Must-Have floor = ceiling(0.70 × N)
2. Recommended floor = ceiling(0.40 × N)
3. Recommended's ceiling is always (Must-Have floor − 1); Opportunity's ceiling is always (Recommended floor − 1); Opportunity's floor is always 1.

**Example at N=8:** Must-Have floor = ceiling(5.6) = 6, so Must-Have is 6-8. Recommended floor = ceiling(3.2) = 4, so Recommended is 4-5 (since Must-Have starts at 6). Opportunity is 1-3.

**Example at N=9 (odd N, the harder case):** Must-Have floor = ceiling(6.3) = 7, so Must-Have is 7-9. Recommended floor = ceiling(3.6) = 4, so Recommended is 4-6. Opportunity is 1-3.

There is no tier for 0-occurrence entities — every row in the matrix came from at least one fetched page by construction, so a true "appears nowhere" entity can't be represented here. (Entities present only on "Your Page" and absent from every competitor are surfaced in the Gap Analysis section instead, as an existing strength — not as a matrix tier.)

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

Order the "Prioritized Entity List" section of the output as: all Must-Have entities (by descending avg. salience), then all Recommended entities (by descending avg. salience), then all Opportunity entities (by descending avg. salience). Every entity in the report must show its page-count and tier — never present a ranked entity without that evidence.
